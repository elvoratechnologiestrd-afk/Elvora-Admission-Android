# Elvora Institute Admission Portal Android app

This Android WebView wrapper opens the live portal at https://admission.elvoratech.in/ . The portal's forms, logins, payment verification, receipts, student dashboard and admin functions must already be implemented and working on the website; this Android wrapper does not create or replace the PHP/MySQL backend.

## Build an installable APK in GitHub Actions
1. Create a GitHub repository named `elvora-admission-android`.
2. Upload the contents of this folder to the repository (the `.github` folder must also be uploaded).
3. Open the repository's **Actions** tab and enable Actions if prompted.
4. Select **Build Elvora Admission APK** and click **Run workflow**.
5. When the workflow completes, open the run and download the `Elvora-Admission-Portal-APK` artifact.
6. Extract the downloaded artifact ZIP; it contains `app-debug.apk`. Transfer it to Android and tap it to install. Allow installation from that source if Android asks.

For a public Play Store release, create a signed release build and protect the signing key; this debug APK is for testing/installation, not Play Store publishing.
