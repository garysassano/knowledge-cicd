# Agent Instructions

This repository collects CI/CD knowledge as independent topics under `topics/<topic>/`.

## Route by task

- Rust/Cargo CI caching, compiler caches, runner-provider cache features: [`topics/cargo-cache/`](topics/cargo-cache/AGENTS.md).
- GitHub Actions workflow examples, general runner behavior, and RunsOn as a runner (upgrades, labels, isolation): [`topics/github-actions/`](topics/github-actions/AGENTS.md).

Read the topic's `AGENTS.md` before editing it; its rules and validation commands apply only inside that topic.

## Layout

- `README.md`: index of topics; add a row when adding a topic.
- `news/`: announcement inboxes filtered daily from `garysassano/news-archive` through `news/filters.yaml` by the shared inbox workflow in `news-archive`; each filter names the topic docs it marks as documented. Validate them with `../news-archive/inbox/check.sh --news-dir news`.
- `.github/workflows/`: `ci.yml` lints the root and the github-actions topic, `cargo-cache.yml` runs that topic's checks when it changes, plus the news sync and the Actions lockfile check.

## Validation

Run `biome check .` and `mise run lint:workflows` from the repository root, plus the topic's own checks. Biome covers the root files and the github-actions topic; the cargo-cache topic and the generated `news/` tables keep their own formatting.

## Style

Write one sentence or paragraph per line and never hard-wrap prose. Never commit credentials, account IDs, organization-specific runner labels, or private repository details.
