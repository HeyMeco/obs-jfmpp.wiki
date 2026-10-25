# System Integration

Files the package installs besides OBS itself. All are removed with the package.

## Device permissions (udev)

`/usr/lib/udev/rules.d/70-obs-jfmpp-rockchip.rules`

MPP opens `/dev/mpp_service` read-write and allocates frames from `/dev/dma_heap/*`; vendor
kernels often restrict both to `root`. The rule gives the MPP/VPU nodes (`mpp_service`,
`vpu_service`, `hevc-service`, `rkvenc`, `vepu`), `/dev/rga` and the DMA heaps to the
**`video` group** and, through `uaccess`, to the **user logged in at the desktop**.

It's applied to existing devices on install. Log out and back in afterwards, or add yourself
to the group: `sudo usermod -aG video $USER`.

## apt pin

`/etc/apt/preferences.d/obs-jfmpp`

```
Package: obs-studio
Pin: version /\+jf/
Pin-Priority: 1001
```

Keeps `apt upgrade` from replacing this build with a newer distribution `obs-studio`
(without the Rockchip encoders, HDMI input and camera source). Newer obs-jfmpp packages still
install over it.

## WirePlumber rule for HDMI-in audio

`/usr/share/wireplumber/wireplumber.conf.d/50-obs-jfmpp-hdmiin.conf`

Disables the RK3588 HDMI-in ALSA card (`rockchip,hdmiin`) in PipeWire. The
[[Rockchip HDMI Input]] source records it itself.

Why: whenever the receiver is re-detected (replug, EDID switch, reset), the vendor kernel
marks an open HDMI-in stream as disconnected until it's reopened. PipeWire retries forever
and floods the log with `snd_pcm_status error: File descriptor in bad state`, tens of
thousands of lines a minute, enough to fill Armbian's `/var/log`.

It applies after logging in again or `systemctl --user restart wireplumber`. To hand the card
back to PipeWire, override it in `/etc/wireplumber/wireplumber.conf.d/` or
`~/.config/wireplumber/wireplumber.conf.d/` with `device.disabled = false`.
