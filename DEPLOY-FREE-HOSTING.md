# استضافة مجانية للنسخة الديمو

تم ربط المشروع بـ GitHub بالفعل، والروابط دي **دائمة ومجانية** (طول ما الريبو موجود):

## الروابط الدائمة

- الموقع/PWA: https://fooox007.github.io/everest-clinic-demo/
- صفحة الريبو: https://github.com/FoOoX007/everest-clinic-demo
- صفحة الإصدار (Pre-release): https://github.com/FoOoX007/everest-clinic-demo/releases/tag/v1.0-demo
- تحميل الـ APK من Release: https://github.com/FoOoX007/everest-clinic-demo/releases/download/v1.0-demo/everest-clinic-demo.apk
- تحميل الـ APK من الموقع: https://fooox007.github.io/everest-clinic-demo/everest-clinic-demo.apk

ده أفضل حل: رابط ثابت، مجاني، ومناسب تبعته للعيادة أو للمرضى.

## محتوى مجلد hosting/

- نسخة الويب (PWA) شغّالة ومقابلة للـ APK.
- ملف everest-clinic-demo.apk جاهز للتحميل.
- ملفات الأيقونات والصور وmanifest.webmanifest وsw.js.

## بديل مجاني: Cloudflare Pages

1. سجل دخول https://dash.cloudflare.com/sign-up
2. Workers & Pages > Create > Pages > Upload assets.
3. اسحب مجلد hosting/ كله.
4. هتاخد رابط https://xxx.pages.dev مجانًا، ويرفع فيه الـ APK أيضًا.

## بديل مجاني: itch.io

1. اعمل حساب مجاني على https://itch.io
2. اعمل مشروع جديد وارفع everest-clinic-demo.apk كـ Android build.
3. الرابط مجاني، بس الشكل شبه متجر ألعاب، فأنسب للتحميل التجريبي مش للاستخدام الرسمي للعيادة.

## روابط مؤقتة بدون تسجيل

مواقع زي tmpfiles.org أو transfer.sh أو 0x0.st بتدي رابط سريع لكن الملفات بتنتهي بعد أيام. **مش أنسب للعيادة**، استخدمها بس لو عايز ترسل نسخة لشخص واحد للتجربة.

## تنبيه قبل النشر

النسخة دي **ديمو**: الحجز والدفع محفوظان على الجهاز فقط، والدفع تجريبي مش حقيقي. قبل التحصيل الفعلي محتاجين خادم + بوابة دفع مرخّصة (Stripe / PayPal / بوابة بنك محلية) وتأكيد بيانات الأطباء من العيادة.
