# AMO Pointing

AMO Pointing builds a pointing model for a telescope. It slews the mount around the sky, plate-solves a short exposure at each point, fits a pointing model to those samples, and can write the coefficients to the mount controller after a preview, a backup, and a confirmation. While primarily designed for Astrometric Instruments ATCP controlled mounts, it can be used for any mount that accepts pointing coefficients.

## Safety Notice — Use at Your Own Risk

AMO Pointing actively commands the telescope mount, camera, and dome. **Use at your own risk.** You are solely responsible for monitoring the mount, cables, pier or tripod clearance, dome or roof state, and physical safety limits at all times, and for keeping hardware limits and emergency stops configured and within reach. The software is provided "as is", without warranty of any kind. The author is not liable for equipment damage, cable snags, pier collisions, or personal injury.

## Platforms

| Computer | How it connects | Installer |
| --- | --- | --- |
| Mac with Apple silicon (M1 and later) | INDI or ASCOM Alpaca | [`AMO-Pointing-1.5.9-macos-arm64.pkg`](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-macos-arm64.pkg) |
| Mac with an Intel processor | INDI or ASCOM Alpaca | [`AMO-Pointing-1.5.9-macos-x86_64.pkg`](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-macos-x86_64.pkg) |
| Windows 10 or 11, x86-64 | ASCOM Alpaca | [`AMO-Pointing-1.5.9-windows-x86_64-setup.exe`](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-windows-x86_64-setup.exe) |
| Ubuntu, Debian, and StellarMate OS (x86_64) | INDI or ASCOM Alpaca | [`amo-pointing_1.5.9_amd64.deb`](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing_1.5.9_amd64.deb) |
| Raspberry Pi and other ARM64 Linux | INDI or ASCOM Alpaca | [`amo-pointing_1.5.9_arm64.deb`](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing_1.5.9_arm64.deb) |

Linux builds need glibc 2.39 or later and an X11 or Wayland desktop. A `.run` file is also on the release for a custom directory or a distribution that does not use `apt`. It checks the processor before it installs.

## Download

**[Latest release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest)** · **[Version 1.5.9](https://github.com/ajaisehgal/amo-pointing-releases/releases/tag/v1.5.9)**

| File | Download |
| --- | --- |
| Ubuntu, Debian, and StellarMate OS (x86_64) | [amo-pointing_1.5.9_amd64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing_1.5.9_amd64.deb) |
| Raspberry Pi and other ARM64 Linux | [amo-pointing_1.5.9_arm64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing_1.5.9_arm64.deb) |
| Linux x86_64, custom path or non-apt | [amo-pointing-1.5.9-linux-x86_64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing-1.5.9-linux-x86_64.run) |
| Linux ARM64, custom path or non-apt | [amo-pointing-1.5.9-linux-aarch64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing-1.5.9-linux-aarch64.run) |
| Mac with Apple silicon | [AMO-Pointing-1.5.9-macos-arm64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-macos-arm64.pkg) |
| Mac with an Intel processor | [AMO-Pointing-1.5.9-macos-x86_64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-macos-x86_64.pkg) |
| Windows installer | [AMO-Pointing-1.5.9-windows-x86_64-setup.exe](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-1.5.9-windows-x86_64-setup.exe) |
| Windows portable zip | [amo-pointing-1.5.9-windows-x86_64.zip](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/amo-pointing-1.5.9-windows-x86_64.zip) |
| User Guide (PDF) | [AMO-Pointing-User-Guide.pdf](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-User-Guide.pdf) |
| Checksums | [SHA256SUMS.txt](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/SHA256SUMS.txt) |

Each installer includes the user guide as a PDF and the third-party notices.

## Install

**Ubuntu, Debian, and StellarMate OS (x86_64):**

```sh
sudo apt install ./amo-pointing_1.5.9_amd64.deb
```

**Raspberry Pi and other ARM64 Linux:**

```sh
sudo apt install ./amo-pointing_1.5.9_arm64.deb
```

**A custom directory, or a distribution that does not use apt:**

```sh
sh ./amo-pointing-1.5.9-linux-x86_64.run
```

Use `amo-pointing-1.5.9-linux-aarch64.run` when `uname -m` prints `aarch64` or `arm64`. The installer checks the processor before it writes any files. A file for the other processor stops and names the download to use, and it leaves an existing installation in place.

**macOS:** open `AMO-Pointing-1.5.9-macos-arm64.pkg` or `AMO-Pointing-1.5.9-macos-x86_64.pkg`. On macOS 15 and later, if the package cannot be opened, use **System Settings → Privacy & Security → Open Anyway**.

**Windows:** run `AMO-Pointing-1.5.9-windows-x86_64-setup.exe`. If SmartScreen appears, choose **More info**, then **Run anyway**. The `.zip` is the same build without the installer.

Check a download against [SHA256SUMS.txt](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/SHA256SUMS.txt):

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Documentation

- [AMO Pointing User Guide](docs/user-guide/AMO-Pointing-User-Guide.md) ([PDF, v1.5.9](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.9/AMO-Pointing-User-Guide.pdf))
- [Install notes and screenshots](docs/user-guide/README.md)
- [Pointing model](docs/pointing-model.md)
- [Controller export](docs/controller-export.md)
- [Interface reference](docs/gui.md)
- [INDI client library on macOS](docs/indi-on-macos.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## License

Copyright (c) 2026 Ajai Sehgal. All rights reserved.

AMO Pointing is free for personal, non-commercial observatory use. Commercial use and redistribution require written permission from Ajai Sehgal. The software is provided "AS IS", without warranty.

Qt 6 and the INDI client library are dynamically linked under the GNU Lesser General Public License. Their notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The full terms are in [LICENSE](LICENSE).
