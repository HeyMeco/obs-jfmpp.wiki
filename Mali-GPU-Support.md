# Mali GPU Support

Fixes that make OBS usable on Arm Mali GPUs with Mesa (Panthor on RK3588, Panfrost on
RK3568/RK3566 and others).

## Automatic OpenGL 3.3

Mesa's Panthor/Panfrost drivers don't advertise the GL 3.3 core profile OBS needs, so stock
OBS fails to start without manual environment variables. This build detects these drivers at
startup and sets

```sh
MESA_GL_VERSION_OVERRIDE=3.3
MESA_GLSL_VERSION_OVERRIDE=330
```

itself. Values you export yourself take precedence. The OBS log records when the override
is applied.

## No render stalls when GPU encoding starts

When a GPU encoder starts (e.g. pressing *Start Recording* with a
[[Rockchip MPP encoder|Rockchip MPP Encoders]]), OBS allocates its encode textures while
holding the graphics thread. A 4K texture takes several milliseconds on Mali, all of them
together a few frames, which showed up as dropped frames at the start of every recording.
This build lets the graphics thread render between those allocations (OBS 33 builds).

## Zero-copy everywhere

The HDMI input, camera and encoders all pass frames as dma-bufs imported into the GPU, so
nothing is copied or read back on the CPU, which is slow on Mali:

- [[Rockchip MPP Encoders]]: OBS's NV12 output is drawn into MPP's frame buffers.
- [[Rockchip HDMI Input]] and [[Rockchip Camera]]: capture buffers are sampled directly as
  textures and converted in a shader.
