# Install PocketPOS for Android

PocketPOS is distributed as an APK through [GitHub Releases](https://github.com/codeWmigz-shesh/pocketpos-mobile-android/releases/tag/v1.0.0). The APK is not stored in the repository. Replace `OWNER` in this link with the GitHub account or organization that owns this repository before publishing.

## Before you install

- Open the release page and choose the version you want. Read its release notes and confirm that it supports your Android version.
- Download the APK asset attached to that release. Do not install APKs from unofficial mirrors or links posted in issue comments.
- Android may warn that the APK is from outside Google Play. Continue only if you trust this publisher and obtained the file from this repository's Releases page.
- If the release provides a checksum, verify the downloaded file against it before installing.

## Install

1. On your Android device, download the APK from the selected GitHub Release.
2. Open the downloaded file from the notification or your Downloads app.
3. If prompted, allow your browser or file manager to install apps from this source. The setting's name and location vary by Android version. Enable it only for the app you used to download the APK, then return to the installer.
4. Review the Android installer prompt and tap **Install**.
5. When installation finishes, open PocketPOS. Revoke the temporary “install unknown apps” permission if you no longer need it.

If Android says the package conflicts with an existing app, or the update cannot be installed, do not uninstall the existing app as a workaround: uninstalling may erase locally stored business data. Confirm you downloaded the official release and contact the maintainer with your Android version and the exact message. Never post private business records.

## Update PocketPOS

Download and install the newer APK from its GitHub Release. Android can normally update an existing installation when the package identity and signing key match. Keep the existing app installed during an update so its local data is not removed. If Android rejects the update, stop and contact the maintainer rather than uninstalling or installing a different build.

Before updating, use PocketPOS's in-app data export or backup feature if one is available and follow its instructions. Release notes should be checked for any version-specific migration or backup guidance.

## Uninstall

Uninstalling an Android app may permanently remove its local data. Before uninstalling PocketPOS, use any available in-app export or backup feature and confirm that the exported data can be accessed. Do not assume reinstalling the app will restore sales or inventory records.

## Troubleshooting and safety

- **Android blocks installation:** Confirm the APK came from the official release page, then check Android's per-source install permission.
- **“App not installed” or signature/package conflict:** Check whether PocketPOS is already installed and whether the release notes describe an upgrade path. Do not remove the existing app if you need its data.
- **Download seems incomplete:** Download the release asset again over a reliable connection. Compare its published checksum, if available.
- **Unexpected permission prompt:** Review the permission before granting it. If the prompt is unclear, cancel and ask the maintainer before proceeding.

For help, open a [GitHub issue](https://github.com/OWNER/pocketpos-android/issues) and include the PocketPOS release version and Android version. Do not attach APKs, database backups, customer information, or payment details.
