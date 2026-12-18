# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- GitHub Actions CI running typecheck, the vitest suite, the build, and the
  end-to-end smoke test (including the geometric QA gate) on Node 20 and 22.

### Fixed

- README Development section now states the real test count (128, was 111).

## [0.1.0] - 2026-12-18

First tagged release. Build Minecraft entity models — geometry, texture, UV
atlas and animations — by writing a TypeScript script or a plain JSON spec;
no Blockbench in the loop.

### Added

- Geometry: bones and pivots, cubes, real element rotation, 45° bevels,
  mirroring, tapered chains and spike rows.
- Texture: RGBA canvas, PNG encode/decode, atlas islands, discrete colour
  ramps, brushes, palette harmony and geometry-aware seam softening.
- UV: island-based atlas policies, per-face rules, skin-field fallback, box UV.
- Animation: keyframe builders, curve sampling, and idle / walk / run /
  tail / head generators with real skeletal posing in previews.
- Export: `.bbmodel`, Java Block/Item JSON + `.mcmeta`, Oraxen and ItemsAdder
  packs, YAML — with deterministic, name-derived UUIDs (byte-identical rebuilds).
- QA gate: `auditSeal` fails the build on open joints (exact SAT penetration
  depth) and `findBuriedFaces` reports cubes with no visible face left.
- Headless orthographic renderer with a depth buffer: contact sheets, posed
  animation strips and detail crops; self-contained HTML previews.
- Examples: Fire Dragon, T-Rex and a JSON-spec Crate, plus eight installable
  agent skill packages in `skills/`.
- 128 vitest tests and a 35-check end-to-end smoke test.
