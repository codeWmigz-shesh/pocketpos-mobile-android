# PocketPOS for Android

PocketPOS is an offline-first point-of-sale and inventory management app for micro-retailers, sari-sari stores, mini-groceries, and cafés. This public repository distributes the compiled Android app and its documentation; the application source code is not published here.

## Download

Download the APK from the [latest GitHub Release](https://github.com/OWNER/pocketpos-mobile-android/releases/latest). APK files are attached to releases and are intentionally not committed to this repository. Install only APKs published on this repository's Releases page.

See [Install PocketPOS](docs/INSTALL.md) before installing. Android may display a warning when installing an APK outside Google Play.

## Documentation

- [Installation and updates](docs/INSTALL.md)
- [User guide](docs/USER_GUIDE.md)
- [Privacy notice](docs/PRIVACY.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

## Help and feedback

- [Report a bug](https://github.com/OWNER/pocketpos-mobile-android/issues/new?template=bug_report.md)
- [Request a feature](https://github.com/OWNER/pocketpos-mobile-android/issues/new?template=feature_request.md)

When opening an issue, include the PocketPOS version, Android version, and steps to reproduce. Do not post passwords, payment details, customer or employee information, sales records, backups, or other sensitive data. Issues in this public repository may be visible to everyone.

## Release authenticity

Use the release notes to check version and compatibility details. If a release includes a checksum, verify it before installing. An APK update generally requires the same Android package identity and signing key as the installed app; do not uninstall an existing installation to work around an update error, because local data may be lost.

## Repository setup for the maintainer

Before publishing, replace every `OWNER` placeholder in links with the GitHub account or organization that owns this repository. Attach each compiled APK to a GitHub Release, include its version, supported Android versions, release notes, and (preferably) a SHA-256 checksum. Do not commit APKs, source code, signing keys, or private credentials.

**Privacy publication requirement:** the privacy notice currently records that the APK's network behavior and third-party SDKs have not been confirmed. Verify the exact release build's permissions, SDKs, and data flows, then update [the privacy notice](docs/PRIVACY.md) with accurate disclosures before presenting it as a final privacy policy.
