# Android port status (iLoader 2.4.3)

This is an initial Android-port preparation, **not a working APK**.

## Changes in this source package
- Frontend platform detection now recognizes Android user agents.
- The desktop updater plugin is excluded from Android/iOS builds.

## Blocking work before a functional Android APK
The upstream backend currently obtains iOS devices through `idevice`'s usbmuxd connection (`src-tauri/src/device.rs`). Android does not provide the desktop usbmuxd daemon/socket automatically. A native Android USB-host transport and an adapter compatible with the backend's device provider are required.

The backend also uses desktop keyring implementations (`keyring` dependency and `src-tauri/src/account.rs`, `secure_storage.rs`). Android needs a secure-storage implementation backed by Android Keystore or an explicitly supported encrypted app-private store.

Further Android work required:
1. Add Android USB Host permission/device attach handling and claim/release interfaces safely.
2. Implement an Android-native usbmuxd transport or compatible provider for `idevice`.
3. Port credential and anisette storage to Android Keystore.
4. Review file picker/export flows and Android storage permissions.
5. Add Android-specific Tauri capabilities and validate all plugins on Android.
6. Build and test on a physical Android device with USB OTG and a trusted iPhone/iPad.

## Build environment limitation
The environment used to prepare this package does not have Cargo/Rust, Bun, or an Android SDK configured, so it cannot produce or verify an APK here. Do not install this source ZIP as an APK; it is for development only.
