# Provenance — Apache CouchDB (`3.5.3-CE-ubuntu24.04-r12`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/apache/couchdb
- Revision built: `3.5.3` (commit `7a1f97558cea50d7e79604c3f0707d4adfad3708`)
- Source tree: `bc80e8228ac6505f45587d14b5ab2e935dc5164e58db5a3694af9063e0cd747b` over 1514 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-erlang`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797614795` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/couchdb:3.5.3-CE-ubuntu24.04-r12` — index digest `sha256:39c3af2bbf100842aa3023069933470962365fec69a1e8af6a63dd03d994145e` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:b88c66d09ab28fea8714c8f5a4c3188aa41792ac82134c834a09bd74fdaba1e6` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/couchdb:3.5.3-CE-ubuntu24.04-r12`

## Pinned inputs, and why

- 30 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 1, language runtimes and toolchains 2, dependency versions readystack sets 13, pins in the kit's dockerfiles 5, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.trail.json`, published beside this archive and signed with the release key (`ReadyStack-couchdb-3.5.3-CE-ubuntu24.04-r12.trail.json.sigstore`), and readable at https://readystack.dev/products/couchdb/trail/3.5.3-CE-ubuntu24.04-r12.

