# Mini Shooter — پروژه نمونه بازی HTML/JavaScript

این پروژه یک بازی دوبعدی ساده و لمسی است و برای آزمایش روی گوشی آماده شده است.

## فایل‌ها
- `www/index.html`: کل بازی (HTML، CSS و JavaScript)
- `package.json`: وابستگی‌های Capacitor
- `capacitor.config.json`: تنظیمات اپ اندروید
- `.github/workflows/android-apk.yml`: گردش‌کار نمونه برای ساخت APK با GitHub Actions

## اجرای سریع در گوشی
1. فایل ZIP را استخراج کن.
2. پوشه `www` را در Acode باز کن.
3. فایل `index.html` را با Preview اجرا کن.
4. برای بازی، دکمه‌های چپ، شلیک و راست را لمس کن.

## آماده‌سازی پروژه اندروید در Termux
ترجیحاً پوشه پروژه را در حافظه داخلی گوشی قرار بده و از Termux به آن دسترسی بده.
دستورات:
```bash
pkg update && pkg upgrade -y
pkg install nodejs-lts git -y
termux-setup-storage
```
به مسیر پروژه برو و اجرا کن:
```bash
npm install
npx cap add android
npx cap sync android
```

نکته: ساخت پوشه Android با `cap add` به معنی تولید APK نیست. کامپایل Android معمولاً به Android SDK، JDK و Gradle نیاز دارد. به‌جای کامپایل سنگین روی گوشی، می‌توان از GitHub Actions استفاده کرد؛ فایل workflow موجود نمونه اولیه است و برای اجرای واقعی باید پروژه Android تولیدشده نیز به مخزن اضافه شود.

## ساخت APK با GitHub
1. یک مخزن جدید در GitHub بساز.
2. محتویات این پوشه را در مخزن آپلود کن.
3. پروژه Android را با Capacitor ایجاد و پوشه `android` را هم به مخزن اضافه کن.
4. از تب Actions، گردش‌کار `Build Android APK` را اجرا کن.
5. پس از موفقیت، APK در بخش Artifacts همان اجرا قرار می‌گیرد.

برای نسخه انتشار در Google Play باید APK امضاشده یا ترجیحاً AAB تولید شود. این نمونه برای شروع و تست است، نه نسخه انتشار نهایی.
