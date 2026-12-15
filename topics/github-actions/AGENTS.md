# Agent Instructions: GitHub Actions

This topic is a reference library of copyable GitHub Actions workflow patterns and notes on how runners behave.

- Keep `README.md` as the single navigation page for `examples/` and the notes beside it.
- Every workflow file under `examples/` must pass `jactionlint` and `biome check .` (run from the repository root), as enforced by the repository's `.github/workflows/ci.yml`.
- Runner behavior that affects caching on a specific provider belongs in the cargo-cache topic's provider pages; general runner behavior (disks, mounts, cleanup, preinstalled software) belongs in `runners.md`, and RunsOn's own runner behavior (stack upgrades, labels, isolation settings, release changes) in `runs-on.md`.
- Keep top-level `permissions: { contents: read }` and scope write or `id-token: write` permissions to individual jobs; set `persist-credentials: false` on `actions/checkout`.
- Verify upstream action and provider releases before bumping versions; never leave broken paths, dead triggers, or duplicate steps in examples.
- Never commit credentials, account IDs, organization-specific runner labels, or private repository details.
- Write one sentence or paragraph per line in Markdown and never hard-wrap prose. Biome formats Markdown and YAML (`biome check --write .`).
