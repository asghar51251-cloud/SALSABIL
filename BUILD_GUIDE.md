# راهنمای ساخت فایل‌های اجرایی ویندوز (EXE) و اندروید (APK)

این پروژه به فایل‌ها و اسکریپت‌های کامل بسته‌بندی برای سیستم‌عامل **Windows (فایل نصب‌کننده و قابل‌حمل `.exe`)** و **Android (فایل `.apk`)** مجهز شده است.

---

## ۱. ساخت فایل ویندوز (`.exe`) با Electron

اپلیکیشن ویندوزی شامل بک‌اند تعبیه‌شده (Node + Express + SQLite) است و دیتابیس را به صورت خودکار در مسیر امن کاربر ویندوز (`%APPDATA%\پخش غذایی سپهر\data`) ذخیره می‌کند تا حتی در حالت نصب در `Program Files` بدون خطای دسترسی اجرا شود.

### پیش‌نیازها روی ویندوز
- Node.js نسخه ۲۲ یا بالاتر

### دستور ساخت
در پوشه اصلی پروژه با PowerShell دستور زیر را اجرا کنید:

```powershell
.\scripts\build-windows.ps1
```

یا به صورت دستی:

```bash
npm install
npm install --no-save electron@^35.0.0 electron-builder@^25.1.8
npm run build:win
```

خروجی فایل‌های `.exe` (نسخه نصبی NSIS و نسخه پرتابل بدون نیاز به نصب) در پوشه `release/` ساخته می‌شوند.

> **اتصال کلاینت ویندوز به سرور مرکزی (اختیاری):** اگر می‌خواهید اپ ویندوزی به جای دیتابیس محلی به سرور آنلاین متصل شود، قبل از بیلد متغیر `VITE_API_BASE_URL` را تنظیم کنید یا هنگام اجرا متغیر محیطی `APP_REMOTE_URL` را به آدرس سرور بدهید.

---

## ۲. ساخت فایل اندروید (`.apk`) با Capacitor

فایل‌های پروژه اندروید در پوشه `android/` و تنظیمات کپسیتور در `capacitor.config.ts` قرار دارند.

### پیش‌نیازها
- Node.js نسخه ۲۲
- Java JDK 17 و Android SDK (یا Android Studio)

### تنظیم آدرس سرور برای نسخه اندروید
قبل از ساخت APK، آدرس سرور آنلاین خود را در متغیر `VITE_API_BASE_URL` تنظیم کنید:

```bash
VITE_API_BASE_URL=https://your-server-domain.com npm run build
```

### دستور ساخت APK
در لینوکس/مک:
```bash
chmod +x scripts/build-android.sh
VITE_API_BASE_URL=https://your-server-domain.com ./scripts/build-android.sh
```

در ویندوز (PowerShell):
```powershell
$env:VITE_API_BASE_URL="https://your-server-domain.com"
.\scripts\build-android.ps1
```

خروجی فایل `.apk` در مسیر زیر ایجاد می‌شود:
`android/app/build/outputs/apk/debug/app-debug.apk`

برای ساخت نسخه امضاشده انتشار (`Release APK`) می‌توانید پوشه `android/` را در **Android Studio** باز کرده و از منوی **Build > Generate Signed Bundle / APK** استفاده کنید.

---

## ۳. ساخت خودکار در GitHub Actions

فایل `.github/workflows/build-release.yml` آماده است تا با انتشار تگ (`v*`) یا اجرای دستی (`workflow_dispatch`) در گیت‌هاب، هر دو فایل **Windows `.exe`** و **Android `.apk`** را به صورت خودکار تولید و در بخش Artifacts برای دانلود آماده کند.
