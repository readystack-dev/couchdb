# Apache CouchDB 3.5.3 — ReadyStack release `3.5.3-CE-ubuntu24.04-r6`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/couchdb:3.5.3-CE-ubuntu24.04-r6` (linux/amd64). Index digest `sha256:ade3909d5da1265476cf5b6495ef655be5130f1dbcedfab3c04d3c4dd421fc2a` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:5c0f9725fd886525883a5965f3c3b0eb4a44ea33f9cf893e03344bde3da96ef1` [`TARGET_DIGEST.txt`].
- **Upstream:** Apache CouchDB 3.5.3 built from source at `3.5.3` of https://github.com/apache/couchdb — upstream notes: https://github.com/apache/couchdb/releases/tag/3.5.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `couchdb`.
- **Build:** `source-rebuild-erlang`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `3.5.3-CE-ubuntu24.04-r5`.

## What changed in this release

- Upstream version unchanged (3.5.3); ReadyStack rebuild.
- Apache CouchDB 3.5.3 is unchanged from the release this supersedes (3.5.3-CE-ubuntu24.04-r5); this release rebuilds it. Changes: the image is rebuilt on the current ubuntu:24.04 image (sha256:261d8cb462e9…), which its maintainers updated after 3.5.3-CE-ubuntu24.04-r5 was built on sha256:9c7f200c07e3…. Settings, ports and data volumes are those of 3.5.3-CE-ubuntu24.04-r5: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `couchdb` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/couchdb:3.5.3-CE-ubuntu24.04-r6` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The HTTP API listens on all interfaces (upstream's bind_address = any) over plain http: keep port 5984 on a private network or behind a TLS proxy, or configure CouchDB's own TLS ([ssl] in a local.d .ini). Ports 4369 and 9100 are Erlang distribution: publish them only between cluster nodes, with COUCHDB_ERLANG_COOKIE set to a shared secret.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:5c0f9725fd886525883a5965f3c3b0eb4a44ea33f9cf893e03344bde3da96ef1`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 4 of 4 use cases passed (4 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (ReadyStack package): CVE-2024-9680 in libmozjs-115-0t64 115.10.0-1 is on CISA's Known Exploited Vulnerabilities list — CVE-2024-9680 (https://www.mozilla.org/en-US/security/advisories/mfsa2024-51/) [`RSD-couchdb-ed6c1c1d6c`] (carried from `3.5.3-CE-ubuntu24.04-r1`, recorded there as `RSD-couchdb-a46dba9a5d`)
- **high** (ReadyStack package): CVE-2024-9680 in libmozjs-115-0t64 115.10.0-1 is on CISA's Known Exploited Vulnerabilities list — CVE-2024-9680 (https://www.mozilla.org/en-US/security/advisories/mfsa2024-51/) [`RSD-couchdb-76e650a671`] (carried from `3.5.3-CE-ubuntu24.04-r2`, recorded there as `RSD-couchdb-29438e52be`)
- **low** (ReadyStack package): Docker Hub README: README tells the customer to remove first-start passwords from the env file after setup; with the documented run command and no local.d volume that makes the next container start exit (or reset the… [`RSD-couchdb-94184b7bf1`] (carried from `3.5.3-CE-ubuntu24.04-r2`, recorded there as `RSD-couchdb-0367fb0fc4`)

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/couchdb:3.5.3-CE-ubuntu24.04-r6
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

