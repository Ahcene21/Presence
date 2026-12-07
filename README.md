# تطبيق حضور الطلبة (PWA)

ملفات: index.html, manifest.json, sw.js, xlsx.full.min.js, icons/

## 1) التثبيت على الهاتف (الأسهل)
1. ارفع المجلد كله إلى استضافة HTTPS مجانية (GitHub Pages أو Netlify أو Cloudflare Pages).
2. افتح الرابط في Chrome (أندرويد) ثم القائمة ⋮ ← «تثبيت التطبيق».
   على آيفون: Safari ← مشاركة ← «إضافة إلى الشاشة الرئيسية».
3. يعمل بعدها بدون إنترنت.

## 2) ملف APK لأندرويد
- أسهل طريقة: https://www.pwabuilder.com ← أدخل رابط الموقع المنشور ← Android ← Download.
- أو عبر Capacitor:
    npm i @capacitor/core @capacitor/cli @capacitor/android
    npx cap init "حضور الطلبة" com.example.attendance --web-dir .
    npx cap add android && npx cap open android   # ثم Build APK من Android Studio
