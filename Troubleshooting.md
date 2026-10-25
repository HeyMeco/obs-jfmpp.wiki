# Troubleshooting

## "Failed to init MPP context: -1" / encoder fails to open

MPP couldn't open a device. Check:

```sh
ls -l /dev/mpp_service /dev/rga /dev/dma_heap/
getfacl /dev/mpp_service          # your user should be listed (uaccess)
journalctl -b -t mpp | tail       # MPP's own reason; OBS also prints it to the terminal
/usr/lib/obs-jellyfin-ffmpeg/bin/ffmpeg -f lavfi -i testsrc2=size=1920x1080:rate=30 \
  -t 5 -c:v h264_rkmpp /tmp/rkmpp-test.mp4
```

If the test works with `sudo` but not as your user, it's permissions: log out and back in
after installing, or `sudo usermod -aG video $USER`. See [[System Integration]].

## Rockchip encoders don't appear

No MPP device node exists (`/dev/mpp_service`, `/dev/vpu_service`, `/dev/rkvenc`,
`/dev/vepu`). You need a Rockchip vendor/BSP kernel, see [[Installation]].

## Recording drops frames to rendering lag

- Use **NV12** as the color format (Settings → Advanced) so the encoder reads GPU textures
  directly ([[Rockchip MPP Encoders]]).
- Don't capture the HDMI port with *Video Capture Device (V4L2)*; use
  [[Rockchip HDMI Input]].

## HDMI input is black / "No HDMI signal"

- Check the Properties window: it states why (no signal, waiting for the first frame,
  import failed, disconnected).
- If the picture stopped after the sending device changed mode, the source resets the
  receiver within 30 s (log: *Resetting the HDMI receiver*). Replugging also works.
- Was **Disconnect** pressed? Press **Connect**.

## No 10-bit, HDR or 120 Hz from the HDMI source

The receiver's EDID doesn't offer it. Pick an HDR or high refresh rate EDID in the source's
**EDID** property ([Rockchip HDMI Input → EDID](Rockchip-HDMI-Input#edid)). For 120 fps, also set OBS's FPS to 120.

## HDMI audio missing, or the log fills with "File descriptor in bad state"

- Properties → Audio says why audio isn't recording.
- If PipeWire still holds the card (Properties say so), log in again or run
  `systemctl --user restart wireplumber` so the package's WirePlumber rule applies.
- Remove any *Audio Input Capture* source pointing at the HDMI-in device.

## Camera picture is dark/green

- Use **Rockchip Camera**, not *Video Capture Device (V4L2)* ([[Rockchip Camera]]).
- If Properties say the tuning is *made for another module*, colours may be off; there's no
  tuning file for your module.
- If image settings have no effect, `rkaiq_3A_server` is running; stop it.

## Camera not listed

- Enable the camera's device tree overlay and check `dmesg` for the sensor.
- Only one source can use a camera at a time.

## OBS fails to start with a GL version error

The automatic Mali override only applies to Mesa Panthor/Panfrost. If you exported
`MESA_GL_VERSION_OVERRIDE` yourself with a different value, unset it. See
[[Mali GPU Support]].
