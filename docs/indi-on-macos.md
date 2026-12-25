# INDI client library on macOS

Copyright (c) 2026 Ajai Sehgal. All rights reserved.

AMO Pointing talks to a running `indiserver` through the INDI client
library (`libindiclient`). That library is LGPL and is linked dynamically.
It is not copied into the source tree.

Homebrew does not ship a current INDI client library. Build the shared
library from source and point CMake at it. Do not link `libindiclient.a`.

The installers on the Releases page already include the INDI client
library. The steps below are for a source checkout of AMO Pointing. The
`tools/` scripts named here are part of that checkout and are not in this
download repository.

## Apple Silicon

This is the build that has been run on the observatory Mac. Clone the
private AMO Pointing repository with the GitHub CLI (`gh repo clone`); a
password prompt against GitHub does not authenticate.

```sh
gh repo clone ajaisehgal/AMO-Pointing
cd AMO-Pointing
brew install cmake ninja eigen catch2
brew install cfitsio libnova libusb gsl fftw libev jpeg-turbo curl zlib pkgconf
python3 -m venv "$HOME/aqt"
"$HOME/aqt/bin/pip" install "aqtinstall @ git+https://github.com/miurahr/aqtinstall.git@4c759852b1108cc801d8e24979136b895b5155d4"
"$HOME/aqt/bin/aqt" install-qt mac desktop 6.12.1 clang_64 -m qtmultimedia --outputdir "$HOME/Qt"
```

`pkgconf` is required. Without it, configuring INDI stops with
`Could NOT find PkgConfig`. Qt comes from Qt's own universal build, not
Homebrew: Homebrew's `qtmultimedia` has no FFmpeg backend on macOS, so it
cannot play Observatory Camera Live View (RTSP and RTSPS). If `qtbase` or `qtmultimedia`
from Homebrew is installed, leave it off the prefix path.

Build only the INDI client library into a prefix you control:

```sh
gh repo clone indilib/indi "$HOME/src/indi"
cmake -S "$HOME/src/indi" -B "$HOME/src/indi/build" -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local" \
  -DINDI_BUILD_DRIVERS=OFF
cmake --build "$HOME/src/indi/build"
cmake --install "$HOME/src/indi/build"
```

`INDI_BUILD_DRIVERS=OFF` leaves the driver tree out of this prefix.
Drivers run as separate processes (`indiserver` on a StellarMate, or a
local simulator). The application only needs the client library.

Configure and build AMO Pointing:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="$HOME/.local;$HOME/Qt/6.12.1/macos;$(brew --prefix eigen);$(brew --prefix catch2)"
cmake --build build
ctest --test-dir build --output-on-failure
./build/amop --check-live-view
```

An existing `build` directory configured with Homebrew Qt keeps that Qt in
its cache. Run the configure line above again with the new prefix, or delete
`build` first.

`find_library` looks for a `.dylib` whose name is `indiclient`, and
`find_path` looks for `baseclient.h`. With `$HOME/.local` on the prefix
path, that configure finds `libindiclient.dylib` and produces
`libapindi.dylib` in the build directory, beside the programs. The CLI and
the GUI load that module at run time. They do not link `libindiclient`
themselves.

The executables are in the build directory, not under `src/` and not inside
a `Release/` folder:

```sh
./build/amop-cli version
./build/amop
```

`./build/amop-cli` is the CLI. `./build/amop`
opens the session window (points, terms, fit, plots) and the live-capture
panel. On a Mac with a display, leave `QT_QPA_PLATFORM` unset.

## KStars / INDI macOS build

The KStars macOS build (Craft, or the official KStars packaging scripts)
also produces `libindiclient.dylib`. After that build, put its install
prefix on `CMAKE_PREFIX_PATH` in place of `$HOME/.local`, and keep
`$HOME/Qt/6.12.1/macos` for Qt.
Configure prints `-- Qt6 Multimedia: ON`; `./build/amop --check-live-view`
confirms Live View loads.

## Bundling into the .app

`tools/build_macos_indi.sh <prefix>` builds the INDI client library (tag
v2.1.6, client only) and its LGPL dependency as shared libraries for the
current deployment target. `tools/make_macos_app.sh` then runs the
`macdeployqt` from the Qt the binary was linked against (not another
`macdeployqt` earlier on `PATH`) for Qt, Qt's media plugin and Qt's LGPL
FFmpeg libraries, copies
`libindiclient` and its non-system dependencies into
`AMOPointing.app/Contents/Frameworks`, rewrites every install name to
`@rpath`, removes absolute rpaths, and signs the bundle. A local build is
ad hoc. When `AP_CODESIGN_IDENTITY` is a Developer ID Application identity,
the same script signs inside-out with the hardened runtime and a timestamp.
Set `AP_MACOS_LIB_DIRS` to the INDI prefix's `lib` directory so the script can
find those libraries. The script fails if any Mach-O in the bundle still
loads a library from outside the bundle or the system. Nothing is expected
in `/usr/local` or Homebrew on the observatory Mac. The same `.app` is what a
Mac uses to reach a StellarMate `indiserver` over the network (for example
over Tailscale): the server runs on the StellarMate, and the client library
runs inside the application.

The CMake install RPATH is `$ORIGIN/../lib` on the Unix layout and is the
place a staged `libindiclient.dylib` belongs before the `.app` bundle step.
