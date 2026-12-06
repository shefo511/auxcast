# android/

المراحل 3 و4 و5. هنا هيتحط مشروع التطبيق (Kotlin + Jetpack Compose، أندرويد 10 وأعلى):

- التقاط صوت التليفون الداخلي بـ MediaProjection + AudioPlaybackCapture (صوت بس، من غير فيديو)
- Foreground Service بإشعار دائم
- اكتشاف السيرفر (NSD) + إدخال IP يدوي + إعادة اتصال تلقائي
- الواجهة بستايل Liquid Glass (انظر [`docs/DESIGN.md`](../docs/DESIGN.md))

مش محتاج تثبّت Android Studio ولا SDK: الـ build كله بيتم على GitHub Actions.
بروتوكول الشبكة متوصّف في [`docs/PROTOCOL.md`](../docs/PROTOCOL.md).
