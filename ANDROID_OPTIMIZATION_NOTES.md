# Horizon Android 1.0.1 — performance patch notes

This source patch focuses on mobile rendering stability and preserving the selected graphics backend.

## Changes

- New 64-bit Android configurations default to OpenGL ES. Existing saved renderer selections are preserved, and the ARMv7 compatibility fallback remains unchanged.
- Super Performance no longer switches the renderer to Vulkan. It preserves the API selected in Settings and disables Battery Performance while active.
- Super Performance now has priority over Fast Chunk Upload and sets its lower 1536 KiB chunk-upload budget consistently.
- Mobile terrain uploads now respond to frame time and active interaction on both direct-draw (OpenGL ES) and GPU-batched paths. A slow frame tightens the upload window; camera/menu interaction also reduces it. Large configured upload budgets cannot bypass those safeguards.
- Whole-frame display resolution and the in-game world-only 3D resolution remain separate. The launcher no longer copies its display-scale value into the world-resolution touch setting.
- The default whole-frame scale remains 85%. This represents about 27.75% fewer output pixels than 100% (`1 - 0.85^2`); it is a workload reduction estimate, not a measured FPS gain. Users can restore 100% in Settings.
- Launcher descriptions and Android rendering documentation were updated to match these behaviors.

## Validation

- Android Python test suite: 41 tests passed.
- Android release-audit tests: 8 tests passed.
- Public-tree check: passed on the unpacked source tree.
- Full Python test discovery was not clean: the repository has a duplicate test module name under `tools/` and `tests/`, which causes unittest discovery to import the wrong copy.
- Rust unit tests, Rust formatting, APK compilation, and on-device FPS/thermal measurements were not run because this build environment has no `rustc`, `cargo`, `rustfmt`, Android SDK, or NDK available.

This is a source patch, not a compiled APK. Real performance should be compared on the target phone with the same world, render distance, display refresh rate, and graphics settings before treating an FPS change as verified.

## Vulkan compatibility follow-up

- The conservative `Vulkan / compatibility` mode now permits a PowerVR/IMG adapter
  to attempt Vulkan without GPU batching. The regular Vulkan GPU-batching path
  continues to reject that driver family and can fall back to OpenGL ES through
  the existing startup selection path.
- This is an opt-in driver attempt, not a claim that Vulkan 1.1 is stable on every
  PowerVR device. Actual support depends on the Android Vulkan loader, driver,
  surface and device feature/limit support. A device-side launch test is still
  required before calling the mode verified.
