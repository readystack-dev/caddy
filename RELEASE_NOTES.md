# Caddy v2.11.9 — ReadyStack release `v2.11.9-CE-ubuntu24.04-r6`

Generated 2026-12-17 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/caddy:v2.11.9-CE-ubuntu24.04-r6` (linux/amd64). Index digest `sha256:478e4ca7e778912eb7d71f9f3e605436a579f72a023a6c497ee811fc4deab2d3` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:fc6b3b4b6c9b963ca0175b2a99716e385ae1427fe163a6cbe86c01f5087aebb5` [`TARGET_DIGEST.txt`].
- **Upstream:** Caddy v2.11.9 built from source at `v2.11.9` of https://github.com/caddyserver/caddy — upstream notes: https://github.com/caddyserver/caddy/releases/tag/v2.11.9 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `caddy`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v2.11.9-CE-ubuntu24.04-r5`.

## What changed in this release

- Upstream version unchanged (v2.11.9); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` raised from upstream's `v0.57.0` to at least `v0.58.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` raised from upstream's `v0.60.0` to at least `v0.62.0` (shipped: `v0.64.0`)
  - `golang.org/x/sys` raised from upstream's `v0.48.0` to at least `v0.49.0` (shipped: `v0.50.0`)
  - `golang.org/x/text` raised from upstream's `v0.42.0` to at least `v0.43.0` (shipped: `v0.44.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.83.2` (shipped: `v1.83.2`)
  - `github.com/klauspost/compress` raised from upstream's `v1.20.1` to at least `v1.20.3` (shipped: `v1.20.3`)
- Caddy v2.11.9 is unchanged from the release this supersedes (v2.11.9-CE-ubuntu24.04-r5); this release rebuilds it. Changes: golang.org/x/net moves from 0.62.0 to 0.64.0 (CVE-2026-97044, CVE-2026-97047). Settings, ports and data volumes are those of v2.11.9-CE-ubuntu24.04-r5: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-17)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `caddy` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/caddy:v2.11.9-CE-ubuntu24.04-r6` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:fc6b3b4b6c9b963ca0175b2a99716e385ae1427fe163a6cbe86c01f5087aebb5`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /health` (200), `GET /config/` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **low** (ReadyStack package): Security report: Lists the enforced golang.org/x/net floor as v0.62.0 instead of the v0.64.0 floor enforced by Dockerfile.vendor:46 and recorded in PINS.md:122. [`RSD-caddy-d865e7313e`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): Lists the enforced golang.org/x/net floor as v0.62.0 rather than v0.64.0, contradicting '(shipped: v0.64.0)', RELEASE_NOTES.md:24, Dockerfile.vendor:46, and PINS.md:122. [`RSD-caddy-2596f0c2fe`]

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/caddy:v2.11.9-CE-ubuntu24.04-r6
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

