# wang-font agent guidance

## Ultra-clear text / 文字超高清优先，不为性能牺牲清晰度

- Never trade text fidelity for speed, memory, power or download size. Preserve font units, signed metrics, face indices and offsets exactly. Never pre-round to device pixels in this parser, truncate metrics, substitute another face or bypass input validation as a fast path.
- Keep this metadata library distinct from its consumers. A successful parse is not proof of shaping, hinting, glyph coverage or visual quality. In renderers, rasterize at the final physical density and phase, rebuild on size or DPI changes and never blur or enlarge cached small text. Optimize caching and batching, not fidelity.
- For changes affecting layout inputs, compare the selected face and metrics with independent known values including negative descenders and nonzero collection faces. For downstream visual claims require native-size comparisons of small Latin, CJK, punctuation and digits at fractional and high DPI, in development and packaged builds. Record the exact face, size, scale, backend, differences and gaps. Do not ship known regressions.

## Git and push / 提交与推送

- Verify the intended remote, visibility, branch and authorization. Keep changes focused, stage only reviewed paths, inspect the staged diff and run `git diff --cached --check`. Never force-push or move a published tag.
- Before pushing code, run the affected checks from [the repository skill](.agents/skills/wang-font/SKILL.md) with the exact dependency lock and explicit stock mode. Record results and unverified scopes in the PR; review before merging. For docs-only changes verify links, scope and unchanged dependency pins. Verify the remote commit after push. A push is not a release.
- Use synthetic or explicitly licensed examples. Never commit private consumer details, user text, local paths, raw logs, caches, binaries or unlicensed font data. Include provenance and notices when authorized assets or dependencies change.

## Repository workflow

- Load [the repository skill](.agents/skills/wang-font/SKILL.md) before changing or consuming this library. It contains exact API routing, known bounds, source pin and targeted validation.
- Follow Wang canonical `const` / `var`, `@Test`, PascalCase names and exact import paths where the current compiler supports them.
- Prefer local incremental checks; reuse the configured shared dependency cache. Keep logs, temporary fixtures and generated build data out of commits. Do not assume authority to contact an external service or push unrelated files.
- Update the skill when public APIs, failure semantics, dependencies, or verification commands change.

<!-- wang-cwang-policy:v2 -->
## Native dependency policy

- Default validation and final acceptance for every official Wang library/feature, including optional TLS, H2, H3 and QUIC, require explicit `CWANG=0` with compiler-shipped verified target providers. No user-installed external archive, native library or C toolchain for official features. Prefer only affected VM/WBC or supported stock native tests.
- Never silently set `CWANG=1` or retry using a hosted toolchain after a stock failure. Unset transitional behavior or a link-only artifact is not proof of stock native execution. Report unsupported targets and actual gaps honestly.
- `CWANG=1` is restricted to an explicitly selected user-supplied foreign C ABI, dynamic library or external provider. Current official adapters that still need a separately supplied archive may have explicitly selected `CWANG=1` transitional compatibility receipts only; this is not final/default acceptance. Keep exact pins and do not broaden runtime/platform claims.
<!-- /wang-cwang-policy:v2 -->
