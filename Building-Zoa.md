# Building Zoa

The easiest way to run Zoa is to download an installer from the
[Releases page](https://github.com/jeremynesbitt/zoa/releases). These
instructions are for building from source for development.

Zoa depends on:

- **gtk4**
- **gtk-fortran** (minimum 4.4.1)
- **PLplot** (with the Fortran bindings)

Building the dependencies uses **CMake** (gtk-fortran and PLplot); Zoa itself
uses **Meson**.

---

## macOS

Instructions below use the [Homebrew](https://brew.sh) package manager.

### gtk4

```
brew install gtk4
```

### PLplot

While PLplot is available via Homebrew, the CMake options Zoa's packaging
scripts want mean it's easiest to build it from source. Download the latest
version from https://plplot.sourceforge.net, then from the PLplot source
directory:

```
mkdir build && cd build
cmake -DBUILD_SHARED_LIBS=ON -DENABLE_DYNDRIVERS=OFF -DUSE_RPATH=OFF -DPLD_xwin=OFF -DPL_USE_PTHREADS_XWIN=OFF -DPLD_xcairo=OFF -DENABLE_cxx=OFF ..
make
sudo make install
```

> A few of these CMake options are only needed if you're going to build a macOS
> app bundle with the packaging scripts. If you just want to build and run the
> application, most of them are optional.

### gtk-fortran

Download the latest release from https://github.com/vmagnin/gtk-fortran, then
from its source directory:

```
mkdir build && cd build
cmake .. -DCMAKE_BUILD_WITH_INSTALL_NAME_DIR=ON -DCMAKE_INSTALL_NAME_DIR="/usr/local/lib"
make
sudo make install
```

> **pkg-config fix:** on macOS you may hit a pkg-config error later. Edit
> `/usr/local/lib/pkgconfig/gtk-4-fortran.pc` and change the `-R${libdir}` on
> the last line to `-L${libdir}`, then save.

### Zoa

From the Zoa source directory, for a development build:

```
meson setup buildHB
meson compile -C buildHB
```

Run the test suite:

```
meson test -C buildHB
```

To build an installable app bundle you also need
[dylibbundler](https://github.com/auriamg/macdylibbundler):

```
brew install dylibbundler
meson setup buildRelease --prefix "$PWD/buildRelease/Zoa.app" --bindir Contents/MacOS --buildtype release
meson install -C buildRelease
```

This produces `buildRelease/Zoa.app`. The signed, notarized `.pkg` installer is
produced by the scripts in the (private) release-tools repo.

> **Note:** Zoa reads resources from `~/Library/Application Support/Zoa`
> (glass catalogs, the lens library, etc.). The release installer sets these up
> for you; to do it by hand, copy everything from the repo's `Library/` folder
> into that directory.

---

## Windows

At present the **Intel Fortran Classic** compiler is required, due to
[gtk-fortran issue #244](https://github.com/vmagnin/gtk-fortran/issues/244):
UIs such as the lens-editor dialog crash the program when built with gfortran.
This rules out the otherwise-simpler MSYS2 path.

Prerequisites:

- Visual Studio 2022
- Intel oneAPI Fortran Classic compiler

### gtk4

Install gtk4 with [gvsbuild](https://github.com/wingtk/gvsbuild). It installs
gtk4 and also sets up Meson and pkg-config, which greatly simplifies the
following steps. For the command-line steps below, use the **Intel oneAPI
command prompt for Intel 64 for Visual Studio 2022**.

### PLplot

Download the latest PLplot source from https://plplot.sourceforge.net and place
it somewhere (e.g. `c:\dev\plplot`):

```
mkdir build
cd build
set FC=ifort
cmake .. -G "NMake Makefiles" -DBUILD_TEST=ON -DBUILD_SHARED_LIBS=ON -DPKG_CONFIG_EXECUTABLE=C:\gtk-build\gtk\x64\release\bin\pkg-config.exe -DCMAKE_INSTALL_PREFIX=C:\gtk-build\gtk\x64\release -DENABLE_fortran=ON -DTEST_DYNDRIVERS=ON
nmake
nmake install
```

This points CMake at the pkg-config files gvsbuild set up for gtk4 and installs
PLplot in the same location, so downstream dependencies can find it.

> **Note:** `set FC=ifort` is required — otherwise CMake finds the newer Intel
> `ifx` compiler first and the PLplot config fails.

### gtk-fortran

Very similar to PLplot. Download the latest source from
https://github.com/vmagnin/gtk-fortran and place it somewhere
(e.g. `c:\dev\gtk-fortran`):

```
mkdir build
cd build
set FC=ifort
cmake .. -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DPKG_CONFIG_EXECUTABLE=C:\gtk-build\gtk\x64\release\bin\pkg-config.exe -DCMAKE_INSTALL_PREFIX=C:\gtk-build\gtk\x64\release
nmake
nmake install
```

> **Important:** building gtk-fortran with the CMake **Debug** flag under ifort
> has issues — build it as **Release** as shown above.

### Zoa

Download the latest Zoa source and place it somewhere (e.g. `c:\dev\zoa`):

```
mkdir build
cd build
meson setup .. --pkg-config-path=C:\gtk-build\gtk\x64\release\lib\pkgconfig
meson compile
```

> **Note:** the Windows build hides the console window only in release mode. Add
> `--buildtype=release` to the `meson setup` command to suppress the debug
> console.

### Installer

The Windows installer uses [Inno Setup](https://jrsoftware.org/isinfo.php). Load
the config file in the repo's `Windows/` directory, then compile and run it.
Zoa needs its resource files in `%APPDATA%\Zoa`; the installer handles this, or
you can copy the repo's `Library/` contents there yourself.

---

## Linux

Linux isn't officially tested, but it should build following the macOS
dependency instructions above (gtk4 via your distro's package manager, PLplot
and gtk-fortran from source, then Meson for Zoa). Reports welcome.

---

## Notes for contributors

- `buildHB` is the day-to-day **debug** build; `meson test -C buildHB` must pass
  (golden-file regression suite).
- The debug build compiles with `-frecursive`; the release build does not, so a
  recursive procedure that compiles in `buildHB` can still fail in a release
  build. **Verify `ninja -C buildRelease` compiles cleanly before tagging a
  release.**
