# NetConnect

The Android app that turns a phone into [NetShell](../NetShell)'s trackpad, keyboard and
notification relay.

This repository is only the wrapper: the Java that hosts a WebView, the notification listener, the
launcher icons and the build script. The page inside the WebView is served by the computer itself
(`http://<computer>:8787`), so the app never carries a copy of it — whatever NetShell serves is what
the phone shows.

## Installing

NetShell's Settings → Devices pane shows two QR codes. "Get the app" points at the newest release
here:

```
https://github.com/theskysanctum/NetConnect/releases/latest/download/netconnect.apk
```

"Pair this phone" then opens the freshly installed app with the computer's address and pairing code
already filled in.

Android asks once whether to install an app from this source. The app talks cleartext to a LAN
address only, which `android/res/xml/network_security_config.xml` allows and nothing else.

## Building

```sh
bash scripts/build-android.sh
```

No Gradle, no Android Studio: `aapt2`, `javac`, `d8`, `zipalign` and `apksigner` from the SDK are
enough. It needs `build-tools` and `platforms/android-34` installed, in `ANDROID_HOME` or the usual
per-user SDK location. The APK lands in `android/netconnect.apk`.

## Releasing

```sh
git tag v1.1.0
git push origin v1.1.0
```

The `Release` workflow builds the app on Ubuntu with JDK 17 and attaches `netconnect.apk` to the
tag's release. Because the shell's QR encodes `releases/latest/download/netconnect.apk`, phones pick
up a new build without the shell changing at all.

## Signing

`android/debug.keystore` is committed on purpose. It is the throwaway debug key (store and key
password `android`), and committing it is what makes CI builds and local builds share one signature,
so a new APK installs over the old one instead of demanding an uninstall first. It is not a secret
and it proves nothing about who built the app — it is not a publisher identity, and this APK is not
meant for a store.

## Notifications

`NotificationRelay` is a `NotificationListenerService`: Android only binds it after the user grants
Notification access, and it forwards each posted notification to the page, which sends it to the
paired computer. Nothing leaves the local network.
