# AMO Pointing

**Telescope pointing models for macOS, Linux / StellarMate, and Windows.**

AMO Pointing slews your mount around the sky, plate-solves a short exposure at each point, fits a pointing model to the results, and writes the coefficients to your mount controller, with a preview, a backup, and a confirmation before anything is sent.

![AMO Pointing: a 69-point pointing model fitted and ready to write](images/pointing-model.png)

- Works with **INDI** (macOS and Linux, local or remote, including StellarMate over the LAN or Tailscale) and **ASCOM Alpaca** (every platform, including classic ASCOM drivers through ASCOM Remote on Windows).
- Mounts, cameras with cooling, and domes, with a live sky chart of the capture run.
- Installs **ASTAP** and its star database for you; **Astrometry.net** is supported too.
- Fits equatorial, German equatorial, and alt-az models, with charts of the residuals before and after the fit.
- Writes ATCS pointing coefficients over INDI or Alpaca, with limit checks, automatic backups, and read-back verification.
- On connect, writes today's IERS Bulletin A UT1-UTC to an Astrometric ATCS mount, over INDI (`ATCS_UT1.OFFSET`) or ASCOM Alpaca (ATCL `TGo1` / `TSo1`). A mount that cannot take the offset is left unchanged.
- Watches the observatory through a **Ring** camera or any **web camera** (snapshot, RTSP, HLS, or MJPEG) while it works. See [Web camera credentials](#web-camera-credentials).

## Web camera credentials

Username and Password are saved in `web-camera.json` and are never shown in the log. Snapshot and Live View URLs may contain `{user}` and `{password}`. `{pwd}` and `{pass}` mean the same as `{password}`, in any capitalization. AMO Pointing fills them in when it requests the picture. The saved URL keeps the placeholder, not the password.

Use the placeholders when the camera reads the name and password from the URL. Leave them out when the camera uses HTTP authentication: the fields are then sent as Basic, and as Digest if the camera asks. An `rtsp://` address with no user of its own receives the username and password in the URL.

- Older Foscam MJPEG: `http://CAMERA_IP/videostream.cgi?user={user}&pwd={password}`
- Axis, HTTP auth, no placeholders: `http://CAMERA_IP/axis-cgi/mjpg/video.cgi`
- RTSP: `rtsp://CAMERA:554/stream1` or `rtsp://{user}:{password}@CAMERA:554/stream1`

**Host requires authentication** means the camera wants credentials in the URL (use the placeholders) or different HTTP credentials. The full steps are in the [user guide](AMO-Pointing-User-Guide.md#web-camera).

## Download — Version 1.5.10

Files are on the [latest release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest). Checksums are in [SHA256SUMS.txt](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/SHA256SUMS.txt).

| Your Computer | Download |
| --- | --- |
| Mac with Apple silicon (M1 and later) | [AMO-Pointing-1.5.10-macos-arm64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-arm64.pkg) |
| Mac with an Intel processor | [AMO-Pointing-1.5.10-macos-x86_64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-x86_64.pkg) |
| Ubuntu, Debian, and Raspberry Pi OS (x86_64) | [amo-pointing_1.5.10_amd64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_amd64.deb) |
| Ubuntu, Debian, and Raspberry Pi OS (ARM64) | [amo-pointing_1.5.10_arm64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_arm64.deb) |
| StellarMate OS, Arch, and other non-Debian Linux (x86_64) | [amo-pointing-1.5.10-linux-x86_64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-x86_64.run) |
| StellarMate OS, Arch, and other non-Debian Linux (ARM64) | [amo-pointing-1.5.10-linux-aarch64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-aarch64.run) |
| Windows 10 and 11 (64-bit) | [AMO-Pointing-1.5.10-windows-x86_64-setup.exe](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-windows-x86_64-setup.exe) or the portable [amo-pointing-1.5.10-windows-x86_64.zip](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-windows-x86_64.zip) |

Each installer is self-contained: it includes everything AMO Pointing needs, this documentation as a PDF, and the third-party license notices.

## Install

- **macOS 12 or later:** open the `.pkg`. It is signed with a Developer ID and notarized by Apple. [Details](AMO-Pointing-User-Guide.md#installing-on-macos)
- **Ubuntu, Debian, and Raspberry Pi OS:** `sudo apt install ./amo-pointing_1.5.10_amd64.deb` on x86_64, or `sudo apt install ./amo-pointing_1.5.10_arm64.deb` on ARM64. [Details](AMO-Pointing-User-Guide.md#installing-on-linux-and-stellarmate)
- **StellarMate OS, Arch, and other non-Debian Linux:** `sh ./amo-pointing-1.5.10-linux-x86_64.run` on x86_64, or `sh ./amo-pointing-1.5.10-linux-aarch64.run` on ARM64. The `.run` file checks the processor before it installs. It is also the installer for a custom directory on a Debian-based system. [Details](AMO-Pointing-User-Guide.md#installing-on-linux-and-stellarmate)
- **Windows:** run the `setup.exe`. If SmartScreen appears, click **More info → Run anyway**. [Details](AMO-Pointing-User-Guide.md#installing-on-windows)

## Documentation

- [AMO Pointing User Guide](AMO-Pointing-User-Guide.md) (also as a [PDF](AMO-Pointing-User-Guide.pdf))
  - [Quick Start: Your First Model](AMO-Pointing-User-Guide.md#quick-start-your-first-model)
  - [Mount_Camera Setup](AMO-Pointing-User-Guide.md#mount_camera-setup)
  - [UT1-UTC](AMO-Pointing-User-Guide.md#ut1-utc)
  - [Plate Solvers](AMO-Pointing-User-Guide.md#plate-solvers)
  - [Capture Points](AMO-Pointing-User-Guide.md#capture-points)
  - [Pointing Model](AMO-Pointing-User-Guide.md#pointing-model)
  - [Export And Write](AMO-Pointing-User-Guide.md#export-and-write)
  - [Observatory Camera](AMO-Pointing-User-Guide.md#observatory-camera)
  - [Web Camera](AMO-Pointing-User-Guide.md#web-camera)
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
