# Provenance — Mattermost (`v12.1.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/mattermost/mattermost
- Revision built: `v12.1.0` (commit `243e3d0135203ab9166fe8f2873b07f697b06fd4`)
- Source tree: `0464dec4f7d6a3bb3884c97aa564968bd37af6103511463f9b59afb3dbd34d1e` over 16329 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1795614458` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/mattermost:v12.1.0-CE-ubuntu24.04-r1` — index digest `sha256:0b0ccb2442827da760563e8909fef180d90f431d20a2a041b4f5562c706b4f46` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:3d764d35937f52457badc89679f26278b3b560fd59025a57ae7dabbc45b5bfee` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 37 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 15, pins in the kit's dockerfiles 9, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-mattermost-v12.1.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-mattermost-v12.1.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/mattermost/trail/v12.1.0-CE-ubuntu24.04-r1.

