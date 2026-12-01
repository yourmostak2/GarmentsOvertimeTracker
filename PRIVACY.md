# Privacy Policy: Garments OT Tracker

Last updated: 2026-12-01

Garments OT Tracker is an app for keeping your own attendance, overtime and salary records. This page explains what data the app uses, where it goes and what you can control. The developer is Mostak ([@yourmostak2](https://github.com/yourmostak2)).

## What you give the app

- **Account:** your email address and, if you register with email, your name and a password. Passwords are handled by Firebase Authentication; the app does not save them with your records.
- **Google sign-in:** if you use it, Google passes your sign-in to Firebase Authentication, which can include your name, email address and profile picture address.
- **Your records:** employee names, employee codes, salary, bonus, OT rate, tiffin bill, night bill, daily attendance (status, IN and OUT times, bill choices) and Bazar / Advance entries (date, amount, note).
- **Profile (optional):** the name and photo you set on the Account page. The app reads only the picture you pick. It is cropped and made smaller on your phone, and only that small copy is saved on the phone and synced to your account.

If you enter details about other people as employees, make sure you are allowed to do so.

## What is stored on your phone

- A copy of your records and profile, so the app can work offline.
- Your settings, notification list, reminder setup and Google Drive connection details.
- A temporary safety copy after a restore, so you can undo it.

The app does not add its own encryption to this data. **Signing out does not erase the copy of your records on the phone.** To erase it, clear the app's storage in Android settings or uninstall the app.

Android's own backup is allowed for this app. If backup is turned on in your phone, Android may include app data in your phone's backup.

## What is synced to your account

When you are signed in, your records and profile are synced with Google Firebase (Authentication and Cloud Firestore).

- The Firebase project is run by the developer. **The developer has administrative access to it, which includes account details and synced records.**
- The database rules are set so that a signed-in user can read and change only their own record.
- Data is sent over encrypted connections (HTTPS). It is **not end-to-end encrypted**.
- Google may process technical information, such as IP address and sign-in times, to run and protect these services. See [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

## Google Drive backup (optional)

Nothing goes to Google Drive unless you connect it.

- The app asks for access to its own hidden app folder in your Drive. This access does not let it open your other Drive files.
- The app reads the email address of the connected Drive account, to show you which account is in use.
- A backup contains your records, your profile name and photo if you set them, the email address you use to sign in to the app, the app version and the backup time.
- When automatic backup is on, the app makes a backup when you open it, if your data has changed and about a day has passed since the last one.
- The app keeps the newest 5 backups for each app account and removes older ones.

## Other connections

- **Google:** the app loads Firebase code from Google's servers and uses Google services for sign-in, sync and Drive backup.
- **GitHub:** the app checks GitHub for new versions (also in the background, about every 3 hours, when update notifications are on), downloads updates from it, and loads the developer's public profile and picture.
- **Telegram:** opens only when you tap the link.

These services receive ordinary connection information, such as your IP address, and handle it under their own privacy policies.

## What the app does not do

- It shows no ads.
- It includes no analytics, advertising or crash reporting service.
- The developer does not sell your data.
- It does not ask for your location, contacts, camera or microphone.

If the app crashes, it copies a technical error log to your phone's clipboard the next time it starts. The app does not send it anywhere.

## Permissions

| Permission | Why |
|---|---|
| Internet and network state | Sign in, sync, backup and updates |
| Notifications | Entry reminders and update alerts (optional) |
| Run after restart | To set up reminders and checks again |
| Install apps | To install an update that you choose to install |

Android libraries used by the app also add a few technical permissions for background tasks and Google services, such as keeping the phone awake for a short task.

## Your choices

- Edit or delete employees and entries in the app.
- Change your profile name, or change or remove your profile photo.
- Turn reminders, update notifications and automatic backup on or off.
- Disconnect Google Drive at any time.
- **Delete your account** in the app. This deletes your synced record, your sign-in account and that account's data on the phone you use to delete it.
- Deleting your account **does not delete Google Drive backups**. To remove them, open Google Drive on the web, go to **Settings → Manage apps**, and delete this app's hidden data.
- Copies on other phones, in phone backups, or held by Google for a limited time under its own policies are not removed immediately by the in-app delete.

## Changes

If this policy changes, this page will be updated with a new date.

## Contact

For questions or requests, open an [issue](https://github.com/yourmostak2/GarmentsOvertimeTracker/issues) or message through [Telegram](https://t.me/mygithubproject). Issues are public, so do not post your email address, password or salary details there.
