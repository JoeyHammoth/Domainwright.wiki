# Maintaining on a game update

The `watch-game-update` workflow probes Steam every six hours and opens a `game-update` issue when the build id changes.

## Procedure

0. **First signal: the tooltip dry-run.** Load a save, open **Domain Limit...**, hover all four delta options, click one, then grep `error.log` for `dlc_`. Any line there means a reachable `limit` reads a variable the dry-run pass cannot see; see section 11 of `docs/game-internals.md`.
1. Read the `game-update` issue; it records the new build id and the last verified one.
2. Run **validate** (`validate.yml`) on the self-hosted runner against the new build. Fix every new ck3-tiger report; add a baseline entry only with a written justification.
3. Run the runtime checklist (`tests/runtime/checklist.md`), at minimum R1–R9 and R16.
4. Run a smoke subset of the AI protocol (`tests/ai/protocol.md`) and record the result.
5. If everything passes:
   - bump `.github/known_build.txt`;
   - bump `supported_version` in `mod/descriptor.mod` and `supported_game_version` in `mod/.metadata/metadata.json`;
   - update `CHANGELOG.md`;
   - tag a release.
6. If something breaks: label the issue `breaking`, say so on the Workshop page, fix, and repeat.

## Why the validator is self-hosted

ck3-tiger needs the vanilla files, which cannot be published. The job runs only on manual dispatch and on pushes to `main`, never on pull requests from forks. No runner is registered yet, so the workflow is manual-only until one is.
