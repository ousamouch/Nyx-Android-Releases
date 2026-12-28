# Nyx Android Releases

Public distribution repository for official Nyx Android builds by Oroxis.

Download the APK from the **Releases** section:
https://github.com/ousamouch/Nyx-Android-Releases/releases

The repository is provisioned under the `ousamouch` account. GitHub Actions can notify Android installations whenever a published release contains an APK.


## Android release notifications

The workflow `.github/workflows/notify-android-release.yml` sends a Firebase Cloud Messaging notification to the topic `nyx-android-updates` when a release containing an APK is published.

To activate it, add this Actions repository secret:

- `FIREBASE_SERVICE_ACCOUNT_JSON`: full Firebase service-account JSON for the same project as the Android app. Grant the service account Firebase Cloud Messaging send permission.

The Android app subscribes to this topic. Tapping the notification opens the latest release page:
https://github.com/ousamouch/Nyx-Android-Releases/releases/latest
