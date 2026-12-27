# SAM Client Lite

SAM Client Lite is an Android VPN client with English and Persian interfaces. This QA3 build is for ARM64 devices on Android 10 or newer. Download the signed APK from GitHub Releases. Take the [latest release](https://github.com/Salarvand-Education/sam-client/releases/latest). QA3 is separate from QA2 and does not import QA2 data.

The app uses AndroidLibXrayLite (LGPL v3), Xray-core (MPL 2.0), and other third-party components. See `THIRD-PARTY-NOTICES.md` for exact sources and license terms. The matching release includes an adapter relink kit. It contains the public adapter source and compiled application files for rebuilding with your own Android test key; it does not include SAM source or the official signing key. A build you sign cannot update an official QA3 installation.

## فارسی

سَم کلاینت لایت یک VPN اندروید با رابط فارسی و انگلیسی است. این نسخهٔ آزمایشی QA3 برای دستگاه‌های ARM64 با اندروید ۱۰ یا جدیدتر است. فایل APK امضاشده را از بخش Releases بگیر. همیشه [آخرین ریلیز](https://github.com/Salarvand-Education/sam-client/releases/latest) را بگیر. QA3 جدا از QA2 نصب می‌شود و داده‌های QA2 را وارد نمی‌کند.

لایسنس‌ها و لینک سورس اجزای بیرونی در `THIRD-PARTY-NOTICES.md` آمده‌اند. کیت تعویض آداپتور در فایل‌های همین ریلیز است. این کیت سورس سَم و کلید امضای رسمی را ندارد. نسخه‌ای که با کلید خودت می‌سازی نمی‌تواند روی نسخهٔ رسمی به‌عنوان آپدیت نصب شود.

## Verify your download / بررسی فایل دانلودی

Each file on the release page shows its SHA-256. Compare it with the file you downloaded:

```bash
sha256sum SAM-Client-*.apk
```

<p dir="rtl">کنار هر فایل در صفحهٔ ریلیز، مقدار SHA-256 آن نوشته شده است. آن را با خروجی دستور بالا مقایسه کنید.</p>

## Screenshots / نماهای برنامه

SAM Client Lite 0.8.24 QA3 on Android, with no saved servers and no active VPN connection. Select an image for the full-size screenshot.

<p dir="rtl">نماهای سَم کلاینت لایت ۰.۸.۲۴ (QA3) در اندروید، بدون سرور ذخیره‌شده یا اتصال فعال. برای دیدن تصویر در اندازهٔ اصلی، روی آن بزنید.</p>

<details open>
<summary><strong>Main screens / صفحه‌های اصلی</strong></summary>

<p>
  <a href="assets/screenshots/home-en.png"><img src="assets/screenshots/home-en.png" alt="Home: disconnected" width="205"></a>
  <a href="assets/screenshots/servers-en.png"><img src="assets/screenshots/servers-en.png" alt="Servers: import options and empty server list" width="205"></a>
</p>

<p>
  <a href="assets/screenshots/usage-fa.png"><img src="assets/screenshots/usage-fa.png" alt="Usage: no recorded traffic" width="205"></a>
  <a href="assets/screenshots/settings-fa.png"><img src="assets/screenshots/settings-fa.png" alt="Settings: app and support sections" width="205"></a>
</p>

</details>

<details>
<summary><strong>Add a server / افزودن سرور</strong></summary>

<p>
  <a href="assets/screenshots/add-link-en.png"><img src="assets/screenshots/add-link-en.png" alt="Add from a server or subscription link" width="205"></a>
  <a href="assets/screenshots/add-manual-en.png"><img src="assets/screenshots/add-manual-en.png" alt="Add a server manually" width="205"></a>
</p>

</details>

<details>
<summary><strong>Appearance and connection / ظاهر و اتصال</strong></summary>

<p>
  <a href="assets/screenshots/appearance-en.png"><img src="assets/screenshots/appearance-en.png" alt="Language and AMOLED dark mode" width="205"></a>
  <a href="assets/screenshots/connection-en.png"><img src="assets/screenshots/connection-en.png" alt="Connection: notifications, reconnect and two-hop controls" width="205"></a>
</p>

<p>
  <a href="assets/screenshots/connection-advanced-en.png"><img src="assets/screenshots/connection-advanced-en.png" alt="Always-on VPN and server lookup settings" width="205"></a>
  <a href="assets/screenshots/android-lookup-en.png"><img src="assets/screenshots/android-lookup-en.png" alt="Android lookup with no domain profiles" width="205"></a>
</p>

<p>
  <a href="assets/screenshots/per-app-en.png"><img src="assets/screenshots/per-app-en.png" alt="Choose which apps use the VPN" width="205"></a>
  <a href="assets/screenshots/settings-en.png"><img src="assets/screenshots/settings-en.png" alt="Settings overview in English" width="205"></a>
</p>

</details>

<details>
<summary><strong>Backup and support / پشتیبان‌گیری و پشتیبانی</strong></summary>

<p>
  <a href="assets/screenshots/backup-en.png"><img src="assets/screenshots/backup-en.png" alt="Profiles and backup" width="205"></a>
  <a href="assets/screenshots/diagnostics-en.png"><img src="assets/screenshots/diagnostics-en.png" alt="Diagnostics menu" width="205"></a>
</p>

<p>
  <a href="assets/screenshots/tools-en.png"><img src="assets/screenshots/tools-en.png" alt="Diagnostics tools dialog" width="205"></a>
  <a href="assets/screenshots/updates-en.png"><img src="assets/screenshots/updates-en.png" alt="App updates at the time of capture" width="205"></a>
</p>

<p>
  <a href="assets/screenshots/about-en.png"><img src="assets/screenshots/about-en.png" alt="About: version, build and third-party licenses" width="205"></a>
  <a href="assets/screenshots/license-fa.png"><img src="assets/screenshots/license-fa.png" alt="LGPL license details in Persian" width="205"></a>
</p>

</details>

The Servers screen shows the QR scanner entry. Camera and Android permission screens, live connections, exported profiles and log contents are not shown.

<p dir="rtl">گزینهٔ اسکن QR در صفحهٔ سرورها دیده می‌شود. صفحهٔ دوربین و مجوزهای اندروید، اتصال فعال، پروفایل خروجی و محتوای گزارش‌ها در این تصاویر نیستند.</p>
