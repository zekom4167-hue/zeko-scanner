# Zeko Scanner — ماسح ومُنشئ المستندات

تطبيق ويب عربي (RTL) لمسح الأوراق بالكاميرا وتصديرها PDF، وإنشاء مستندات نصية وتصديرها PDF أو Word.

- المالك والمطوّر: محمد ماجد — ENG/ MOHAMED MAGED · OWNER & DEVELOPER
- يعمل بالكامل داخل المتصفح: لا سيرفر، وكل الملفات تبقى على جهاز المستخدم.
- افتح: https://zekom4167-hue.github.io/zeko-scanner/

## مكوّنات المشروع

- `src/pdftext.js` — تنسيق النص العربي داخل PDF (تشكيل الحروف + ترتيب bidi + لف الأسطر) فوق pdf-lib.
- `src/pdfimage.js` — بناء PDF من صفحات مصوّرة + طبقات التوقيع.
- `src/docx.js` — إنشاء وقراءة ملفات Word (RTL).
- `src/imaging.js` — تصحيح المنظور، التدوير، فلاتر التحسين (إضاءة + تباين + أبيض/أسود).
- `src/detect.js` — كشف حدود الورقة داخل الصورة.
- `src/app.js` — واجهة الاستخدام (يُجمَّع إلى `app.js` بواسطة esbuild).

## بناء

```
npm install
npx esbuild src/app.js --bundle --format=iife --target=es2019 --outfile=app.js --minify
```
