# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## betterTogether

Critical matches: 3 → 0. Remaining counts: {"HIGH": 23, "MODERATE": 27, "LOW": 9}.
Updates: cross-spawn, websocket-driver.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "betterTogether",   "manifest_sha256": "26657243310a3019a16599604524005e643996662f144c8c1028741c3d0f8c6a",   "lock_sha256": "1896c8c6635c6fe4153a7618f940cc64769bb1f532888b8e9e0aee904c853752",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
