# Permanent Android release signing

Use the original signing keystore for this application's existing installations. An unrelated keystore with the same alias/password is still a different signing identity. Do not uninstall an app before safeguarding its projects and data.

In Settings → Secrets and variables → Actions, configure repository secrets:
- `KEYSTORE_BASE64`: base64 of the original keystore file
- `KEYSTORE_PASSWORD`: store password
- `KEY_ALIAS`: key alias
- `KEY_PASSWORD`: key password

Add repository variable `ANDROID_RELEASE_CERT_SHA256` containing the public SHA-256 certificate digest (64 hex digits; optional colons supported). Verify that it matches the previous installable APK using `apksigner verify --print-certs old.apk`. Alternatively, derive the public certificate digest locally with `keytool -exportcert -keystore release.jks -alias YOUR_ALIAS | sha256sum`. Keep keystore and passwords out of source code, chats, logs and artifacts. GitHub Actions secrets cannot be read back.

The new manual signing workflow stops on a missing key, password or pinned certificate, validates the key certificate before building, and verifies every release APK before upload or publishing. It uploads a verified release APK artifact only; it does not create GitHub Releases. A valid legacy APK signed with a lost temporary key cannot be updated in place with a new signer; make a safe one-time migration and retain a backup of the permanent key.

This branch does not modify the default branch or publish a release. Review the new manual workflow and configure the original signing credentials before enabling it. GitHub requires a new workflow to exist on the default branch before dispatching it; this branch is not merged automatically. Don't change applicationId or decrease versionCode.
