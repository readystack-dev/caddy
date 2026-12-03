# Provenance — Caddy (`v2.11.9-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/caddyserver/caddy
- Revision built: `v2.11.9` (commit `0d98caea58f794f88e709b1bef2880996a471bca`)
- Source tree: `5d2facdc29aac86a8324199b17b926492644473e77c2f6684159598b839ed808` over 740 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796332945` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/caddy:v2.11.9-CE-ubuntu24.04-r4` — index digest `sha256:cc26304421c499822df0b6cb538c8c3f133769ab8555d76a354f313c7f79d6ff` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:cf1269287e54962d4db19f610d7de54a8847f396ca53fbf13e637d7e6bcad12b` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/caddy:v2.11.9-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 38 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 12, pins in the kit's dockerfiles 12, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/caddy/trail/v2.11.9-CE-ubuntu24.04-r4.

