# Welcome to the Source Engine Stalea wiki! 🌱

This page walks you through building the engine on Linux, Windows, macOS, BSD, and Android. Pick your platform below and follow along.

## Table of contents
- [Linux](#linux)
  - [Ubuntu 18.04 / Debian 10](#ubuntu-1804-bionic--debian-10-buster)
  - [Arch Linux](#arch-linux-and-arch-linux-based-distros)
- [Windows](#windows)
- [macOS](#macos)
- [BSD (FreeBSD)](#bsd)
- [Common build instructions](#common-build-instructions-for-all-os)
- [Dedicated server](#dedicated-server)
- [Android (built on Linux)](#android-on-linux)

---

## Linux

### Ubuntu 18.04 (bionic) / Debian 10 (buster)

**Preparing**
1. Install `git` and clone the repository:
   ```bash
   git clone --recursive --depth 1 https://github.com/soleil-des-chats/source-engine-stalea
   ```
   - `--recursive` initializes and updates submodules on clone.
   - `--depth 1` fetches only the latest commit, keeping the clone fast and small.
2. Add the `i386` architecture to dpkg (needed for the 32-bit build):
   ```bash
   sudo dpkg --add-architecture i386
   ```
3. Install build tools:
   ```bash
   sudo apt install build-essential gcc-multilib g++-multilib pkg-config ccache
   ```

**Required dependencies** (for a 64-bit system building the 32-bit engine)
```bash
sudo apt install libsdl2-dev:i386 libfreetype6-dev:i386 libfontconfig1-dev:i386 \
  libopenal-dev:i386 libjpeg-dev:i386 libpng-dev:i386 libcurl4-gnutls-dev:i386 \
  libbz2-dev:i386 libedit-dev:i386
```
> You can substitute `libcurl4-openssl-dev` or `libcurl4-nss-dev` for `libcurl4-gnutls-dev` if you prefer.

**Optional: OPUS (voice chat support)**

If you want voice chat, pass `--enable-opus` to WAF and build Opus from source first.

> ⚠️ **Do not install the default `libopus-dev` package** — the distro build of Opus doesn't include custom-mode support, which the engine needs.

```bash
git clone --recursive --depth 1 https://github.com/xiph/opus
cd opus
sudo apt update && sudo apt install automake autoconf libtool
export CFLAGS="-m32" CPPFLAGS="-m32"   # required on 64-bit systems for the 32-bit engine build
./autogen.sh
./configure --enable-custom-modes
make -j$(nproc)
sudo make install
```

Once that's done, continue with the [common build instructions](#common-build-instructions-for-all-os).

---

### Arch Linux (and Arch-based distros)

**Required dependencies**
```bash
sudo pacman -S git python gcc gcc-multilib sdl2 freetype2 fontconfig zlib bzip2 \
  libjpeg libpng curl openal opus
```

For a 32-bit build, also install:
```bash
sudo pacman -S lib32-gcc-libs lib32-sdl2 lib32-freetype2 lib32-fontconfig lib32-zlib \
  lib32-bzip2 lib32-libjpeg lib32-libpng lib32-curl lib32-openal lib32-opus
```

Then continue with the [common build instructions](#common-build-instructions-for-all-os).

---

## Windows

1. Install **MSVC 15.9** and the **Windows SDK** via the Visual Studio Installer — or install the full Visual Studio 2017 (which includes MSVC 15.9).
2. Install [Python 3](https://python.org/downloads) and make sure it's added to your `PATH`.
3. Use **PowerShell** to run the build — for some reason, it doesn't behave well in other shells (e.g. cmd.exe).
4. Continue with the [common build instructions](#common-build-instructions-for-all-os).

---

## macOS

**Preparing**
1. Install Xcode from the App Store.
2. Install the Xcode command-line tools:
   ```bash
   xcode-select --install
   ```
3. Install [Homebrew](https://brew.sh/).

**Required dependencies**
```bash
brew install sdl2 freetype2 fontconfig pkg-config opus libpng libedit
```

Then continue with the [common build instructions](#common-build-instructions-for-all-os).

---

## BSD

### FreeBSD

**Required dependencies**
```bash
pkg install python sdl2 freetype2 fontconfig curl pkgconf openal-soft jpeg-turbo png
```

Then continue with the [common build instructions](#common-build-instructions-for-all-os).

---

## Common build instructions (for all OS)

The engine uses the **WAF** build system, which requires Python (Python 3 recommended).

1. Configure the build:
   ```bash
   ./waf configure -T BUILDMODE
   ```
   Replace `BUILDMODE` with either `release` or `debug`.

2. **Windows users:** use `.\waf.bat`, or run the script directly with `python3 waf`.

3. If you see an error like:
   ```
   /usr/bin/env: 'python': No such file or directory
   ```
   prefix your commands with `python3` instead of relying on `./waf` directly (e.g. `python3 waf configure ...`).

4. For a 64-bit build, add `-8` or `--64bits` to the configure command:
   ```bash
   ./waf configure -T release --64bits
   ```

---

## Dedicated server

Add the `-d` flag at the project configure step:
```bash
./waf configure -T release -d
```

---

## Android (on Linux)

**Preparing**
1. Download and extract **Android NDK r10e** — [download here](https://github.com/android/ndk/wiki/Unsupported-Downloads).
2. Download and extract **Clang 11**: either the [official release](https://github.com/llvm/llvm-project/releases/download/llvmorg-11.1.0/clang+llvm-11.1.0-x86_64-linux-gnu-ubuntu-16.04.tar.xz), or install it via the [LLVM APT repository](https://apt.llvm.org) if you're on an APT-based distro.
3. Set up your environment:
   ```bash
   export ANDROID_NDK_HOME="PATH/TO/NDK/android-ndk-r10e"
   export PATH="PATH/TO/CLANG/bin:$PATH"
   # or, if using the llvm.sh installer script:
   export PATH="/usr/lib/llvm-11/bin:$PATH"
   ```
4. Add the following to your WAF configure arguments:
   ```bash
   --toggles --android=armeabi-v7a-hard,host,21
   ```
   - Replace `armeabi-v7a-hard` with `aarch64` for an arm64 build.
   - For arm64, also add `-8` or `--64bits`.