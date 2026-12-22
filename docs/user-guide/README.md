# AMO Pointing

**Telescope pointing models for macOS, Linux / StellarMate, and Windows.**

AMO Pointing slews your mount around the sky, plate-solves a short exposure at each point, fits a pointing model to the results, and writes the coefficients to your mount controller, with a preview, a backup, and a confirmation before anything is sent.

![AMO Pointing: a 69-point pointing model fitted and ready to write](images/pointing-model.png)

- Works with **INDI** (macOS and Linux, local or remote, including StellarMate over the LAN or Tailscale) and **ASCOM Alpaca** (every platform, including classic ASCOM drivers through ASCOM Remote on Windows).
- Mounts, cameras with cooling, and domes, with a live sky chart of the capture run.
- Installs **ASTAP** and its star database for you; **Astrometry.net** is supported too.
- Fits equatorial, German equatorial, and alt-az models, with charts of the residuals before and after the fit.
- Writes ATCS pointing coefficients over INDI or Alpaca, with limit checks, automatic backups, and read-back verification.
- Watches the observatory through a **Ring** camera or any **web camera** (snapshot, RTSP, HLS, or MJPEG) while it works.

## Download — Version 1.5.6

| Your Computer | Download |
| --- | --- |
| Mac with Apple silicon (M1 and later) | `AMO-Pointing-1.5.6-macos-arm64.pkg` |
| Mac with an Intel processor | `AMO-Pointing-1.5.6-macos-x86_64.pkg` |
| StellarMate X and other x86_64 Linux | `amo-pointing-1.5.6-linux-x86_64.run` (or `.tar.gz`) |
| Raspberry Pi-based StellarMate and other aarch64 Linux | `amo-pointing-1.5.6-linux-aarch64.run` (or `.tar.gz`) |
| Windows 10 and 11 (64-bit) | `AMO-Pointing-1.5.6-windows-x86_64-setup.exe` (or the portable `.zip`) |

The files are attached to each release on the **Releases** page.

Each installer is self-contained: it includes everything AMO Pointing needs, this documentation as a PDF, and the third-party license notices.

## Install

- **macOS 12 or later:** open the `.pkg`. The first time, macOS asks you to allow it in **System Settings → Privacy & Security → Open Anyway**. [Details](AMO-Pointing-User-Guide.md#installing-on-macos)
- **Linux and StellarMate:** `chmod +x amo-pointing-1.5.6-linux-x86_64.run && ./amo-pointing-1.5.6-linux-x86_64.run` as your normal user (no `sudo`). [Details](AMO-Pointing-User-Guide.md#installing-on-linux-and-stellarmate)
- **Windows:** run the `setup.exe`. If SmartScreen appears, click **More info → Run anyway**. [Details](AMO-Pointing-User-Guide.md#installing-on-windows)

## Documentation

- [AMO Pointing User Guide](AMO-Pointing-User-Guide.md) (also as a [PDF](AMO-Pointing-User-Guide.pdf))
  - [Quick Start: Your First Model](AMO-Pointing-User-Guide.md#quick-start-your-first-model)
  - [Mount_Camera Setup](AMO-Pointing-User-Guide.md#mount_camera-setup)
  - [Plate Solvers](AMO-Pointing-User-Guide.md#plate-solvers)
  - [Capture Points](AMO-Pointing-User-Guide.md#capture-points)
  - [Pointing Model](AMO-Pointing-User-Guide.md#pointing-model)
  - [Export And Write](AMO-Pointing-User-Guide.md#export-and-write)
  - [Observatory Camera](AMO-Pointing-User-Guide.md#observatory-camera)
  - [Troubleshooting and FAQ](AMO-Pointing-User-Guide.md#troubleshooting-and-faq)
- [Third-Party Notices](THIRD_PARTY_NOTICES.md)

## Screenshots

| | |
| --- | --- |
| ![Capture Points](images/capture-points.png) | ![Mount_Camera Setup](images/mount-camera.png) |
| **Capture Points:** the live sky, the last image, and the capture log. | **Mount_Camera Setup:** mount, dome, and camera over INDI. |
| ![Plate Solvers](images/plate-solver.png) | ![Export And Write](images/export-write.png) |
| **Plate Solvers:** optics, field of view, ASTAP, and Astrometry.net. | **Export And Write:** preview, backup, and write to the controller. |
| ![Sky map before the fit](images/sky-map-before.png) | ![Sky map after the fit](images/sky-map-after.png) |
| **Before the fit:** the raw pointing errors. | **After the fit:** what the model leaves. |
| ![Observatory Camera](images/observatory-camera-ring.png) | ![Windows with ASCOM Alpaca](images/mount-camera-windows.png) |
| **Observatory Camera:** watch the dome and telescope. | **Windows:** ASCOM Alpaca with Maestro and DomePro. |

## License

AMO Pointing is copyright © 2026 Ajai Sehgal. All rights reserved. AMO Pointing is proprietary software. It includes open-source components under their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
