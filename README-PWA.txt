# حزمة PWA والتغليف — NACITA Security Portal

## الملفات المرفقة
- `manifest.json`: تعريف التطبيق (الاسم، RTL، الأيقونات، الوضع المستقل).
- `sw.js`: Service Worker للكاش السريع وتجاوز طلبات Firebase المباشرة.
- `icons/icon-192.svg` و `icons/icon-512.svg`: أيقونات الشعار.
- `.well-known/assetlinks.json`: قالب ربط TWA للأندرويد (عدّل package_name وبصمة SHA-256).

## خطوات التفعيل والتغليف
1. ارفع ملف `NACITA Security Portal.html` مع هذا المجلد على استضافة HTTPS (مثل GitHub Pages أو Firebase Hosting).
2. أضف داخل `<head>` في `NACITA Security Portal.html`:
   `<link rel="manifest" href="./manifest.json" />`
3. أضف في نهاية `<script>` تسجيل Service Worker:
   `if ("serviceWorker" in navigator) { window.addEventListener("load", () => navigator.serviceWorker.register("./sw.js")); }`
4. أدخل رابط الـ HTTPS في PWABuilder أو Bubblewrap لتوليد حزمة APK/AAB الموقّعة.
