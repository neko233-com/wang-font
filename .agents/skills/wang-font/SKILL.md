---
name: wang-font
description: "Probe TTF/OTF/TTC table directory and supported font metrics."
---

<!-- wang-library-agent-skill:v1 -->
# wang-font

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-font`, manifest version `0.1.0`, entry `src/Font.wang`.
- Source revision: `101e42f4508efaf248a7e36dbc2213fa262911cf` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: ByteCodec. Exact current lock `e5fda831df8bcdfb8f518cdf58fb2223ad042fce`. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Font.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Font = { git = "https://github.com/neko233-com/wang-font", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Font;`. Do not silently update an existing lock.

## Choose the API

`Parse` / `ParseFace`

- Check `Ok`; `Parse` chooses face0, `ParseFace` uses the exact TTC v1/v2 face index. Collection table offsets stay absolute. Reject malformed hex, bad face/header/record ranges and duplicate or undersized required metric tables; no complete checksum/outline validation. Use tiny synthetic headers.

## Boundaries

- Not font rasterization, shaping, glyph outlines or complete OpenType validation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Font.test.wang`.
- Example from repo root: `wang test tests/Font.test.wang --strict -j 1` and `wang test tests/Font.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
