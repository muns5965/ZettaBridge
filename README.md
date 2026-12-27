# ZettaBridge — StyleTap on Android 17

[한국어](README.ko.md) · **English** · [Original ZettaBridge README](docs/README-original.md)

> **Experimental, unofficial fork.** Not an official release of StyleTap or ZettaBridge.

The goal is to run **StyleTap 0.8.0034**, a 32-bit-only Palm OS emulator, on a 64-bit-only **Android 17** phone without root. The 32-bit native code is translated by [ZailoxTT/ZettaBridge](https://github.com/ZailoxTT/ZettaBridge).

## Branches

| Branch | Contents |
| --- | --- |
| `main` | Upstream code as of 2026-10-01. **No StyleTap changes yet** |
| [`feature/styletap-android17`](https://github.com/muns5965/ZettaBridge/tree/feature/styletap-android17) | StyleTap port in progress |

StyleTap changes are merged into `main` only after device testing. Upstream [v0.1.1](https://github.com/ZailoxTT/ZettaBridge/releases/tag/v0.1.1) is not in `main` yet.

## Current status

As of the 2026-10-26 development build (`732982e`).

| Item | Status |
| --- | --- |
| Debug APK build, StyleTap import | Verified |
| `libStyleTap.so` loads, 18 JNI methods register | Verified |
| StyleTap start, Palm display, pen and English input | Verified on device |
| Korean input | **Not supported.** StyleTap's own text handling hangs |
| Filter that prevents the Korean input hang | Implemented, awaiting device results |
| Network address lookup (`SIOCGIFCONF`) | Implemented, awaiting device results |
| Web Tools connection | Not verified |

The filter does not enable Korean input. It stops Korean characters from reaching StyleTap.

## Install and test

1. Download a successful `feature/styletap-android17` build from [debug APK Actions](https://github.com/muns5965/ZettaBridge/actions/workflows/styletap-debug-apk.yml).
2. Install ZettaBridge, import your legally obtained StyleTap APK and launch it.
3. If something fails, long-press StyleTap and copy the **Last run report**. ADB is not required.

Debug APKs are signed differently in each build, so an update may be refused. Uninstalling the app also deletes its stored data.

StyleTap APKs and native libraries are not included in this repository.

## Original documentation and license

- Original README: [English](docs/README-original.md) · [Russian](docs/README-original.ru.md)
- Original author: [ZailoxTT](https://github.com/ZailoxTT)
- The upstream licenses apply unchanged: PolyForm Noncommercial 1.0.0 and PolyForm Perimeter 1.0.1 ([LICENSE](LICENSE))
