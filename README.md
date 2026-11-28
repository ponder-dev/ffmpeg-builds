# ffmpeg builds

The exact macOS builds of FFmpeg that the PonderDev tools bundle, kept here so a tool's build never depends on a third
party's download page staying up. Nothing here is built or changed by us: each file is byte for byte the one its publisher
shipped, and the tools check every download against the SHA-256 below before they use it.

The files are on the [releases page](https://github.com/ponder-dev/ffmpeg-builds/releases).

## The files

| File | FFmpeg | Licence | SHA-256 | Publisher |
| --- | --- | --- | --- | --- |
| `ffmpeg-9.1-darwin-x64` | 9.1 (`9.1-tessus`) | GPL v3 or later | `1e3026f19f8b8d67c5fa0987aa3bac376d45c7b0e0485dc22515fc011546f8c2` | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffprobe-9.1-darwin-x64` | 9.1 (`9.1-tessus`) | GPL v3 or later | `272759075855b9d34a37b60dfef2274f599f12fe97735019aa5c763a2bf89e75` | [evermeet.cx](https://evermeet.cx/ffmpeg/) |
| `ffmpeg-9.0-darwin-arm64` | 9.0 | GPL v2 or later | `591260c945d0eef150e3bf82b0ef988bd36a9cecc18ff05d6679617159f0a95e` | [osxexperts.net](https://www.osxexperts.net) |
| `ffprobe-9.0-darwin-arm64` | 9.0 | GPL v2 or later | `e11c17e8200b3ee4c4c186d245e2b4053f01d56957336c1817fca0b997469106` | [osxexperts.net](https://www.osxexperts.net) |

The same list, for `shasum -a 256 -c`, is in [SHA256SUMS](SHA256SUMS). The configure line of each is in
[CONFIGURE.md](CONFIGURE.md).

## Where each came from

- **Intel Macs (x86_64):** evermeet.cx's static builds, `https://evermeet.cx/ffmpeg/ffmpeg-9.1.zip` and
  `https://evermeet.cx/ffmpeg/ffprobe-9.1.zip`, the binary inside each zip. These are the copies that shipped in the
  released apps' macOS builds.
- **Apple silicon (arm64):** osxexperts.net's builds, from `https://www.osxexperts.net/ffmpeg9arm.zip` and
  `https://www.osxexperts.net/ffprobe9arm.zip`, the binary inside each zip. Those addresses no longer answer; the
  publisher now offers 9.1. The SHA-256 above is the one the publisher listed for each binary.

## Source

FFmpeg's own source for both versions is attached to the same release: `ffmpeg-9.0.tar.xz` and `ffmpeg-9.1.tar.xz`,
as published at <https://ffmpeg.org/releases/>, with FFmpeg's signatures (`.asc`). The project's repository is
<https://github.com/FFmpeg/FFmpeg>. The libraries compiled into these builds (x264, x265, libvpx, libopus, libvorbis,
libmp3lame and the others the configure lines name) are their own projects, each under its own licence; the configure
line of a build is the list of what it carries.

## Licences

FFmpeg's core is LGPL v2.1 or later. Every build here is configured with `--enable-gpl`, which moves the whole binary to
the GPL: the Intel builds also carry `--enable-version3` and are **GPL v3 or later**, the Apple silicon builds are **GPL
v2 or later**. The texts are in [licenses/](licenses/): `gpl-3.0.txt`, `gpl-2.0.txt` and FFmpeg's own
`ffmpeg-license.txt`. This repository's own files are under the GPL v3 ([LICENSE](LICENSE)).

## Checking a file

```sh
shasum -a 256 -c SHA256SUMS
```
