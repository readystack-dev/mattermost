# Provenance — Mattermost (`v12.1.1-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/mattermost/mattermost
- Revision built: `v12.1.1` (commit `e3b9a7f69af5aab484992cbec2f3f98bba40e597`)
- Source tree: `4f689ae6886da71a9f4aa8998bb2690904092a8ec05415d5a40a743cfff5e0b4` over 16334 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796804455` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/mattermost:v12.1.1-CE-ubuntu24.04-r2` — index digest `sha256:036d17b59e2caa7f236c6cd73237e8a06ecf70b21c58bb86162ef283240da5f2` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:5a0a5da337e51b6de9caa258fc5aa1ac601d81f9ed434cda43e3fa700befaeb6` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/mattermost:v12.1.1-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 48 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 3, language runtimes and toolchains 1, dependency versions readystack sets 25, pins in the kit's dockerfiles 9, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-mattermost-v12.1.1-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-mattermost-v12.1.1-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/mattermost/trail/v12.1.1-CE-ubuntu24.04-r2.

