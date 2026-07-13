نسخة Cloudflare Pages النهائية

ارفع محتويات هذا المجلد كما هي إلى Cloudflare Pages:
- index.html
- assets/
- favicon.svg
- icons.svg
- manifest.webmanifest
- _redirects
- _headers

الإعداد المقترح إذا ربطت المشروع من GitHub:
Build command: pnpm install --frozen-lockfile && pnpm run build
Build output directory: dist/client

ملاحظات:
- هذه نسخة ثابتة لا تحتاج إلى قاعدة بيانات أو خادم.
- ملف _redirects يجعل روابط التطبيق الداخلية تعمل عند فتحها مباشرة.
- الموقع منصة تدريب خاصة وليس موقعاً رسمياً تابعاً لـ CvTE.
