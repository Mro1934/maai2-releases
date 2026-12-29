# MAai2 — Releases

مستودع إصدارات **MAai2** العام. لا يحتوي كود المصدر (المصدر مغلق)، بل ملفات الإصدارات المنشورة عبر GitHub Releases فقط.

- أحدث بيان تحديث موقّع: [`releases/latest/download/latest.json`](https://github.com/Mro1934/maai2-releases/releases/latest/download/latest.json)
- صفحة الإصدارات (المثبّتات وملاحظات الإصدار): [github.com/Mro1934/maai2-releases/releases](https://github.com/Mro1934/maai2-releases/releases)

## ملاحظات

- كل بيان `latest.json` موقّع بـ Ed25519 (المفتاح العام مدمج في التطبيق) ويحمل SHA-256 وحجم المثبّت.
- التطبيق يتحقق من التوقيع وSHA-256 قبل التثبيت؛ لا يُقبل أي تحديث غير موقّع.
- قد يظهر تحذير SmartScreen لأن المثبّت غير موقّع بشهادة Authenticode.
- لا تُحذف الإصدارات القديمة؛ يمكن التراجع عبر رابط الإصدار المحدد `releases/download/v<version>/latest.json`.

© MAai2 — جميع الحقوق محفوظة.
