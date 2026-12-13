# crDroid 7.39 (Android 11) for ASUS Zenfone 5 (T00F / T00J)

![Android 11](https://img.shields.io/badge/Android-11%20(R)-3DDC84?style=flat-square&logo=android&logoColor=white)
![crDroid 7.39](https://img.shields.io/badge/crDroid-7.39-1976D2?style=flat-square)
![SELinux Enforcing](https://img.shields.io/badge/SELinux-Enforcing-brightgreen?style=flat-square)
![Kernel 3.10.107](https://img.shields.io/badge/Kernel-3.10.107-blue?style=flat-square&logo=linux&logoColor=white)
![Devices](https://img.shields.io/badge/Devices-T00F%20%7C%20T00J-orange?style=flat-square)
![Maintainer](https://img.shields.io/badge/Maintainer-furkngld-purple?style=flat-square)

Unified **crDroid 7.39 (Android 11)** device tree, Linux `3.10.107` Clovertrail+ kernel, proprietary vendor blobs, Intel Houdini ARMv7 translation layer, and rebased AOSP/crDroid 11.0 source patches for the **ASUS Zenfone 5 (`T00F` / `A500CG` & `T00J` / `A501CG`)**, with fully automated **GitHub Actions** cloud builds and releases.

---

## Supported Variants (Unified Build)

| Model | ASUS Code | SFI `PROJ_ID` | Reported Model | Status |
| --- | --- | --- | --- | --- |
| **ASUS Zenfone 5 (`T00F`)** | `A500CG` | `0x0`, `0x1` | `ASUS Zenfone 5 (T00F)` | Supported |
| **ASUS Zenfone 5 (`T00J`)** | `A501CG` | `0x2`, `0x3`, `0x4` | `ASUS Zenfone 5 (T00J)` | Supported |

---

## Key Features & Hardware Fixes (Carried Over & Rebased from T00F LineageOS 18.1)

- **SELinux Enforcing:** Full device-specific SELinux policy (`asus_config`, audio, BT/FM/GPS HCI, Wi-Fi, watchdog, touchscreen).
- **PowerVR SGX544MP2 & SurfaceFlinger Optimization:**
  - Fixed HWC 1.3 (`sLastItem`) 250ms GL backpressure deadlock and added 30ms idle flip completion in `drmlfb_displayclass.c`.
  - Tuned SurfaceFlinger VSync phase offsets (`6ms / 4.5ms` -> `12.17ms` work duration) and disabled background blur (`TARGET_DISABLE_BLUR=true`) for smooth SGX544MP2 performance.
  - Cached RenderEngine FBOs for TBDR stability; fixed full-screen video overlay flicker / green strip / color shift.
- **Hardware-Accelerated WebView (GLES 2.0):** Version-independent `patch_webview_gles2.py` patches Chromium x86 WebView for PowerVR SGX544MP2 GLES 2.0 compatibility.
- **Hardware & Software Video Decode:** Intel `VXD392` OMX hardware H.264/AVC decoding (up to 1080p60) + tuned Codec2 `slow-cpu` SSSE3 configuration.
- **Standalone FM Radio & Broadcom A-GPS:** Custom `FmHciServer` & `GpsHciServer` HCI multiplexer on `BCM2076B1` (`hwbinder`), Broadcom LTO2 PSDS + Google SUPL.
- **Intel Houdini 6.1.2 (ARMv7):** Full Android 11 `libnativebridge` v2->v6 adapter + Bionic `dlopen` & TLS `dso_handle` fixes.
- **Clean `S5` Power-Off & `S0i3` Deep Standby:** Verified clean shutdown and `99%+` ATM-C6 deep idle.
- **SIM-less Auto Time Zone + `tzdata2026f`** & **Synaptics DSX Double-Tap-to-Wake (DT2W)**.
- **x86 Safety Guard:** Skips ARM/ARM64-only `external/faceunlock/config.mk` on x86 while preserving `faceunlock_framework` for crDroid Settings compilation.

---

## Downloads & Automated Builds

Flashable ROM ZIPs (`crDroidAndroid-11.0-*-T00F-v7.39.zip`) and Intel OSIP `boot.img` are built automatically in the cloud via GitHub Actions and published under **[Releases](https://github.com/furkngld/crdroid-7-asus-T00F/releases)**.

## Flashing Instructions (TWRP)

> **Important:** Always flash the full ROM ZIP via **TWRP** — never `dd` a raw `boot.img`.

1. Boot into TWRP and back up your current setup.
2. Wipe **Dalvik / ART Cache, Cache, System, Data** (clean flash required when migrating from LineageOS or another ROM).
3. Flash **`crDroidAndroid-11.0-*-T00F-v7.39.zip`** (plus optional x86 GApps / microG).
4. Reboot to System.

---

## Credits

- **crDroid Android Project** & **LineageOS / AOSP**
- **ASUS Zenfone 5 (T00F/T00J)** community developers (`tank0412`, `flex1911`, `dgadelha`, `VTEK-TEAM`)
- Maintained by **furkngld**
