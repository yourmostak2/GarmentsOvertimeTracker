# Privacy Policy: Garments OT Tracker

Last updated: 2026-12-23

Garments OT Tracker is an app for keeping your own attendance, overtime and salary records. This page explains what data the app uses, where it goes and what you can control. The developer is Mostak ([@yourmostak2](https://github.com/yourmostak2)).

## What you give the app

- **Account:** your email address and, if you register with email, your name and a password. Passwords are handled by Firebase Authentication; the app does not save them with your records.
- **Google sign-in:** if you use it, Google passes your sign-in to Firebase Authentication, which can include your name, email address and profile picture address.
- **Your records:** employee names, employee codes, salary, bonus (attendance bonus and Eid / extra bonus), absent deduction per day, OT rate, tiffin bill, night bill, daily attendance (status, IN and OUT times, bill choices) and Bazar / Advance entries (date, amount, note).
- **Profile (optional):** the name and photo you set on the Account page. The app reads only the picture you pick. It is cropped and made smaller on your phone, and only that small copy is saved on the phone and synced to your account.

If you enter details about other people as employees, make sure you are allowed to do so.

## What is stored on your phone

- A copy of your records and profile, so the app can work offline.
- Your settings, notification list, reminder setup and Google Drive connection details.
- Your app lock PIN, if you turn the lock on. Only a scrambled (hashed) form of the PIN is saved, not the digits.
- Your usual shift, if you set one.
- A short log of the latest technical errors (see **Problem reports** below).
- If you add the home-screen widget: a small summary of this month's estimated pay for the widget to show. Anyone who can see your home screen can see it.
- A temporary safety copy after a restore, so you can undo it.

The app does not add its own encryption to this data. The app lock only hides the screen; it does not encrypt your records. **Signing out does not erase the copy of your records on the phone.** To erase it, clear the app's storage in Android settings or uninstall the app.

Android's own backup is allowed for this app. If backup is turned on in your phone, Android may include app data in your phone's backup.

## What is synced to your account

When you are signed in, your records and profile are synced with Google Firebase (Authentication and Cloud Firestore).

- The Firebase project is run by the developer. **The developer has administrative access to it, which includes account details and synced records.**
- The database rules are set so that a signed-in user can read and change only their own record.
- Data is sent over encrypted connections (HTTPS). It is **not end-to-end encrypted**.
- Google may process technical information, such as IP address and sign-in times, to run and protect these services. See [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).
- The app keeps this month and the 5 months before it. Older attendance and Bazar / Advance records are removed automatically from the app and from this synced copy. This happens only after the app has checked that your phone's date is correct. Older Google Drive backups are not changed.

## Google Drive backup (optional)

Nothing goes to Google Drive unless you connect it.

- The app asks for access to its own hidden app folder in your Drive. This access does not let it open your other Drive files.
- The app reads the email address of the connected Drive account, to show you which account is in use.
- A backup contains your records, your profile name and photo if you set them, the email address you use to sign in to the app, the app version and the backup time.
- When automatic backup is on, the app makes a backup when you open it, if your data has changed and about a day has passed since the last one.
- The app keeps the newest 5 backups for each app account and removes older ones.

## Other connections

- **Google:** the app loads Firebase code from Google's servers and uses Google services for sign-in, sync and Drive backup.
- **GitHub:** the app checks GitHub for new versions (also in the background, about every 3 hours, when update notifications are on), downloads updates from it, loads the developer's public profile and picture, reads a small online settings file (for example the Donate number and any change to government holiday dates), and uses GitHub's server clock to confirm your phone's date before it removes old records.
- **Telegram:** opens only when you tap the link.
- **Salary slip:** when you share a salary slip, the app makes a picture on your phone and opens Android's share menu. It goes only to the app you choose. The app does not upload it.
- **Donate:** the Donate button only shows a bKash / Nagad / Rocket number that you can copy. Payments happen outside the app, and the app never sees them.

These services receive ordinary connection information, such as your IP address, and handle it under their own privacy policies.

## Problem reports

When the app runs into a technical error, it keeps the last few error messages on your phone. While you are signed in and online, the app sends that log to the developer's Firebase project so the problem can be found and fixed.

- **A report contains:** the app version, a short description of your phone's browser (which includes your Android version and phone model), the error messages with the file and line number, your account ID and the time.
- It is not meant to hold your records, and the app does not add your name, email address or salary to it.
- The developer can read these reports. The app and other users cannot.
- Reports are used only to find and fix problems.
- You can also tap **Send problem report** in App Info to share the same log yourself.

## What the app does not do

- It shows no ads.
- It includes no analytics or advertising service, and no third-party crash reporting service.
- The developer does not sell your data.
- It does not ask for your location, contacts, camera or microphone.

## Permissions

| Permission | Why |
|---|---|
| Internet and network state | Sign in, sync, backup and updates |
| Notifications | Entry reminders and update alerts (optional) |
| Run after restart | To set up reminders and checks again |
| Install apps | To install an update that you choose to install |
| Vibration | Light touch feedback (you can turn it off in Settings) |
| Fingerprint / biometrics | To unlock the app with your fingerprint, if you turn on the app lock. Android checks the fingerprint; the app never sees it |

Android libraries used by the app also add a few technical permissions for background tasks and Google services, such as keeping the phone awake for a short task.

## Your choices

- Edit or delete employees and entries in the app.
- Change your profile name, or change or remove your profile photo.
- Turn reminders, update notifications, automatic backup, the app lock and touch feedback on or off.
- Remove the home-screen widget at any time.
- Disconnect Google Drive at any time.
- **Delete your account** in the app. This deletes your synced record, your sign-in account and that account's data on the phone you use to delete it.
- Deleting your account **does not delete Google Drive backups**. To remove them, open Google Drive on the web, go to **Settings → Manage apps**, and delete this app's hidden data.
- Copies on other phones, in phone backups, or held by Google for a limited time under its own policies are not removed immediately by the in-app delete.

## Changes

If this policy changes, this page will be updated with a new date.

## Contact

For questions or requests, open an [issue](https://github.com/yourmostak2/GarmentsOvertimeTracker/issues) or message through [Telegram](https://t.me/mygithubproject). Issues are public, so do not post your email address, password or salary details there.
