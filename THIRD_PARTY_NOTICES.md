# AMO Pointing 1.5.7 — Third-Party Notices

AMO Pointing is copyright © 2026 Ajai Sehgal. All rights reserved. AMO Pointing itself is proprietary software.

The AMO Pointing installers also contain open-source components. Those components are **not** covered by the AMO Pointing license; each one is provided under its own license, listed below. Nothing in the AMO Pointing license limits your rights under those licenses.

## Summary

| Component | License | macOS | Linux | Windows |
| --- | --- | --- | --- | --- |
| Qt 6 | LGPL-3.0 | 6.8.3, bundled | 6.4.2, bundled | 6.8.3, bundled |
| FFmpeg (used by Qt Multimedia) | LGPL-2.1-or-later | Bundled (Qt's build) | Not bundled; the system's FFmpeg is used | Bundled (Qt's build) |
| INDI client library (libindiclient) | LGPL-2.1-or-later | 2.1.6, bundled | 1.9.9, bundled | Not used |
| libnova | LGPL-2.0-or-later | 0.16 (git `edbf65a`), bundled | 0.16, bundled | Not used |
| Linux support libraries | Various (see below) | — | Bundled | — |
| Eigen | MPL-2.0 | Compiled in (header-only) | Compiled in | Compiled in |
| libjpeg-turbo (in Qt's JPEG plugin) | IJG and BSD-3-Clause | Bundled | Bundled | Bundled |
| Microsoft Visual C++ Runtime | Microsoft software license | — | — | Bundled |
| ASTAP, Astrometry.net | MPL-2.0; GPL-3.0 / BSD-3-Clause | Not bundled | Not bundled | Not bundled |

## How the LGPL Libraries Are Used

Qt, FFmpeg, the INDI client library, libnova, and the Linux support libraries are **linked dynamically** and shipped as separate, unmodified shared libraries. None of them is statically linked into AMO Pointing, and AMO Pointing does not include their source code.

You may replace any of these libraries with your own build of a compatible version, as the GNU Lesser General Public License allows:

| Platform | Where the Libraries Are |
| --- | --- |
| macOS | `/Applications/AMOPointing.app/Contents/Frameworks/` (Qt frameworks, FFmpeg, `libindiclient`, `libnova`) and `Contents/PlugIns/` (Qt plugins). Re-sign the app after replacing a file: `codesign --force --deep --sign - /Applications/AMOPointing.app`. |
| Linux | `<install folder>/lib/` (shared libraries, with the original SONAMEs) and `<install folder>/lib/qt6/plugins/`. |
| Windows | The install folder (`Qt6*.dll`, `avcodec-*.dll`, `avformat-*.dll`, `avutil-*.dll`, `swresample-*.dll`, `swscale-*.dll`) and its plugin subfolders. |

To the extent the LGPL requires it, you are permitted to modify AMO Pointing for your own use and to reverse-engineer it in order to debug such modifications to the LGPL libraries.

### Source Code

The libraries are used without modification. Their complete source code is available from the upstream projects at the addresses below, at the versions listed above. If you cannot obtain it there, a copy of the corresponding source code for any LGPL library shipped with a given AMO Pointing release is available on request for at least three years after that release, at no charge beyond the cost of providing it, by opening an issue in the AMO Pointing download repository.

## Qt 6

- **License:** GNU Lesser General Public License version 3 (LGPL-3.0). <https://www.gnu.org/licenses/lgpl-3.0.html>
- **Copyright:** The Qt Company Ltd. and other contributors.
- **Modules used:** Qt Core, Qt GUI, Qt Widgets, Qt Network, Qt Multimedia, Qt Multimedia Widgets, Qt D-Bus (Linux), and the platform, image-format, TLS, and multimedia plugins.
- **Source:** <https://download.qt.io/archive/qt/> (Qt 6.8.3 and Qt 6.4.2). The Linux build uses Ubuntu 24.04's Qt 6.4.2 packages; their source is at <https://launchpad.net/ubuntu/+source/qt6-base>.
- Qt itself contains third-party code (for example HarfBuzz, FreeType, libpng, PCRE2, zlib, double-conversion, and md4c) under permissive licenses. Those notices are listed at <https://doc.qt.io/qt-6/licenses-used-in-qt.html>.

## FFmpeg

- **License:** GNU Lesser General Public License version 2.1 or later (LGPL-2.1-or-later). <https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html>
- **Copyright:** The FFmpeg developers.
- **Use:** video playback for Live View on the Observatory Camera tab, loaded by Qt Multimedia's FFmpeg plugin.
- **macOS and Windows:** the FFmpeg libraries distributed by The Qt Company with Qt 6.8.3, built in an LGPL-only configuration. Source: <https://ffmpeg.org/download.html> and <https://download.qt.io/>.
- **Linux:** FFmpeg is not included. Qt's plugin uses the FFmpeg libraries installed on the system.

## INDI Client Library

- **License:** GNU Lesser General Public License version 2.1 or later (LGPL-2.1-or-later).
- **Copyright:** Jasem Mutlaq, Elwood C. Downey, and the INDI Library contributors.
- **Use:** connecting to INDI servers (macOS and Linux). INDI drivers and `indiserver` are separate programs and are not shipped.
- **Source:** <https://github.com/indilib/indi> (tag `v2.1.6` for macOS). The Linux bundle uses Ubuntu 24.04's `libindiclient1` 1.9.9 package; source at <https://launchpad.net/ubuntu/+source/indi>.

## libnova

- **License:** GNU Lesser General Public License version 2 or later (LGPL-2.0-or-later).
- **Copyright:** Liam Girdwood, Petr Kubánek, and contributors.
- **Use:** astronomical calculations required by the INDI client library.
- **Source:** <https://sourceforge.net/projects/libnova/> (macOS: git revision `edbf65abe27ef1a2520eb9e839daaf58f15a6941`). Linux: Ubuntu 24.04's `libnova-0.16-0` package, source at <https://launchpad.net/ubuntu/+source/libnova>.

## Linux Support Libraries

The Linux bundle includes, unmodified and as separate shared libraries, the libraries from Ubuntu 24.04 that Qt and the INDI client library need and that are not part of every Linux system. They include ICU, GLib, HarfBuzz, FreeType, Graphite2, libpng, libjpeg-turbo, PCRE2, double-conversion, md4c, zlib, zstd, xz (liblzma), LZ4, bzip2, Brotli, libffi, expat, GnuTLS, Nettle, GMP, libtasn1, p11-kit, libidn2, libunistring, libpsl, nghttp2, libcurl, libssh, librtmp, Kerberos (MIT krb5), OpenLDAP, Cyrus SASL, libgcrypt, libgpg-error, PulseAudio client, libsndfile, FLAC, Ogg, Vorbis, Opus, LAME, mpg123, libproxy, Duktape, libb2, D-Bus, systemd (libsystemd), AppArmor, SELinux, libcap, util-linux (libblkid, libmount, libuuid), keyutils, e2fsprogs (libcom_err), libbsd, libmd, libasyncns, and GCC's OpenMP runtime.

These libraries are distributed under their own licenses, including the LGPL (2.1 and 3), the GPL with linking exceptions (GCC runtime), MIT, BSD, zlib, Apache-2.0, ICU, FreeType, and the Unicode license. The exact library files are listed in `<install folder>/lib/`, and `<install folder>/lib/LGPL-NOTICES.txt` summarizes the replacement rights. The license and source of each one is available from Ubuntu at <https://packages.ubuntu.com/noble/> and <https://launchpad.net/ubuntu/noble>.

fontconfig, OpenSSL, FFmpeg, glibc, and the X11 or Wayland libraries are not bundled; the system's copies are used.

## Eigen

- **License:** Mozilla Public License 2.0 (MPL-2.0). <https://mozilla.org/MPL/2.0/>
- **Use:** linear algebra in the model fit. Eigen is a header-only library compiled into AMO Pointing, unmodified.
- **Source:** <https://gitlab.com/libeigen/eigen>

## libjpeg-turbo

- **License:** IJG License and BSD-3-Clause.
- **Use:** decoding JPEG camera snapshots, through Qt's JPEG image plugin.
- **Source:** <https://libjpeg-turbo.org/>
- This software is based in part on the work of the Independent JPEG Group.

## Microsoft Visual C++ Runtime (Windows)

The Windows installer includes the Microsoft Visual C++ runtime libraries, redistributed under the Microsoft Software License Terms for Visual Studio.

## Plate Solvers (Not Included)

AMO Pointing does not include a plate solver. It can download and run these separate programs, which keep their own licenses:

- **ASTAP** by Han Kleijn, Mozilla Public License 2.0. <https://www.hnsky.org/astap.htm>, source at <https://github.com/han-k59/astap>. The D50 and D80 star databases are derived from ESA Gaia data.
- **Astrometry.net** (`solve-field`), GNU General Public License version 3 or later for the combined work, with parts under the BSD-3-Clause license. <https://astrometry.net>, source at <https://github.com/dstndstn/astrometry.net>. Index files from <https://data.astrometry.net>.

AMO Pointing starts these programs as separate processes and reads their results; it does not link to them.

## Trademarks

Qt is a trademark of The Qt Company Ltd. FFmpeg is a trademark of Fabrice Bellard. Ring is a trademark of Ring LLC. ASCOM and Alpaca are trademarks of the ASCOM Initiative. StellarMate is a trademark of Ikarus Technologies. Other names are trademarks of their respective owners. Their use here does not imply endorsement.
