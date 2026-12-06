# Design: Liquid Glass x Luxury Black x Neon Green

One identity for the Android app and the server web page.

## Palette

| Token | Value | Use |
|---|---|---|
| `bg0` | `#030504` | deepest background |
| `bg1` | `#08110C` | end of the background gradient (a hint of green) |
| `neon` | `#39FF88` | accent: main button, active states, numbers |
| `neonDim` | `#17B85C` | pressed / secondary accent |
| `glow` | `#39FF88` at 35 to 55 % | soft glow behind accent elements |
| `glass` | white at 6 to 10 % | glass surface fill |
| `glassStroke` | white 18 % (top-left) to 3 % (bottom-right) | thin glowing edge |
| `textHi` | `#EAFBF1` | titles, numbers |
| `textMid` | `#9DB5A6` | secondary text |
| `warn` | `#FFC24D` | "this app blocks audio capture" |
| `danger` | `#FF4D5E` | errors |

## Glass recipe

1. Background: `bg0` to `bg1` gradient plus 2 or 3 large, heavily blurred neon blobs
   that drift slowly. This is what the glass appears to refract.
2. Card: translucent fill, 1 dp gradient border (bright top-left, faint bottom-right)
   and a faint highlight along the top edge.
3. Main button: large circle, glass fill, neon ring with a soft outer glow.
   Idle: slow breathing glow. Streaming: the ring pulses with the audio level.
4. Motion: 200 to 400 ms ease-out. No hard edges, no pure white, no flat grey.
5. Type: clean system sans-serif, big light-weight numbers, small letter-spaced labels.

## Notes

- Android: Compose has no ready-made "blur what is behind me", so the glass look is
  built from layered gradients and blurred blobs. That works on Android 10 and up.
- Server page: CSS `backdrop-filter: blur()` works in all current browsers.
