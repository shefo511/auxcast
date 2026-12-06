# AuxCast protocol v1

The contract between the Android app (sender) and the server (receiver).
If the code and this file disagree, fix one of them in the same change.

## 1. Goals

- End-to-end latency of roughly 100 ms on a normal home Wi-Fi (hard target: under 150 ms).
- Simple enough to debug with Wireshark. No handshake that can get stuck.
- LAN only. No encryption and no authentication in v1.

## 2. Ports and discovery

| What | Value |
|---|---|
| Audio + control (UDP) | `5800` (env `AUDIO_PORT`) |
| Web UI + JSON API (TCP) | `8780` (env `WEB_PORT`) |
| mDNS service type | `_auxcast._udp.local.` |
| mDNS instance name | `AuxCast <hostname>` |
| mDNS port | the UDP audio port |
| mDNS TXT records | `v=1`, `web=8780`, `fmt=pcm16`, `rate=48000`, `ch=2` |

The app discovers the server with Android `NsdManager`. If discovery fails it
falls back to a manually typed IP address and remembers the last one that worked.

## 3. Audio format (v1)

- PCM, signed 16-bit little-endian, interleaved stereo, 48 000 Hz.
- One packet = 240 sample-frames = 5 ms = 960 bytes of audio.
- Why 5 ms and not 10 ms: 12 + 960 = 972 bytes fits in one Ethernet/Wi-Fi frame
  (MTU 1500). 10 ms of PCM (1920 bytes) would be IP-fragmented, and losing one
  fragment loses the whole packet.
- Bandwidth: 972 bytes x 200 packets/s = about 1.55 Mbit/s.
- The `codec` field in HELLO is reserved for Opus (codec = 1) so it can be added
  later without changing the header.

## 4. Packet header (12 bytes, big-endian)

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 2 | magic | ASCII `AX` (0x41 0x58). Anything else is ignored. |
| 2 | 1 | version | `1` |
| 3 | 1 | type | see below |
| 4 | 2 | session | random u16 chosen by the app every time Start is pressed |
| 6 | 2 | seq | u16, +1 per AUDIO packet, wraps. Compare with a signed 16-bit difference. |
| 8 | 4 | timestamp | u32, index of the first sample-frame in the packet (+240 per packet), wraps |

Types: `1` HELLO, `2` HELLO_ACK, `3` AUDIO, `4` PING, `5` PONG, `6` BYE.

### Payloads

- **HELLO** (app to server): `codec u8` (0 = PCM16), `channels u8` (2), `rate u32` (48000),
  `frame u16` (240), `name_len u8`, `name` (UTF-8 phone model, may be empty).
- **HELLO_ACK** (server to app): `status u8` (0 ok, 1 unsupported format, 2 busy),
  `jitter_ms u16`, `out_ms u16`.
- **AUDIO**: raw PCM bytes.
- **PING** (app to server): `echo u32` (the app's monotonic clock in ms).
- **PONG** (server to app): `echo u32` (copied from PING), `queued_ms u16`
  (audio waiting in the jitter buffer and ALSA), `lost u16` (packets lost in the last 5 s).
- **BYE**: empty.

## 5. Session flow

1. The app sends HELLO every 500 ms until HELLO_ACK (status 0) arrives.
   After 10 s without an answer it shows "server not responding" and keeps trying.
2. The app then sends AUDIO every 5 ms and PING every 1 s.
3. No PONG for 3 s: the app shows "reconnecting", picks a new session id and goes
   back to step 1 (Wi-Fi came back, roaming, server restarted...).
4. Stop button: the app sends BYE (3 times) and stops.
5. Server: a HELLO from a new sender replaces the current one (last one wins).
   No AUDIO for 3 s ends the session. AUDIO from an unknown (ip, session) is ignored.

## 6. Server playout

- Jitter buffer target: `JITTER_MS`, default 30 (allowed 10 to 200). Fill it before
  playback starts and again after an underrun.
- Missing packet: 5 ms of silence with a very short fade at the edges to avoid clicks.
  Late or duplicate packet: dropped.
- Clock drift (phone clock vs sound-card clock): watch the buffer level and nudge the
  playback speed by a tiny amount instead of dropping samples.
- ALSA device: `AUDIO_DEVICE` (default `plughw:0,0`), changeable from the web UI.
  Period 5 ms, 3 to 4 periods.
- The server closes the sound card after 5 s without audio so other programs can use it.

## 7. Latency budget (typical estimates, to be measured on real devices)

| Stage | ms |
|---|---|
| Android playback-capture buffer | 10 to 30 |
| Packet (5 ms frame) | 5 |
| Wi-Fi + UDP | 2 to 15 |
| Server jitter buffer | 20 to 40 |
| ALSA buffer | 10 to 20 |
| DAC / amplifier | 1 to 5 |
| **Total** | **about 50 to 115** |

The app shows an estimate: `capture + frame + RTT/2 + queued_ms`.

Wi-Fi quality is the biggest factor. The app holds a Wi-Fi lock and a partial wake lock
while streaming (best effort, behaviour differs between phone makers). Best results:
phone on 5 GHz, server on a network cable.

## 8. Web API (server, TCP `WEB_PORT`)

| Endpoint | Purpose |
|---|---|
| `GET /` | status page |
| `GET /api/status` | JSON: state, sender name and IP, queued_ms, lost, device, volume |
| `GET /api/devices` | ALSA playback devices |
| `POST /api/device` | `{ "name": "plughw:1,0" }` |
| `POST /api/volume` | `{ "percent": 0-100 }` (software gain, default 100) |
| `POST /api/test-tone` | plays a 2 s 440 Hz tone on the selected device |
