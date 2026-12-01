# NEXUS OS Android

هذا مشروع Android بسيط يعرض نسخة الويب المنشورة من NEXUS OS داخل WebView.

- package: `com.nexus.os`
- رابط الويب: `https://inspiring-swan-94e3f7.netlify.app`
- APK تجريبي: `assembleDebug`
- AAB: `bundleRelease`

## البناء عبر GitHub Actions
1. ارفع محتويات هذا المجلد إلى مستودع GitHub جديد أو مجلد المشروع الحالي.
2. افتح تبويب Actions.
3. شغّل `Build NEXUS OS Android` عبر Run workflow أو ادفع التغييرات إلى main.
4. نزّل Artifact باسم `NEXUS-OS-Android`.

ملاحظة: ملف APK الناتج من debug قابل للتثبيت للاختبار. ملف AAB الناتج غير موقّع بمفتاح رفع خاص بك، ويلزم إعداد توقيع release خاص قبل النشر الفعلي في Google Play. لا تضع ملف keystore أو كلمات مروره في المستودع.

ملاحظة تقنية: هذا غلاف WebView وليس إعادة كتابة Native كاملة. الصوت/الكاميرا والإشعارات الخلفية تحتاج صلاحيات وتكاملًا إضافيًا؛ لا تعتبرها مفعّلة تلقائيًا.
