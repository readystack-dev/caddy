[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fcaddy-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/caddy) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/caddy)](https://hub.docker.com/r/readystack/caddy)

# Caddy: ReadyStack build kit

The offline build kit for the Docker image `readystack/caddy:v2.11.9-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v2.11.9-CE-ubuntu24.04-r5](https://github.com/readystack-dev/caddy/releases/tag/v2.11.9-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/caddy:v2.11.9-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/caddy/tags), manifest digest `sha256:49e15bdbf7303588c4e423c9cc4f84a28e9738d82a5b0d59b0a4846baa77c870`
- Product page: https://readystack.dev/products/caddy
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=caddy

## The image

Single container, single static binary, foreground process. No sidecars, no DB.

## Who uses Caddy and why

Developers and system administrators who serve websites, APIs and apps and want HTTPS without handling certificates by hand.

Caddy is a web server and reverse proxy with HTTPS on by default: it gets and renews certificates for public names and runs its own local certificate authority for internal names.

A typical use: A small team runs several web apps on one server. A short Caddyfile puts each app behind its own domain name as a reverse proxy; Caddy obtains and renews the certificates and redirects plain HTTP to HTTPS, so nobody copies certificate files around or tracks expiry dates.

From the upstream project's own description: https://github.com/caddyserver/caddy, https://caddyserver.com/docs/, https://caddyserver.com/docs/automatic-https.

Caddy is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v2.11.9-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/caddy/releases/tag/v2.11.9-CE-ubuntu24.04-r5): `ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r5.tar.gz` (440.5 MB), SHA-256 `19b51d89fcfbbadcd31ff73d3d0cefe9dfa64de20c8d8c1a14d768643f96e9e1`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r5.tar.gz
cd v2.11.9-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-caddy-v2.11.9-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/caddy/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
