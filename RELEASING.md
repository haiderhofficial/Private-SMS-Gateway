# Releasing Private SMS Gateway

Releases are built and published by GitHub Actions when you push a version tag (`.github/workflows/release.yml`).
The APK is signed with **your own keystore**, which lives only in GitHub secrets, never in the repository.

## One-time setup

### 1. Create a signing keystore

```bash
keytool -genkeypair -v -keystore release.jks -alias privatesmsgateway -keyalg RSA -keysize 4096 -validity 10000
```

* On Windows, `keytool` is inside Android Studio: `"C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe"`
  (or run `keytool` from any JDK 17 install).
* Choose strong passwords and remember the **alias** (`privatesmsgateway` above).
* **Back up `release.jks` and the passwords somewhere safe (password manager plus an offline copy).**
  If you lose them you can never publish an update that installs over the existing app; users would have to uninstall first.
* Never commit the keystore. `.gitignore` already excludes `*.jks` and `*.keystore`.

### 2. Turn the keystore into text

Windows PowerShell (copies the result to the clipboard):
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.jks")) | Set-Clipboard
```
Linux / macOS:
```bash
base64 -w0 release.jks     # macOS: base64 -i release.jks
```

### 3. Add four secrets to GitHub

Repository **Settings > Secrets and variables > Actions > New repository secret**:

| Secret | Value |
|---|---|
| `KEYSTORE_BASE64` | the base64 text from step 2 |
| `KEYSTORE_PASSWORD` | the keystore password |
| `KEY_ALIAS` | `privatesmsgateway` (or the alias you chose) |
| `KEY_PASSWORD` | the key password (same as the keystore password if you pressed Enter) |

## Making a release

1. In `app/build.gradle.kts` raise `versionCode` (a whole number, +1 every release) and set `versionName`, e.g. `0.1.1`.
   Android refuses to install an update whose `versionCode` is not higher than the installed one.
2. Commit and push to `main`.
3. Tag and push the tag. The tag must be `v` + `versionName`:
   ```bash
   git tag v0.1.1
   git push origin v0.1.1
   ```
4. Open the **Actions** tab. When the *Release* run turns green, the signed APK and `SHA256SUMS.txt` appear under **Releases**
   (release notes are generated from your commits and pull requests).

If the tag does not match `versionName`, or a secret is missing, the workflow stops with a clear message.

## Updates for users

* Users can download the new APK from Releases and install it over the old one (settings are kept, because the signing key is the same).
* The **Obtainium** app can watch your GitHub Releases and update the app automatically. See `INSTALL.md`.

## Tips

* To redo a failed release: delete the tag locally and on GitHub (`git tag -d v0.1.1`, `git push origin :refs/tags/v0.1.1`),
  fix the problem, then tag again. Delete the half-made release on the Releases page first if one was created.
* Keep the debug workflow (`build.yml`) for everyday pushes; the release workflow only runs on tags.
