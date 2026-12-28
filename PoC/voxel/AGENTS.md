# voxel

Render spike package, not part of the Minecraft port and not Java-derived: it exists to answer
how the port draws a voxel world with the current Blood stack (`pkg/ui` 0.0.23) and to measure
the software rasterizer. Findings, measurements and the render-path decision live in
`../VOXEL_SPIKE.md`.

- No external dependencies on purpose: `blood run` works natively on Windows and inside
  `nix develop` without the ui Linux dev stack.
- No tests and no CI job: PoC packages do not need them; verify by running `--dump`/`--bench`.
- The CLI is headless: `--dump out.bmp` writes one frame, `--bench N` times an orbiting camera
  (`--release` gives meaningful numbers).
- Lighting is one `shade` constant per face baked in `FACES` (`src/grid.blood`), texture is a
  procedural 32x32 atlas (`src/atlas.blood`); both are spike placeholders for the resource
  pack atlas and vanilla face brightness.
