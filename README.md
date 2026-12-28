# ModHub — دليل مشاريع أندرويد مفتوحة المصدر

موقع عصري ثنائي اللغة (**عربي RTL / إنجليزي LTR**) جاهز للنشر مباشرة على **GitHub Pages** أو **Netlify Drop**.

## محتويات المجلد
- `index.html` — الصفحة الرئيسية الكاملة (تضم: المشاريع، الأدلة التقنية، من نحن، سياسة الخصوصية، تواصل ودعم).
- `apps.json` — ملف البيانات المنفصل لتعديل أو إضافة التطبيقات الجديدة بسهولة من الموبايل أو الكمبيوتر.
- `assets/` — صور مصممة خصيصاً لكل تطبيق (`kernelsu.jpg`, `dirtyfrag.jpg`, `hyperunlocked.jpg`, `photoncamera.jpg`).
- `robots.txt` و `sitemap.xml` — ملفات تحسين الظهور في محركات البحث (SEO).

---

## 1. إزاي ترفع الموقع أونلاين مجاناً؟

### الطريقة الأسرع: Netlify Drop
1. افتح [app.netlify.com/drop](https://app.netlify.com/drop).
2. اسحب مجلد `modhub-site` بالكامل وارميه جوه الصفحة.
3. هتحصل على رابط عام شغال على جوجل كروم وكل الهواتف خلال ثوانٍ.

### الطريقة الأفضل والأدوم: GitHub Pages
1. أنشئ Repository جديد (Public) على GitHub.
2. ارفع جميع الملفات الموجودة داخل `modhub-site/` (بحيث يكون `index.html` في المجلد الرئيسي للمستودع).
3. ادخل إلى **Settings → Pages** → اختر الفرع `main` ثم اضغط **Save**.
4. سيعمل الموقع عبر الرابط: `https://USERNAME.github.io/REPO-NAME/`.

---

## 2. إزاي تضيف تطبيق جديد من غير ما تلمس كود HTML؟
1. افتح ملف `apps.json` (يمكنك تعديله مباشرة من GitHub على الموبايل).
2. انسخ أي عنصر موجود داخل القائمة `[ ... ]` وألصقه في النهاية بعد فاصلة `,`.
3. عدّل البيانات (`id`, `name`, `owner`, `category`, `image`, `repoUrl`, `releasesUrl`, `desc`, `highlights`, `related`).
4. احفظ الملف — وسيظهر التطبيق تلقائياً لكل الزوار!

> **القيم المتاحة لحقل `category`:** `root` | `security` | `modules` | `camera`

---

## 3. تخصيص البيانات قبل النشر
- استبدل `contact@example.com` ورابط `https://ko-fi.com/` داخل `index.html` ببريدك ورابط الدعم الخاص بك (أو رابط InstaPay / PayPal).
- استبدل `https://example.com` في ملفّي `robots.txt` و`sitemap.xml` بدومينك الحقيقي بعد الشراء أو النشر.
- بعد الربط بدومين خاص، سجّل موقعك في **Google Search Console**.
