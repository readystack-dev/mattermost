# Mattermost v12.1.0 — ReadyStack release `v12.1.0-CE-ubuntu24.04-r2`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/mattermost:v12.1.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:e79edc48ad0680bce3c50d81c23cfe0dd986422f8b07c70e50dbeb50abb5aa5b` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:a29f8b2fbbf85f315af530742df6966dc1bba12df6d3c2e0290ed5aad66cc26c` [`TARGET_DIGEST.txt`].
- **Upstream:** Mattermost v12.1.0 built from source at `v12.1.0` of https://github.com/mattermost/mattermost — upstream notes: https://github.com/mattermost/mattermost/releases/tag/v12.1.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `mattermost`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v12.1.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v12.1.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.57.0` (shipped: `v0.58.0`)
  - `google.golang.org/grpc` raised from upstream's `v1.84.0` to at least `v1.85.0-dev.0.20260825072537-93e31b48545e` (shipped: `v1.85.0-dev.0.20260825072537-93e31b48545e`)
  - `golang.org/x/net` raised from upstream's `v0.58.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.19.2` to at least `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/andybalholm/brotli` at least `v1.2.7`: not raised, upstream already pins `v1.2.7` (shipped: `v1.2.7`)
- Mattermost v12.1.0 is unchanged from the release this supersedes (v12.1.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: libexpat1 moves from 2.6.1-2ubuntu0.7 to 2.6.1-2ubuntu0.8 (USN-9276-1); libicu74 moves from 74.2-1ubuntu3.1 to 74.2-1ubuntu3.2 (UBUNTU-CVE-2025-5222); libsasl2-2 moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1); libsasl2-modules-db moves from 2.1.28+dfsg1-5ubuntu3.1 to 2.1.28+dfsg1-5ubuntu3.2 (USN-9275-1). Settings, ports and data volumes are those of v12.1.0-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `mattermost` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The first account created on a new server becomes the System Admin without an invitation. Create it before exposing the port.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:a29f8b2fbbf85f315af530742df6966dc1bba12df6d3c2e0290ed5aad66cc26c`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /api/v4/system/ping` (200), `GET /api/v4/config/client?format=old` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-mattermost-f13809d3d3`]
- **low** (ReadyStack package): Admin handbook: Round-1 minor not corrected: restore step 6's block still begins with the stop/rm that step 1 already ran, so the first command fails and, in a script with set -e, stops the procedure before docker… [`RSD-mattermost-df27e49870`] (carried from `v12.1.0-CE-ubuntu24.04-r1`, recorded there as `RSD-mattermost-801d3631a2`)

## Defects fixed

- 1 problem found before release and fixed before it shipped (1 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

