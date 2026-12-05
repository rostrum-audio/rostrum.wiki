There are two ways to run Rostrum: the AppImage from the
[releases page](https://github.com/rostrum-audio/rostrum/releases), or a build from source
installed into your home folder. This page covers both, and how to update or remove Rostrum later.

## The AppImage

The current release is
[Rostrum 0.5.0](https://github.com/rostrum-audio/rostrum/releases/tag/v0.5.0). Download
[Rostrum-0.5.0-x86_64.AppImage](https://github.com/rostrum-audio/rostrum/releases/download/v0.5.0/Rostrum-0.5.0-x86_64.AppImage)
and [SHA256SUMS](https://github.com/rostrum-audio/rostrum/releases/download/v0.5.0/SHA256SUMS)
into the same folder, then:

```sh
sha256sum -c SHA256SUMS
chmod +x Rostrum-0.5.0-x86_64.AppImage
./Rostrum-0.5.0-x86_64.AppImage
# If FUSE is unavailable:
./Rostrum-0.5.0-x86_64.AppImage --appimage-extract-and-run
```

What it needs:

- **x86_64 and glibc 2.43 or newer.** Ubuntu 26.04 works. Debian 13 (glibc 2.41) and Fedora 43
  (2.42) do not; build from source there. There is no aarch64 AppImage.
- **PipeWire 1.4 or newer and WirePlumber 0.5 or newer**, a desktop session with D-Bus, X11 or
  Wayland, and FUSE to run it mounted.
- Qt, KDE Frameworks, QML modules and icons are inside the AppImage.

The AppImage was tested on a clean Ubuntu 26.04 with PipeWire 1.6.2 and WirePlumber 0.5.13. A
newer glibc is no guarantee that another distribution works. The release notes list the limits.

Keep the AppImage where you put it. It does not add itself to your app menu, but **Launch at
login** (in first-time setup, or **Settings → General → Startup**) starts that file at login, and
updates replace it in place.

## Build from source

### Requirements

| Component | Version |
| --- | --- |
| Linux with PipeWire | 1.4 or newer |
| WirePlumber | 0.5 or newer |
| Qt | 6.5 or newer: Base, Declarative, WebSockets and SVG |
| KDE Frameworks | 6.8 or newer: Kirigami, CoreAddons, DBusAddons, GlobalAccel, I18n, StatusNotifierItem, and at run time KDeclarative, KItemModels and QQC2 Desktop Style; plus Kirigami Addons |
| toml++ | 3 |
| CMake | 3.22 or newer, plus C and C++20 compilers |
| RNNoise | Optional, for noise removal. Without your distribution's rnnoise development package, CMake downloads RNNoise 0.2 while configuring and builds it in. |

PulseAudio is not used or required. Rostrum talks to PipeWire directly; the `pipewire-pulse`
package provides the PulseAudio compatibility that apps like Discord, browsers and most games use.

### Install the build dependencies

**Kubuntu and Ubuntu 26.04 or newer.** Ubuntu 24.04 has Qt 6.4 and no KDE Frameworks 6, so it
cannot build Rostrum.

```sh
sudo apt install build-essential cmake ninja-build pkg-config extra-cmake-modules \
  libpipewire-0.3-dev libtomlplusplus-dev qt6-base-dev qt6-declarative-dev qt6-websockets-dev \
  libkirigami-dev kirigami-addons-dev libkf6coreaddons-dev libkf6dbusaddons-dev \
  libkf6i18n-dev libkf6globalaccel-dev libkf6statusnotifieritem-dev \
  qml6-module-org-kde-kirigami qml6-module-org-kde-kquickcontrols qml6-module-org-kde-desktop \
  qml6-module-org-kde-kirigamiaddons-formcard qml6-module-org-kde-kitemmodels \
  qml6-module-qtquick-dialogs qml6-module-qtcore qt6-svg-plugins \
  pipewire pipewire-pulse wireplumber
```

**Fedora 43 or newer:**

```sh
sudo dnf install gcc-c++ cmake ninja-build pkgconf-pkg-config extra-cmake-modules \
  pipewire-devel tomlplusplus-devel qt6-qtbase-devel qt6-qtdeclarative-devel qt6-qtwebsockets-devel \
  kf6-kirigami-devel kf6-kcoreaddons-devel kf6-kdbusaddons-devel kf6-ki18n-devel \
  kf6-kglobalaccel-devel kf6-kstatusnotifieritem-devel \
  kf6-kirigami-addons kf6-kdeclarative kf6-qqc2-desktop-style kf6-kitemmodels qt6-qtsvg \
  pipewire pipewire-pulseaudio wireplumber
```

**Arch Linux:**

```sh
sudo pacman -S --needed base-devel cmake ninja extra-cmake-modules tomlplusplus \
  qt6-base qt6-declarative qt6-websockets qt6-svg \
  kirigami kirigami-addons kcoreaddons kdbusaddons ki18n kglobalaccel kstatusnotifieritem \
  kdeclarative qqc2-desktop-style kitemmodels \
  pipewire pipewire-pulse wireplumber
```

On another distribution, install the same components under its own package names. The project's
CI builds and starts the app on Ubuntu, Fedora and Arch with the lists above.

### Build and install

Get the source, and check out the release you want:

```sh
git clone https://github.com/rostrum-audio/rostrum.git
cd rostrum
git checkout v0.5.0
```

Build and install into `~/.local`:

```sh
cmake -S . -B build -G Ninja
cmake --build build
cmake --install build --prefix ~/.local
```

Installing into `~/.local` adds the app menu entry, the icon, and the entry Plasma uses to list
Rostrum's shortcuts in System Settings. It also puts the `rostrum` command in `~/.local/bin`, which
you can use from scripts (see [Command Line and D-Bus](Command-Line-and-D-Bus)). Nothing is
installed system-wide and you never need root to run Rostrum.

Rostrum was smoke-tested on **Kubuntu 26.04 LTS with KDE Plasma 6 on Wayland**, PipeWire 1.6.2,
WirePlumber 0.5.13, Qt 6.10 and KDE Frameworks 6.24.

## Start Rostrum

Run the AppImage, or open **Rostrum** from your app menu after a source install (or run
`~/.local/bin/rostrum`). Only one copy runs at a time: starting it again brings the running window
to the front. Running it with an option such as `--toggle-mic` controls the running copy instead;
see [Command Line and D-Bus](Command-Line-and-D-Bus).

The AppImage and a source install share the same settings, scenes and app rules. Before you start a
different build, quit the running one from the tray menu or **Settings → General → Session → Quit
Rostrum**: closing the window only hides it to the tray.

On first start, Rostrum opens first-time setup. Continue with [Getting Started](Getting-Started).

> **No audio server?** If Rostrum shows "Rostrum can't reach PipeWire", see
> [Troubleshooting](Troubleshooting#rostrum-cant-reach-pipewire).

## Update

Rostrum checks once a day whether a new version is out. You can turn this off; see
[Privacy and Crash Reports](Privacy-and-Crash-Reports#update-checks).

- **AppImage:** Rostrum downloads the new AppImage, checks it against the release's checksum and
  replaces the file in place. Automatic install is on by default; turn it off to wait for
  **Install** instead.
- **Source install:** Rostrum only tells you; it never replaces your build. To update:

  ```sh
  cd rostrum
  git fetch --tags
  git checkout v0.5.0   # the new release's tag
  cmake --build build
  cmake --install build --prefix ~/.local
  ```

Then choose **Restart Rostrum** from the tray menu or in **Settings → General → Session**. Rostrum
quits and starts the new version. Your mix keeps playing meanwhile, and a copy restarted from the
tray while its window was hidden stays in the tray.

## Uninstall

1. Quit Rostrum.
2. Delete the program:
   - **AppImage:** the AppImage file.
   - **Source install:** `~/.local/bin/rostrum`, `~/.local/bin/rostrum-probe`,
     `~/.local/lib/rostrum/` (`~/.local/lib64/rostrum/` on Fedora), `~/.local/share/applications/dev.getrostrum.Rostrum.desktop`,
     `~/.local/share/metainfo/dev.getrostrum.Rostrum.metainfo.xml`,
     `~/.local/share/dbus-1/interfaces/dev.getrostrum.Rostrum1.xml`, the
     `dev.getrostrum.Rostrum.svg` icons under `~/.local/share/icons/hicolor/`,
     `~/.local/share/doc/rostrum/` and, if it is there, `~/.local/share/licenses/rostrum/`.
3. Delete Rostrum's settings, state and rule files, listed in
   [Files and Folders](Files-and-Folders).
4. Run this to remove Rostrum's virtual devices from PipeWire:

   ```sh
   systemctl --user restart pipewire pipewire-pulse wireplumber
   ```

   If OBS is open, restart it too: OBS's audio clients do not reconnect after a PipeWire restart.

## Building for development

Developers can run Rostrum straight from the build folder with `./build/src/app/rostrum` and run
the unit tests with `ctest --test-dir build`. Build options, test instructions and code style are in
[CONTRIBUTING.md](https://github.com/rostrum-audio/rostrum/blob/main/CONTRIBUTING.md).
