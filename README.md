<p align="center">
  <img src="Docs/banner.png" width="100%" alt="Garments OT Tracker. A day from 8 AM to 12 AM: general duty until 5 PM, then 7 OT hours, with tiffin bill and night bill.">
</p>

<p align="center"><b>Know your overtime. Know your bills. Know what your month adds up to.</b><br>
A simple Android app made for garments workers, in English and বাংলা, with no ads.</p>

<p align="center">
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest"><img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download-APK-5765E6?style=for-the-badge" height="48" alt="Download APK"></a>
</p>

<p align="center">
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest"><img src="https://img.shields.io/github/v/release/yourmostak2/GarmentsOvertimeTracker?style=flat-square&label=version&color=2F3AA8" alt="Latest version"></a>
  <a href="https://github.com/yourmostak2/GarmentsOvertimeTracker/releases"><img src="https://img.shields.io/github/downloads/yourmostak2/GarmentsOvertimeTracker/total?style=flat-square&label=downloads&color=2E7D32" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Android-6.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 6.0 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-B71C1C?style=flat-square" alt="License: All Rights Reserved"></a>
  <a href="https://t.me/movievaultupdate"><img src="https://img.shields.io/badge/Telegram-updates-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram updates"></a>
</p>

<p align="center">
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-duty-is-counted">Duty rules</a> •
  <a href="#-download">Download</a> •
  <a href="#-privacy">Privacy</a> •
  <a href="#-license">License</a> •
  <a href="#-বাংলায়">বাংলা</a>
</p>

---

## 📸 Screenshots

<table>
  <tr>
    <th width="25%">🏠 Home</th>
    <th width="25%">📅 Attendance</th>
    <th width="25%">📊 Reports</th>
    <th width="25%">⚙️ Settings</th>
  </tr>
  <tr>
    <td><a href="Docs/home.png"><img src="Docs/home.png" width="100%" alt="Home screen with net payable, OT amount and quick actions"></a></td>
    <td><a href="Docs/attendance.png"><img src="Docs/attendance.png" width="100%" alt="Daily attendance with IN, OUT, status and monthly totals"></a></td>
    <td><a href="Docs/reports.png"><img src="Docs/reports.png" width="100%" alt="Attendance summary with days listed by status"></a></td>
    <td><a href="Docs/settins.png"><img src="Docs/settins.png" width="100%" alt="Settings with language, theme, backup and updates"></a></td>
  </tr>
</table>

<p align="center"><sub>Tap a picture to see it full size.</sub></p>

---

## ✨ Features

### 🧾 Daily work
| Feature | What you get |
|---|---|
| 📅 **Attendance** | IN, OUT and status for every day: Present, General, OT, Friday, Govt, CL, ML and Absent |
| ⏱️ **Overtime** | OT hours and OT amount are counted for you |
| 🍱 **Bills** | Tiffin bill and night bill, at the rates you set |
| 🛒 **Bazar / Advance** | Taken off your total for the month |

### 💰 Your month
| Feature | What you get |
|---|---|
| 💵 **Net Payable** | Salary, bonus, OT and bills, minus Bazar / Advance |
| 📊 **Reports** | Attendance rate and the dates under each status |
| 👥 **Employees** | Separate salary, bonus and rates for each one, editable at any time |

### 🛡️ Safe and handy
| Feature | What you get |
|---|---|
| 🔐 **Sign in** | Email or Google account |
| ☁️ **Sync** | Your records follow your account, and the app works offline after you sign in |
| 💾 **Drive backup** | Back up to your own Google Drive, restore, and undo a restore |
| 🔔 **Reminders** | Daily entry reminder, update alerts and a notification list |
| 🔄 **In-app updates** | See what is new, then download and install inside the app |
| 🎨 **Your style** | Light, Dark or System theme, with five colours |
| 🌐 **Two languages** | English and বাংলা |

---

## 🧮 How duty is counted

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

## 📥 Download

| Step | What to do |
|:---:|---|
| **1** | Open the **[latest release](https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest)** |
| **2** | Download the file `OT-Tracker-v….apk` |
| **3** | Open it on your phone. If asked, allow installs from your browser or file manager |
| **4** | Sign in or register. With email, first open the verification link we send you |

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

## 🔐 Privacy

- 📱 Your records are saved on your phone and synced to your account.
- 🔥 Account data is stored with Google Firebase, in a project run by the developer, who has administrative access to it.
- 💾 Google Drive backups are kept in a hidden app folder in your own Drive.
- 🚫 No ads and no analytics service.
- 🌍 The app contacts GitHub to check for updates and to show the developer profile.

➡️ Read the full **[Privacy Policy](PRIVACY.md)**.

---

## 📄 License

**Copyright © 2026 Mostak (@yourmostak2). All Rights Reserved.**

This app is not open source. You may download the official APK and use it for your own personal, non-commercial records. Copying, re-uploading, changing, reverse engineering or selling it is not allowed without written permission, except where the law says otherwise. Third-party components keep their own licenses.

Read the full **[LICENSE](LICENSE)**.

---

## 🇧🇩 বাংলায়

গার্মেন্টসে কাজ করেন? প্রতিদিনের **IN, OUT আর স্ট্যাটাস** দিন, বাকি হিসাব অ্যাপ করবে।

- ⏱️ ওভারটাইম কত ঘণ্টা আর কত টাকা
- 🍱 টিফিন বিল ও 🌙 নাইট বিল
- 💵 বেতন, বোনাস ও বাজার/অ্যাডভান্স মিলিয়ে মাস শেষে কত পাবেন
- 🔔 এন্ট্রি দিতে মনে করিয়ে দেওয়ার রিমাইন্ডার
- 💾 নিজের গুগল ড্রাইভে ব্যাকআপ

👉 **[অ্যাপ ডাউনলোড করুন](https://github.com/yourmostak2/GarmentsOvertimeTracker/releases/latest)**

> অ্যাপের হিসাব আপনার দেওয়া তথ্য থেকে করা আনুমানিক হিসাব। আসল বেতন আপনার প্রতিষ্ঠানের রেকর্ড ও নিয়ম অনুযায়ী হবে।

---

## 💬 Help and feedback

Found a problem or have an idea? Open an [issue](https://github.com/yourmostak2/GarmentsOvertimeTracker/issues). Issues are public, so do not post passwords or personal salary details. Release news: [@movievaultupdate](https://t.me/movievaultupdate).

This app is not connected with any factory or company.

## 🙏 Credits

[Capacitor](https://capacitorjs.com/) • [Firebase](https://firebase.google.com/) • [Lucide icons](https://lucide.dev/) • [Anek Bangla font](https://fonts.google.com/specimen/Anek+Bangla)

<p align="center"><br><img src="Docs/logo.png" width="72" height="72" alt="Garments OT Tracker logo"><br><b>Made by <a href="https://github.com/yourmostak2">Mostak</a></b><br>⭐ If the app helps you, give this repository a star.</p>
