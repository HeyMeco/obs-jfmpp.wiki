# Rockchip HDMI Input

**Sources → Rockchip HDMI Input** captures the RK3588's HDMI receiver (`rk_hdmirx`), with
video and audio, without touching the pixels on the CPU.

> Don't use *Video Capture Device (V4L2)* for this port. The receiver only delivers the
> pixel format the connected device sends and can't convert it. Macs and many PCs send YCbCr
> 4:4:4 (`NV24`), which the V4L2 source can't use (`Unable to set format`, black picture), and
> even with a supported format it copies every frame on the CPU, which is very slow here.

## How it works

The source exports the capture buffers as dma-bufs, imports them into the Mali GPU as
textures and converts them to RGB in a shader. It accepts every format the receiver
delivers, so the sending device's colour settings don't matter:

| Signal | Receiver format | Path to the GPU |
|--------|-----------------|-----------------|
| RGB, 8-bit | `BGR3` | GPU directly |
| YCbCr 4:4:4, 8-bit | `NV24` | GPU directly |
| YCbCr 4:2:2, 8-bit | `NV16` | GPU directly |
| YCbCr 4:2:0, 8-bit | `NV12` | GPU directly |
| YCbCr 4:2:2, 10-bit | `NV20` | RGA3 → `NV16` → GPU |
| YCbCr 4:2:0, 10-bit | `NV15` | RGA3 → `NV12` → GPU |

The GPU can't sample the packed 10-bit layout (four samples in five bytes), so the two RGA3
cores unpack those frames to 8-bit into dma-bufs of their own. 8-bit signals skip RGA
entirely. (RGA2 can't read packed 10-bit and only addresses the first 4 GB of RAM; no RGA on
the RK3588 reads `NV24`.)

## Signal handling

- Resolution and frame rate follow the HDMI signal, **up to 3840x2160p60** (sources usually
  send 4K60 as 4:2:0 `NV12`), or **1440p120 / 1080p120** with a high refresh rate EDID.
- On a mode change or reconnect the source restarts by itself; without a signal it's empty.
- The vendor driver only reprograms its DMA for a new pixel encoding on hotplug. When a
  source switches encoding without replugging (e.g. macOS going from 1080p 4:4:4 to 4K
  4:2:0), the receiver stops delivering frames; the source then **resets the receiver** (at
  most every 30 s, takes a few seconds; log: *Resetting the HDMI receiver*).
- For 10-bit 2160p60 4:2:2 the receiver reports a quarter of the real pixel clock and frame
  rate. The source measures the frame rate from buffer timestamps and shows both.

## HDR and 10-bit

- 10-bit signals are converted to 8-bit.
- **HDR10 (PQ)** is decoded to linear Rec. 709 in the shader and the source reports itself to
  OBS as HDR: on an SDR canvas OBS tone-maps it (the *HDR Tone Mapping* filter works on it),
  HDR canvases get it unchanged. The source reads PQ from the HDR infoframe through the
  driver's private ioctl and follows HDR being switched on and off. HLG is shown as SDR.
- **Decode HDR** off: the PQ-encoded Rec. 2020 values pass through untouched as SDR (washed
  out), e.g. to tone-map with a LUT or record the signal as is.
- The receiver has no 10-bit store for 4:4:4 and RGB: HDR sent that way (macOS can) is kept at
  8 bits and may band. Properties flag this.

## EDID

Sources only send 10-bit, HDR or high refresh rates if the receiver's EDID advertises them,
and the driver's default doesn't. Choose in the **EDID** property:

| Option | Notes |
|--------|-------|
| *Leave unchanged* (default) | keeps whatever the receiver presents |
| *SDR, up to 4K60 4:2:0 (340 MHz)* | the driver's default |
| *SDR, up to 4K60 4:4:4 (600 MHz)* | driver EDID |
| *HDR10 and 10-bit, up to 4K60 (600 MHz)* | driver EDID |
| *SDR, up to 1440p120, 1080p120 and 4K60 (600 MHz)* | adds 2560x1440@120 (preferred)/60, 1920x1080@120/100 |
| *HDR10 and 10-bit, up to 1440p120, 1080p120 and 4K60 (600 MHz)* | same, with HDR; 1440p120 HDR arrives as 4:2:2 |

- Written through V4L2, so **no root needed**. The source device re-detects the receiver as
  if replugged.
- The choice is re-applied whenever capture starts (the driver restores its own EDID after
  resume). Until reboot it also applies to other programs.
- None of the EDIDs offers 10-bit 4:2:0, so 10-bit 2160p60 arrives as 4:2:2 (`NV20`).
- For **120 fps** recordings set **Settings → Video → FPS** to 120 too; otherwise surplus
  frames are counted as *skipped*.
- Avoid the driver's root-only sysfs switch
  (`/sys/devices/platform/fdee0000.hdmirx-controller/hdmirx/hdmirx/edid`): after writing `5`
  once it keeps presenting the HDR EDID regardless of later writes.

## Audio

**Capture HDMI audio** (on by default) records the HDMI audio from the receiver's ALSA card
(`rockchip,hdmiin`) at the source's sample rate, in stereo. It appears in the audio mixer
like any other source. Properties show whether audio is recording or why not (e.g. *the HDMI
signal carries no audio*).

Whenever the receiver is re-detected (replug, EDID switch, reset), the vendor kernel marks
the open audio stream as disconnected; the source closes and reopens it by itself. PipeWire
doesn't, and would flood the log, so the package keeps PipeWire away from that card (see
[[System Integration]]). **Don't** add the HDMI-in device as *Audio Input Capture*.

## Properties window

Shows: resolution, frame rate (reported and measured), pixel clock, pixel format,
colorimetry and range, HDR, the receiver EDID, the conversion path (with RGA3 time per frame
for 10-bit), GPU textures, audio state, **capture time**, and **dropped frames** in the last
minute and in total (with share of all frames).

- *Dropped* = frames lost although OBS could have shown them.
- *Skipped* = frames left out because the signal is faster than the OBS frame rate (e.g.
  120 Hz into a 60 FPS canvas).
- Frames OBS misses to rendering lag appear in OBS's own stats, not here.

Buttons:

- **Refresh** updates capture time, frame counts and timings (signal changes update
  automatically).
- **Disconnect** stops capturing and closes the video and audio devices so other programs can
  use them, until **Connect** (or an OBS restart).

## Log

- `Capturing 1920x1080p @ 60.00 Hz, NV24, 8 buffers` when capture starts;
- `3 frames dropped in the last 10 s (5 in total)` every 10 s while dropping, to match drops
  to a point in a recording;
- capture time and frame counts when capture stops.
