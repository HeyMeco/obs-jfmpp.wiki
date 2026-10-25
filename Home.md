# obs-jfmpp

OBS Studio `.deb` packages for **arm64 Rockchip boards** (RK3588, RK3568, RK3566, …), built
against [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg) with Rockchip MPP
hardware encoding/decoding and RGA 2D acceleration.

This wiki documents what the package adds on top of a stock OBS Studio build. The
[README](https://github.com/HeyMeco/obs-jfmpp#readme) covers the same ground in one page.

## Features

| Feature | What it gives you | Page |
|---------|-------------------|------|
| Rockchip MPP H.264 / HEVC encoders | Hardware streaming and recording, fed straight from GPU textures (no CPU readback), in Simple and Advanced output mode | [[Rockchip MPP Encoders]] |
| Rockchip HDMI Input source | Zero-copy capture of the RK3588 HDMI receiver: every pixel format, 10-bit and HDR10, up to 4K60 or 1440p120, EDID switching, HDMI audio | [[Rockchip HDMI Input]] |
| Rockchip Camera source | MIPI CSI camera modules (e.g. Radxa Camera 4K / IMX415) through the RK3588 ISP with the rkaiq 3A engine: auto exposure, white balance, tuning files, image controls | [[Rockchip Camera]] |
| Mali GPU fixes | Automatic OpenGL 3.3 on Mesa Panthor/Panfrost, no render stalls when GPU encoding starts | [[Mali GPU Support]] |
| System integration | udev permissions for MPP/RGA/DMA heaps, apt pin, WirePlumber rule for HDMI-in audio | [[System Integration]] |
| Browser source | CEF build pinned by the OBS release, verified by SHA-256 | [[Installation]] |

## Quick start

```sh
sudo apt install ./obs-studio_<obs>-jf<jellyfin-ffmpeg>_<trixie|resolute>_arm64.deb
```

Then log out and back in (for device permissions), start OBS, and:

- pick *Hardware (Rockchip MPP, H.264)* / *HEVC* under **Settings → Output**;
- add **Sources → Rockchip HDMI Input** for the HDMI-in port;
- add **Sources → Rockchip Camera** for a MIPI CSI camera.

More: [[Installation]] · [[Troubleshooting]] · [[Building and Patches]]
