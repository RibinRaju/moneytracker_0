# Money Tracker – Android project

This wraps the Money Tracker web app (www/index.html) in a real Android app using Capacitor.
Your data stays on the phone (saved inside the app).

## What you need (one time, on a PC or Mac)
1. Node.js (LTS) – https://nodejs.org
2. Android Studio – https://developer.android.com/studio (let it install the Android SDK)

## Build the APK
Open a terminal in this folder and run:

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

Android Studio opens. Wait for Gradle to finish, then:
- Build > Build Bundle(s) / APK(s) > Build APK(s)
- Click "locate" in the pop-up to find app-debug.apk
- Copy it to your phone and tap it to install (allow "install unknown apps" if asked).

To run it straight on a phone: enable USB debugging, plug it in, press the green Run button.

## Updating the app later
Replace www/index.html with the new version, then run:

    npx cap sync android

and build the APK again.

## Play Store
For the Play Store use Build > Generate Signed Bundle / APK and choose Android App Bundle.

## Phone notifications (included)
The app schedules real notifications on your phone:
- EMI: the day before the due date, on the due date, and daily for 3 days while overdue (9:00 am).
- Spending: an 8:00 pm alert when expenses pass your alert % of income, or a category goes over its budget.

In the app open Settings > Phone reminders, tap "Allow notifications", then "Send test" to check it.
Reminders are rescheduled every time you open the app or change data, so open it now and then.
Note: Android may deliver them a few minutes late to save battery.
If the permission pop-up never appears (Android 13+), add this line inside <manifest> in
android/app/src/main/AndroidManifest.xml and sync again:

    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>

## Get the APK without Android Studio (GitHub)
1. Create a free account at github.com and make a new repository (private is fine).
2. Upload ALL files of this folder to it, including the hidden .github folder (on a PC: drag the folder contents into the repository page, or use GitHub Desktop).
3. Open the repository > Actions tab > "Build Android APK" > Run workflow. If it does not start, enable Actions when asked.
4. After about 5-10 minutes open the finished run and download "money-tracker-apk" from Artifacts. Unzip it to get app-debug.apk.
5. Send the APK to your phone and tap it to install (allow "install unknown apps" if asked).
