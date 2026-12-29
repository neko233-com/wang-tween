---
name: wang-tween
description: "Sample Wang easing functions and deterministic keyframe tracks."
---

<!-- wang-library-agent-skill:v1 -->
# wang-tween

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-tween`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `e618c96ea22c8e7259652905e7ee3c75ec5809cd` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `tween = { git = "https://github.com/neko233-com/wang-tween", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import tween;`. Do not silently update an existing lock.

## Choose the API

`Ease`, `Lerp`, `NewTrack`, `Linear`, `BounceOut`

- Choose easing name and time range, add keys in checked order and sample deterministic track times.

## Boundaries

- Scalar/keyframe helper, not full animation graph, editor or GPU rendering.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Fixture.test.wang`, `tests/Resources.test.wang`, `tests/Tween.test.wang`.
- Example from repo root: `wang test tests/Fixture.test.wang --strict -j 1` and `wang test tests/Fixture.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
