# Installing Private SMS Gateway

Private SMS Gateway is **not on Google Play**. Google only allows the SMS-sending permission for apps that are the
phone's default SMS app, which a gateway is not. It is distributed here on GitHub only.

## Option 1: Download from GitHub Releases

1. On your Android phone, open https://github.com/haiderhofficial/Private-SMS-Gateway/releases
2. Under the latest release, download `PrivateSmsGateway-vX.Y.Z.apk`.
3. Open the downloaded file. Android will ask you to allow installs from your browser or file manager, so allow it once.
4. If Play Protect shows a warning for an unknown app, choose **Install anyway**.
5. Open the app and follow the checklist on the **Status** tab.

**Verify the download (optional):** compare the file's SHA-256 with `SHA256SUMS.txt` on the release page.

**Updating:** download the newer APK and install it over the old one. Your settings are kept.

## Option 2: Obtainium (automatic updates from GitHub)

1. Install Obtainium from its GitHub releases page.
2. In Obtainium choose **Add app** and paste `https://github.com/haiderhofficial/Private-SMS-Gateway`.
3. Install from there. Obtainium will notify you about new releases and update the app.

## Option 3: Build it yourself

See the **Building** section of the README: open the folder in Android Studio, or run `./gradlew assembleDebug`.
A self-built APK has a different signature than the official release, so uninstall one before installing the other.

## First run

1. **Status** tab: grant SMS, phone state and notification permissions, and set battery optimization to unrestricted.
2. **Send test SMS** to your own number.
3. **Settings** tab: enter your Poll URL, Result URL and token (or use *Import settings from clipboard*).
4. Press **Poll now**, then switch the gateway on.
