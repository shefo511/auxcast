# server/

المرحلة 2. هنا هيتحط:

- كود السيرفر (Rust): استقبال UDP، jitter buffer، تشغيل على ALSA، إعلان mDNS
- `Dockerfile`
- `docker-compose.yml` مع بيانات CasaOS (`x-casaos`)
- واجهة الويب البسيطة (الحالة + الـ volume + اختيار كارت الصوت + نغمة تجريبية)

بروتوكول الشبكة متوصّف في [`docs/PROTOCOL.md`](../docs/PROTOCOL.md).
