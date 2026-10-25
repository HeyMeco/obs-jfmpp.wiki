# Installation

## Supported systems

| Target | Package suffix |
|--------|----------------|
| Debian 13 Trixie (arm64) | `_trixie_arm64.deb` |
| Ubuntu 26.04 Resolute Raccoon (arm64) | `_resolute_arm64.deb` |

Download from the [Releases](https://github.com/HeyMeco/obs-jfmpp/releases) page.

The board needs the **Rockchip vendor/BSP kernel drivers** (`/dev/mpp_service`, `/dev/rga`,
`/dev/dma_heap/*`, and `rk_hdmirx` / the ISP for capture), as shipped by Armbian's `vendor`
branch or [ubuntu-rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip). Mainline kernels
don't provide these nodes; the encoders then stay hidden and OBS falls back to x264.

## Install

```sh
sudo apt install ./obs-studio_<obs>-jf<jellyfin-ffmpeg>_<trixie|resolute>_arm64.deb
```

The package is named `obs-studio` and replaces the distro's `obs-studio`,
`obs-studio-common`, `libobs0t64`, `obs-plugins` and `libobs-dev`; apt removes those
automatically. Log out and back in afterwards so the device permissions apply to your
session (see [[System Integration]]).

## What gets installed

- OBS Studio in `/usr`, with the patches described in this wiki.
- The **browser source**, built against the CEF version the OBS release pins, downloaded from
  `cdn-fastly.obsproject.com` and verified against OBS's SHA-256.
- A **private** copy of jellyfin-ffmpeg (libraries plus `ffmpeg` / `ffprobe`), Rockchip MPP
  (`librockchip_mpp`), RGA (`librga`) and the camera 3A engine (`librkaiq`, with RK3588 sensor
  tuning files) in `/usr/lib/obs-jellyfin-ffmpeg`. OBS finds it through `RUNPATH`; the
  system FFmpeg is untouched and nothing else uses this copy.
- udev rule, apt pin and WirePlumber rule, see [[System Integration]].

FFmpeg is built with `--enable-rkmpp --enable-rkrga` plus x264, x265, libvpx, SVT-AV1, dav1d,
Opus, LAME, Vorbis, libass, VA-API, etc.:

```sh
/usr/lib/obs-jellyfin-ffmpeg/bin/ffmpeg -hide_banner -encoders | grep rkmpp
```

**Not included:** NVENC, QSV, AJA, WebRTC output, fdk-aac.

## Packaging notes

The packaging follows Debian's
[obs-studio packaging](https://salsa.debian.org/multimedia-team/obs-studio) where it matters
at runtime: the same runtime `Depends` (`qt6-svg-plugins`, `qt6-wayland`,
`qt6-image-formats-plugins`), `Suggests: pkexec | polkitd, v4l2loopback-dkms`, `-Werror`
stripped from `.pc` files, non-executable `.pem` files, and a DEP-5
`/usr/share/doc/obs-studio/copyright` covering OBS, jellyfin-ffmpeg, MPP/RGA, rkaiq and CEF.

It deliberately stays a single package (Debian splits it five ways) and skips Debian-policy-only
patches. Upstream already installs the `libobs.so.0` / `libobs-frontend-api.so.0`
compatibility links. It was tested over Trixie's OBS 30.2.3 and Resolute's OBS 32.1.0.

## Removing

```sh
sudo apt remove obs-studio
```

This also removes the apt pin, udev rule and WirePlumber rule. Reinstall the distribution
packages afterwards if you want the stock OBS back.
