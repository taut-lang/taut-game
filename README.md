# taut-game

Zero-GC generational SoA ECS, @mem.no_heap 3D physics & math, PBR Cook-Torrance rendering, and glTF 2.0 scene graph for Taut.

[![Taut Package CI](https://github.com/taut-lang/taut-game/actions/workflows/ci.yml/badge.svg)](https://github.com/taut-lang/taut-game/actions/workflows/ci.yml)

> **Source of truth**: Exported and SHA-256 lockfile-verified from [`taut-lang/taut`](https://github.com/taut-lang/taut) (`packages/taut-game/`) via `taut pkg export-repo`.

## Highlights

- GPU-aligned `@ffi.repr(C)` 2D/3D math (`Vec2f`, `Vec4f`, `Quatf`, `Mat4f`) & `@mem.no_heap` hot-path functions (`math3d.taut`)
- ABA-safe generational ECS world + contiguous SoA archetype storage (`engine.taut`, `ecs_soa.taut`)
- `@mem.no_heap` 3D narrowphase collision & impulse rigid-body solver (`physics3d.taut`)
- Verified 3D PBR Cook-Torrance renderer, acyclic RenderGraph validator, glTF 2.0 loader & audio mixer (`pbr_scene.taut`, `render_gltf_audio.taut`)

## Usage

Add `taut_game` to your project's `taut.toml`:

```toml
[dependencies.taut_game]
git = "https://github.com/taut-lang/taut-game.git"
```

Then sync and verify lockfile integrity:

```bash
taut pkg sync
taut pkg verify .
```

## Verify & Test Locally

Install Taut (macOS / Linux via Homebrew):

```bash
brew install taut-lang/tap/taut
```

Run package integrity verification and formal tests:

```bash
taut pkg verify .
taut test .
```

## License

MIT — see [LICENSE](LICENSE).
