# AMO Pointing

AMO Pointing builds a pointing model for a telescope. It slews the mount around the sky, plate-solves a short exposure at each point, fits a pointing model to those samples, and can write the coefficients to the mount controller after a preview, a backup, and a confirmation. While primarily designed for Astrometric Instruments ATCP controlled mounts, it can be used for any mount that accepts pointing coefficients.

## Platforms

| Computer | How it connects | Installer |
| --- | --- | --- |
| Mac with Apple silicon (M1 and later) | INDI or ASCOM Alpaca | `AMO-Pointing-1.5.6-macos-arm64.pkg` |
| Mac with an Intel processor | INDI or ASCOM Alpaca | `AMO-Pointing-1.5.6-macos-x86_64.pkg` |
| Windows 10 or 11, x86-64 | ASCOM Alpaca | `AMO-Pointing-1.5.6-windows-x86_64-setup.exe` |
| Linux x86-64: Ubuntu 24.04 or later, Arch, and StellarMate X | INDI or ASCOM Alpaca | `amo-pointing-1.5.6-linux-x86_64.run` |
| Linux aarch64: Raspberry Pi OS Trixie and Raspberry Pi-based StellarMate | INDI or ASCOM Alpaca | `amo-pointing-1.5.6-linux-aarch64.run` |

Linux builds need glibc 2.39 or later and an X11 or Wayland desktop.

## Download

**[Latest release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest)** · **[Version 1.5.6](https://github.com/ajaisehgal/amo-pointing-releases/releases/tag/v1.5.6)**

Each installer includes this user guide as a PDF and the third-party notices. `SHA256SUMS.txt` on the release lists the checksum of every installer.

## Documentation

- [AMO Pointing User Guide](docs/user-guide/AMO-Pointing-User-Guide.md) ([PDF](docs/user-guide/AMO-Pointing-User-Guide.pdf))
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
