# Quickstart

Use this page when you want the current answer without reading the full archive.

## Recommended Default

For GitHub Actions Rust builds, start with:

- A clean local `target/`.
- On GitHub-hosted runners, [`mbx`](tools/mr-boxington.md) through `jdx/mr-boxington-action@v1`. This is the default in my own repositories, such as harsync and omnifob; it is a choice, not the result of a paired benchmark on hosted runners.
- RunsOn Magic Cache with input-only `Swatinem/rust-cache` as the pragmatic default when RunsOn is available.
- No Rust cache as the paired control.
- `CARGO_INCREMENTAL=0` for a later `sccache` comparison.
- `mise-action` when repeated Rust, Zig, or helper-tool setup is material.

This shape is low-risk because it keeps tool setup and dependency downloads reusable without persisting mutable target state. Prefer no Rust cache when input-only setup is effectively tied with normal dependency downloads. On RunsOn, keep Magic Cache isolation on first ([D12](decisions/README.md)); it is the default from v3.7.0, but CloudFormation stacks created earlier keep their current value until it is set. For frequently changing PR workloads, canary `sccache` and Mr. Boxington object mode with mbx 1.15.0, action 1.4.0, and explicit `backend: github` and `github-cache-mode: objects`. In the controlled September 22 retest, mbx 1.15.0 was effectively tied with 1.12.0 on three exact-warm workload samples, restored seven additional actions, and eliminated six native-library bypasses; its workload median was 80.83 seconds versus 93.93 seconds for sccache. On RunsOn, runs-on/action v2.6.0 serves both through the agent with `remote_cache: sccache` and `remote_cache: mbx`, which need RunsOn v3.6.0, released on 2026-11-04. On ruff with 32 vCPUs, `remote_cache: mbx` was fastest cold, warm and on a pull request, while `remote_cache: sccache` beat no cache only when warm ([benchmark](evidence/runs-on-agent-remote-cache-sccache-vs-mbx.md)). Add a separate Cargo-input archive only when dependency-download timing justifies it. Mr. Boxington target mode was faster in an earlier immediate exact-warm pair, but its current package-name pruning is not size-bounded or generation-aware; it remains a narrow stable-workload option until changed-source soak testing rules out the target growth seen in production. The canonical decision record is [Decisions](decisions/README.md).

## Copy The Right Shape

| Need                                                   | Use                                                                                                                                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Clean RunsOn target with optional Cargo-input cache    | [RunsOn Deployment Map](deployments/runs-on/README.md) and [`runs-on-mise-rust-cache.yml`](../examples/workflows/runs-on-mise-rust-cache.yml)                                              |
| Compiler cache through RunsOn Magic Cache              | [Compiler caches through Magic Cache](deployments/runs-on/README.md#compiler-caches-through-magic-cache)                                                                                   |
| Direct S3 compiler-cache canary on a trusted stack     | [`sccache`](tools/sccache.md) and [`runs-on-sccache-canary.yml`](../examples/workflows/runs-on-sccache-canary.yml)                                                                         |
| RunsOn sticky-input or sticky-target canary after v3.2 | [Sticky-Disk Options](deployments/runs-on/README.md#sticky-disk-options)                                                                                                                   |
| Conditional whole-target archive                       | [`Swatinem/rust-cache` with mtime-preserving checkout](approaches/rust-cache-mtime-checkout.md) and [`rust-cache-mtime-checkout.yml`](../examples/workflows/rust-cache-mtime-checkout.yml) |
| Tool setup with Rust, Zig, `cargo-lambda`, or Trunk    | [Mise Tool Setup](operations/mise-tool-setup.md)                                                                                                                                           |
| Phase-level cache and runner comparison                | [Measuring Cache Performance](operations/measuring-cache-performance.md)                                                                                                                   |
| Rebuild diagnosis                                      | [Diagnosing Cargo Rebuilds In CI](operations/diagnosing-rebuilds.md)                                                                                                                       |

## When To Escalate

Use a whole-target archive only when a narrow stable workload has exact source/build lineage, one trusted writer, no broad target fallback, and a small monitored archive whose restore/save is cheaper than recompilation.

After RunsOn v3.2, test sticky Cargo inputs before a custom sticky target. Keep EBS/filesystem snapshots as the highest-fidelity archived alternative when lifecycle complexity is acceptable. Do not use S3 Files for Cargo target no-op state based on this archive's experiments.

## Mental Model

Cargo can skip compilation only when source inputs, source mtimes, workspace paths, target artifacts, dep-info, fingerprints, build-script outputs, dependency source paths, toolchain, flags, profile, features, and relevant environment agree with each other.

The short explanation is [Cargo Freshness Model](concepts/cargo-freshness-model.md). The detailed signal table is [Cargo Freshness Signals](reference/cargo-freshness-signals.md).

For other compiler wrappers, see the [qualified Mr. Boxington approach](tools/mr-boxington.md) and [untested Kache entry](reference/vendor-ci-cache-sources.md#kache-not-tested). Provider documentation and blog posts live in the [ecosystem catalog](reference/vendor-ci-cache-sources.md); proposed RunsOn improvements live under [Research](research/README.md).
