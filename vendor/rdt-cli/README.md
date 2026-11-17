# rdt-cli (vendored for maps-lists)

A patched copy of [rdt-cli](https://github.com/public-clis/rdt-cli) by jackwener, licensed
Apache-2.0 (see `LICENSE`). maps-lists uses it only to search Reddit and read threads during
research. `maps-lists reddit setup` installs it from this folder with `uv tool install`.

Upstream hasn't merged anything since 2026-03-21, and PyPI's 0.4.1 can't search any more. Reddit
answers `www.reddit.com/search.json` with 403 (upstream issue #27).

## Changes from upstream

Based on upstream commit `5e4fb3720d5c174e976cd425ccc3b879d52cac66` (2026-03-21), with these open
PRs merged. Each changed file says so in its first line.

| Upstream PR | Head commit | Change |
|---|---|---|
| #28 | `1735fa6b` | `search` falls back to `api.reddit.com` when `search.json` is 403 |
| #26 | `363afda5` | curl_cffi with Chrome's TLS fingerprint instead of httpx, which Reddit blocks (#13) |
| #16 | `97a6a644` | Reddit cookies from every Chrome/Chromium profile, not only Default (#9, #11) |
| #23 | `9ab71b77` | Chromium's own cookie store; any required cookie instead of a hard-coded name (#9) |

#16 and #23 conflict in `auth.py`. The merge keeps #16's profile scan and adds #23's
`browser_cookie3.chromium` attempt and `REQUIRED_COOKIES` check. The version is `0.4.2+maps.1`,
which lets `maps-lists reddit` tell this copy apart from a PyPI install and replace that one.

Left out on purpose: the upstream `SKILL.md`, `SCHEMA.md`, CI, `uv.lock` (stale after the httpx
swap) and PRs that add ways to write to Reddit (#14, #18, #19, #21). maps-lists can't reach rdt's
vote, comment or subscribe commands anyway (`src/reddit.ts` passes only search and read).

## Updating

Bump the `+maps.N` in `pyproject.toml`, `rdt_cli/__init__.py` and `RDT_VERSION` in
`src/reddit.ts` together. The `npm test` check fails if they differ. Tests:
`uv run --with pytest --with-editable . pytest -q` in this folder (CI runs them).
