# tmiptv-libmpv-win32

LGPL `libmpv` for Windows x86_64 with the **OpenGL render API**, built for
[`media_kit`](https://github.com/media-kit/media-kit) apps on Flutter Windows.

It is a fork of media-kit's
[`libmpv-win32-video-cmake`](https://github.com/media-kit/libmpv-win32-video-cmake),
which itself follows shinchiro's
[`mpv-winbuild-cmake`](https://github.com/shinchiro/mpv-winbuild-cmake). The
`tmiptv` branch (the default) holds the changes; the `master` history comes
from upstream.

## Why this build exists

`media_kit_video` on Windows renders through OpenGL (ANGLE/EGL). The libmpv
bundled by `media_kit_libs_windows_video` 1.0.11 is from 2023 (mpv 0.36,
FFmpeg 6.0). Its HLS demuxer drops every video packet after a seek in some
fMP4 HLS streams (for example Smooth Streaming origins served as HLS), so the
player looks frozen after a seek. mpv options can't work around it.

Newer published builds fix FFmpeg, but none fit an app that uses
`media_kit_video` as it is and isn't GPL:

| Build | FFmpeg fix | OpenGL render API | LGPL |
| --- | --- | --- | --- |
| media-kit `20230924` (pub default) | no | yes | yes |
| media-kit `20261123` | yes | no (D3D11 and SW only) | yes |
| shinchiro `mpv-winbuild-cmake` | yes | yes | no (GPL, rubberband) |
| **this repository** | **yes** | **yes** | **yes** |

If you use a media_kit version with a D3D11 renderer, media-kit's own newer
builds may suit you better.

## Download

Get the archive from [Releases](https://github.com/tm1981/tmiptv-libmpv-win32/releases).

| Release | mpv | FFmpeg | Archive | MD5 | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| [`20261202`](https://github.com/tm1981/tmiptv-libmpv-win32/releases/tag/20261202) | v0.42.0 (`b0841e8c4d`) | n9.1 | `mpv-dev-x86_64-20261202-git-b0841e8c4d.7z` | `c8b471e90c41cf583e1ef549048c2b9e` | `30b2349d16744a4bba3eb62b911b1168ee4b6b81a87da07904471a1c4ac463be` |

Each release also carries `source-revisions.txt`, the exact upstream commit of
every dependency.

The archive contains:

- `libmpv-2.dll` (about 74 MB, stripped; debug symbols are linked with
  `.gnu_debuglink` but not shipped)
- `libmpv.dll.a` (import library)
- `include/mpv/`: `client.h`, `stream_cb.h`, `render.h`, `render_gl.h`,
  `render_d3d11.h`

## Using it with media_kit

`media_kit_libs_windows_video` downloads libmpv in its `windows/CMakeLists.txt`.
To use this build, vendor that package (for example under
`third_party/media_kit_libs_windows_video`, then point to it with a
`dependency_overrides` path in `pubspec.yaml`) and change three lines:

```cmake
set(LIBMPV "mpv-dev-x86_64-20261202-git-b0841e8c4d.7z")
set(LIBMPV_URL "https://github.com/tm1981/tmiptv-libmpv-win32/releases/download/20261202/${LIBMPV}")
set(LIBMPV_MD5 "c8b471e90c41cf583e1ef549048c2b9e")
```

Keep the extraction folder named `libmpv`, because `media_kit_video` links
`${CMAKE_BINARY_DIR}/libmpv/libmpv.dll.a`. An existing `build/windows` folder
still holds the old DLL, so delete it (or `flutter clean`) after the switch.

Other apps can link `libmpv.dll.a` and ship `libmpv-2.dll` next to the
executable, as with any libmpv build.

## What's in the build

- **Render APIs:** OpenGL (`render_gl.h`), D3D11 and SW.
- **mpv:** `-Dgpl=false`, `-Dlibmpv=true`, `-Dcplayer=false` (no `mpv.exe`),
  Lua and JavaScript disabled, libcurl enabled, LTO on.
- **FFmpeg:** `--disable-gpl --disable-nonfree --enable-version3`, so it
  reports "LGPL version 3 or later". No x264, x265 or rubberband; encoders and
  muxers are limited to what playback needs. Hardware decoding: D3D11VA and
  DXVA2 (FFmpeg's Windows defaults), plus NVDEC/CUVID, AMF and oneVPL.
- **Architecture:** x86_64 only. The scripts accept other targets, but only
  x86_64 has been built and tested.

See `packages/mpv.cmake` and `packages/ffmpeg.cmake` for the full option lists.

## Changes from media-kit's recipe

On the `tmiptv` branch, on top of media-kit's mpv 0.42.0 / FFmpeg 9.1 update:

- Build the OpenGL render API too, for `media_kit_video`'s ANGLE output.
- Fix the mingw-w64 GCC build: link ngtcp2's and curl's extra libraries last
  (GNU ld order), including in their feature checks.
- Skip LuaJIT for libmpv (Lua is disabled), but keep it for `mpv-release`.
- Strip `libmpv-2.dll` and add a debuglink.

## Building from source

Releases are built in WSL 2 (Ubuntu 24.04) with the mingw-w64 GCC toolchain
that this project builds itself. The first build takes several hours and needs
about 3 GB of disk.

1. Install the prerequisites (Ubuntu / WSL):

   ```sh
   sudo apt-get install build-essential bison flex gettext git ninja-build cmake \
     yasm nasm automake autoconf pkgconf libtool libtool-bin gcc-multilib g++-multilib \
     libgmp-dev libmpfr-dev libmpc-dev gperf ragel texinfo autopoint re2c \
     python3-pip unzip p7zip-full curl
   pip3 install meson mako jsonschema   # Meson 1.3.0 or newer is required
   ```

   shinchiro's [README](https://github.com/shinchiro/mpv-winbuild-cmake#setup-build-environment)
   has the full list and notes for Arch, MSYS2 and Cygwin. Use bash as `/bin/sh`.

2. Clone the source **inside the Linux file system** (not under `/mnt/c`, which
   is much slower) and configure:

   ```sh
   git clone -b tmiptv https://github.com/tm1981/tmiptv-libmpv-win32.git
   cd tmiptv-libmpv-win32
   cmake -DTARGET_ARCH=x86_64-w64-mingw32 -DCOMPILER_TOOLCHAIN=gcc -G Ninja -B build_x86_64
   ```

3. Build the toolchain once, then libmpv:

   ```sh
   ninja -C build_x86_64 gcc
   ninja -C build_x86_64 mpv
   ```

The output is `build_x86_64/mpv-dev-x86_64-<date>-git-<mpv commit>/`. Pack it
with 7-Zip to match the release archive layout.

### Reproducing a release exactly

Most packages follow a branch, so a fresh build picks up newer dependency
commits. To rebuild a release byte for byte as far as the toolchain allows,
check out the revisions listed in that release's `source-revisions.txt` in
the matching `build_x86_64/packages/<name>-prefix/src/<name>` folders before
running `ninja mpv`.

### GitHub Actions

The `.github/workflows` files come from upstream and build with Clang. They
have not been used for these releases, which were built locally with GCC as
above.

## Licence

[`LICENSE`](LICENSE) is the GNU Lesser General Public License v3.0. The LGPL
v3 adds to the GPL v3, whose text is in [`COPYING.GPLv3`](COPYING.GPLv3).

It covers the released libmpv binaries and this repository's own changes on
the `tmiptv` branch. As built, mpv is LGPL-2.1-or-later (`-Dgpl=false`) and
FFmpeg is LGPL-3.0-or-later (`--enable-version3`), so the combined library is
distributed under LGPL-3.0-or-later. Ship `libmpv-2.dll` as a separate,
replaceable DLL and follow the LGPL's terms for distribution, including access
to the corresponding source (this repository plus `source-revisions.txt`). The
libraries linked into it keep their own licences.

The build system comes from
[`mpv-winbuild-cmake`](https://github.com/shinchiro/mpv-winbuild-cmake) and
media-kit's fork, which state no licence. Their files are not relicensed by
this repository and remain under their authors' terms.

## Credits

- [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake),
  the build system.
- [media-kit/libmpv-win32-video-cmake](https://github.com/media-kit/libmpv-win32-video-cmake),
  the LGPL recipe for media_kit.
- [mpv](https://mpv.io) and [FFmpeg](https://ffmpeg.org).
