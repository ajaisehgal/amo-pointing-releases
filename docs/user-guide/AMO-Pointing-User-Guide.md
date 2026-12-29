# AMO Pointing 1.5.10 User Guide

AMO Pointing builds a pointing model for your telescope. It slews the mount around the sky, takes a short exposure at each point, plate-solves the image, and records where the mount thought it was against where it really was. It then fits a pointing model to those samples, shows how good the fit is, and can write the coefficients to the mount controller, with a backup and a confirmation before anything is sent.

It runs on macOS (Apple silicon and Intel), on Linux including StellarMate (x86_64 and aarch64), and on Windows. Mounts, cameras, and domes are reached through INDI on macOS and Linux, and through ASCOM Alpaca on every platform.

![The Pointing Model tab with a 69-point equatorial session fitted](images/pointing-model.png)

## Contents

- [Safety Notice — Use at Your Own Risk](#safety-notice--use-at-your-own-risk)
- [Before You Start](#before-you-start)
- [Downloads](#downloads)
- [Installing on macOS](#installing-on-macos)
- [Installing on Linux and StellarMate](#installing-on-linux-and-stellarmate)
- [Installing on Windows](#installing-on-windows)
- [Upgrading and Uninstalling](#upgrading-and-uninstalling)
- [Quick Start: Your First Model](#quick-start-your-first-model)
- [The Main Window](#the-main-window)
- [Mount_Camera Setup](#mount_camera-setup)
- [Plate Solvers](#plate-solvers)
- [Capture Points](#capture-points)
- [Pointing Model](#pointing-model)
- [Polar Alignment](#polar-alignment)
- [Export And Write](#export-and-write)
- [Observatory Camera](#observatory-camera)
- [Command Line: amop-cli](#command-line-amop-cli)
- [Pointing Files and Settings](#pointing-files-and-settings)
- [Troubleshooting and FAQ](#troubleshooting-and-faq)
- [License and Third-Party Software](#license-and-third-party-software)

# Safety Notice — Use at Your Own Risk

AMO Pointing actively commands your telescope mount, camera, and dome. It slews the mount, can park and stop it, takes exposures, and can open, close, and rotate a dome.

**Use at your own risk.** You are solely responsible for monitoring the mount, cables, pier or tripod clearance, dome or roof state, and physical safety limits at all times, and for ensuring hardware limits and emergency stops are properly configured and accessible.

The software is provided "as is", without warranty of any kind. The author is not liable for equipment damage, cable snags, pier collisions, or personal injury.

# Before You Start

## What You Need

- A mount, a camera on the telescope, and optionally a dome, each with an INDI driver (macOS and Linux) or an ASCOM or Alpaca driver (any platform). AMO Pointing writes the finished model straight to an Astrometric Instruments ATCS Controller (ATCS); for any other mount it exports the coefficients to a file for the mount's own software (see [ATCS Versus Other Mounts](#atcs-versus-other-mounts)).
- A plate solver. AMO Pointing installs **ASTAP** and its star database for you from **Setup → Plate Solvers…**. **Astrometry.net** (`solve-field`) is also supported on macOS and Linux.
- The telescope's focal length and the camera's pixel size and sensor size, so the solver knows the field of view. AMO Pointing can read the last two from the camera.
- The site's latitude, longitude, and elevation.

## System Requirements

| Platform | Requirement |
| --- | --- |
| macOS | macOS 12 Monterey or later. Apple silicon (arm64) or Intel (x86_64). |
| Linux | Ubuntu 24.04 or later, Raspberry Pi OS Trixie 64-bit, Arch Linux and StellarMate OS, or any other 64-bit x86_64 or aarch64 Linux with glibc 2.39 or later and an X11 or Wayland desktop. Live View uses the LGPL FFmpeg shipped with Qt. |
| Windows | Windows 10 or 11, 64-bit. The ASCOM Platform for ASCOM drivers. |
| Screen | 1280 × 800 or larger. The window works best at 1600 × 1000 or more. |
| Disk | About 300 MB for the program. ASTAP and its D50 database take about 1 GB more; D80 about 1.5 GB. |

## Network Ports

AMO Pointing is a network client. It opens no listening ports of its own. Allow these outbound connections through any firewall between AMO Pointing and the observatory computer:

| Port | Protocol | Used For |
| --- | --- | --- |
| 7624 | TCP | The standard INDI port. A Flatpak or libindi 2.2 or later that includes `indi_atcs_telescope` serves the mount here, with the camera and dome. |
| 7625 | TCP | Optional. Any free TCP port, such as 7625, for a second `indiserver` when this computer's libindi does not include `indi_atcs_telescope` and you run that driver yourself. See [The ATCS INDI Driver on Its Own](#the-atcs-indi-driver-on-its-own). |
| 11111 | TCP | ASCOM Alpaca (HTTP), the default port of ASCOM Remote and most Alpaca servers. |
| 32227 | UDP | Alpaca discovery (broadcast). Only used by **Discover**. |
| 443 | TCP | IERS Bulletin A for UT1-UTC, Ring Camera, the plate-solver downloads, and HTTPS web cameras. |
| 554 / 322 | TCP | RTSP and RTSPS Live View from a web camera. |

# Downloads

Version 1.5.10 is on the [latest AMO Pointing release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest). The `.pkg`, `.deb`, `.run`, and `setup.exe` files are the installers. The `.zip` is the portable Windows build. [SHA256SUMS.txt](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/SHA256SUMS.txt) lists the checksum of each file.

| Computer | File |
| --- | --- |
| Mac with Apple silicon (M1 and later) | [AMO-Pointing-1.5.10-macos-arm64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-arm64.pkg) |
| Mac with an Intel processor | [AMO-Pointing-1.5.10-macos-x86_64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-x86_64.pkg) |
| Ubuntu, Debian, and Raspberry Pi OS (x86_64) | [amo-pointing_1.5.10_amd64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_amd64.deb) |
| Ubuntu, Debian, and Raspberry Pi OS (ARM64) | [amo-pointing_1.5.10_arm64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_arm64.deb) |
| StellarMate OS, Arch, and other non-Debian Linux (x86_64) | [amo-pointing-1.5.10-linux-x86_64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-x86_64.run) |
| StellarMate OS, Arch, and other non-Debian Linux (ARM64) | [amo-pointing-1.5.10-linux-aarch64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-aarch64.run) |
| Windows 10 or 11, 64-bit | [AMO-Pointing-1.5.10-windows-x86_64-setup.exe](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-windows-x86_64-setup.exe) or the portable [amo-pointing-1.5.10-windows-x86_64.zip](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-windows-x86_64.zip) |

On a Mac, **Apple menu → About This Mac** shows **Chip: Apple M…** for Apple silicon or **Processor: Intel** for Intel. On Linux, `uname -m` prints `x86_64` or `aarch64`. `arm64` is the same as `aarch64`. Ubuntu, Debian, and Raspberry Pi OS use the `.deb` and `sudo apt install`. StellarMate OS, Arch, and other non-Debian Linux use the `.run` file, which checks the processor before it installs. The `.run` file is also the installer for a custom directory. See [Installing on Linux and StellarMate](#installing-on-linux-and-stellarmate).

Every installer contains this guide as `AMO-Pointing-User-Guide.pdf` and the license notices as `THIRD_PARTY_NOTICES.md`.

# Installing on macOS

## Run the Installer

1. Double-click [AMO-Pointing-1.5.10-macos-arm64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-arm64.pkg) (or [AMO-Pointing-1.5.10-macos-x86_64.pkg](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-macos-x86_64.pkg) on an Intel Mac).
2. Follow the installer. It asks for an administrator password because it installs into `/Applications`. The package is signed with a Developer ID and notarized by Apple, so macOS opens it.
3. Open **AMO Pointing** from Launchpad or the Applications folder.

The installer puts these files on the Mac:

| Location | Contents |
| --- | --- |
| `/Applications/AMOPointing.app` | The program, with its own Qt, FFmpeg (for Live View), INDI client, and libnova libraries inside the app. This guide is in `Contents/Resources/docs/`. |
| `/usr/local/bin/amop-cli` | A small launcher for the command-line program inside the app. |
| `/Library/Documentation/AMO Pointing/` | This guide (PDF and Markdown with its images) and `THIRD_PARTY_NOTICES.md`. |

Nothing else needs to be installed. You do not need Homebrew, Qt, or INDI on the Mac to run AMO Pointing. The installed app is notarized with the package, so Launchpad and Finder open it.

To confirm the install, open Terminal and run:

```sh
amop-cli version
/Applications/AMOPointing.app/Contents/MacOS/amop --check-live-view
```

The first prints `AMO Pointing 1.5.10`. The second prints `Live View: Ready (...)`.

## First-Time Setup on macOS

A Mac usually talks to the observatory computer over the network: a StellarMate or other Linux box running the INDI servers, or a Windows computer running ASCOM Remote.

**Reaching a StellarMate on the same network.** Use its local name, for example `stellarmate.local`. On **Mount_Camera Setup** choose **Backend: INDI**. Port `7624` is the standard INDI port for the mount, camera, and dome. Use another port for the mount only when `indi_atcs_telescope` is running in its own server, as in [The ATCS INDI Driver on Its Own](#the-atcs-indi-driver-on-its-own).

**Reaching a StellarMate from away with Tailscale.** Install Tailscale on the Mac and on the StellarMate and sign both into the same tailnet. Use the StellarMate's MagicDNS name, for example `stellarmate.your-tailnet.ts.net`, or its Tailscale address, as the host. The ports are the same as on the local network. INDI over Tailscale works like a local connection, a little slower for image downloads.

**Plate solvers.** Open **Setup → Plate Solvers…**. The dialog reads the optics from a connected camera (**Read From INDI**), or you can type them. Click **Install ASTAP And D50** (the button names the database your field needs) and, if you want Astrometry.net, **Install Solve-Field**. Both install from this dialog. Homebrew is not part of the normal setup. If **Install Solve-Field** does not finish, the optional fallback is `brew install astrometry-net`, then **Detect** and **Download Index Files**. See [Plate Solvers](#plate-solvers).

**Observatory Camera.** Pick **Ring Camera** or **Web Camera** under **Observatory Camera** on Mount_Camera Setup, then set it up on the Observatory Camera tab. See [Observatory Camera](#observatory-camera).

**ASCOM Alpaca from a Mac.** If the mount computer runs Windows, choose **Backend: ASCOM Alpaca** and enter that computer's name or address and port `11111`, or click **Discover**. See [ASCOM Alpaca on macOS and Linux](#ascom-alpaca-on-macos-and-linux).

# Installing on Linux and StellarMate

## Choose the Right File

`uname -m` prints the processor type. `x86_64` is Intel or AMD, including StellarMate X. `aarch64` and `arm64` are the same ARM64 processor, including a Raspberry Pi and a Pi-based StellarMate.

Ubuntu, Debian, and Raspberry Pi OS install the `.deb` package with `apt`. StellarMate OS, Arch, and other non-Debian Linux install the `.run` file. StellarMate OS is Arch-based and uses `pacman`. Its root filesystem is read-only and its updates are atomic, so the `.deb` is not the installer there. The `.run` file is also what you use for a directory other than `/opt/amo-pointing`. It checks `uname -m` before it extracts or writes anything. A file for the other processor stops with an error that names the file to download, and the existing installation is left as it is.

AMO Pointing runs on Ubuntu 24.04 or later, Raspberry Pi OS Trixie 64-bit, Arch Linux and StellarMate OS, and any other 64-bit Linux with glibc 2.39 or later. The bundle carries its own Qt 6.12.1, the LGPL FFmpeg libraries from that Qt build, the INDI client library, libnova, and the support libraries they need, so it does not depend on the INDI or Qt version installed on the system. It uses the system's glibc, fontconfig, and OpenSSL. Live View uses the LGPL FFmpeg libraries shipped in the bundle. An X11 or Wayland desktop is required.

## Install the .deb Package

Use this on Ubuntu, Debian, and Raspberry Pi OS. Download the package on the computer where AMO Pointing will run. In a browser, open the [latest release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest):

- [amo-pointing_1.5.10_amd64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_amd64.deb) for x86_64
- [amo-pointing_1.5.10_arm64.deb](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing_1.5.10_arm64.deb) for ARM64, including Raspberry Pi OS

Open a terminal in the folder that contains the file and run:

```sh
sudo apt install ./amo-pointing_1.5.10_amd64.deb
```

On ARM64, including Raspberry Pi OS, run `sudo apt install ./amo-pointing_1.5.10_arm64.deb`.

The package installs the program under `/opt/amo-pointing`, puts `amop` and `amop-cli` on the command path as `/usr/bin/amop` and `/usr/bin/amop-cli`, and adds **AMO Pointing** to the desktop menu. This guide is in `/opt/amo-pointing/share/doc/amo-pointing/`.

```sh
amop-cli version
```

That prints `AMO Pointing 1.5.10`.

## Install with the .run File

Use the `.run` file on StellarMate OS, Arch, and any other Linux that is not Debian-based, and when you want a directory other than `/opt/amo-pointing`. On StellarMate the installer does not use `sudo`. When `/run/media/stellarmate/Data` is writable, it installs onto `/run/media/stellarmate/Data/opt/amo-pointing`, which survives StellarMate updates, and adds **AMO Pointing** to the desktop menu.

Download the file from the [latest release](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest):

- [amo-pointing-1.5.10-linux-x86_64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-x86_64.run) for x86_64, including StellarMate X
- [amo-pointing-1.5.10-linux-aarch64.run](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-linux-aarch64.run) for ARM64, including a Pi-based StellarMate

Run it as your normal user:

```sh
sh ~/Downloads/amo-pointing-1.5.10-linux-x86_64.run
```

On ARM64, including a Pi-based StellarMate, run `sh ~/Downloads/amo-pointing-1.5.10-linux-aarch64.run`.

Before it extracts or writes any file, the installer compares `uname -m` with the processor it was built for. `x86_64` matches an x86_64 file. `aarch64` and `arm64` match an aarch64 file. A different processor stops, and the message names the file for this machine:

```text
Error: this installer is for aarch64, but this machine is x86_64. Use amo-pointing-1.5.10-linux-x86_64.run instead.
```

Nothing already installed is changed.

A headless install is optional. Copy the same `.run` file with `scp`, open a shell with `ssh`, and run the `sh` command above. AMO Pointing itself does not use SSH.

The `.run` file accepts these options:

| Option | Effect |
| --- | --- |
| `--help` | Print the options and exit. The architecture check still runs first. |
| `--prefix DIR` | Install into `DIR` (an absolute path). |
| `--extract-only [DIR]` | Unpack the `amo-pointing/` folder into `DIR` (default: the current folder) without installing. |

Without `--prefix`, the installer chooses the first of these that applies:

1. `/run/media/stellarmate/Data/opt/amo-pointing`, the StellarMate Data disk, when it exists and is writable.
2. `/opt/amo-pointing` when run as root.
3. `~/.local/opt/amo-pointing` otherwise.

The installer then:

- Links `amop` and `amop-cli` into `~/.local/bin` (or `/usr/local/bin` for a root install).
- Adds **AMO Pointing** to the desktop menu with its icon. The menu entry uses the full path of the program, so it works even when `~/.local/bin` is not on the desktop's `PATH`.
- Links this guide and `THIRD_PARTY_NOTICES.md` into `~/.local/share/doc/amo-pointing/`.
- Prints the installed version.

Add `~/.local/bin` to your `PATH` if you want to type `amop-cli` in a terminal. A `.deb` install already provides `/usr/bin/amop-cli`.

## First-Time Setup on Linux

**INDI on the same computer.** On a StellarMate, start your equipment profile in the StellarMate app or in KStars/Ekos as usual. The INDI server listens on port **7624**. Camera, dome, and any mount driver already in that server use this port. In AMO Pointing choose **Backend: INDI**, host `localhost`, port `7624`, and click **Connect** in the **Mount INDI**, **Dome INDI**, and **Camera INDI** boxes.

**The ATCS driver is not in StellarMate's Flatpak yet.** The Astrometric Instruments ATCS INDI driver (`indi_atcs_telescope`) is new. StellarMate's Flatpak does not include it, and neither does an older `libindi`. StellarMate users, and anyone else on a libindi that does not ship the driver, set it up on its own with [The ATCS INDI Driver on Its Own](#the-atcs-indi-driver-on-its-own), just below, until it ships in StellarMate's Flatpak. That section runs `indi_atcs_telescope` in its own `indiserver` on a free port such as 7625 and leaves the camera and dome on 7624. In **Mount INDI**, enter that port. Leave **Same Server As Mount** unchecked in the Camera and Dome boxes so they stay on port 7624. When a future Flatpak or libindi already includes `indi_atcs_telescope`, skip that section and use port 7624 for the mount as well.

**Remote INDI.** From a laptop, use the StellarMate's name (`stellarmate.local`) or its Tailscale name. The INDI server must accept network connections, which StellarMate's does by default. The port is still 7624 unless the ATCS driver is on the separate server above.

**Plate solvers.** Open **Setup → Plate Solvers…**. Click **Install ASTAP And D50** (the button names the database your field needs). That downloads ASTAP and the database into your home folder; no root access is needed. StellarMate already includes `solve-field`: click **Detect**, then **Download Index Files** for the index files your field needs. On another distribution, install its `astrometry.net` package first, then **Detect** and **Download Index Files**. Wait until the button reads **Installed**.

**Camera and dome.** Connect the camera and dome boxes to the server where their drivers run. Set the cooler target in the Camera box before a run.

## The ATCS INDI Driver on Its Own

Port **7624** is the standard INDI port. StellarMate's Flatpak does not include `indi_atcs_telescope` yet, so the steps below are what a StellarMate, or an older libindi, uses until that driver ships there. A later Flatpak or libindi that already includes the driver can run it on 7624 with the rest of the equipment profile: **Mount INDI** host `localhost` (or the computer's name), port `7624`, device **Astrometric ATCS**.

Build and run the driver yourself only when this computer's libindi or Flatpak does not include `indi_atcs_telescope`, or when you want that driver beside an `indiserver` that is already using 7624. Any free TCP port works. The steps below use **7625** as that second port. They do not replace the server on 7624.

On Debian or Ubuntu, install the build tools and the INDI development package, then build [indilib/indi](https://github.com/indilib/indi) and install it under `/usr/local` so the packaged server on 7624 is left in place:

```sh
sudo apt-get install -y git cmake ninja-build build-essential \
    libindi-dev libnova-dev libcfitsio-dev zlib1g-dev libgsl-dev libusb-1.0-0-dev libev-dev
git clone --depth 1 https://github.com/indilib/indi.git
cd indi
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build build --target indi_atcs_telescope
sudo cmake --install build
```

`indi_atcs_telescope` is then `/usr/local/bin/indi_atcs_telescope`. The same install provides `/usr/local/bin/indiserver`, built with that driver. Start only the mount:

```sh
/usr/local/bin/indiserver -p 7625 /usr/local/bin/indi_atcs_telescope
```

To run the camera, dome, focuser, and weather drivers in that same server, add each installed driver executable on the same command. Simulators that ship with INDI show the shape of the command; replace them with the drivers you actually use:

```sh
/usr/local/bin/indiserver -p 7625 \
    /usr/local/bin/indi_atcs_telescope \
    indi_simulator_ccd indi_simulator_dome indi_simulator_focus indi_simulator_weather
```

If those other devices stay on the server at 7624, do not add them here. Point only **Mount INDI** at port 7625.

A user service keeps the server up after you log out. Create `~/.config/systemd/user/indi-atcs.service`:

```ini
[Unit]
Description=INDI server for indi_atcs_telescope
After=network-online.target

[Service]
ExecStart=/usr/local/bin/indiserver -p 7625 /usr/local/bin/indi_atcs_telescope
Restart=on-failure

[Install]
WantedBy=default.target
```

Enable it for your user, including when you are not logged in:

```sh
systemctl --user daemon-reload
systemctl --user enable --now indi-atcs.service
loginctl enable-linger "$USER"
```

Check that the driver answered. `indi_getprop` prints one `name=value` line per element and exits 0 when it sees the device:

```sh
indi_getprop -h 127.0.0.1 -p 7625 "Astrometric ATCS.*"
```

In AMO Pointing, on **Mount_Camera Setup**, choose **Backend: INDI**. In **Mount INDI** set Host to `localhost` (or the computer's name from another machine) and Port to `7625`, click **Connect**, and choose **Astrometric ATCS**. Leave **Same Server As Mount** unchecked on the camera and dome when those drivers are still on port 7624, and set their port to 7624. Check **Same Server As Mount** only when those drivers were started on this same `indiserver`.

# Installing on Windows

## Run the Installer

1. Double-click [AMO-Pointing-1.5.10-windows-x86_64-setup.exe](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/AMO-Pointing-1.5.10-windows-x86_64-setup.exe). The portable build is [amo-pointing-1.5.10-windows-x86_64.zip](https://github.com/ajaisehgal/amo-pointing-releases/releases/download/v1.5.10/amo-pointing-1.5.10-windows-x86_64.zip).
2. The installer is not code-signed, so Microsoft Defender SmartScreen may say **Windows protected your PC**. Click **More info**, check that the app is `AMO-Pointing-1.5.10-windows-x86_64-setup.exe`, and click **Run anyway**.
3. Choose **Install for me only** (no administrator rights, installs under `%LOCALAPPDATA%\Programs\AMO Pointing`) or **Install for all users** (installs under `C:\Program Files\AMO Pointing`).
4. Optional tasks: **Create a Desktop Icon**, and **Add the install folder to the user PATH for amop-cli**.
5. Start **AMO Pointing** from the Start menu. **User Guide (PDF)** is in the same Start menu folder.

The `.zip` holds the same files for a portable install: unpack it anywhere and run `amop.exe`.

## ASCOM and Alpaca on Windows

On Windows, AMO Pointing talks to mounts, cameras, and domes through **ASCOM Alpaca**, the network form of ASCOM. Classic ASCOM drivers, such as the Astrometric Maestro telescope driver, the DomePro dome driver, and ASCOM camera drivers, are reached through **ASCOM Remote**, which publishes them as Alpaca devices.

1. Install the **ASCOM Platform** (version 7 recommended) and the ASCOM drivers for your mount, camera, and dome.
2. Install **ASCOM Remote** from the ASCOM Initiative and open **ASCOM Remote Server**.
3. In its **Setup**, add the devices: **Telescope 0** = your mount driver (for example Astrometric Maestro), **Camera 0** = your camera driver, **Dome 0** = your dome driver (for example DomePro). Leave the port at **11111**. Click **Connect** in each driver setup that asks for it.
4. Click **Start** in ASCOM Remote Server.
5. In AMO Pointing, on **Mount_Camera Setup**, the backend is **ASCOM Alpaca**. The host is `127.0.0.1` and the port `11111`. Click **Discover** to search the network, or keep the defaults, then click **Connect** in the **Mount ASCOM Alpaca** box.
6. The **Mount**, **Camera**, and **Dome** lists fill with the devices the server publishes. Pick each one and click **Connect** in its box.

![Mount_Camera Setup on Windows, with an Astrometric Maestro mount, a ZWO camera, and a DomePro dome through ASCOM Remote](images/mount-camera-windows.png)

A device that speaks Alpaca natively needs no ASCOM Remote. Enter its address and port, or click **Discover**.

**Writing the pointing model on Windows.** For an ATCS mount, AMO Pointing reads and writes the coefficients through the Astrometric Maestro driver's CommandString action; see [ATCS Over ASCOM Alpaca](#atcs-over-ascom-alpaca). ASCOM has no standard way to write a pointing model, so for any other mount AMO Pointing exports the coefficients to a file that you enter in the mount's own software; see [Other Mounts](#other-mounts).

**Reaching ASCOM Remote from another computer.** In ASCOM Remote Server's setup, set the IP address to listen on all interfaces (or the computer's network address), and allow ASCOM Remote through Windows Defender Firewall on TCP 11111 (and UDP 32227 for discovery). A Mac or Linux computer can then use **Backend: ASCOM Alpaca** with this computer's address.

## Plate Solvers on Windows

Open **Setup → Plate Solvers…**, fill in the optics or click **Read From Alpaca** once the camera is connected, and click **Install ASTAP And D50** (or the database your field needs). ASTAP and the D50 or W08 database are installed into `%LOCALAPPDATA%\astap`; no administrator rights are needed. The D80 database is distributed as an installer: the dialog downloads and launches it, and says *Launched D80 Installer — Click Detect After It Finishes.* Finish that installer, then click **Detect**. An ASTAP you installed yourself under Program Files is also found with **Detect**.

ASTAP is the recommended solver on Windows. Astrometry.net's `solve-field` is not packaged for Windows; if you have one, point **Solve-Field** at it with **Browse**.

## Observatory Camera on Windows

The Observatory Camera tab works the same as on the other platforms, with the Live View player included in the installer. See [Observatory Camera](#observatory-camera).

# Upgrading and Uninstalling

## Upgrading

Your settings, pointing files, solver downloads, and controller backups are kept outside the program folder, so an upgrade keeps them.

- **macOS:** run the new `.pkg`. It replaces `/Applications/AMOPointing.app` and the `amop-cli` launcher.
- **Linux:** On Ubuntu, Debian, and Raspberry Pi OS, install the new `.deb` with the same `sudo apt install ./…` command. It replaces `/opt/amo-pointing`. On StellarMate OS, Arch, and other non-Debian Linux, or when the first install used the `.run` file, run the new `.run` the same way as before (the same `--prefix`, or none). The program is replaced in the same folder and the menu entry is refreshed.
- **Windows:** run the new `setup.exe`. It installs over the old version.

## Uninstalling

**macOS:** drag `AMOPointing.app` from Applications to the Trash, then remove the launcher and the documentation folder:

```sh
sudo rm -f /usr/local/bin/amop-cli
sudo rm -rf "/Library/Documentation/AMO Pointing"
```

**Linux:** for a `.deb` install, run `sudo apt remove amo-pointing`. For a `.run` install, run the `uninstall.sh` in the install folder, for example:

```sh
/run/media/stellarmate/Data/opt/amo-pointing/uninstall.sh   # StellarMate
~/.local/opt/amo-pointing/uninstall.sh                      # other systems
```

It removes the program folder, the `amop` and `amop-cli` links, the menu entry, the icon, and the documentation links. It does not touch your settings or pointing files.

**Windows:** use **Settings → Apps → Installed apps → AMO Pointing → Uninstall**. Settings and pointing files are kept.

To remove your settings and data as well, delete the folders listed under [Pointing Files and Settings](#pointing-files-and-settings).

# Quick Start: Your First Model

1. **Connect the equipment.** On **Mount_Camera Setup**, choose the backend, enter the host and port for the mount, camera, and dome, and click **Connect** in each box. Check the site's latitude, longitude, elevation, and the mount geometry. For an Astrometric ATCS mount, **Sync UT1-UTC On Connect** is on and writes today's IERS value when the mount connects, over INDI or over ASCOM Alpaca. A mount that cannot take the offset is left unchanged. See [UT1-UTC](#ut1-utc).
2. **Set up a plate solver.** **Setup → Plate Solvers…**: fill in the optics, install ASTAP and the suggested database, and wait for **Installed**.
3. **Cool the camera.** Set the cooler target in the Camera box and click **Set**. Wait for the temperature to settle.
4. **Clear the controller's old model, if you plan to replace it.** A new model is measured against the mount as it behaves now, including any correction the controller already applies. Write zeros or disable the controller's pointing correction before the run whose model you intend to keep.
5. **Capture points.** On **Pointing Model**, click **New**. AMO Pointing creates a pointing file named after the mount and the date in `Documents/amo-pointing/` and switches to **Capture Points**. Choose the number of points (40 to 70 is typical), the altitude range (25° to 80° is a good start), and the solver. Leave **Sync Once Before Run** checked and click **Start**.
6. **Fit.** When the run finishes, go back to **Pointing Model**, where the points have been added to the session. Click **Fit**, then **All Helpful Terms**. Check that **LOOCV** is close to **RMS** and that no fitted terms share a colored group badge.
7. **Write.** Click **Export And Write**. For an ATCS mount, choose the **ATCS** profile and click **Preview**, read the old and new values, then click **Write These Coefficients** and confirm. For any other mount, choose **Generic** and click **Export**, then enter the coefficients in the mount's own software. See [ATCS Versus Other Mounts](#atcs-versus-other-mounts).

# The Main Window

The window has five tabs:

| Tab | What It Does |
| --- | --- |
| **Pointing Model** | Open a pointing file, choose terms, fit, and read the residuals and charts. Opens **Export And Write**. |
| **Capture Points** | Run the sky grid: slew, expose, solve, and record. Shows the live sky, the last image, and the capture log. |
| **Polar Alignment** | Shows how far, and which way, to move the polar axis, from the fitted MA and ME terms. |
| **Mount_Camera Setup** | Choose the backend and connect the mount, camera, and dome. Site, geometry, and UT1-UTC for an ATCS mount. Chooses the Observatory Camera. |
| **Observatory Camera** | Watch the inside of the observatory with a Ring camera or a web camera. |

The menus are:

- **Setup → Plate Solvers…** opens the solver and optics dialog.
- **Setup → Text Color…** changes the text color of the whole window: **Default (Soft White)**, **Night Red**, **Amber**, **Green**, or **Custom…**. Night Red and Amber help keep your night vision at the telescope.
- **Help → About AMO Pointing…** shows the version, the license, and the third-party notices. On macOS it is also in the **AMO Pointing** application menu.

The bar at the bottom of the window always shows the mount's connection and tracking state, the camera's connection, and the cooler.

# Mount_Camera Setup

![Mount_Camera Setup with the mount on one INDI server and the camera and dome on another](images/mount-camera.png)

## Backend

| Backend | Use It For |
| --- | --- |
| **Simulator** | Rehearsing without hardware. A simulated mount, camera, and solver produce a realistic session. |
| **INDI** | INDI servers, local or remote (macOS and Linux). |
| **ASCOM Alpaca** | Alpaca devices and ASCOM drivers published by ASCOM Remote. On Windows this is the only hardware backend. |

The choice and every host, port, device, and site setting are remembered for the next start.

## Mount, Dome, and Camera Boxes

Each box has its own **Host** and **Port**, **Connect**, **Disconnect**, and **Refresh**, a **Status** line, and a device list. In the figure the camera and dome use the standard INDI port `7624`, and the mount is on a second server at `7625` only because that example runs the ATCS driver on its own. When the driver is on the usual server, the mount uses `7624` as well. Check **Same Server As Mount** in the Camera or Dome box when that device is on the mount's server; its host and port then follow the mount's.

- **Mount:** the colored pills show the connection and **Tracking**, **Slewing**, or **Parked**. **Park** (or **Unpark** while parked) and **Stop** control the mount. **Pointing** shows the mount's RA, Dec, altitude, and azimuth.
- **Dome (optional):** five lights on one line show **Connected**, **Idle** or **Slewing**, **Parked** or **Unparked**, the shutter (**Open**, **Closed**, **Opening**, **Closing**, or **Error**), and **Slaved** or **Unslaved**. Hold the pointer over a light to see what it shows. **Open Shutter**, **Close Shutter**, **Park** / **Unpark**, **Enable Slaving** / **Disable Slaving**, and **Stop** control the dome. Parking turns slaving off first, and **Enable Slaving** stays disabled while the dome is parked. During a capture run, AMO Pointing waits after each slew until the dome has stopped moving.
- **Camera:** the pills show the connection and the cooler (**Cooler On**, power, and temperature). **Target** and **Set** set the cooler temperature; **Cooler Off** turns it off. **Exposure** and **Binning** are used for every capture.

The log at the bottom of the tab records each connection and any error in full.

## Site And Geometry

**Geometry** is **Equatorial** (an equatorial fork or any equatorial mount without pier flips), **German Eq.** (a German equatorial; each point records the pier side), or **Alt-Az**. **Latitude** is north positive, **Longitude** east positive, and **Elevation** is in metres. A connected mount that reports its location fills these in; they stay editable.

## UT1-UTC

**Sync UT1-UTC On Connect** writes today's UT1-UTC from IERS Bulletin A into an Astrometric ATCS mount. The value is seconds, from -1 to +1, rounded to 0.001 s. The checkbox and the **UT1-UTC** line, with **Refresh** and **Apply**, are in **Site And Geometry**. The checkbox is on the first time you run AMO Pointing, and the choice is saved with the other site settings. A failure here leaves the connection up.

On **INDI**, the value is the property `ATCS_UT1`, element `OFFSET` (`ATCS_UT1.OFFSET`). On **ASCOM Alpaca**, including Windows, where Alpaca is the live backend, AMO Pointing uses the same ATCL commands Astrometric Maestro accepts through ASCOM `CommandString`. `TGo1` reads the offset. `TSo1` writes it: the setter, a signed three-decimal number, and the unit, for example `TSo1-0.114sec`. The driver frames that as `!TSo1-0.114sec;` when Raw is false.

A mount that cannot take this offset is left as it is. On INDI that is a driver with no `ATCS_UT1.OFFSET`. On Alpaca that is a driver that does not implement `CommandString` (Alpaca error 1024, Not Implemented), or that answers `TGo1` with an error or with a reply that is not an ATCL offset. The line says **Mount Has No UT1-UTC**, nothing is sent, and the mount stays connected. If that mount has a UT1-UTC or DUT1 setting in its own controller or driver software, read the Bulletin A value on the **UT1-UTC** line and enter that number there yourself.

The number comes from IERS Bulletin A at [https://datacenter.iers.org/data/latestVersion/bulletinA.txt](https://datacenter.iers.org/data/latestVersion/bulletinA.txt). The International Earth Rotation and Reference Systems Service publishes that file every Thursday from the US Naval Observatory (USNO / IERS). The file has two tables. **Rapid Service** holds the measured UT1-UTC values for the week leading up to publication. **Predictions** holds 365 days of daily official IERS forecasts. AMO Pointing saves the file as `cache/bulletinA.txt` in its application-data folder. The folders are in [Where AMO Pointing Keeps Its Files](#where-amo-pointing-keeps-its-files). The check runs when the window opens.

Today's value is the row for today's date in UTC. AMO Pointing uses the **Rapid Service** row for that date when the bulletin has one, and the **Predictions** row otherwise. The number is rounded to the nearest 0.001 s, the step ATCS stores. The **UT1-UTC** line shows that number, **Rapid Service** or **Predictions**, and when the bulletin was read. Hold the pointer over the line to see the UTC date.

A saved copy younger than 7 days is used, and nothing is downloaded. A missing copy, or one that is 7 days old or older, is downloaded again from the address above. The download waits up to 15 seconds. **Refresh** downloads again even when the saved copy is still fresh. A download that succeeds replaces the saved copy.

An observatory with no internet keeps working from the last file that did download. When a download fails, times out, or is not a bulletin, AMO Pointing keeps that saved copy, including its Predictions rows, and looks up today's UTC date in it. A Rapid Service row for today is still preferred while that week is in the file. Afterward today's row comes from the Predictions table, so the offset can keep updating for as long as the saved bulletin still lists today: up to a full year of those daily forecasts, with no further internet access. The line starts with **Offline**, and the log says *Bulletin A was not downloaded. Using the cached copy.*

Two cases write nothing. The mount stays connected, and it keeps whatever UT1-UTC value the controller already holds:

- The computer has never downloaded Bulletin A. The download times out after 15 seconds. The line says **Bulletin Unavailable**, and the log says *Bulletin A is unavailable.*
- A saved bulletin is on disk, but it no longer has a row for today's UTC date. That is what a cache older than about a year becomes, once its Predictions table has run out. The line says **No UT1-UTC For Today**.

| What You See | Meaning |
| --- | --- |
| **No Bulletin Yet** | No bulletin has been read. |
| **Fetching Bulletin A** | The first download is in progress. |
| **Bulletin Unavailable** | The download failed and there is no saved copy. The log says *Bulletin A is unavailable.* |
| **No UT1-UTC For Today** | The bulletin has no row for today's UTC date. |
| `-0.114 s · Rapid Service · Fetched Just Now` | A download just finished. The number on your screen is today's value. |
| `-0.114 s · Predictions · Cached 2 Days Ago` | The saved copy is in use. The age reads **Cached Today**, **Cached 1 Day Ago**, or **Cached N Days Ago**. |
| `Offline · -0.114 s · Rapid Service · Cached 30 Days Ago` | A download was tried and the older saved copy is in use. The log says *Bulletin A was not downloaded. Using the cached copy.* |
| `Offline · -0.114 s · Predictions · Cached 40 Days Ago` | The saved copy's Rapid Service week has passed. Today's row is a Predictions forecast. |

When an ATCS mount connects and **Sync UT1-UTC On Connect** is checked, AMO Pointing writes the rounded value. On INDI that write is `ATCS_UT1.OFFSET`. On ASCOM Alpaca it is `TSo1`. The same write runs when you pick another such INDI device on a server that is already connected, when an Alpaca mount connects, and again when a new bulletin changes the rounded value while that mount is connected. If today's value is not known yet and the bulletin is still downloading, the write waits for it.

On connect, a value the controller already holds is left as it is. Both numbers are rounded to 0.001 s first, and a difference smaller than 0.0005 s is not written. **Apply** sends the value on the line anyway: it sends when the checkbox is off, and it sends when the controller already has that value. A successful write adds **Sent** on the line and logs *UT1-UTC Sent.*

The write is skipped, and the mount stays connected, in these cases:

- The checkbox is off. **Apply** still sends the value on the line.
- The mount is not connected. **Apply** says **Connect The Mount**.
- The INDI driver has no `ATCS_UT1.OFFSET`, or the Alpaca mount does not implement `CommandString` or does not answer `TGo1` with an ATCL offset. The line says **Mount Has No UT1-UTC**, and the mount is unchanged. If the mount keeps UT1-UTC or DUT1 in its own software, copy the number from the line into that setting.
- There is no value for today. **Apply** says **No Bulletin Yet** or **No UT1-UTC For Today**.
- The rounded value is outside -1 to +1 s. The line says **Out Of Range**.
- The controller rejects the write. The line says **Not Written**, and the log shows the driver's message.

## Observatory Camera Selector

**Observatory Camera**, under **Backend**, chooses what the Observatory Camera tab shows: **Ring Camera** or **Web Camera**. The tab changes as soon as you choose.

## ASCOM Alpaca on macOS and Linux

With **Backend: ASCOM Alpaca**, Mount_Camera Setup uses the same boxes as Windows: **Mount ASCOM Alpaca**, **Dome ASCOM Alpaca**, and **Camera ASCOM Alpaca**. Each box has **Host**, **Port**, **Connect**, **Disconnect**, **Refresh**, a **Status** line, and a device list. **Discover** in the mount box searches the local network for Alpaca servers. **Same Server As Mount** in the Camera and Dome boxes keeps those devices on the mount's host and port; clear it to give a device its own host and port. The Windows setup steps are in [ASCOM and Alpaca on Windows](#ascom-and-alpaca-on-windows).

**Backend: INDI** switches back to **Mount INDI**, **Dome INDI**, and **Camera INDI**, including **Same Server As Mount** and a separate camera or dome host. Hosts, ports, and devices for INDI and for Alpaca are stored separately, so switching away and back restores each set. There is no extra **ASCOM Alpaca** box beside those three.

## When the Connection Drops

If an INDI server stops, crashes, or drops off the network, every box on that server shows **Disconnected**, its status reads **Disconnected: Server Lost**, and the log names the server, for example *Mount Disconnected: the connection to the INDI server at stellarmate.local:7624 was lost. Press Connect When The Server Is Back.* A server that closes its connection is noticed within about a second. One that is switched off or unplugged is noticed within about 30 seconds. Click **Connect** once the server is running again.

If the server keeps running but the driver goes away, the box shows **Device Disconnected** until the device returns.

An Alpaca device that is disconnected elsewhere shows **Disconnected** at the next status poll.

# Plate Solvers

**Setup → Plate Solvers…** sets up the optics and the two supported solvers. ASTAP, its star database, and Solve-Field with its index files are installed by the buttons in that dialog. The Capture Points tab only chooses which solver a run uses.

![Plate Solvers with the optics filled in and both solvers installed](images/plate-solver.png)

## Optics And Field Of View

Enter the telescope's **Focal Length** (mm), the camera's **Pixel Size** (µm), the **Sensor Width** and **Sensor Height** (pixels), and **Binning**. Or connect the camera and click **Read From INDI** (**Read From Alpaca** on Windows). The line under the fields shows the image scale and field of view; the figure's 1624 mm focal length and 3.76 µm pixels give 0.48 arcsec per pixel and a 0.55° × 0.37° field.

The dialog then recommends the solver files for that field:

- **ASTAP database:** D80 below 0.6°, D50 from 0.6° to 10°, W08 above 10° (field height).
- **Astrometry.net index files:** the 4100 or 5200 series index numbers that cover the field. The **Indexes** line lists them and how many are already downloaded.

## ASTAP

**Install ASTAP And D50** (the button names the database your field needs, for example **Install ASTAP And D80**) downloads the ASTAP command-line solver and the database, unpacks them, and checks them. It needs no administrator rights:

| Platform | Install Folder |
| --- | --- |
| macOS | `~/Library/Application Support/Observatory/amo-pointing/solvers/astap` |
| Linux | `~/.local/share/Observatory/amo-pointing/solvers/astap` |
| Windows | `%LOCALAPPDATA%\astap` (the D80 database is an installer the dialog launches; click **Detect** when it finishes) |

**Download Database** fetches a different database later. **ASTAP Database** chooses which one the solver uses. **Detect** finds an ASTAP you installed yourself, and **Browse** sets the program or database folder by hand. ASTAP shows **Installed** when the program and a matching database are both present.

## Astrometry.net (Solve-Field)

- **macOS:** Open **Setup → Plate Solvers…** and click **Install Solve-Field**. The dialog installs Solve-Field and downloads the index files for your field into your user folder. Homebrew is not required for this. Once the program is present the button reads **Download Index Files** and only fetches indexes. **Detect** finds a Solve-Field that is already on the Mac, and **Browse…** points at one you choose. If the in-app install does not finish, an optional fallback is `brew install astrometry-net`, then click **Detect** and **Download Index Files**.
- **Linux and StellarMate:** AMO Pointing does not install system packages. StellarMate already includes `solve-field`; on another distribution install its `astrometry.net` package. **Detect** finds the program, and **Download Index Files** fetches the recommended index files into AMO Pointing's solver folder.
- **Windows:** use ASTAP. The Solve-Field box is not shown.

Solve-Field shows **Installed** when the program exists and the index folder holds at least one `index-*.fits` file. A missing index for your image scale is the most common reason a solve fails.

**Cancel** stops a download. Click the install button again to retry an interrupted download.

# Capture Points

![Capture Points during a 69-point run: the live sky, the last image, and the capture log](images/capture-points.png)

## Run Settings

| Control | Meaning |
| --- | --- |
| **Points** | How many sky positions the grid has. 40 to 70 gives a good model; more points are never wasted. |
| **Min Altitude**, **Max Altitude** | The altitude window. Stay above 20° to 25° to avoid refraction and obstructions, and below about 80° to 85° on an alt-az mount. |
| **Settle** | Seconds to wait after each slew (and after the dome stops) before exposing. |
| **Plate Solver** | **ASTAP** on every platform. On Windows that is the only plate solver in the list. macOS and Linux also offer **Solve-Field** (Astrometry.net). **Simulator** is listed with the Simulator backend. |
| **Sync Once Before Run** | Slews, exposes, solves, and syncs the mount once before the first point. That sample is not recorded. Leave it on. |
| **Park On Completion** | Parks the mount when the grid finishes. A pause, an abort, or a failed run never parks. |

**Start** begins the run, **Pause** and **Resume** hold and continue it, **Skip** moves on from the current point, and **Abort** ends it. **Solver Ready** under the buttons confirms the selected solver and its files were found.

## Watching a Run

The **Live Sky** chart has north at the top and east on the left, like a sky chart held overhead. Open circles are **Planned** points, gold is **Active**, green is **Solved**, orange is **Failed**, and the cyan cross is where the mount is pointing now. **RMS** above the chart is the running residual of the points solved so far.

The image under the chart is the last exposure, with its length, binning, and solve state, and a line with the image size and the minimum, median, and maximum pixel values. **Expose** takes a single test frame without moving the grid on.

The capture log lists every slew, exposure, download, and solve with its time. A long solver message stays readable there.

When a dome is connected, each point waits for the dome to finish rotating and for the shutter to stop moving, then settles and exposes. If the dome has not finished within 120 seconds the run stops.

Start a run with **New** on the Pointing Model tab: it creates a pointing file named after the mount and the date in `Documents/amo-pointing/` and brings you here. Each solved point is added to that session and written to the file as it arrives, so a run that stops early keeps every point taken.

## Tips for a Good Grid

- Cover as much of the sky as the mount and the dome allow. Index, collimation, polar, and flexure terms can only be told apart when the points span a wide range of hour angle and declination.
- A narrow declination band makes declination terms indistinguishable (they share a colored group badge after the fit).
- On a German equatorial mount, take points on both sides of the pier if you want the pier-side terms.
- Cool the camera before the run and keep the exposure short: 2 to 5 seconds is usually enough to solve.

# Pointing Model

The **Pointing Model** tab is where a session is fitted and judged.

## Sessions

The bar at the top shows the open pointing file (`.apdat`). **New** creates an empty session file for a capture run and switches to Capture Points. **Open**, **Save**, **Save As**, and **Close** manage files. **Close** removes that pointing model. When it was the last one open, Fitted Terms, the fit summary, the RMS and LOOCV readout, the residual and sky plots, and the polar-alignment report are cleared, so Export And Write has no leftover fit to preview or write. **Simulate** creates a realistic simulated session so you can practise without a mount.

The point table lists every sample: time, hour angle, declination, azimuth, altitude, pier side, the two residual components (xi and eta, arcsec), and the state (**Used**, **Masked**, or **Clipped**). Click the **Use** check mark to mask a point by hand. **Use All** and **Mask All** change every row. Masked and clipped points stay in the file; they are only left out of the fit.

## Terms

**Terms** lists the terms that apply to the session's mount geometry. Check the ones to fit. **Select All** checks every listed term.

Equatorial and German equatorial terms (arcseconds):

| Term | Meaning |
| --- | --- |
| IH | Hour-angle index |
| ID | Declination index |
| CH | Optical-axis collimation in hour angle |
| NP | Polar / declination axis non-perpendicularity |
| DNP | Non-perpendicularity without a pier reversal |
| MA | Polar-axis misalignment about the meridian (east–west) |
| ME | Polar-axis misalignment in elevation |
| TF | Tube flexure toward the horizon |
| TX | Tube flexure, tangent form |
| FO | Fork flexure |
| DAF | Declination-axis flexure |
| IHP, IDP | Hour-angle and declination index that reverse with pier side (German equatorial) |
| HCES, HCEC | First-order sine and cosine of hour angle |
| PHH, PDD | Periodic hour-angle and declination error |
| REF | Scale on standard refraction (no unit) |

Alt-az terms:

| Term | Meaning |
| --- | --- |
| IA | Azimuth index |
| IE | Elevation index |
| CA | Collimation in azimuth |
| NPAE | Azimuth / elevation axis non-perpendicularity |
| AN | Azimuth axis tilt toward north |
| AW | Azimuth axis tilt toward west |
| TF | Tube flexure |
| REF | Scale on standard refraction |

Hold the pointer over a term to see its description and the ATCS coefficient it maps to, with the sign and scale, for example `IX (+IH)`, `IY (-ID)`, or `SX (-PHH × 2π)`. Hour-angle harmonics map to `X1`/`X2` and declination harmonics to `Y1`/`Y2`. A term ATCS does not take says `(not exported to ATCS)`. The same note is on each Fitted Terms row.

**Harmonic terms** are sine and cosine pairs of orders 1 to 20: `XH1S`, `XH1C` … in hour angle, `YD1S`, `YD1C` … in declination, and `AZ` and `EL` pairs for alt-az. The list shows orders 1 and 2; higher orders appear when a fit or **All Helpful Terms** uses them.

## Fitting

| Button | What It Does |
| --- | --- |
| **Fit** | Fits the checked terms. |
| **All Helpful Terms** | Searches every term for this mount and keeps each one that genuinely improves the model, then fits. |
| **Drop Unhelpful Terms** | Removes, one at a time, terms whose removal does not make the model worse, then fits. |
| **Export And Write** | Opens the export dialog for this fit. |

**Fit Results** summarizes the fit: the mount, the site, the points used and rejected, and the condition of the solution.

The **Fitted Terms** table shows each term's **Value** and **Sigma** (standard error) in arcseconds, **Ratio** (value ÷ sigma), **RMS Delta** (how much the RMS grows without that term), and **Usefulness** (**Helpful** or **Not Helpful**). A term whose ratio is small and which is **Not Helpful** is usually noise.

**Colored group badges.** Terms whose effects on the sky are nearly identical for these points (correlation 0.85 or more) share a colored badge, **G1**, **G2**, and so on. The data cannot tell them apart. Fit only one term from each group, or collect points that separate them, before writing the model.

## RMS and LOOCV

The line above the fitted terms gives two numbers:

- **RMS** is the root-mean-square sky residual of the fitted points, in arcseconds.
- **LOOCV** is the leave-one-out residual: each point is predicted from a fit without it. LOOCV is the honest measure of how well the model will point at a new target. Adding a term always lowers RMS; if it raises LOOCV, the term is fitting noise.

Points far from the model (more than 3 sigma) are clipped automatically and shown in orange on the charts.

## Residual Charts

**Plot** chooses the chart: **Vs HA**, **Vs Dec**, **Vs Az**, **Vs Alt**, or **Sky Map**. The second menu shows **Before And After Fit**, **Before Fit**, or **After Fit**.

![Residuals versus hour angle, before and after the fit](images/residuals-vs-ha.png)

Open marks are residuals before the fit and filled marks after, in blue for hour angle and gold for declination. Crosses are masked points and orange rings are clipped points. After a good fit the filled marks lie close to the zero line with no slope, wave, or step left in them.

**Sky Map** draws each point's residual as an arrow on an all-sky chart, north up and east left, with rings at 30° and 60° altitude. The longest arrow's length is printed at the top right as the scale.

![Sky map, before the fit: the raw pointing errors](images/sky-map-before.png)

![Sky map, after the fit: what is left once the model is applied](images/sky-map-after.png)

**Before And After Fit** overlays both, light arrows before and green arrows after:

![Sky map with both series](images/sky-map.png)

A good model leaves only short green arrows. A patch of sky without points is a patch the model has not seen.

# Polar Alignment

**Polar Alignment** turns the fitted MA and ME terms of an equatorial model into a polar-axis adjustment.

![The polar alignment reticle and the suggested adjustment](images/polar-alignment.png)

The white mark is the true pole and the blue mark is where the mount's polar axis points. The green arrow is the adjustment. The rings are at 30 arcsec and 1, 1.5, and 2 arcmin. The report under the reticle gives MA and ME with their standard errors and a sentence such as **Move polar axis West by … and Down by …**.

After adjusting the mount, capture a new set of points: the old model no longer describes the mount.

This tab needs an equatorial or German equatorial fit that includes MA and ME.

# Export And Write

**Export And Write** (on the Pointing Model tab) turns the fitted model into the coefficients your mount controller uses. Depending on the mount, AMO Pointing either sends them to the controller itself or writes them to a file that you load with the mount's own software. Nothing is sent until you confirm.

![Export And Write after a Preview against an ATCS controller](images/export-write.png)

## ATCS Versus Other Mounts

How the coefficients reach the mount depends on the controller, not on the computer AMO Pointing runs on.

- **ATCS, with the ATCS profile.** AMO Pointing talks to the controller directly. It reads the coefficients the controller is using now, saves them as a backup, writes the new ones, reads them back to check them, and can put the backup back. It converts the fitted term names to ATCS coefficient names with the signs and scales ATCS expects. This works over INDI (a StellarMate or other Linux computer, or a Mac reaching one) and over ASCOM Alpaca (Windows with the Astrometric Maestro driver).
- **Every other mount, with the Generic profile.** ASCOM and Alpaca (`ITelescopeV3`) have no standard way to read or write a pointing model, and neither does INDI. AMO Pointing still drives any ASCOM, Alpaca, or INDI mount for the capture run (slewing, imaging, and plate solving) and fits the model the same way. **Export** then writes the fitted coefficients to a file with their sign convention, and you enter or load them in the mount's own controller software. When an INDI driver publishes a pointing-coefficient property, AMO Pointing can write to it directly instead (see [Other Mounts](#other-mounts)).

| | ATCS over INDI | ATCS over ASCOM Alpaca | Other mount over INDI | Other mount over ASCOM Alpaca |
| --- | --- | --- | --- | --- |
| Profile | **ATCS** | **ATCS** | **Generic**, or a loaded mount profile | **Generic** |
| Capture, plate solve, and fit | Yes | Yes | Yes | Yes |
| Preview of the new coefficients | Yes, against the controller's values | Yes, against the controller's values | Yes, when the driver has a coefficient property; otherwise offline | Yes, offline: the coefficients and limits, without reading the mount |
| Read the current values and back them up | Yes | Yes | Yes, when the driver has a coefficient property | No |
| Write, read-back check, and revert | Yes | Yes | Yes, when the driver has a coefficient property | No |
| How the values are sent | `ATCS_POINTING_TERMS` property of the ATCS INDI driver | ATCS commands through the driver's CommandString | `POINTING_COEFFICIENTS`, or the property in the mount profile | — |
| Export to a file | ATCS pointing file | ATCS pointing file | Term list (text; CSV from `amop-cli`) | Term list (text; CSV from `amop-cli`) |

## The Dialog

| Field | Meaning |
| --- | --- |
| **Profile** | **ATCS** for an ATCS controller; **Generic** for any other mount (the fitted term names and values). **Load Profile…** loads a custom mount profile, which maps each term onto another controller's INDI property. The command line still uses `atcs` and `generic`. |
| **Use The Open Session** | Export the fit on the Pointing Model tab. Uncheck it to choose another `.apdat` in **Data**. |
| **Connection**, **Latitude**, **Mount** | The controller and site this export is for. The connection is the mount connected on Mount_Camera Setup. |
| **Export File** | Where **Export** writes the coefficient file. |

## Preview, Write, and Revert

1. **Preview** reads the controller's current coefficients, saves them as a backup, and lists each change as `NAME old -> new`, followed by the backup file's path. Nothing is sent. Without a connected mount, Preview still lists the new coefficients and checks them against the limits (an *Offline Preview*).
2. **Write These Coefficients** becomes available only after a Preview with the mount connected has passed every check. While it is disabled, its tooltip says why, for example *Preview The Change With A Connected Mount First*, or *Cannot Write: SY is outside +/-900 arcsec; nothing was written*. Click it, read the confirmation, and click **Yes** to send.
3. After the send, AMO Pointing reads the coefficients back and compares them with what was sent.
4. **Revert To Latest Backup** loads the most recent backup into the preview; click **Write These Coefficients** to send it back to the controller. It stays disabled until a backup file exists for the connected mount, and turns on as soon as a Preview or a write creates one.

**Export** writes the coefficients to the export file without connecting.

## Safety Checks

- A write is refused while the mount is slewing. Wait for it to stop, then Preview again.
- Every value is checked against the controller's limits before anything is sent. If one is out of range, nothing is written.
- The current coefficients are always backed up before a write. Backups are kept in the `controller-backups` folder (see [Pointing Files and Settings](#pointing-files-and-settings)).
- Every write, refusal, and revert is recorded in `writes.log` in the same folder.
- With the **ATCS** profile, each value is rounded to the step the ATCS controller stores before it is sent: 0.1 arcsec for the 13 coefficients and the harmonic magnitudes, 0.1 degree for harmonic phases, and 0.01 for harmonic frequencies. Preview shows the rounded values. The read-back accepts a difference of up to one step (0.11, or 0.011 for a frequency); anything larger, or a value the controller rejected, is reported as a read-back mismatch and the backup is kept. The **Generic** profile compares to within 0.05 arcsec.

## How Terms Map To ATCS

The **ATCS** profile converts the fitted terms to ATCS coefficients for a northern equatorial mount as follows. The same mapping is used over INDI and over ASCOM Alpaca, and for the ATCS pointing file that **Export** writes. Hold the pointer over a term on the Pointing Model tab to see its mapping.

| Fitted Term | ATCS Coefficient | Conversion | Set / Read Command |
| --- | --- | --- | --- |
| IH | IX | +IH | `PSix` / `PGix` |
| ID | IY | −ID | `PSiy` / `PGiy` |
| NP | YX | +NP | `PSyx` / `PGyx` |
| CH | OY | +CH | `PSoy` / `PGoy` |
| DNP | YXD | −DNP | `PSyd` / `PGyd` |
| ME | SA | −ME | `PSsa` / `PGsa` |
| MA | SH | +MA | `PSsh` / `PGsh` |
| FO | FF | −FO | `PSff` / `PGff` |
| TF | FS | +TF | `PSfs` / `PGfs` |
| TX | FT | +TX | `PSft` / `PGft` |
| PHH | SX | −PHH × 2π | `PSsx` / `PGsx` |
| PDD | SY | −PDD × 2π | `PSsy` / `PGsy` |
| — | FL | Not fitted; left at the controller's value | `PSfl` / `PGfl` |

IX and IY are limited to ±1800 arcsec; the other coefficients to ±900 arcsec. Coefficients for terms you did not fit keep the controller's current value.

ATCS has four harmonic channels, X1 and X2 for hour angle and Y1 and Y2 for declination. Each has a magnitude in arcsec, a frequency (the harmonic order, 1 to 20), and a phase in degrees. The fitted hour-angle harmonics fill X1 and X2, and the declination harmonics fill Y1 and Y2.

| Channel | Magnitude | Frequency | Phase |
| --- | --- | --- | --- |
| X1 | `PX1m` / `Px1m` | `PX1f` / `Px1f` | `PX1p` / `Px1p` |
| X2 | `PX2m` / `Px2m` | `PX2f` / `Px2f` | `PX2p` / `Px2p` |
| Y1 | `PY1m` / `Py1m` | `PY1f` / `Py1f` | `PY1p` / `Py1p` |
| Y2 | `PY2m` / `Py2m` | `PY2f` / `Py2f` | `PY2p` / `Py2p` |

Frequency is an unsigned value with two decimals, from 1.00 to 20.00. Magnitude is unsigned with one decimal, zero or positive, at most 900 arcsec at frequency 1 and 200 arcsec otherwise. Phase is signed with three decimals, from −180 to +180. A model with more than two harmonic orders on one axis cannot be written in full; the export lists the orders it left out. The controller also has U1 and V1 (`PU1m` / `Pu1m` and `PV1m` / `Pv1m`, with frequency and phase the same way). A read collects them. An equatorial fit does not fill them, and azimuth and elevation harmonics are left out.

## ATCS Over INDI

On macOS and Linux, and on a StellarMate, choose **Backend: INDI** and connect the ATCS mount driver on port 7624, or on the port of its own server when you [run that driver yourself](#the-atcs-indi-driver-on-its-own). With the **ATCS** profile, AMO Pointing reads the driver's `ATCS_POINTING_TERMS` number property for the Preview and the backup. When the driver publishes `ATCS_POINTING_TERMS` as writable, the new values are sent directly to it and read back from it, which works over any network connection, including a Mac or laptop reaching a StellarMate. With a driver whose `ATCS_POINTING_TERMS` is read-only, AMO Pointing instead writes an ATCS pointing file and asks the driver to load it (`ATCS_POINTING_FILE` and `ATCS_POINTING_FILE_ACTION`), so AMO Pointing must run on the same computer as the INDI server in that case.

## ATCS Over ASCOM Alpaca

On Windows, the ATCS controller is reached through the Astrometric Maestro ASCOM driver, published as an Alpaca telescope by ASCOM Remote (see [ASCOM and Alpaca on Windows](#ascom-and-alpaca-on-windows)). A Mac or Linux computer can reach the same driver with **Backend: ASCOM Alpaca**.

Preview, Write, and Revert send ATCS commands through the driver's CommandString action with Raw set to false; the driver adds the controller's framing to each command and checks its reply.

- **Preview** reads each coefficient with its read command (`PGix` … `PGfl`, and `Px1f`, `Px1m`, `Px1p` through `Pv1p` for the harmonic channels) and saves the backup.
- **Write** sends each value with its set command, for example `PSix+17.100` to set IX to 17.1 arcsec, then sends `PSdeYes` to switch dynamic correction on, and reads every value back.
- **Revert** sends the backup's values the same way.

The backup, limits, rounding, and read-back checks are the same as over INDI.

## Other Mounts

Use the **Generic** profile for any mount that is not driven by ATCS.

**Exporting the coefficients.** Click **Export**. The file lists each fitted term with its value and uncertainty in arcseconds, and starts with the sign convention:

```text
Fitted values are mount-minus-solved residuals, in arcseconds: the error. A correction that removes the residual has the opposite sign.
name value_arcsec sigma_arcsec sense
IH 25.000000 0.000000 error
ID -15.000000 0.000000 error
```

Each value is the pointing *error* the term describes, not the correction. If your mount software asks for corrections, enter each value with the opposite sign. The term names are the standard ones described in [Terms](#terms); check how your mount software names and scales each term before you enter it. For the same list as CSV, use the command line:

```sh
amop-cli export tonight.apdat --format csv --output tonight-coefficients.csv
```

**Preview with a mount that is not ATCS.** Click **Preview**. Over ASCOM Alpaca with the **Generic** profile, the mount can stay connected: Alpaca has no standard way to read or write a pointing model, so AMO Pointing shows an *Offline Preview* that lists the coefficients and checks them against the limits, without contacting the mount. **Write These Coefficients** stays disabled, and its tooltip says to use **Export**. Over INDI, Preview reads the driver's coefficient property as described below. If an **ATCS** Preview cannot read the controller, the fitted coefficients stay on screen, followed by why the live comparison and the direct write are not available.

**Writing over INDI.** With the **Generic** profile on INDI, AMO Pointing reads and writes the mount driver's `POINTING_COEFFICIENTS` number property, one element per fitted term name, with the same backup, read-back, and revert as for ATCS. If the driver does not publish that property, Preview reports *the device has no POINTING_COEFFICIENTS property*; use **Export** instead. For a driver that names its property or elements differently, click **Export Profile Template…** to save a mount profile CSV. Each row maps a fitted term (`fitted_term`) onto the element the driver uses (`mount_term`) in an INDI number property, with a `factor` for sign and scale and a `limit_arcsec`. Edit it for your controller, then load it with **Load Profile…**.

# Observatory Camera

The **Observatory Camera** tab shows a camera inside the observatory, so you can watch the telescope and the dome slit while the mount and dome move. Choose **Ring Camera** or **Web Camera** with **Observatory Camera** on Mount_Camera Setup. No text is drawn over the picture; times, states, and messages are in the status line and the log under it.

## Ring Camera

![Ring Camera showing a snapshot of the observatory](images/observatory-camera-ring.png)

AMO Pointing talks to Ring directly; nothing else needs to run.

**Ring Account.** Click **Ring Account**. **How To Get Token** shows the same steps as below. Open the [Ring Developer Portal](https://developer.amazon.com/docs/ring) (`developer.amazon.com/docs/ring`).

1. Create a Ring app. Its credentials page shows the **Client ID**, **Client Secret**, and **HMAC Signature Key**. The HMAC key is how Ring signs webhooks. Live View and snapshots do not need it, so that field can stay empty.
2. Link your Ring account to that app once, with the account-linking flow the portal describes. The token exchange at the end returns a **Refresh Token**.
3. In the Ring app, share the observatory camera with your app.
4. Paste the values into **Ring Account** and click **Connect / Load Cameras**. The **Camera** list fills with your cameras and the account bar folds away, showing **Connected · 1 Camera**.

The fields are masked, stored in `ring-camera.json` in AMO Pointing's settings folder (readable only by your user on macOS and Linux), and never shown in the log. Ring issues a new Refresh Token on every refresh, and AMO Pointing saves it. A Refresh Token that goes unused for about 30 days expires, and the account has to be linked again.

**Snapshot** shows Ring's latest picture from the camera. Ring keeps pictures from motion events and live sessions, so the status line shows when the picture was taken, for example *Captured 22:14:05 (12 s ago)*. If the picture is old, start Live View for a few seconds and click **Snapshot** again.

## Web Camera

![Web Camera with a snapshot URL and an RTSP Live View URL](images/observatory-camera-web.png)

A Web Camera is any IP camera, or a bridge, reachable by address:

- **Snapshot URL:** an `http://` or `https://` address that returns a single JPEG or PNG picture.
- **Live View URL:** an `rtsp://` or `rtsps://` stream, an `.m3u8` HLS stream, or an `http://` MJPEG stream.
- **Username** and **Password** (optional) are saved in `web-camera.json`, readable only by your user on macOS and Linux. The log, the status line, and errors never show the password.

Type the real name and password only in **Username** and **Password**. In the URLs, use a placeholder when the camera reads those values from the address. `{user}` becomes the username. `{password}` becomes the password. `{pwd}` and `{pass}` mean the same thing as `{password}`, and the capital letters do not matter. AMO Pointing fills them in when it requests the picture, percent-encoded for the part of the address they sit in. The saved URL keeps the placeholder. It does not keep the filled-in password.

**The camera reads the name and password from the URL.** Put the placeholders in the Snapshot or Live View URL. An older Foscam MJPEG camera is this kind. Its Live View URL is:

```
http://CAMERA_IP/videostream.cgi?user={user}&pwd={password}
```

**The camera uses HTTP authentication.** Leave the URL free of placeholders. **Username** and **Password** are sent as HTTP Basic, and as Digest when the camera asks. An Axis camera is this kind. A typical Live View URL is:

```
http://CAMERA_IP/axis-cgi/mjpg/video.cgi
```

A URL that already contains a placeholder is not also sent with an HTTP Authorization header unless the camera challenges for one.

**RTSP.** With no user written into the address, Live View puts **Username** and **Password** there for you:

```
rtsp://CAMERA:554/stream1
```

The same stream with placeholders, which the saved settings keep as written:

```
rtsp://{user}:{password}@CAMERA:554/stream1
```

Your camera's manual lists its own paths. A snapshot and a stream are often both published, for example `http://observatory-cam.local/snapshot.jpg` and `rtsp://observatory-cam.local:554/stream1`.

## Snapshots, Live View, and Auto-Reconnect

These controls are the same for both camera types:

| Control | Meaning |
| --- | --- |
| **Snapshot** | Fetch one picture now. |
| **Auto-Refresh** | Repeat the snapshot every few seconds (5 to 60 s for Ring, 2 to 60 s for a web camera). |
| **Start Live View** / **Stop Live View** | Play or stop the live video. |
| **Auto-Reconnect** | Reconnect at once if the stream drops, and replace the session with a fresh one after the interval in the spin box (30 to 3600 s, 540 s by default). Ring ends live sessions after about ten minutes, so 540 s reconnects just ahead of that. A change to the interval takes effect at once. The status line counts down to the next reconnect, and the log says why each one happened. |
| **Max Live View** | Stop Live View after this many minutes (0 = never). |
| **Stop When Leaving Tab** | Stop Live View and Auto-Refresh when you switch to another tab, and resume Auto-Refresh when you come back. On by default, so a camera is never streamed all night by accident. |

The pill beside the status line reads **Connecting**, **Live**, **Snapshot**, **Error**, or **Disconnected** (Ring) / **Idle** (web camera).

# Command Line: amop-cli

`amop-cli` does the same work as the window from a terminal or a script. It is on the `PATH` after installation on macOS and Linux; on Windows it is `amop-cli.exe` in the install folder (choose **Add the install folder to the user PATH** in the installer to type it anywhere).

| Command | What It Does |
| --- | --- |
| `amop-cli version` | Prints the version. |
| `amop-cli paths` | Prints the settings and data folders (`--json` for JSON). |
| `amop-cli terms` | Lists every term and the mounts it applies to. |
| `amop-cli simulate` | Writes a simulated pointing file. |
| `amop-cli fit FILE` | Fits a pointing file and prints the report. |
| `amop-cli import-atcs FILE.csv` | Converts an ATCS driver CSV into a pointing file. |
| `amop-cli live` | Runs a capture grid. |
| `amop-cli export FILE` | Writes the coefficients as text, CSV, or an ATCS pointing file. |
| `amop-cli write FILE` | Previews, and with `--yes` writes, the coefficients to the controller. |
| `amop-cli revert` | Previews, and with `--yes` sends, the latest backup. |

Exit codes: 0 success, 1 usage error, 2 unreadable file or failed connection, 3 failed fit or write.

## Examples

Capture 69 points. Port 7624 is the standard INDI port. This example uses 7625 only because the mount driver is on its own server; use 7624 for the mount as well when it shares the camera's server:

```sh
amop-cli live --latitude 49.5 --longitude -119.2 --backend indi \
    --mount-host stellarmate.local --mount-port 7625 \
    --camera-host stellarmate.local --camera-port 7624 \
    --mount "Astrometric ATCS" --ccd "ZWO ASI2600MC Pro" \
    --geometry fork --points 69 --min-alt 25 --max-alt 80 \
    --settle 8 --exposure 4 --solver astap \
    --sync-before-run --park-on-stop --output tonight.apdat
```

While it runs, type `pause`, `resume`, `skip`, `abort`, or `park` and press Return.

Fit, with 3-sigma clipping and the unhelpful terms removed:

```sh
amop-cli fit tonight.apdat --terms IH,ID,CH,NP,MA,ME,TF --drop-unhelpful
```

Preview the ATCS write, then send it:

```sh
amop-cli write tonight.apdat --profile atcs \
    --host stellarmate.local --port 7624 --device "Astrometric ATCS"
amop-cli write tonight.apdat --profile atcs \
    --host stellarmate.local --port 7624 --device "Astrometric ATCS" --yes
```

The same write over ASCOM Alpaca (on Windows, or to a Windows computer):

```sh
amop-cli write tonight.apdat --profile atcs --backend alpaca \
    --alpaca-host 127.0.0.1 --alpaca-port 11111 --alpaca-telescope 0 --yes
```

Send the latest backup back to the controller:

```sh
amop-cli revert --profile atcs \
    --host stellarmate.local --port 7624 --device "Astrometric ATCS" --yes
```

## Common Options

| Option | Commands | Meaning |
| --- | --- | --- |
| `--latitude`, `--longitude`, `--elevation` | simulate, live, import-atcs | Site, degrees (north and east positive) and metres. |
| `--mount fork\|german\|altaz` | simulate, import-atcs | Mount geometry. `--geometry` for `live`. |
| `--host`, `--port` | live, write, revert | INDI server (default `localhost:7624`). |
| `--mount-host`, `--mount-port`, `--camera-host`, `--camera-port` | live | Separate servers for the mount and the camera. |
| `--backend indi\|alpaca` | live, write, revert | Connection type. `live` also accepts `simulator`. |
| `--alpaca-host`, `--alpaca-port`, `--alpaca-telescope`, `--alpaca-camera` | live, write, revert | Alpaca server and device numbers (default `127.0.0.1:11111`, device 0). |
| `--points`, `--min-alt`, `--max-alt`, `--settle`, `--exposure` | live | Grid and exposure. |
| `--solver astap\|solve-field\|simulator` | live | Plate solver. |
| `--terms A,B,C`, `--fix NAME=value`, `--disable NAME` | fit, export, write | Term selection. |
| `--clip K`, `--no-clip` | fit, export, write | Sigma clipping (default 3). |
| `--profile atcs\|generic`, `--device NAME` | write, revert | Controller profile and INDI device. |
| `--yes` | write, revert | Actually send. Without it nothing is sent. |
| `--output FILE`, `--json` | most | Output file; machine-readable output. |

`amop-cli help` and `amop-cli <command> --help` list every option.

# Pointing Files and Settings

## Pointing Files

A pointing file (`.apdat`) is plain text: the line `APDAT 1`, a header of `key: value` lines (site, mount type, epoch, refraction), a line containing `---`, and one CSV row per point. New files are saved in `Documents/amo-pointing/` in your home folder.

## Where AMO Pointing Keeps Its Files

| What | macOS | Linux | Windows |
| --- | --- | --- | --- |
| Settings | `~/Library/Preferences/com.observatory.amo-pointing.plist` (managed by macOS; do not edit it while the app runs) | `~/.config/Observatory/amo-pointing.conf` | Registry: `HKEY_CURRENT_USER\Software\Observatory\amo-pointing` |
| Camera settings (`ring-camera.json`, `web-camera.json`) | `~/Library/Preferences/Observatory/amo-pointing/` | `~/.config/Observatory/amo-pointing/` | `%LOCALAPPDATA%\Observatory\amo-pointing\` |
| Solver downloads | `~/Library/Application Support/Observatory/amo-pointing/solvers/` | `~/.local/share/Observatory/amo-pointing/solvers/` | `%APPDATA%\Observatory\amo-pointing\solvers\` and `%LOCALAPPDATA%\astap\` |
| Controller backups and `writes.log` | `~/Library/Application Support/Observatory/amo-pointing/controller-backups/` | `~/.local/share/Observatory/amo-pointing/controller-backups/` | `%APPDATA%\Observatory\amo-pointing\controller-backups\` |
| IERS Bulletin A (`cache/bulletinA.txt`) | `~/Library/Application Support/Observatory/amo-pointing/cache/` | `~/.local/share/Observatory/amo-pointing/cache/` | `%APPDATA%\Observatory\amo-pointing\cache\` |
| Pointing files | `~/Documents/amo-pointing/` | `~/Documents/amo-pointing/` | `Documents\amo-pointing\` |

`amop-cli paths` prints the settings and data folders on your computer.

# Troubleshooting and FAQ

## Installation

**macOS says the package or the app cannot be opened.** Download the `.pkg` again from the [release page](https://github.com/ajaisehgal/amo-pointing-releases/releases/latest) and open that file. The release package is signed with a Developer ID and notarized by Apple. See [Installing on macOS](#installing-on-macos).

**Windows says "Windows protected your PC".** Click **More info**, then **Run anyway**.

**The Linux `.run` file names a different download.** It was built for the other processor. Download the file the message names. `uname -m` prints `x86_64`, or `aarch64` / `arm64` on a Raspberry Pi. The check runs before any file is written, so an existing installation is unchanged.

**`Exec format error` on Linux.** A binary from the other processor was started directly. Use the `.deb` or `.run` that matches `uname -m`.

**The program is not in the Linux menu, or the menu entry does nothing.** Run the installer again; it rewrites the menu entry with the full path. Log out and in if the menu still has not refreshed.

**`amop-cli: command not found`.** A `.deb` install provides `/usr/bin/amop-cli`. After a `.run` install, add `~/.local/bin` to `PATH`, or run the full path the installer printed. On Windows, run the installer again with **Add the install folder to the user PATH**, or use the full path.

## Connecting

**Connect fails with "could not connect to the INDI server".** Check that the INDI server is running (start the equipment profile on the StellarMate), that the host and port are right, and that no firewall blocks TCP 7624. If the ATCS driver is on its own server, allow that port too. Test from a terminal with `nc -vz stellarmate.local 7624`.

**`stellarmate.local` is not found.** Your network may not pass `.local` names. Use the StellarMate's IP address from your router, or its Tailscale name.

**The boxes show "Disconnected: Server Lost".** The INDI server stopped or the network dropped. Restart the server or reconnect the network, then click **Connect**. See [When the Connection Drops](#when-the-connection-drops).

**The UT1-UTC line says "Bulletin Unavailable" or starts with "Offline".** AMO Pointing downloads Bulletin A from `datacenter.iers.org` on port 443. **Offline** means the last saved bulletin is still in use. **Bulletin Unavailable** means that download failed and there is no saved copy. Click **Refresh** once the computer can reach the site. See [UT1-UTC](#ut1-utc).

**UT1-UTC was not written.** The automatic write runs for a connected Astrometric ATCS mount: INDI through `ATCS_UT1.OFFSET`, or ASCOM Alpaca through ATCL `TGo1` and `TSo1`. **Sync UT1-UTC On Connect** has to be checked. **Apply** sends the value on the line. A connect leaves a value that is already the same 0.001 s. **Mount Has No UT1-UTC** means this mount cannot take that offset, and the mount is unchanged. If it has a UT1-UTC or DUT1 setting of its own, type the number from the line into that setting. **Bulletin Unavailable** means this computer has no saved Bulletin A. **No UT1-UTC For Today** means the saved file no longer lists today's UTC date. The connection stays up either way, with the offset the controller already holds. See [UT1-UTC](#ut1-utc).

**A box shows "Device Disconnected".** The server is running but the driver disconnected the device. Reconnect it in the INDI control panel or the StellarMate app.

**Discover finds no Alpaca server.** Discovery uses UDP broadcasts on port 32227, which some networks and VPNs (including Tailscale) do not carry. Type the host and port instead. On Windows, allow ASCOM Remote through the firewall.

**The Windows mount connects but Preview or Write reports that the command is not supported.** The ASCOM driver must accept ATCS commands through CommandString. Use a driver that does, such as Astrometric Maestro, and make sure the mount computer runs the current driver.

**Revert To Latest Backup is disabled.** No backup exists yet for this mount. Click **Preview** with the mount connected to read the controller and save one.

## Camera and Cooling

**The cooler never reaches the target.** The camera can only cool a fixed amount below the air temperature (often 30 to 35 °C). Set a target the camera can reach at near full power, and check the camera's power supply: many coolers need 12 V connected.

**Images are blank or the download times out.** Check the camera's own INDI or ASCOM control panel. On INDI, AMO Pointing switches the camera to send images to the client before each exposure; another program that switches it back can interfere. Close other capture programs during a run.

## Plate Solving

**Solver Ready never appears.** Open **Setup → Plate Solvers…**. ASTAP needs the program and a database matching **ASTAP Database**; Solve-Field needs the program and at least one index file. Click **Detect** and wait for **Installed**.

**Every solve fails.** Check the optics first: a wrong focal length or pixel size is the most common cause. Then check focus, exposure (stars should be visible but not saturated), and that the database or index files match the field the dialog shows. ASTAP's own message (for example *No solution found*) is in the capture log.

**Some solves fail near the horizon or the pole.** Raise **Min Altitude** a little; the solver needs clear stars, and the grid needs only good points.

**The sync before the run failed and the run stopped.** This is deliberate; a bad sync would spoil every point. Fix the solve, then start again.

## Fitting and Writing

**Terms share a colored badge (G1, G2…).** The points cannot separate those terms. Fit only one from each group, or capture a wider grid (more declination range, or both pier sides for DNP and the pier terms).

**LOOCV is much larger than RMS.** Too many terms for the data. Use **Drop Unhelpful Terms**, or capture more points.

**Export says a magnitude is outside ±900 or ±200.** A harmonic term ran away, usually because the grid was too narrow. Drop the harmonic or widen the grid. Nothing was written.

**Write These Coefficients is disabled.** Hold the pointer over it to see why. Connect the mount, then click **Preview**.

**My mount is not ATCS. How do I get the model into it?** Choose the **Generic** profile and click **Export**, then enter the values in the mount's own software, reversing the sign if it asks for corrections. A direct write is possible only for an ATCS controller, or for an INDI driver with a pointing-coefficient property. See [Other Mounts](#other-mounts).

**Preview over ASCOM Alpaca fails with an ATCL or CommandString error.** With the **ATCS** profile, Preview reads ATCS coefficients, so it works only with an ATCS controller behind the Astrometric Maestro driver. For any other mount, choose the **Generic** profile: Preview then lists the coefficients offline, and **Export** writes them to a file.

**Write is refused while slewing.** Wait until the mount is tracking, then Preview and write again.

**The read-back reports a mismatch.** The controller did not store a value, or stored something more than 0.11 arcsec different. The backup is kept; click **Revert To Latest Backup** and **Write These Coefficients** to restore the old model, then check the controller.

## Observatory Camera

**Start Live View is missing or says Qt Multimedia could not be loaded.** The player and Qt's LGPL FFmpeg are included on Linux, macOS, and Windows. Run `amop --check-live-view` to check it.

**Host requires authentication.** The camera wants credentials in the URL (use `{user}` and `{password}`, or the aliases `{pwd}` and `{pass}`) or different HTTP credentials than the ones in **Username** and **Password**.

**The Ring snapshot is old.** Ring only keeps pictures from motion and live sessions. Start Live View for a few seconds, then click **Snapshot**.

**Live View stops every few minutes.** Turn on **Auto-Reconnect** and set **Max Live View** to 0 if you want it to run until you stop it.

# License and Third-Party Software

AMO Pointing is copyright © 2026 Ajai Sehgal. All rights reserved.

![About AMO Pointing](images/about.png)

AMO Pointing uses open-source libraries, including Qt 6 and the INDI client library under the GNU Lesser General Public License (LGPL) and Eigen under the Mozilla Public License 2.0. The LGPL libraries are shipped as separate shared libraries, linked dynamically, so you may replace them with your own compatible builds. The **License & Third-Party Notices** section of **Help → About AMO Pointing** shows the full notices, and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) lists every component, its license, and how to obtain its source code.

ASTAP and astrometry.net are separate programs with their own licenses. AMO Pointing downloads and runs them but does not include their code.
