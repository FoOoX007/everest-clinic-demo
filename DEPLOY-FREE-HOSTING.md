# استضافة مجانية للنسخة الديمو

جهّزت لك مجلد `hosting/` فيه:
- نسخة الويب (PWA) شغّالة ومقابلة للAPK.
- ملف `everest-clinic-demo.apk` جاهز للتحميل.
- ملفات الأيقونات والصور.

## الخيار الأفضل: GitHub Pages + GitHub Releases (مجاني ودائم)

1. اعمل حساب/سجل دخول على GitHub.
2. اعمل Repository جديد مثل `everest-demo` وارفع محتوى مجلد `hosting/` كله.
3. من `Settings > Pages` اختار `Deploy from a branch` و `main / root` واحفظ.
4. هتاخد رابط مثل:
   `https://YOUR-USERNAME.github.io/everest-demo/`
5. ارفع الـ APK كـ Release:
   `Releases > Draft a new release > اكتب tag مثل v1 > اسحب ملف everest-clinic-demo.apk > Publish`.
6. رابط التحميل المباشر هيبقى:
   `https://github.com/YOUR-USERNAME/everest-demo/releases/download/v1/everest-clinic-demo.apk`

ده أفضل حل: رابط ثابت، مجاني، ومناسب تبعته للعيادة أو للمرضى.

## بديل مجاني: Cloudflare Pages

1. سجل دخول https://dash.cloudflare.com/sign-up
2. `Workers & Pages > Create > Pages > Upload assets`.
3. اسحب مجلد `hosting/` كله.
4. هتاخد رابط `https://xxx.pages.dev` مجانًا، ويرفع فيه الـ APK أيضًا.

## بديل مجاني: itch.io

1. اعمل حساب مجاني على https://itch.io
2. اعمل مشروع جديد وارفع `everest-clinic-demo.apk` كـ Android build.
3. الرابط مجاني، بس الشكل شبه متجر ألعاب، فأنسب للتحميل التجريبي مش للاستخدام الرسمي للعيادة.

## روابط مؤقتة بدون تسجيل
مواقع زي `transfer.sh` أو `0x0.st` بتدي رابط سريع لكن الملفات بتنتهي بعد أيام. **مش أنسب للعيادة**، استخدمها بس لو عايز ترسل نسخة لشخص واحد للتجربة.

### روابط سريعة جاهزة (مؤقتة - للتجربة فقط)
- APK مباشر: https://tmpfiles.org/dl/1795819038.223ebe83aeb022a6/wrA3vRsYQlYs/everest-clinic-demo.apk
- أرشيف الاستضافة: https://tmpfiles.org/dl/1795819063.85abef843cd8a98b/wZATvvsZzD6w/everest-demo-hosting.zip

الروابط دي على `tmpfiles.org` ومؤقتة، مش بديل للاستضافة الدائمة.

## تنبيه قبل النشر
النسخة دي **ديمو**: الحجز والدفع محفوظان على الجهاز فقط، والدفع تجريبي مش حقيقي. قبل التحصيل الفعلي محتاجين خادم + بوابة دفع مرخّصة (Stripe / PayPal / بوابة بنك محلية) وتأكيد بيانات الأطباء من العيادة.
