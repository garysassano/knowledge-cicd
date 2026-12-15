# Evidence

This category preserves the test setup, observations, and interpretation behind the repository's recommendations. Evidence pages support decisions; they do not own workflow guidance or repeat complete approach descriptions.

## Pages

| Page                                                                                                              | Purpose                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Target archive growth in production](target-archive-growth.md)                                                   | Records anonymized whole-target archive growth, degraded restore/save phases, concurrent-save duplication, and PR timing before and after target caching was disabled.                            |
| [Cache strategy benchmarks](cache-strategy-benchmarks.md)                                                         | Compares no Rust cache, input-only caching, whole-target archives, and S3 `sccache` modes on a representative full workload and a controlled benchmark.                                           |
| [sccache and Mr. Boxington through RunsOn Magic Cache](runs-on-magic-cache-sccache-vs-mbx.md)                     | Compares the unreleased `sccache: true` and `mbx: true` integrations with no cache on RunsOn v3.5.0 with isolation: cold, warm, pull-request and re-run builds, pipelining, storage, and scoping. |
| [sccache and Mr. Boxington through the RunsOn agent's remote cache](runs-on-agent-remote-cache-sccache-vs-mbx.md) | Repeats that benchmark with the released `remote_cache: sccache` and `remote_cache: mbx` on RunsOn v3.6.0-rc.2: cold, warm, pull-request and re-run builds, pipelining, and storage.              |
| [mbx through the RunsOn agent's remote cache](runs-on-remote-cache-mbx-manifests.md)                              | Smoke-tests `remote_cache: mbx` on RunsOn v3.6.0-rc.2: conditional manifest writes and a fresh-runner restore.                                                                                    |
| [sccache and Mr. Boxington through the RunsOn agent on v3.8.0](runs-on-agent-remote-cache-v3-8.md) | Repeats the agent benchmark on released RunsOn v3.8.0 with sccache 0.21.0 and mbx 2.0.1, and traces sccache's cross-runner warm misses. |
| [RunsOn v3.8.0 behavior checks](runs-on-v3-8-checks.md) | Rechecks the agent's conditional manifest writes and the custom snapshot action with sticky-disk isolation off and on, and tries `extras=git-cache` with Cargo Git dependencies. |
| [`mr-boxington` vs `sccache`](mr-boxington-vs-sccache.md)                                                         | Separates same-job, historical path-mapping, corrected mbx 1.11.1, action-transport, native-S3, and mbx 1.15.0 qualification trials.                                                              |
| [Mr. Boxington 1.15 target-mode features](mr-boxington-target-features.md)                                        | Records target adoption, detached collection, statistics latency, incremental-state transport, and enabled sharing behavior without a cross-tool comparison.                                      |
| [Mr. Boxington target mode on Windows](mr-boxington-target-mode-windows.md) | Records a Windows save of a new target entry against Linux with mbx 2.1.0 and action v1.10.0, and that unit-use pruning runs only on Linux. |
| [`Swatinem/rust-cache` vs `runs-on/snapshot`](rust-cache-vs-snapshot.md)                                          | Compares restored Cargo state and repeated-build behavior.                                                                                                                                        |
| [Cached worktree and source-keyed target cache](cached-worktree-and-target-cache.md)                              | Records the source-mtime fix, exact-hit outliers, workaround, and native prototype.                                                                                                               |
| [S3 Files experiment](s3-files.md)                                                                                | Records network-filesystem layouts, timings, setup costs, and interpretation.                                                                                                                     |

## Evidence Rules

- Record the test shape, observed values, interpretation, and limitations.
- Keep current recommendations and tradeoffs in [`docs/approaches/`](../approaches/README.md).
- Keep procedures in [`docs/operations/`](../operations/README.md).
- Keep dense reusable technical detail in [`docs/reference/`](../reference/README.md) when it would make a first-read page heavy.
- Prefer focused evidence records over a chronological experiment diary.

## Page Shape

Evidence pages follow this order: question, test setup or progression, observations, interpretation, limitations, and implications.
