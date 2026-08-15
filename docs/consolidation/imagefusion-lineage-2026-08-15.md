# `imagefusion` lineage consolidation evidence

Date: 2026-08-15

## Decision

Treat `MASSIVEMAGNETICS/Image-Fusion` as the canonical successor to `MASSIVEMAGNETICS/imagefusion` for this lineage.

This change records provenance only. It does **not** delete, archive, rename, force-push, rewrite, or otherwise mutate the source repository.

## Provenance

- Source repository: `MASSIVEMAGNETICS/imagefusion`
- Source commit inspected: `2314350976f571046d57d00ab7488f1a54c287cc`
- Canonical repository: `MASSIVEMAGNETICS/Image-Fusion`
- Canonical commit inspected: `e098decd42c330a2170a00cff2ce851d086611d6`

## Verification evidence

The repositories normalize to the same lineage name (`imagefusion`) and share exact Git blobs:

- `index.html`: `a71ec73e6113a21e4b7e4416eec4f2f399612fe5`
- `vite.config.ts`: `980af20039d6207eb4279c7d78d2775d38eda635`

The source repository is a flat AI Studio snapshot. Its `README.md` contains the same local-run instructions that appear in the canonical repository's `image_fusion/README.md`; the canonical README extends those instructions with Docker deployment.

The source `index.tsx` implements five blend modes (`Fuse`, `Sample`, `Reffer`, `Smash`, `Mash`). The canonical `image_fusion/index.tsx` retains those modes and adds `Cinematic Fusion`, `Chrono-Clash`, `Quantum Flux`, `Fractal Fusion`, `Neural Dreamscape`, `Kaleidoscope`, and `Aurora Bloom`, together with a dedicated mode-aware prompt generator.

The canonical repository also contains production/package assets absent from the source snapshot:

- `image_fusion/Dockerfile`
- `image_fusion/nginx.conf`
- `image_fusion/.dockerignore`
- `image_fusion/package-lock.json`

Neither inspected tree contains a license file, so this consolidation record introduces no cross-license merge.

## Source-exclusive material intentionally not ported

The source tree contains `.env.local` at blob `be86fc11ae3d9fbf392091d4adf7e9c2ba2bf05e`. Its complete value is only the placeholder configuration `GEMINI_API_KEY=PLACEHOLDER_API_KEY`; importing an environment file into the canonical repository would add no functional value and would establish a bad secret-management precedent.

The source versions of `index.tsx`, `metadata.json`, `package.json`, `tsconfig.json`, `.gitignore`, and `README.md` have different blob hashes, but the inspected canonical versions are later/evolved forms rather than missing independent modules. They are therefore preserved by immutable source commit reference instead of copied over or duplicated.

## Safety result

- Unique functional source files requiring import: **0**
- Existing canonical files overwritten: **0**
- Source repository mutations: **0**
- Source history preserved by commit SHA: **yes**
- Canonicalization confidence: **high**

The source repository should remain untouched until a separate human-reviewed lifecycle decision is made. This record is sufficient for the consolidation controller to stop repeatedly treating the pair as unresolved while preserving the source as evidence.
