# Building and Patches

## OBS patch series

`patches/obs-studio/<version>/*.patch` are applied with `git apply` on top of the OBS release
tag. The build uses the folder with the highest version not newer than the OBS being built
(33.0.1 uses `33.0.0/`, 32.2.3 uses `32.2.2/`).

| Patch (33.0.0) | Feature |
|----------------|---------|
| `0001-obs-ffmpeg-Add-Rockchip-MPP-encoders` | [[Rockchip MPP Encoders]] |
| `0002-frontend-Add-Rockchip-MPP-to-Simple-output-mode` | MPP in Simple output mode, x264 fallback for profiles |
| `0003-frontend-Raise-GL-version-on-Mesa-Arm-Mali-drivers` | [[Mali GPU Support]] |
| `0004-Add-Rockchip-HDMI-input-source` | [[Rockchip HDMI Input]] (`plugins/rockchip-hdmirx`) |
| `0005-frontend-Build-with-Qt-6.8` | builds OBS 33 against the distributions' Qt 6.8 |
| `0006-libobs-Let-the-graphics-thread-run-while-GPU-encoding-starts` | [[Mali GPU Support]] |
| `0007-Add-Rockchip-camera-source` | [[Rockchip Camera]] (`plugins/rockchip-camera`) |

`32.2.2/` carries 0001–0004 for older OBS releases.

If a new OBS release changes the code the patches touch, the build fails at "Apply patches":
refresh the series into a new folder named after the release and keep the old one.

`patches/rkaiq` holds the rkaiq fixes described in [Rockchip Camera → rkaiq patches](Rockchip-Camera#rkaiq-patches).

## CEF

The build reads the CEF version, revision and SHA-256 for `ubuntu-aarch64` from the OBS
release's `CMakePresets.json`, so obs-browser and CEF always match (OBS 32.2.x: CEF 6533 /
Chromium 127; OBS 33: 7871 / Chromium 150). Override with `CEF_VERSION`, `CEF_REVISION` and
optionally `CEF_SHA256`.

## Building locally

Needs Docker on an arm64 host (emulation works but is much slower):

```sh
./scripts/docker-build.sh trixie     # or: resolute
OBS_VERSION=32.2.2 JF_VERSION=v8.1.3-1 ./scripts/docker-build.sh trixie
```

The `.deb` lands in `out/`. Sources, build directories, CEF, ccache and the installed
jellyfin-ffmpeg persist in `_build/<distro>/`, so MPP, RGA, FFmpeg and rkaiq are only rebuilt
when their inputs change. Delete `_build/<distro>` to start from scratch. On macOS, Colima
with `--vm-type vz --mount-type virtiofs` is much faster than QEMU/sshfs.

| Script | Does |
|--------|------|
| `scripts/install-deps.sh` | apt build dependencies |
| `scripts/build-ffmpeg.sh` | Rockchip MPP + RGA, then jellyfin-ffmpeg |
| `scripts/build-rkaiq.sh` | rkaiq with `patches/rkaiq`, plus RK3588 tuning files |
| `scripts/build-obs.sh` | applies the OBS patches, fetches and verifies CEF, builds OBS |
| `scripts/package-deb.sh` | bundles FFmpeg, computes `Depends`, builds the `.deb` |
| `scripts/test-deb.sh` | installs the `.deb`, checks rkmpp codecs and library resolution |

## Automated releases

`.github/workflows/build.yml`:

- **Weekly (Mondays 03:23 UTC):** if the latest OBS release has no `obs-<version>` release
  here yet, builds both targets on GitHub's arm64 runners with the current jellyfin-ffmpeg,
  smoke-tests each package in a clean container, and publishes a release. A new
  jellyfin-ffmpeg alone doesn't trigger a build.
- **Manual (Actions → Run workflow):** inputs `obs_version`, `jf_version` (default latest) and
  `force` (rebuild and replace an existing release, e.g. for a newer jellyfin-ffmpeg or a
  packaging fix).

GitHub disables scheduled workflows after 60 days without repository activity; re-enable it
from the Actions tab.
