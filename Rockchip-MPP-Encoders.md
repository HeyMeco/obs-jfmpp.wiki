# Rockchip MPP Encoders

The package adds native **Rockchip MPP H.264** and **Rockchip MPP HEVC** encoders to OBS
(`obs-ffmpeg`, wrapping jellyfin-ffmpeg's `h264_rkmpp` / `hevc_rkmpp`). They work for
streaming and recording, in both output modes.

## Selecting them

### Simple output mode

**Settings → Output → Video Encoder**:

- *Hardware (Rockchip MPP, H.264)*
- *Hardware (Rockchip MPP, HEVC)*

Available for streaming and for recording. Recording quality presets map to constant-QP
encoding.

### Advanced output mode

Pick *Rockchip MPP H.264* or *Rockchip MPP HEVC* as the video encoder. Settings:

| Setting | Values |
|---------|--------|
| Rate control | CBR, VBR, CQP |
| Bitrate / Max bitrate | 50 – 300000 kbps |
| QP | 1 – 51 (CQP) |
| Keyframe interval | seconds, 0 = 2 s |
| Profile | H.264: high, main, baseline · HEVC: main |
| FFmpeg options | free-form, passed to the encoder, e.g. `qp_min=20 qp_max=40` |

## Zero-copy GPU input

The encoders take OBS's frames **straight from the GPU**. OBS renders NV12, which is drawn
into MPP's own frame buffers (dma-bufs imported into the Mali GPU) and encoded from there;
no frame is read back to the CPU.

This matters on Mali: reading frames back is slow, and 4K60 recordings dropped more than
half their frames to rendering lag that way.

- Keep **Settings → Advanced → Color Format** at **NV12** for the GPU path. With **I420**,
  OBS hands the encoder system-memory frames instead (slower).
- Input is 8-bit only. HDR (Rec. 2100) output isn't supported; OBS shows an error if the
  color space is set to Rec. 2100.

## Availability

The encoders only show up when an MPP device node exists: `/dev/mpp_service`,
`/dev/vpu_service`, `/dev/rkvenc` or `/dev/vepu`. A profile set to an rkmpp encoder falls
back to x264 on a machine without one, so profiles can be shared between machines.

Your user needs read-write access to `/dev/mpp_service`, `/dev/rga` and `/dev/dma_heap/*`;
the package's udev rule takes care of that (see [[System Integration]]). If opening the
encoder fails, OBS says so and points at those nodes. See [[Troubleshooting]].

## Testing outside OBS

```sh
/usr/lib/obs-jellyfin-ffmpeg/bin/ffmpeg -f lavfi -i testsrc2=size=1920x1080:rate=30 \
  -t 5 -c:v h264_rkmpp /tmp/rkmpp-test.mp4
```
