<p align="center">
  <img src="Docs/logo-large.png" width="144" height="144" alt="Garments OT Tracker logo">
</p>

<h1 align="center">Garments OT Tracker</h1>

<p align="center"><b>ডিউটি, ওভারটাইম আর বেতনের হিসাব, আপনার ফোনেই।</b><br>
A simple attendance and overtime app for garments workers.<br>
বাংলা ও English &nbsp;·&nbsp; No ads &nbsp;·&nbsp; Android 6.0+</p>

<p align="center">
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest"><img src="Docs/btn-download.png" width="400" alt="Download APK"></a>
</p>

<p align="center">
  <a href="https://t.me/mygithubproject"><img src="Docs/btn-telegram.png" width="150" alt="Telegram channel"></a>
  &nbsp;
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest"><img src="Docs/btn-whatsnew.png" width="150" alt="What's new in the latest release"></a>
</p>

<p align="center">
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest"><img src="https://img.shields.io/github/v/release/yourmostak2/GarmentsOvertimeTracker?label=latest&color=5765E6&labelColor=171B33" alt="Latest version"></a>
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases"><img src="https://img.shields.io/github/downloads/yourmostak2/GarmentsOvertimeTracker/total?label=downloads&color=5765E6&labelColor=171B33" alt="Total downloads"></a>
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#privacy">Privacy</a> &nbsp;·&nbsp;
  <a href="#বাংলায়">বাংলা</a>
</p>

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center"><a href="Docs/home.png"><img src="Docs/home.png" width="100%" alt="Home screen with net payable, OT amount and quick actions"></a><br><b>🏠 Home</b></td>
    <td width="50%" align="center"><a href="Docs/attendance.png"><img src="Docs/attendance.png" width="100%" alt="Daily attendance with IN, OUT, status and monthly totals"></a><br><b>📅 Attendance</b></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="Docs/reports.png"><img src="Docs/reports.png" width="100%" alt="Attendance summary with days listed by status"></a><br><b>📊 Reports</b></td>
    <td width="50%" align="center"><a href="Docs/settins.png"><img src="Docs/settins.png" width="100%" alt="Settings with language, theme, backup and updates"></a><br><b>⚙️ Settings</b></td>
  </tr>
</table>

<p align="center"><sub>Tap a picture to see it full size.</sub></p>

---

## Why this app

At the end of the month, it can be hard to remember how many hours of overtime you worked or which nights had a bill. Enter your **IN, OUT and status** each day, and the app adds it up for you.

## Features

**Every day**
- 📅 **Attendance:** Present, General, OT, Friday, Govt, CL, ML and Absent
- ⏱️ **Overtime:** OT hours and OT amount, counted for you
- 🍱 **Bills:** tiffin bill and night bill, at the rates you set
- 🛒 **Bazar / Advance:** taken off your total for the month

**Every month**
- 💵 **Net Payable:** salary, bonus, OT and bills, minus Bazar / Advance
- 📊 **Reports:** attendance rate and the dates under each status
- 👥 **Employees:** separate salary, bonus and rates for each one

**Yours and safe**
- 👤 **Profile:** your own name and photo
- 🔐 **Sign in:** email or Google account
- ☁️ **Sync:** records follow your account, and the app works offline after you sign in
- 💾 **Drive backup:** back up to your own Google Drive, restore, and undo a restore
- 🔔 **Reminders:** daily entry reminder and update alerts
- 🔄 **In-app updates:** see what is new and install it from inside the app
- 🎨 **Your style:** pure black dark theme, light theme or follow the phone, with five colours

---

## How duty is counted

<p align="center">
  <img src="Docs/banner.png" width="100%" alt="A day from 8 AM to 12 AM: general duty until 5 PM, then 7 OT hours, with tiffin bill and night bill.">
</p>

| Your day | What you get |
|---|---|
| 🌅 IN **8 AM** | Every hour after 5 PM is OT |
| 🌄 IN **7 AM**, status **General** | No OT |
| 🌄 IN **7 AM**, status **OT** | All hours are OT, minus 1 lunch hour if you leave at 5 PM or later |
| 🌆 OUT **10 PM** or later | Tiffin bill |
| 🌙 OUT **12 AM** | Night bill as well |

> [!NOTE]
> You set your own salary, bonus, OT rate, tiffin bill and night bill. The totals are estimates from what you enter. Your employer's records and pay rules decide your actual pay.

---

## Install

1. Tap **[Download APK](https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest)**.
2. On the page that opens, under **Assets**, tap the file that ends in **`.apk`**.
3. Open the file. If your phone asks, allow installs from your browser or file manager.
4. Sign in or register. With email, first open the verification link sent to you.

**You need:** Android 6.0 or newer, and internet for the first sign-in.

> [!TIP]
> Play Protect may show a warning because the app is not from the Play Store. Download it only from this page.

<details>
<summary><b>🔄 How updates work</b></summary>

<br>

- When a newer version is published, the app shows a popup with the list of changes.
- Tap **Download and install**. The APK downloads inside the app, then Android asks you to press **Install**.
- The first time, Android asks you to allow installs from this app.
- Your data stays when you install over the old version.
- With the app closed, it checks about every 3 hours, so the notification is not instant.

</details>

<details>
<summary><b>⚙️ How it works</b></summary>

<br>

- A web app, wrapped as an Android app with [Capacitor](https://capacitorjs.com/).
- Accounts and sync use [Firebase](https://firebase.google.com/).
- Backups go to your own Google Drive, only after you connect it. The newest 5 are kept.
- Reminders are scheduled on your phone. Some battery savers can delay or block them.

</details>

---

## Privacy

- 📱 Your records and optional profile are saved on your phone and synced to your account.
- 🔥 Account data is stored with Google Firebase, in a project run by the developer, who has administrative access to it.
- 💾 Google Drive backups are kept in a hidden app folder in your own Drive.
- 🚫 No ads and no analytics service.
- 🌍 The app contacts GitHub to check for updates and to show the developer profile.

➡️ Read the full **[Privacy Policy](PRIVACY.md)**.

---

## License

**Copyright © 2026 Mostak (@yourmostak2). All Rights Reserved.**

This app is not open source. You may download the official APK and use it for your own personal, non-commercial records. Copying, re-uploading, changing, reverse engineering or selling it is not allowed without written permission, except where the law says otherwise. Third-party components keep their own licenses.

Read the full **[LICENSE](LICENSE)**.

---

## বাংলায়

গার্মেন্টসে কাজ করেন? প্রতিদিনের **IN, OUT আর স্ট্যাটাস** দিন, বাকি হিসাব অ্যাপ করবে।

- ⏱️ ওভারটাইম কত ঘণ্টা আর কত টাকা
- 🍱 টিফিন বিল ও 🌙 নাইট বিল
- 💵 বেতন, বোনাস ও বাজার/অ্যাডভান্স মিলিয়ে মাস শেষে কত পাবেন
- 🔔 এন্ট্রি দিতে মনে করিয়ে দেওয়ার রিমাইন্ডার
- 💾 নিজের গুগল ড্রাইভে ব্যাকআপ
- 👤 নিজের নাম ও ছবি দিয়ে প্রোফাইল

👉 **[অ্যাপ ডাউনলোড করুন](https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest)**

> অ্যাপের হিসাব আপনার দেওয়া তথ্য থেকে করা আনুমানিক হিসাব। আসল বেতন আপনার প্রতিষ্ঠানের রেকর্ড ও নিয়ম অনুযায়ী হবে।

---

## Help and feedback

Found a problem or have an idea? Open an [issue](https://github.com/yourmostak2/GarmentsOvertimeTracker/issues). Issues are public, so do not post passwords or personal salary details. Release news: [@mygithubproject](https://t.me/mygithubproject).

This app is not connected with any factory or company.

## Credits

[Capacitor](https://capacitorjs.com/) • [Firebase](https://firebase.google.com/) • [Lucide icons](https://lucide.dev/) • [Anek Bangla font](https://fonts.google.com/specimen/Anek+Bangla)

<p align="center"><br><b>Made with care by <a href="https://github.com/yourmostak2">Mostak</a></b><br>⭐ If the app helps you, give this repository a star.</p>
