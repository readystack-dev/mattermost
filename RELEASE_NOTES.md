# Mattermost v12.1.1 — ReadyStack release `v12.1.1-CE-ubuntu24.04-r4`

Generated 2026-12-18 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/mattermost:v12.1.1-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:30673b1426a71e560ac4bca5ea0ea02004f7e9d27d153b9a73dcabe4211d97ec` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:ba5060a807e2c04f643a4f0bc4f55264d4ec164b2494571452b2bf8a0a09e8a1` [`TARGET_DIGEST.txt`].
- **Upstream:** Mattermost v12.1.1 built from source at `v12.1.1` of https://github.com/mattermost/mattermost — upstream notes: https://github.com/mattermost/mattermost/releases/tag/v12.1.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `mattermost`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v12.1.1-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (v12.1.1); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.57.0` (shipped: `v0.60.0`)
  - `google.golang.org/grpc` raised from upstream's `v1.84.0` to at least `v1.85.0-dev.0.20260825072537-93e31b48545e` (shipped: `v1.85.0-dev.0.20260825072537-93e31b48545e`)
  - `golang.org/x/net` raised from upstream's `v0.58.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` raised from upstream's `v1.19.2` to at least `v1.20.2` (shipped: `v1.20.2`)
  - `github.com/andybalholm/brotli` at least `v1.2.7`: not raised, upstream already pins `v1.2.7` (shipped: `v1.2.7`)
- Mattermost v12.1.1 is unchanged from the release this supersedes (v12.1.1-CE-ubuntu24.04-r3); this release rebuilds it. Changes: curl moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (UBUNTU-CVE-2026-8926); libcurl3t64-gnutls moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (UBUNTU-CVE-2026-8926); libcurl4t64 moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.17 (UBUNTU-CVE-2026-8926); libperl5.38t64 moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl-base moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1); perl-modules-5.38 moves from 5.38.2-3.2ubuntu0.8 to 5.38.2-3.2ubuntu0.9 (USN-9884-1). Settings, ports and data volumes are those of v12.1.1-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-18)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `mattermost` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The first account created on a new server becomes the System Admin without an invitation. Create it before exposing the port.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:ba5060a807e2c04f643a4f0bc4f55264d4ec164b2494571452b2bf8a0a09e8a1`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (3 authored, 2 kept in the suite; 1 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /api/v4/system/ping` (200), `GET /api/v4/config/client?format=old` (200); the suite checks nothing else.
- 1 further authored check was not exercised and is not counted above: it (`GET /`) was answered with the same page the build's test container served for a made-up path, so it could not show the path exists (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-mattermost-a706ea5211`]
- **low** (ReadyStack package): Admin handbook: Round-1 minor not corrected: restore step 6's block still begins with the stop/rm that step 1 already ran, so the first command fails and, in a script with set -e, stops the procedure before docker… [`RSD-mattermost-5770f3b8a5`] (carried from `v12.1.0-CE-ubuntu24.04-r1`, recorded there as `RSD-mattermost-801d3631a2`)

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

