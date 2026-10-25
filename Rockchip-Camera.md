# Rockchip Camera

**Sources → Rockchip Camera** captures MIPI CSI camera modules through the RK3588's ISP, such
as the **Radxa Camera 4K** (Sony IMX415). Available from the OBS 33 builds on.

## Why a dedicated source

These modules send raw sensor data, which the ISP turns into a picture. To do that well the
ISP needs Rockchip's **3A engine (rkaiq)**: it reads the ISP's statistics every frame and sets
exposure, white balance, colour correction, lens shading, noise reduction and sharpening from
a tuning file made for the sensor and lens. Without it the output is dark and green, which is
what *Video Capture Device (V4L2)* shows for these cameras.

The source runs rkaiq itself while it captures; no extra service is needed. The package
bundles rkaiq (AIQ v6.0x32, matching the ISP driver of the vendor 6.1 and 6.12 kernels) and
Rockchip's RK3588 tuning files.

Like the HDMI input it's **zero-copy**: the ISP scales to the chosen resolution and writes
NV12, which the GPU imports from dma-bufs and converts to RGB in a shader.

## Setup

1. Enable the camera's device tree overlay (e.g. `armbian-config` or `/boot/armbianEnv.txt`).
2. Reboot and check `dmesg` for the sensor, e.g. `imx415 ...: Detected imx415`.
3. In OBS add **Sources → Rockchip Camera**.

## Settings

| Setting | Notes |
|---------|-------|
| **Camera** | sensors found behind the ISP, e.g. *imx415 (RADXA-CAMERA-4K), /dev/video11* |
| **Resolution** | full resolution (3840x2160 for the IMX415), or 2560x1440, 1920x1080, 1280x720 scaled by the ISP |
| **Frame rate** | *Sensor's frame rate, fixed* (default; 30 fps for the IMX415), lower fixed rates, or *Variable (lower in low light)* |
| **Anti-flicker** | 50 Hz (default, as in Rockchip's tuning), 60 Hz (Americas), Off |
| **Automatic exposure** / **Shutter speed** / **Gain** | manual shutter 1/30 – 1/8000 s |
| **Automatic white balance** / **Color temperature** | |
| **Brightness**, **Contrast**, **Saturation**, **Hue**, **Sharpness** | |
| **Mirror horizontally**, **Flip vertically** | |

All image settings apply immediately.

Notes:

- The highest frame rate is set by the sensor driver's mode: the stock IMX415 driver has no
  mode faster than 30 fps on the 4-lane connection, and rkaiq can only slow a mode down.
- Fixed rates suit OBS best. *Variable* lets the camera lengthen the exposure in low light at
  the cost of a lower, changing frame rate.
- Under mains lighting, 1/50 or 1/100 s (50 Hz) and 1/60 or 1/120 s (60 Hz) avoid flicker.

## Properties window

Shows the camera module, the tuning file in use, capture and sensor resolution, measured
frame rate, current exposure (e.g. *1/60 s, gain 2.40x*, or *at its maximum (scene too
dark)*), white balance, capture time and dropped/skipped frames as for the
[[Rockchip HDMI Input]]. **Disconnect** stops the camera until **Connect**.

## Tuning files

Picked by sensor, module and lens name from the device tree, as Rockchip's tools do:

```
/usr/lib/obs-jellyfin-ffmpeg/share/rkaiq/iqfiles/<sensor>_<module>_<lens>.json
```

The Radxa Camera 4K uses Rockchip's IMX415 tuning (Radxa ships the same file under its own
name). For a module without its own file the source uses another file for the same sensor
and says so in Properties; colours may be off, since lenses and IR filters differ.

## rkaiq_3A_server

If `rkaiq_3A_server` (from Rockchip's or Radxa's camera packages) is running, it already runs
the 3A engine for every ISP stream. The source then leaves 3A to the server and only
captures; the image settings don't apply (Properties say so). Stop the server to use them.

## rkaiq patches

The bundled rkaiq carries three patches (`patches/rkaiq`):

- builds natively on arm64 with current GCC;
- **falls back to normal scheduling** when realtime threads aren't allowed. Desktop sessions
  on the vendor 6.12 kernel (RT group scheduling) don't get them, and stock rkaiq then runs
  without exposure and white balance control;
- doesn't crash when the `/tmp/aiq<n>.lock` file belongs to another user (e.g. after running
  `rkaiq_3A_server` as root once).

## Limitations

- RK3588 (ISP 3.0) only.
- One source per camera at a time.
