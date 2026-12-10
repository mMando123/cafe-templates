# MORNING — قوالب الكافيهات (11/12/2026)

## اتعمل إيه
- 3 قوالب جاهزة في `clients/cafe-templates/`: **minimal** و **cozy** و **modern**.
- نفس الهيكل في التلاتة: هيرو + منيو بـ6 أصناف + الأكثر طلبًا (3) + الموقع والساعات + زر واتساب ثابت.
- بيانات تجريبية بالكامل، الاسم وهمي «كافيه النموذج»، مفيش اسم كافيه حقيقي ولا صور حد تاني.
- كل صفحة فيها بانر «نموذج تجريبي غير رسمي — غير تابع لأي علامة تجارية حقيقية» و `<meta name="robots" content="noindex, nofollow">`.
- `.vercelignore` بيستثني `brief.md outreach.md offer.md raw/ .env.local .vercel node_modules/`.
- ريبو جيت محلي بكوميتين، والـ remote متظبّط على `https://github.com/mMando123/cafe-templates.git`.

## الروابط
- GitHub: لسه مفيش رفع (الـ push محتاج توكن).
- Vercel: لسه مفيش نشر (الـ CLI بيطلب تسجيل دخول).

## محتاج قرار
1. **GitHub:** توكن Personal Access Token (صلاحية `repo`) أو أضف بيانات الدخول في Windows Credential Manager. الرفع نفسه أمر واحد: `git push -u origin HEAD`.
2. **Vercel:** تسجيل دخول مرة واحدة بـ `npx vercel login` (بيفتح رابط device code). وبعدها هنشر التلاتة كل واحد مشروع منفصل و production.

## الخطوة الجاية
- بعد التوكن: push الريبو.
- بعد تسجيل الدخول: `vercel link` + `vercel deploy --prod` لكل قالب، وبعدها الروابط تتحط في `status.json`.

## ضوابط
- مفيش أي رسالة اتبعتت لأي عميل.
- مفيش توكن أو مفتاح في الريبو.
- مفيش force push، ومفيش لمس لأي ملف برّه فولدر المشروع.
