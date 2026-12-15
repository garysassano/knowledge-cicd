# Maintenance Checklist

Use this checklist when refreshing the archive or copying its examples into a live repository. For new material, first follow the [ingestion checklist](../README.md#ingesting-new-information), including applicability, ownership, storage mapping, and source status.

## Decisions

- When a conclusion in [`docs/decisions/README.md`](../decisions/README.md) changes, append the prior conclusion to [`docs/decisions/history.md`](../decisions/history.md) before overwriting it, including what changed and the evidence or upstream change that prompted it.
- After updating a decision, update the brief summaries that link to it: the root `README.md`, `docs/quickstart.md`, `AGENTS.md`, and any approach page status field.

## Example Versions

- Check current GitHub-owned action majors for `actions/checkout`, `actions/cache`, `actions/upload-artifact`, and `actions/download-artifact`.
- Keep non-GitHub actions intentionally pinned or floating by policy. For example, this archive keeps `Swatinem/rust-cache@v2` and `dtolnay/rust-toolchain@stable` because those are the intended upstream interfaces.
- Re-check the released `runs-on/action@v2` metadata, `Mozilla-Actions/sccache-action`, and the selected `sccache` binary version before changing the compiler-cache or sticky-disk examples.
- Re-check `jdx/mise-action` inputs and cache-key behavior when changing mise setup examples.
- Re-check where inline `mise_toml` is written and where later build steps run; config discovery is path-sensitive.
- Run `jactionlint examples/workflows/*.yml`.
- Parse all example YAML files after edits.

## Cargo Cache Semantics

- Re-check `Swatinem/rust-cache` release notes before changing the recommendation, especially around target keys, `cache-workspace-crates`, incremental state, and save cleanup behavior.
- Re-check whether the input-only post step still traverses configured target directories on an eligible save even though `cache-targets: false` excludes them from the archive.
- Re-check the [freshness watchlist](../research/cargo-freshness-alternatives.md), including the exact configuration gate, stable-release status, and build-script coverage. Re-check the official [Cargo checksum freshness documentation](https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#checksum-freshness) and [tracking issue](https://github.com/rust-lang/cargo/issues/14136) before changing source-mtime guidance.
- Keep the source-keyed target-cache workaround documented until upstream target keys include workspace source state or an equivalent mechanism exists.
- When using source-keyed target caches, hash source state with the resolved `rustc -Vv` identity, include a manual namespace for remaining build-command semantics, for example `locked-v1-<source-and-compiler-hash>`, and bump the namespace after changing build flags, target triples, profiles, features, or wrappers.
- Do not add a source-independent fallback for a full target archive. Use separate restore/save actions when one trusted canonical writer is required.
- Also bump the target-key namespace after changing setup semantics that affect Cargo's environment, such as moving `MISE_DATA_DIR`, `MISE_RUSTUP_HOME`, cached worktrees, cached target directories, switching from Rust/Zig installer actions to mise, or changing Cargo helper installation backends.
- Prefer `--locked` for CI artifact builds. Do not switch to `--frozen` / `--offline` with `rust-cache` unless complete local registry/index state is known to be restored.
- Prefer `mise-action` with inline `mise_toml` for stable setup tools such as Zig, Rust targets, `cargo-lambda`, `trunk`, and `cargo-binstall`; do not rely on `rust-cache cache-bin=true` as the only cache for those tools when setup time matters.
- Prefer a cached source worktree under `$GITHUB_WORKSPACE`, such as `cached-worktree/app`, so mise can discover `$GITHUB_WORKSPACE/mise.toml` without `MISE_OVERRIDE_CONFIG_FILENAMES`.
- Do not add `depends = ["rust", "cargo-binstall"]` to Cargo-backed mise tools as a workaround for shim/config discovery failures. Fix the config path instead.
- Preserve the [canonical compatibility rule](../concepts/cargo-path-coverage.md#compatibility-rule-canonical) against mixing full filesystem snapshots with `rust-cache` on the same `target/` or `$CARGO_HOME` paths.
- For every whole-target archive, record compressed bytes, target bytes, file count, restore/save time, and exact/partial hit state. Save restrictions, larger capacity, shorter retention, and key rotation do not prune the active object.

## Platform Guidance

- Keep RunsOn Magic Cache, the agent's `remote_cache`, direct S3 `sccache`, sticky-disk, support-transition, and current-version checks in [`docs/deployments/runs-on/README.md`](../deployments/runs-on/README.md). Before relying on `remote_cache`, confirm the stack runs a released RunsOn v3.6.0 or newer and recheck whether the agent's key/value cache honours `If-Match` and `If-None-Match`.
- Verify the RunsOn stack is v3.2.0 or newer before testing sticky disks.
- Set `sticky_wait_timeout` explicitly; documentation and released action metadata agreed on `15m` at the 2026-12-12 review. Recheck the [versioned failure states](../reference/runson-cache-and-disk-details.md#sticky-disk-failure-boundary): explicit unavailability, missing configuration, invalid mounts, and timeout need separate assertions.
- Check the [RunsOn provider source map](../providers/runs-on.md), including the dedicated sccache README, Rust guide, storage capabilities, provider blog posts, and [website/release differences](../reference/runson-cache-and-disk-details.md#website-and-release-differences). Distinguish default-branch code, open PRs, the released action tag, and the deployed stack; verify release metadata through the live API when search caches lag.
- Re-check snapshot initialization settings/costs, Flex/Fleet and OS availability, both independent isolation flags, and the Flex label rules (v3.8.0+) before copying provider examples. From v3.7.0 both isolation flags default to on, but CloudFormation updates keep a stack's current values, so read the deployed values rather than the template default.
- Re-check sticky lineage, default-branch fallback, concurrency, inactive expiry, free-space/inode warnings, automatic reset, and failure/cancellation behavior.
- Re-check the [sticky Git modes](../reference/runson-cache-and-disk-details.md#sticky-git-checkout-mode): mirror scope, the rule that they run before checkout, the separate invocation for workspace-relative records, `token` handling, and whether Cargo Git fetches go through the global `insteadOf` rewrite.
- Treat Magic Cache protocol isolation and direct S3 IAM as separate boundaries. `SCCACHE_S3_RW_MODE=READ_ONLY` is not a substitute for an IAM-enforced read-only runner role.
- Confirm lifecycle and inventory against the actual RunsOn S3 backend; do not assume GitHub cache API commands expose every third-party backend object.
- Keep the RunsOn v3 migration separate from a Rust cache canary, with a parallel-stack test and an explicit rollback path.

## Compiler wrappers and research

- Keep named implementations and comparisons in [Tools](../tools/README.md), provider capabilities and blog posts in [Providers](../providers/README.md), and unstable features in [Research](../research/README.md). Preserve source URLs when reorganizing and label untested products explicitly. An open-source client and a hosted backend have separate applicability boundaries.
- Record mbx binary, action version, and GitHub payload mode separately. The current action's `target` default is a different mechanism from `objects`; recheck these inputs before reproducing old compiler-object trials. For native remotes inside a container, also forward the real CI trust context used by MBX's effective write policy and keep IAM authorization separate.
- Keep same-job reuse separate from fresh-runner restore/export, and do not infer compiler reuse from an exact archive hit.
- Recheck the version of OpenDAL embedded in the tested sccache binary before carrying a fixed upstream limitation forward. Record changed release status in the [implementation reference](../reference/compiler-cache-implementation.md) and decision history.
- Keep proposed inputs, drain APIs, gateways, readiness/index formats, and storage tiers under research until implemented and qualified. Numeric promotion budgets are proposals, not benchmark results.
- Run `python scripts/check_docs.py` after moving or splitting pages to check local Markdown paths/anchors and JSONL identity/accounting. Preserve evidence records and provider URLs; review claim status and example YAML separately. The checker validates structure, not source truth or sanitization.

## Archived AWS Experiments

- Re-check current S3 Files docs before using the S3 Files page for new experiments.
- Re-check `runs-on/snapshot` inputs and snapshot identity behavior before copying the snapshot example.
- Keep credential scrubbing guidance on any snapshot layout that places `$CARGO_HOME` under the snapshot root.
- Keep snapshot and S3 Files local action examples generic; do not reintroduce app-specific names, secrets, or runner labels.

## Evidence Hygiene

- Keep test setup, observations, measurements, interpretation, and limitations in focused pages under `docs/evidence/`.
- Link approach pages to evidence instead of duplicating result tables and timings.
- Do not maintain a chronological experiment diary; retain only findings that affect a current model, decision, procedure, or evidence record.
- Keep diagnostic procedures in `docs/operations/diagnosing-rebuilds.md`.
