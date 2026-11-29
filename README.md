# ffmpeg builds

The exact builds of FFmpeg that the PonderDev tools bundle, for macOS, Windows and Linux, kept here so a tool's build
never depends on a third party's download page staying up. Nothing here is built or changed by us: each file is byte
for byte the one its publisher shipped, and the tools check every download against the SHA-256 below before they use
it.

The files are on the [releases page](https://github.com/ponder-dev/ffmpeg-builds/releases), one release per platform:
`macos-1`, `windows-1` and `linux-1`.

## macOS (release `macos-1`)

| File | FFmpeg | Licence | SHA-256 | Publisher |
| --- | --- | --- | --- | --- |
| `ffmpeg-9.1-darwin-x64` | 9.1 (`9.1-tessus`) | GPL v3 or later | `1e3026f19f8b8d67c5fa0987aa3bac376d45c7b0e0485dc22515fc011546f8c2` | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffprobe-9.1-darwin-x64` | 9.1 (`9.1-tessus`) | GPL v3 or later | `272759075855b9d34a37b60dfef2274f599f12fe97735019aa5c763a2bf89e75` | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffmpeg-9.0-darwin-arm64` | 9.0 | GPL v2 or later | `591260c945d0eef150e3bf82b0ef988bd36a9cecc18ff05d6679617159f0a95e` | [osxexperts.net](https://www.osxexperts.net) |
| `ffprobe-9.0-darwin-arm64` | 9.0 | GPL v2 or later | `e11c17e8200b3ee4c4c186d245e2b4053f01d56957336c1817fca0b997469106` | [osxexperts.net](https://www.osxexperts.net) |

- **Intel Macs (x86_64):** evermeet.cx's static builds, `https://evermeet.cx/ffmpeg/ffmpeg-9.1.zip` and
  `https://evermeet.cx/ffmpeg/ffprobe-9.1.zip`, the binary inside each zip. These are the copies that shipped in the
  released apps' macOS builds.
- **Apple silicon (arm64):** osxexperts.net's builds, from `https://www.osxexperts.net/ffmpeg9arm.zip` and
  `https://www.osxexperts.net/ffprobe9arm.zip`, the binary inside each zip. Those addresses no longer answer; the
  publisher now offers 9.1. The SHA-256 above is the one the publisher listed for each binary.

## Windows (release `windows-1`) and Linux (release `linux-1`)

Both are BtbN's FFmpeg-Builds of FFmpeg's main branch at commit `ae9f4540cb6a549118aacef8361dc2f8da9d5f4a`
(`N-129166-gae9f4540cb`, built 2026-11-21), published in BtbN's release
[autobuild-2026-11-21-12-37](https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-11-21-12-37). Each
archive here is BtbN's own, unchanged; its SHA-256 is the one in BtbN's `checksums.sha256` for that release.

| Release | File | What it holds | Licence | SHA-256 |
| --- | --- | --- | --- | --- |
| `windows-1` | `ffmpeg-N-129166-gae9f4540cb-win64-gpl.zip` | Windows x64, static: `bin/ffmpeg.exe`, `bin/ffprobe.exe` | GPL v3 or later | `4f7e54b17b37ee7d8c539129efb839291929f27998f00f812828aeed1be9ce14` |
| `linux-1` | `ffmpeg-N-129166-gae9f4540cb-linux64-gpl.tar.xz` | Linux x64, static: `bin/ffmpeg`, `bin/ffprobe` | GPL v3 or later | `1492ec42dac9391baf1b3f7e3e3acdbb2b80f0af4efc45945ff9b988f62120c8` |
| `linux-1` | `ffmpeg-N-129166-gae9f4540cb-linux64-gpl-shared.tar.xz` | Linux x64, shared: `bin/ffmpeg`, `bin/ffprobe` and the FFmpeg libraries in `lib/`, found through `$ORIGIN/../lib` | GPL v3 or later | `9e2962a0f2a32fe3a005b969e91d04a419ae812fd1087246e66c6f1d176bd694` |

The binaries inside, by SHA-256 (these are the copies that shipped in the released apps' Windows and Linux builds):

| Binary | SHA-256 |
| --- | --- |
| `win64-gpl/bin/ffmpeg.exe` | `c21022af8e6dab352d878a4df7e12261674866de276c69901132bf6421af83dd` |
| `win64-gpl/bin/ffprobe.exe` | `25b6bf66204ea0ebf20ede7006c44801e9fa34681c887476d80d78fd6f5fd929` |
| `linux64-gpl/bin/ffmpeg` | `52f9f2e4ed5cdb4bcd00340415f5626ff15e8dc02503c9c20f753ab7749066fc` |
| `linux64-gpl/bin/ffprobe` | `0596c91a09fbe76cab4ac9322b3314743a316a42985c31e444d62141d5063610` |

The shared Linux build is about 210 MB for ffmpeg and ffprobe together against about 340 MB for the static pair,
because the two share one set of libraries. It runs on a plain x64 Linux with no FFmpeg of its own, as long as `bin/`
and `lib/` keep their places beside each other.

## Linux, FFmpeg 7.0.2 (release `linux-1`)

John Van Sickle's static builds of FFmpeg 7.0.2, from <https://johnvansickle.com/ffmpeg/>
(`ffmpeg-release-amd64-static.tar.xz` and `ffmpeg-release-arm64-static.tar.xz`), each archive unchanged and named here
for its version. They match the MD5s the publisher lists beside them. These are smaller than the builds above (about
80 MB per binary on x64), and they are what the tools that use them have always shipped.

| File | What it holds | Licence | SHA-256 |
| --- | --- | --- | --- |
| `ffmpeg-7.0.2-amd64-static.tar.xz` | Linux x64, static: `ffmpeg`, `ffprobe` | GPL v3 or later | `abda8d77ce8309141f83ab8edf0596834087c52467f6badf376a6a2a4c87cf67` |
| `ffmpeg-7.0.2-arm64-static.tar.xz` | Linux arm64, static: `ffmpeg`, `ffprobe` | GPL v3 or later | `f4149bb2b0784e30e99bdda85471c9b5930d3402014e934a5098b41d0f7201b1` |

## Source

- **macOS:** FFmpeg's own source for both versions is attached to `macos-1`: `ffmpeg-9.0.tar.xz` and
  `ffmpeg-9.1.tar.xz`, as published at <https://ffmpeg.org/releases/>, with FFmpeg's signatures (`.asc`).
- **Linux, FFmpeg 7.0.2:** attached to `linux-1`: `ffmpeg-7.0.2.tar.xz`, as published at <https://ffmpeg.org/releases/>,
  with FFmpeg's signature (`.asc`).
- **Windows and Linux, main at ae9f4540cb:** attached to `windows-1` and `linux-1`: `ffmpeg-ae9f4540cb6a549118aacef8361dc2f8da9d5f4a.tar.gz`,
  FFmpeg's source at the commit these were built from (from <https://github.com/FFmpeg/FFmpeg>), and
  `FFmpeg-Builds-7f2a6b1050d302144de8366afa37a75e46f326aa.tar.gz`, BtbN's build scripts at the commit of that
  autobuild (from <https://github.com/BtbN/FFmpeg-Builds>), which name and fetch the exact version of every library
  compiled in.

The libraries compiled into these builds (x264, x265, libvpx, libopus, libvorbis, libmp3lame and the others the
configure lines name) are their own projects, each under its own licence; the configure line of a build is the list of
what it carries.

## Licences

FFmpeg's core is LGPL v2.1 or later. Every build here is configured with `--enable-gpl`, which moves the whole binary to
the GPL. The Intel macOS builds and all the Windows and Linux builds (BtbN's and the 7.0.2 ones) also carry `--enable-version3` and are **GPL v3 or
later**; the Apple silicon builds are **GPL v2 or later**. None is configured with `--enable-nonfree`. The configure
line of each is in [CONFIGURE.md](CONFIGURE.md). The texts are in [licenses/](licenses/): `gpl-3.0.txt`, `gpl-2.0.txt`
and FFmpeg's own `ffmpeg-license.txt`. This repository's own files are under the GPL v3 ([LICENSE](LICENSE)).

## Checking a file

```sh
shasum -a 256 -c SHA256SUMS
```
