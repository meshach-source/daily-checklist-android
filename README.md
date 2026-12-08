# Daily Checklist Android app

This is a complete Android WebView project containing the Daily Checklist & Analytics planner.

## Build on GitHub (phone-friendly)

1. Create or open a GitHub repository.
2. Upload the **contents** of this folder to the repository root. Do not upload this folder as one nested folder and do not upload only the ZIP.
3. Keep hidden folders enabled/visible so `.github/workflows/build-apk.yml` is uploaded.
4. Open the repository's **Actions** tab.
5. Select **Build Daily Checklist APK** and choose **Run workflow** (or let the push to `main` start it).
6. Open the completed run and download the `Daily-Checklist-APK` artifact.
7. Extract the artifact ZIP on Android and install `app-debug.apk`. Android may ask you to allow installation from that source.

## Included features

- Daily task lists separated by date
- Task categories, completion and pending status
- Daily progress metrics
- Seven-day completed/pending bar chart
- Selected-day task distribution pie chart
- Local device storage through WebView localStorage
- JSON backup import through Android's file picker
- CSV report export and JSON backup export in the planner

## Project structure

- `app/src/main/assets/index.html` — planner HTML
- `app/src/main/java/.../MainActivity.java` — Android WebView and file picker
- `app/src/main/AndroidManifest.xml` — Android app manifest
- `app/build.gradle` — Android module configuration
- `.github/workflows/build-apk.yml` — GitHub Actions APK build

The generated APK is a debug APK for installation/testing, not a Play Store release-signed APK.
