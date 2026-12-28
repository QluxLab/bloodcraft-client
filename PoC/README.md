# PoC

First experiments for the Blood port. Each experiment is its own Blood package.

## cube - native window + 3D cube via pkg/ui

`pkg/ui` renders native windows through wgpu-native (Vulkan backend on Linux). The cube is
CPU-transformed triangle geometry drawn into a `View.canvas` with `Ctx.tri_solid`.

Run from this directory, inside `nix develop` at the repo root:

```sh
blood pkg lock                          # fetch the pinned ui dependency once
blood test                              # headless math + frame tests
blood run                               # interactive window; Escape or close to quit
blood run -- --frames 240               # auto-quits after ~240 presented frames
blood run -- --dump /tmp/cube.bmp       # offscreen headless render, 32-bit BMP out
```

`--dump` is the offline verification path: it pixel-reads the headless surface and writes a
BMP, no window needed.

Native windowed runs additionally need the `pkg/ui` Linux dev stack (wgpu-native, Wayland/XCB
headers). The repo flake provides it through `nix develop`.

## voxel - software voxel rasterizer spike (P1.0)

Standalone package (no external dependencies, builds and tests natively on Windows too): a
voxel grid is meshed into exposed block faces, rasterized in Blood into an RGBA8 framebuffer
(z-buffer, perspective-correct UV, nearest-sampled procedural atlas) and dumped as a 32-bit
BMP. See `VOXEL_SPIKE.md` for the ui-package findings, measured timings and the P1 render-path
decision.

Run from `voxel/`:

```sh
blood test                                  # 7 tests, no deps
blood run -- --dump out.bmp --w 640 --h 480 # one frame
blood run --release -- --bench 20           # timed orbit frames
```
