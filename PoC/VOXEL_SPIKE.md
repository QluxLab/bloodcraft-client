# Voxel render spike

Question: with the current Blood stack (`blood` 0.0.23 + `pkg/ui`), how does the game draw a
Minecraft-like voxel world, and what is the cheapest path that is still Java-faithful in what it
draws?

## What the ui package can and cannot do

Checked in the pinned `ui` 0.0.23 (`canvas.blood`, `view.blood`, `gpu/abi.blood`,
`gpu/render_queue.blood`):

- `View.canvas` + `Ctx.tri`/`tri_solid` is a 2D command list with a fixed per-canvas budget
  (`CTX_TRIS = 128`, `CTX_STROKES = 256`). No textures, no perspective-correct UV, no depth
  buffer: usable for HUD/debug geometry, not for the world.
- `View.image(key, size, ImageId)` draws an RGBA8 image; `Window.replace_image(id, rgba, w, h)`
  uploads straight-alpha sRGB RGBA8 texels; `Window.create_image` allocates; up to 276 ids per
  view and `UI_MAX_EXTERNAL = 64` external slots (`gpu/abi.blood`, `View.image` in `view.blood`).
  That is the blit seam for a software-rendered framebuffer.
- `pkg/gpu` (first-party, 0.1.0) is a contract plus `Gpu.Sim` only; the real backends live
  inside `ui` (`win/d3d12_win.c`, `linux/wgpu_linux.c`, `mac/metal_mac.m`). There is no public
  3D API to build on.

## The spike

`PoC/voxel/` is a standalone Blood package (no `ui` dependency, so it builds and tests natively
on Windows as well as in `nix develop`):

| file | role |
| --- | --- |
| `src/atlas.blood` | procedural 32x32 RGBA8 atlas, 2x2 tiles (grass top, grass side, dirt, stone), nearest sampling, UV rects pinned to texel centres |
| `src/grid.blood` | `Grid` (32-bit ids in a flat `Vec<u8>`), mesh builder: one quad per exposed block face, neighbours hide shared faces, grid border counts as air |
| `src/raster.blood` | `Framebuffer` (RGBA8 colour + `Vec<f32>` depth), barycentric triangle fill, per-pixel z-test, perspective-correct UVs via 1/z, face shade multiplier |
| `src/math3.blood` | `V3`, look-at camera, orbit camera, projection to pixels |
| `src/scene.blood` | 32x16x32 hilly patch (grass on top, dirt below, stone deeper), sky colour, orbit camera framing it |
| `src/bmp.blood` | bottom-up 32-bit BI_RGB BMP encoder (same layout the cube PoC dump writes) |
| `src/main.blood` | CLI: `--dump out.bmp`, `--bench N`, `--w/--h` |
| `src/voxel_tests.blood` | 7 tests: projection, atlas/UV rects, grid bounds, face culling (1x1x1 cube = 6 faces; 3x2x4 box = 52 faces), rasterizer fill + z-order, terrain render (sky corners, geometry centre), BMP header/row order |

Measured native (Windows, `blood run --release`, single-threaded, 640x480, 32x16x32 terrain =
3678 quads / 7356 triangles, camera orbiting):

- release: **5.46 ms/frame** (dev: 24.4 ms/frame) including clear, projection of every vertex
  and z-test; 7356/7356 triangles drawn per frame
- dump: 640x480 BMP, terrain patch with grass/dirt/stone faces, sky where empty
- `blood test`: 7 passed, 0 failed

The 640x480 dump of that scene (`--dump`, release build) is `voxel/render.png`:

![voxel spike render](voxel/render.png)

## Render-path decision

Draw the world with the CPU rasterizer into an RGBA8 framebuffer in Blood and present it with
`Window.replace_image` + `View.image`; keep HUD and menus in the existing `ui` widget/canvas
layer on top. Then:

- everything except the final upload is pure Blood: it runs under `blood test --engine vm`
  and natively, and the same code serves all three `ui` backends;
- no new FFI, no per-platform renderer to maintain while the world model is still moving;
- 5.5 ms/frame for 7.4k triangles leaves most of a 16.7 ms frame for the rest of the client at
  640x480. Re-check the budget at 1280x720 on the real first-person view before committing to
  it long-term; if the fill cost dominates, render at a lower internal resolution and let the
  image blit upscale, or move just the world pass to a GPU target via the `ui` external-slot
  seam (`Window.bind_external` / `gpu/render_queue.blood`).

Known limits of the spike (all fine for the spike itself, must be handled before a first-person camera
touches blocks):

- no near-plane clipping: a triangle with any vertex at/behind `NEAR` is dropped whole; an
  exterior camera never hits this, a camera inside terrain does;
- no mipmaps or fog: distant faces shimmer under nearest sampling (visible as speckle in the
  dump);
- single texture atlas, face brightness is a per-face constant (vanilla's directional face
  shade), no ambient occlusion or smooth lighting yet;
- the 32x32 procedural atlas is spike-only; the port will sample the resource-pack atlas.

## Run

From `PoC/voxel/`:

```sh
blood test                                   # 7 tests, native, no deps
blood run -- --dump out.bmp --w 640 --h 480  # one frame
blood run --release -- --bench 20            # timed orbit frames
```
