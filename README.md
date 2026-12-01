# PetCare – Android APK

Installable build of the **PetCare** pet-sitting app (`com.example.petcareproject`).

**Download:** grab the latest `PetCare-v1.0.apk` from the [Releases](../../releases/latest) page.

## Install

1. Download the APK on your Android phone.
2. Allow "Install unknown apps" for your browser/file manager when prompted.
3. Open the APK and tap **Install**.

Requires Android 7.0 (API 24) or newer.

## Fix included in this build

The original project's `app/src/main/AndroidManifest.xml` was missing the
network permission, which made Firebase Authentication fail with a network
error on login. This build adds:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## Build info

- Version: 1.0 (versionCode 1)
- Signed release APK (RSA-2048, 10,000 days validity)
- minSdk 24, targetSdk 37
