# U Cam

The camera app of [UnknownOS](https://github.com/UnknownOS-Project), a privacy-focused Android ROM.

U Cam is a rebrand of **GrapheneOS Camera**, which is based on Android's modern CameraX library.
It has no network access (no INTERNET permission).

Changes compared to upstream: app name "U Cam", application id `org.unknownos.camera`,
new launcher icon, JDK 21 toolchain, no Play Store build type.

## Credits and licence

The code is MIT licensed. See [LICENSE](LICENSE). Copyright © 2021-2025 GrapheneOS.
Original project: https://github.com/GrapheneOS/Camera

U Cam is **not affiliated with or endorsed by GrapheneOS**.
"GrapheneOS" is a trademark of its owners; it is only named here to credit the original work.

## Build

```
export ANDROID_HOME=/path/to/android-sdk   # platform android-37.0, build-tools 37.0.0
./gradlew assembleDebug
```

For a signed release, create `keystore.properties` (never commit it).
