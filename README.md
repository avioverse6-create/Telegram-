# IndiGram for Android

Android client for the self-hosted IndiGram messaging service.

## Project repositories

- Android client: https://github.com/avioverse6-create/Telegram-
- Server: https://github.com/avioverse6-create/testgram (branch `dev`)
- Original Android base: https://github.com/glebxdlolreal/testgram-android

This client uses the Testgram-compatible MTProto protocol to connect to the **IndiGram server**, not to Telegram's public servers.

## Configure the server

Before the client can connect, deploy the server and set its public address in:

`TMessagesProj/jni/tgnet/ConnectionsManager.cpp`

Find the `YOUR_SERVER_IP` value and replace it with the IndiGram server's public IP or domain. The default MTProto gateway port in this client is `20443`.

Do not use the upstream Testgram author's server address. The client must point to an IndiGram server that you control.

## Build requirements

The upstream client was built on Linux with:

- OpenJDK 17
- Android SDK platform 36 and Build Tools 36.0.0
- Android NDK 27.2.12479018
- CMake 3.22.1

Initialize native dependencies:

```bash
git submodule update --init --recursive --depth=1
```

Build the release APK:

```bash
./gradlew --no-daemon --max-workers=1 :TMessagesProj_App:assembleRelease
```

If no private signing keystore is configured, the release variant uses Android's generated debug signing key. This is only suitable for development/testing. For distribution, create your own keystore and set these local Gradle properties (do not commit the keystore or real passwords):

```properties
INDIGRAM_KEYSTORE=/absolute/path/to/indigram-release.jks
INDIGRAM_STORE_PASSWORD=...
INDIGRAM_KEY_ALIAS=indigram
INDIGRAM_KEY_PASSWORD=...
```

The repository ignores local `.jks` and `.keystore` files. Never commit signing keys or passwords.

## Current status

- [x] Import the Testgram Android codebase.
- [x] Remove upstream signing keystores and committed signing passwords.
- [x] Set the IndiGram application ID and app display name.
- [x] Remove upstream store credentials and disable Telegram/Play billing integrations.
- [ ] Deploy the IndiGram server and configure its address above.
- [ ] Build and test the APK against the self-hosted server.
- [ ] Replace remaining upstream visual branding and update links.

## License

This project contains code derived from Telegram for Android and Testgram Android. It remains subject to the licenses and attribution requirements in `LICENSE` and the relevant third-party notices. IndiGram is an unofficial independent project and is not affiliated with Telegram.
