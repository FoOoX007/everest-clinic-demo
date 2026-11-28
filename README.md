# Everest Clinic - نسخة APK ديمو

تطبيق أندرويد تجريبي لمركز إيفرست للأسنان، عربي RTL، شغّال بدون إنترنت بعد التثبيت.

## اللي بيشتغل في الديمو
- حجز موعد: خدمة + طبيب + يوم/وقت + بيانات المريض.
- دفع عربون **تجريبي** 200 جنيه (بدون تحصيل حقيقي).
- قائمة المواعيد: عرض، تعديل، إلغاء، إرسال تفاصيل الحجز واتساب.
- لوحة استقبال بالرمز `1234`: تغيير حالة الحجز (وصل / تمت / ملغي) وتقرير واتساب.
- اتصال، واتساب، خريطة Google، والموقع الرسمي للعيادة.
- البيانات محفوظة على الجهاز فقط (SharedPreferences).

## الملفات
- `everest-clinic-demo.apk` — النسخة الجاهزة للتثبيت، موقّعة رقميًا.
- `hosting/` — نفس التطبيق كـ PWA + ملف الـ APK، جاهز للرفع على استضافة مجانية.
- `everest-demo-hosting.zip` — أرشيف مجلد الاستضافة.
- `DEPLOY-FREE-HOSTING.md` — طرق الرفع المجاني (GitHub Pages/Releases، Cloudflare Pages، itch.io).
- `build-apk.ps1` — إعادة بناء الـ APK من المصدر.

## الروابط الدائمة (مجانية)

- الموقع/PWA: https://fooox007.github.io/everest-clinic-demo/
- صفحة الإصدار: https://github.com/FoOoX007/everest-clinic-demo/releases/tag/v1.0-demo
- تحميل الـ APK: https://github.com/FoOoX007/everest-clinic-demo/releases/download/v1.0-demo/everest-clinic-demo.apk

## مهم قبل الاستخدام الحقيقي
الديمو **مش نظام إنتاج**: مفيش خادم، مفيش تحصيل حقيقي، ومفيش مزامنة بين الأجهزة. قبل التفعيل للمرضى لازم:
1. ربط الحجوزات بخادم/قاعدة بيانات.
2. بوابة دفع مرخّصة مع merchant account.
3. تأكيد أسماء الأطباء ومواعيدهم من العيادة.
4. مراجعة الخصوصية وموافقة المرضى.

## البناء
الأدوات المستخدمة محمولة وموجودة في:
`C:\Users\FoOoX\AppData\Local\Temp\opencode\apk-tools`

إعادة البناء:
```
powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Users\FoOoX\OneDrive\Documents\Default Project\everest-dental-apk\build-apk.ps1"
```
