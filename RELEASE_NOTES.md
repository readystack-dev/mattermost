# Mattermost v12.1.1 — ReadyStack release `v12.1.1-CE-ubuntu24.04-r1`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/mattermost:v12.1.1-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:0629d9f6b71d7374bce85d2dad9158d15bbeaed434d091346372f4af73f0b387` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:97dae5fc0148430e28f0726602950d2d714c513a23824f55952f609c252d0056` [`TARGET_DIGEST.txt`].
- **Upstream:** Mattermost v12.1.1 built from source at `v12.1.1` of https://github.com/mattermost/mattermost — upstream notes: https://github.com/mattermost/mattermost/releases/tag/v12.1.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `mattermost`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v12.1.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version v12.1.0 → v12.1.1.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.57.0` (shipped: `v0.58.0`)
  - `google.golang.org/grpc` raised from upstream's `v1.84.0` to at least `v1.85.0-dev.0.20260825072537-93e31b48545e` (shipped: `v1.85.0-dev.0.20260825072537-93e31b48545e`)
  - `golang.org/x/net` raised from upstream's `v0.58.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.19.2` to at least `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/andybalholm/brotli` at least `v1.2.7`: not raised, upstream already pins `v1.2.7` (shipped: `v1.2.7`)
- This release moves Mattermost from 12.1.0 to 12.1.1, a newer release of upstream's 12.1.x line, which upstream describes as containing medium-severity security fixes. Among its changes: plugin signature checks use ProtonMail's go-crypto OpenPGP package instead of golang.org/x/crypto/openpgp and refuse SHA-1 signatures, and some environment settings in the System Console can be changed only with the manage_system permission. Upstream's release notes list what changed: https://github.com/mattermost/mattermost/releases/tag/v12.1.1. 12.1.1 adds no database migration. The image's Ubuntu 24.04 packages are brought to the archive's current versions when it is built, which includes OpenSSL 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of the release this supersedes (v12.1.0-CE-ubuntu24.04-r2): replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `mattermost` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The first account created on a new server becomes the System Admin without an invitation. Create it before exposing the port.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:97dae5fc0148430e28f0726602950d2d714c513a23824f55952f609c252d0056`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /api/v4/system/ping` (200), `GET /api/v4/config/client?format=old` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-mattermost-1b4e61fc69`]
- **low** (ReadyStack package): Admin handbook: Round-1 minor not corrected: restore step 6's block still begins with the stop/rm that step 1 already ran, so the first command fails and, in a script with set -e, stops the procedure before docker… [`RSD-mattermost-c84b732a77`] (carried from `v12.1.0-CE-ubuntu24.04-r1`, recorded there as `RSD-mattermost-801d3631a2`)

## Defects fixed

- 19 problems found before release and fixed before it shipped (19 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

