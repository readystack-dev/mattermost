# Provenance — Mattermost (`v12.1.1-CE-ubuntu24.04-r4`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/mattermost/mattermost
- Revision built: `v12.1.1` (commit `e3b9a7f69af5aab484992cbec2f3f98bba40e597`)
- Source tree: `4f689ae6886da71a9f4aa8998bb2690904092a8ec05415d5a40a743cfff5e0b4` over 16334 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797617065` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/mattermost:v12.1.1-CE-ubuntu24.04-r4` — index digest `sha256:30673b1426a71e560ac4bca5ea0ea02004f7e9d27d153b9a73dcabe4211d97ec` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:ba5060a807e2c04f643a4f0bc4f55264d4ec164b2494571452b2bf8a0a09e8a1` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r4`

## Pinned inputs, and why

- 53 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 30, pins in the kit's dockerfiles 9, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-mattermost-v12.1.1-CE-ubuntu24.04-r4.trail.json`, published beside this archive and signed with the release key (`ReadyStack-mattermost-v12.1.1-CE-ubuntu24.04-r4.trail.json.sigstore`), and readable at https://readystack.dev/products/mattermost/trail/v12.1.1-CE-ubuntu24.04-r4.

