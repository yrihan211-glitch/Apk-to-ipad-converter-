# iLoader 2.4.3 — Android port source

This package preserves the original iLoader 2.4.3 source (React/Tauri UI and Rust backend) and adds an Android-port implementation plan plus a small Android USB-host discovery prototype.

## Important status

This is **source code for an in-progress port**, not a completed Android app and not a verified APK. The desktop implementation relies on `usbmuxd` and desktop-native credential storage. Android does not provide a system `usbmuxd` daemon, so simply enabling the Tauri Android target does not make iPhone/iPad pairing or IPA installation work.

### Feature status

| Feature | In original source | Android status in this package |
|---|---:|---|
| React UI | Yes | Reusable; Android layout still needs device testing |
| Apple ID sign-in / anisette | Yes | Not ported/verified; requires Android-compatible networking and secure persistence |
| iPhone/iPad discovery | Yes, through `idevice` + `usbmuxd` | USB host enumeration prototype only; no Apple usbmux protocol bridge yet |
| Pairing file import/export | Yes | Existing Rust commands depend on device transport; not Android verified |
| SideStore / IPA installation | Yes, through `isideload` | Not Android verified; transport, signing, storage and Apple auth need porting |
| Certificate / App ID management | Yes | Not Android verified; depends on Apple account and sideload backend |
| Secure credential storage | Desktop keyring | Must be replaced with Android Keystore-backed storage |

## Original desktop build

See `README.md` for the upstream desktop build instructions.

## Android build preparation

1. Install Android Studio or Android command-line SDK, Java 17, Rust, and Tauri prerequisites.
2. Install the Tauri v2 Android target and initialize the Android project from this directory using the Tauri CLI (`cargo tauri android init`).
3. Integrate the USB host prototype in `android-port/app/` into the generated Tauri Android app as a Tauri plugin.
4. Implement a user-approved USB transport that speaks Apple's usbmux protocol and exposes the socket interface expected by `idevice` (or port `idevice` to Android `UsbManager`).
5. Replace desktop `keyring` usage with Android Keystore-backed storage; audit anisette and signing dependencies for Android support.
6. Build and test on real Android hardware with USB OTG and a trusted iPhone/iPad.

Do not publish this as a working sideloader until the transport, Apple sign-in, pairing, signing, and installation flows have been tested end-to-end.
