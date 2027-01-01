# Android low-end performance tuning

This source update focuses on keeping the frame thread responsive on Android
phones with an entry-level SoC. The shader work is intentionally excluded.

## Recommended starting profile

- Graphics preset: **Performance**
- Full-detail render distance: **2 chunks**
- Simulation distance: **5 chunks** (the supported minimum)
- Far LOD distance: **16 chunks** by default; raise it to **32 chunks** when
  the far terrain remains smooth
- Far detail: **Reduced**
- Resolution scale: **75%**
- Clouds: **Fast**; particles: **Decreased**; entity shadows: **Off**
- VSync: **Off**; FPS limit: **120**; graphics backend: keep the working
  OpenGL path on devices where Vulkan is unstable

The Performance preset starts at 16 LOD chunks to protect frame time. The 32-chunk
slider stop remains available when the device can keep up with the extra far terrain.

## Source changes

- On Android devices with up to eight available cores, LOD sampling and LOD
  meshing each use one worker, and near-terrain loading holds back far work.
- Android chunk generation uses a smaller automatic worker pool, leaving more
  CPU time for rendering, the integrated server, audio, and the OS.
- Far-terrain observation and sample queues are bounded on mobile.
- GPU mesh uploads yield earlier when measured frame time approaches the
  90-FPS frame budget, and become more conservative on frames slower than 60 FPS.
- Android defaults to Reduced far detail and a 16-chunk LOD distance; the menu
  exposes both 16 and 32 chunk stops.
- The default upload budget is no longer mistaken for an explicit user boost.

## Validation status

This is a **source-only** tuning update. The project could not be compiled or
its Rust unit tests run in this environment because `cargo`, `rustc`, and
`rustfmt` are unavailable. Static source checks passed, and the ZIP archive was
checked for integrity. FPS, thermals, battery use, visual quality, and world
loading still need to be measured on the target phone.

A 90- or 120-FPS software target is not guaranteed by these changes. The phone's
panel refresh rate also limits how many distinct frames can be shown. Treat the
FPS cap as a ceiling, not a promise of sustained performance.
