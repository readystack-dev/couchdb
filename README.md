[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fcouchdb-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/couchdb) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/couchdb)](https://hub.docker.com/r/readystack/couchdb)

# Apache CouchDB: ReadyStack build kit

The offline build kit for the Docker image `readystack/couchdb:3.5.3-CE-ubuntu24.04-r12`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [3.5.3-CE-ubuntu24.04-r12](https://github.com/readystack-dev/couchdb/releases/tag/3.5.3-CE-ubuntu24.04-r12)
- Image: [`docker.io/readystack/couchdb:3.5.3-CE-ubuntu24.04-r12`](https://hub.docker.com/r/readystack/couchdb/tags), manifest digest `sha256:39c3af2bbf100842aa3023069933470962365fec69a1e8af6a63dd03d994145e`
- Product page: https://readystack.dev/products/couchdb
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=couchdb

## The image

A single container running one CouchDB node as the non-root user couchdb (uid 5984) under tini, with upstream's docker-entrypoint.sh. Databases live in /opt/couchdb/data; configuration in /opt/couchdb/etc (default.ini, default.d/10-docker-default.ini, local.ini, local.d/docker.ini written by the entrypoint). The HTTP API and the Fauxton web UI (/_utils) are on port 5984; 4369 and 9100 are for clustering. Logs go to the container's output. There is no sidecar.

Apache CouchDB is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [3.5.3-CE-ubuntu24.04-r12 release](https://github.com/readystack-dev/couchdb/releases/tag/3.5.3-CE-ubuntu24.04-r12): `ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.tar.gz` (430.9 MB), SHA-256 `a026ba12e3dab4795c8fb9a54987eb44e7bec7e4d48f240612c310ba74bc9615`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.rebuild.json.sigstore ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.tar.gz
cd 3.5.3-CE-ubuntu24.04-r12
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/couchdb/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
