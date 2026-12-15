# Decision History

This page records decisions that have changed, so the archive preserves what was previously concluded and why it was superseded. It is keyed by decision, not by date, and it is not a chronological experiment diary. Durable findings still live in the relevant concept, approach, operation, or evidence pages; this page only captures the transition when a [current conclusion](README.md) is overturned or materially revised.

## How To Add An Entry

When a decision in [`docs/decisions/README.md`](README.md) changes, append an entry below before overwriting the current conclusion. Include:

- The decision identifier (for example `D5`) and a short title.
- The prior conclusion, stated plainly.
- The new conclusion.
- The evidence or external change that prompted the revision, with a link.
- The date of the change.

## Entries

### D9 — Target-mode unit-use pruning on Linux, and the Windows save cost

- Changed: 2026-12-15
- Prior conclusion: Target mode's package-name cleanup keeps every hash variant of a current package and has no byte, age, or generation bound, on every platform.
- New conclusion: On Linux, from action v1.9.0 with mbx 2.0 or newer, the save step lets `mbx gc` remove replaced build units after about eight days without use, so a dependency update no longer leaves a permanent second copy of its dependents. Windows and macOS saves are unchanged. Object mode stays the qualified portable canary, and target mode still needs a multi-generation soak on each platform it runs on.
- Reason: Source review of [action PR #130](https://github.com/jdx/mr-boxington-action/pull/130) and `tracksUnitUse()` in [`src/unit-use.ts`](https://github.com/jdx/mr-boxington-action/blob/v1.10.0/src/unit-use.ts), which is Linux-only; upstream's own measurement (aube, three trials) is in the PR, not repeated here. A production push on Windows with mbx 2.1.0 and action v1.10.0 spent 544.6 s archiving and uploading a new 2.95 GB target entry, almost all of it local `tar` with `zstd`, against 62.1 s on Linux; see [Windows target-mode evidence](../evidence/mr-boxington-target-mode-windows.md).

### D4, D7 and D9 — RunsOn v3.8.0 measurements

- Changed: 2026-12-12
- Prior conclusions: D9 kept `remote_cache: mbx` as the leading RunsOn candidate pending qualification on the target runner and with concurrent publishers, from measurements on v3.6.0-rc.2. D7 recorded `remote_cache: sccache` as 2.8× faster than no cache warm but slower cold and on central-crate pull requests. D4 inferred from the v3.7.0 release notes that the custom snapshot action works only with sticky-disk isolation off.
- New conclusions: D9 qualifies `remote_cache: mbx` on released v3.8.0 at 32 vCPU for one publisher per manifest; concurrent publishers stay the open condition because the agent still ignores conditional writes. D7 adds that on v3.8.0 sccache 0.21.0 is close to no cache cold but no faster warm, because a proc-macro library differed between runners and changed 30 keys; it asks for a two-runner warm check before adoption. D4 is confirmed by a run in both settings.
- Reason: The test stack was upgraded to v3.8.0 and the agent benchmark repeated ([v3.8.0 benchmark](../evidence/runs-on-agent-remote-cache-v3-8.md)), with a sccache 0.18.0 control that isolated the regression to the stack or image, plus behavior checks ([v3.8.0 checks](../evidence/runs-on-v3-8-checks.md)).

### D4, D9 and D12 — RunsOn v3.6.0 to v3.8.0 releases

- Changed: 2026-12-12
- Prior conclusions: D9 named `remote_cache: mbx` the leading RunsOn candidate once RunsOn v3.6.0 was released, then a release candidate. D12 said to enable Magic Cache isolation because `EnableCacheIsolation` was off by default. D4 retained the custom EBS snapshot action without a RunsOn version boundary.
- New conclusions: D9 keeps `remote_cache: mbx` as the leading RunsOn candidate, now released with RunsOn v3.6.0, still pending qualification on the target runner size and with concurrent publishers. D12 says to keep isolation on: it is the default from v3.7.0, but CloudFormation stacks created earlier keep their current value until it is set. D4 adds that the custom action works only on a stack that keeps sticky-disk isolation off, which v3.7.0 turns on by default. D7 notes v3.7.1's sccache read prefetch without changing its conclusion.
- Reason: Source review only; nothing was re-measured. [RunsOn v3.6.0](https://github.com/runs-on/runs-on/releases/tag/v3.6.0) shipped the agent's `remote_cache` on 2026-11-04. [v3.7.0](https://github.com/runs-on/runs-on/releases/tag/v3.7.0) turned cache and sticky-disk isolation on by default, which stops `runs-on/snapshot@v1` and the archive's derivative. [v3.7.1](https://github.com/runs-on/runs-on/releases/tag/v3.7.1) added agent-side prefetch for `remote_cache: sccache`. No release through [v3.8.0](https://github.com/runs-on/runs-on/releases/tag/v3.8.0) mentions conditional writes, so the v3.6.0-rc.2 manifest-write finding stands until rechecked. See the [implementation reference](../reference/compiler-cache-implementation.md#release-refresh-2026-12-12) and the [deployment map](../deployments/runs-on/README.md#version-boundary).

### D7, D9 and D12 — RunsOn agent `remote_cache`

- Changed: 2026-11-02
- Prior conclusions: D7 preferred the isolated Magic Cache mode `sccache: true` (open runs-on/action#78) on RunsOn v3.5+. D9 named the per-object Magic Cache helper `mbx: true` (open runs-on/action#65) the leading RunsOn candidate once released. D12 kept compiler caches on the Magic Cache protocol.
- New conclusions: D7 points RunsOn users to `remote_cache: sccache` (runs-on/action v2.6.0, RunsOn v3.6.0) instead of direct S3. D9 names `remote_cache: mbx` the leading RunsOn candidate once RunsOn v3.6.0 is released, pending a concurrent-publisher test. D12 also counts the agent's `remote_cache` as covered by isolation.
- Reason: Neither measured input shipped. #78 closed on 2026-10-19 and #65 on 2026-11-02, both replaced by `remote_cache` ([#81](https://github.com/runs-on/action/pull/81), released in v2.6.0 on 2026-10-27), which stores entries through the RunsOn agent instead of the GitHub Actions cache protocol. Repeating the ruff benchmark on v3.6.0-rc.2 with the released inputs reproduced the cold, warm and pull-request results within about 1 s, with the same storage; one sccache pull-request re-run newly reused its own entries. A smoke test found that the agent ignores conditional manifest writes. See the [agent benchmark](../evidence/runs-on-agent-remote-cache-sccache-vs-mbx.md), the [agent smoke test](../evidence/runs-on-remote-cache-mbx-manifests.md) and the [implementation reference](../reference/compiler-cache-implementation.md#release-refresh-2026-11-02).

### D7, D9 and D12 — Compiler caches through RunsOn Magic Cache

- Changed: 2026-10-15
- Prior conclusions: D7 treated S3-backed `sccache` 0.17 in default server mode as the qualified portable compiler-cache candidate and control. D9 kept native S3 and the `mr-boxington-cache` server as separate MBX backend candidates, with the server preferred for investigation. No decision covered Magic Cache isolation.
- New conclusions: D7 keeps sccache as a qualified candidate whose value depends on runner size and change pattern, and prefers the isolated Magic Cache mode (`sccache: true`) on RunsOn v3.5+. D9 names the per-object Magic Cache helper (`mbx: true`) the leading RunsOn candidate once released, and drops direct S3 and the server for RunsOn. D12 recommends enabling Magic Cache isolation and treats direct S3 caches as non-isolated.
- Reason: RunsOn v3.5.0 serves sccache's GitHub Actions cache backend through broker-scoped, per-ref credentials, while the runner role keeps stack-wide access to `cache/*`. On ruff with 32 vCPUs, `sccache: true` was 2.8× faster than no cache warm but slower cold and on a central-crate pull request, because misses lose Cargo pipelining; the mbx helper was fastest in every scenario at about 7× the storage. The RunsOn maintainer declined integrations that need deployed infrastructure. See the [Magic Cache benchmark](../evidence/runs-on-magic-cache-sccache-vs-mbx.md) and the [implementation reference](../reference/compiler-cache-implementation.md#release-refresh-2026-10-15).

### D9 — Qualify mbx 1.15.0 for object mode

- Changed: 2026-09-22
- Prior conclusion: Canary mbx object mode with mbx 1.12.0 and action 1.4.0 or newer alongside sccache. Later mbx releases needed workload-specific qualification because releases 1.13.0 through 1.15.0 changed accounting and cache eligibility.
- New conclusion: Use mbx 1.15.0 with action 1.4.0 and explicit GitHub object mode as the qualified portable MBX canary alongside sccache.
- Reason: A controlled fresh-runner comparison used one isolated cold cache, three exact-warm baseline samples, one shared-dependency change, and one leaf-package change. The 1.15.0 exact-warm workload median was 80.83 seconds versus 80.38 seconds for 1.12.0 and 93.93 seconds for sccache. Version 1.15.0 restored seven additional actions, removed six native-library bypasses, and had no correctness or remote failures; its cold archive was about 1.4% larger. See [Mr. Boxington evidence](../evidence/mr-boxington-vs-sccache.md#controlled-mbx-1120-versus-1150-comparison).

### D9 — Target growth qualification and MBX remote backends

- Changed: 2026-09-16
- Prior conclusion: Treat MBX target mode separately because it restored pruned Cargo target state and produced the fastest immediate exact-warm result.
- New conclusion: Keep object mode as the qualified portable MBX canary. Target mode is a narrow, unqualified option for stable workloads until multi-generation changed-source testing demonstrates bounded archive size. Keep native S3 and the existing cache server as separate backend candidates; direct S3 was slower than action object transport in one controlled workload, and server mode remains untested.
- Reason: The current target cleanup retains all hash variants matching packages still present in Cargo metadata and has no byte or generation bound. The production whole-target incident reached 17.82 GB, so a one-generation warm result cannot qualify another target archive for high-churn CI. A separate same-batch run measured action objects at 3m01s warm versus 3m06s for native S3, with 626 MB restored by the action versus 3.0 GiB downloaded during native-S3 Clippy. See [Mr. Boxington evidence](../evidence/mr-boxington-vs-sccache.md#action-object-transport-versus-native-s3), [target growth](../evidence/target-archive-growth.md#applicability-to-mr-boxington-target-mode), and [remote-backend research](../research/mr-boxington-remote-backends.md).

### D7 and D9 — Directory-backed Mr. Boxington object transport

- Changed: 2026-09-16
- Prior conclusion: Treat S3-backed `sccache` as the leading measured portable clean-target choice. The corrected mbx 1.11.1 object trial completed native Cargo work slightly faster, but action 1.3.1's nested tar restore/import left the warm job seven seconds slower overall.
- New conclusion: Canary mbx object mode with mbx 1.12.0 and action 1.4.0 or newer alongside sccache. In a controlled same-batch comparison, directory-backed object mode finished seven seconds ahead of sccache and fifteen seconds ahead of action 1.3.1. Keep target mode separate because it restores Cargo target state.
- Reason: Action 1.4.0 adopted the directory-form bundle added in mbx 1.12.0. For the same 773-action, 4,914-object closure, import fell from 5.97 seconds to 0.26 seconds; warm job time fell from 3m16s to 3m01s. See [Mr. Boxington evidence](../evidence/mr-boxington-vs-sccache.md#controlled-action-131-versus-140-comparison) and [object-restore history](../research/mr-boxington-object-restore.md).

### D9 — Mr. Boxington after corrected current-version retest

- Changed: 2026-09-15
- Prior conclusion: Keep Mr. Boxington experimental because its same-job reuse was competitive, but the only fresh-runner Docker trial was limited by Cargo-registry path mapping; mbx 1.9.0 and explicit target/object payload modes still required a corrected retest.
- New conclusion: Keep S3-backed `sccache` for portable clean-target reuse in the measured workload. The corrected mbx 1.11.1 object-mode run restored reusable results and made the Cargo phase slightly faster, but nested archive restore/import left it seven seconds slower overall. Keep mbx target mode separate and experimental; it was substantially faster but restores Cargo target state instead of providing the same clean-target mechanism.
- Reason: The September 15 fresh-runner comparison measured sccache at 3m03s warm, mbx object mode at 3m10s, and mbx target mode at 2m36s. Object import alone took 6.33 seconds for 4,914 objects and 773 actions. See [Mr. Boxington evidence](../evidence/mr-boxington-vs-sccache.md#source-follow-up-and-corrected-retest) and [object-restore research](../research/mr-boxington-object-restore.md).

### D1 — Default Cargo cache approach

- Changed: 2026-08-20
- Prior conclusion: Use `Swatinem/rust-cache` with target caching, workspace-crate retention, and an mtime-preserving cached worktree as the default Cargo cache approach.
- New conclusion: For most RunsOn Rust projects, start with mise, Magic Cache, input-only `Swatinem/rust-cache`, and a clean local `target/`. Keep no Rust cache as the paired control, remove the input cache when measurement shows no material benefit, and treat whole-target archives as a narrow exception rather than the default.
- Reason: A production target archive grew from about 206 MB to 13.9 GB in under five days, and one representative job spent 65.8% of its time handling the cache. The controlled comparison then found only a small net gain from input-only caching, so the replacement default keeps tool setup and dependency downloads reusable without persisting mutable target state. See [target archive growth](../evidence/target-archive-growth.md), [cache strategy benchmarks](../evidence/cache-strategy-benchmarks.md), and the [clean-target approach](../approaches/clean-target.md).

### D3 — Source-keyed full-target archive

- Changed: 2026-08-20
- Prior conclusion: Keep the source-keyed full-target archive as a generally proven workaround for local workspace members that repeatedly rebuild on exact `rust-cache` hits.
- New conclusion: Keep it only as a narrow, measured exception for stable workloads whose archives remain small, exact-keyed, and monitored. Do not use broad fallback restore keys to copy an older mutable target tree into each new lineage.
- Reason: Source keying can fix stale exact-hit freshness, but it does not bound archive size or remove full-tree extraction and compression. Production evidence showed that copy-forward target archives can become slower than recompilation. See [target archive growth](../evidence/target-archive-growth.md).

### Research qualification and version corrections

- Reviewed: 2026-09-06.
- Prior coverage: The current decisions covered sccache and Cargo/filesystem approaches; they did not classify Mr. Boxington or Kache. The expanded proposal also needed to distinguish old upstream limitations from later releases.
- Change: Added experimental D9 and untested D10, retaining D1–D8. Kept local and fresh-runner evidence separate, documented the newer Mr. Boxington action's target-payload default and the merged registry-mapping fix without claiming a local retest, narrowed the cold-cache causal interpretation, and recorded the OpenDAL 0.59.0 GHA finalization and S3 Express updates against the sccache 0.17.0 dependency. The blanket directory-bucket conditional-PUT restriction is not retained; qualify the exact client and operation.
- Basis: [Mr. Boxington evidence](../evidence/mr-boxington-vs-sccache.md), [Kache source status](../reference/vendor-ci-cache-sources.md#kache-not-tested), and [versioned source refresh](../reference/compiler-cache-implementation.md#release-refresh-2026-09-06). No new workload benchmark or cloud deployment was performed for this integration.

### Documentation scope — Separate open-source implementation from broad research coverage

- Changed: 2026-09-06.
- Prior scope: The archive centered its practical guidance on an existing RunsOn deployment without an explicit source-availability boundary for each component.
- Current scope: Future practical implementation targets open-source components used directly in GitHub Actions. Provider-dependent/closed-service, other-platform, and unstable-feature documentation remains in the research/reference coverage. Existing measured conclusions retain their original RunsOn context; public action/template code does not establish an entirely open-source server/agent stack.
- Basis: Maintainer scope clarification, the [documentation scope](../README.md#scope-and-applicability), and the [RunsOn implementation boundary](../providers/runs-on.md#implementation-boundary). No existing benchmark or implementation was reclassified as newly tested.

### D4, D8, and D11 — Distinguish managed EBS storage and nightly content freshness

- Changed: 2026-09-06.
- Prior wording: The generic EBS approach was labeled archived without an explicit managed-sticky route. Sticky unavailability and readiness timeout were grouped as setup failures. Checksum freshness had a short `-Z` reference without the new content-fingerprint configuration or a dedicated status record.
- Current interpretation: D4 refers to the measured custom snapshot implementation; D8 separately tracks managed EBS sticky disks. The [v2.3.1 source contract](../reference/runson-cache-and-disk-details.md#sticky-disk-failure-boundary) distinguishes explicit unavailable-marker cold fallback from missing configuration, invalid mounts, and deadline errors, despite broader failure wording in the capability docs. D11 keeps Cargo's content-fingerprint work on the nightly watchlist after the September 3 call for testing, with build-script mtimes still a limitation.
- Basis: [RunsOn sticky disks](https://runs-on.com/docs/runners/capabilities/sticky-disks/), the pinned action sources linked in the contract, and [Cargo's tracking issue](https://github.com/rust-lang/cargo/issues/14136). This is documentation/source clarification; no new cache engine, provider deployment, or nightly benchmark was run.

### RunsOn deployment qualification — Live documentation and open proposals

- Reviewed: 2026-09-06.
- Prior coverage: Some platform sections still carried an August 20 review date, omitted initialization/isolation details and several storage/blog sources, and linked only the closed sccache-prefix proposal.
- Current qualification: Checked stack v3.2.3 and action v2.3.1, retained the explicit prefix override while PR #58 is open, separated NVMe/tmpfs/EFS and Flex/Fleet availability, and documented initialization cost plus the legacy snapshot permission-removal boundary. Recorded conflicting website, blog, and released-action claims explicitly.
- Basis: [Provider sources and articles](../providers/runs-on.md), [version boundary](../deployments/runs-on/README.md#version-boundary), and [website/release differences](../reference/runson-cache-and-disk-details.md#website-and-release-differences). D1–D11 and all archived measurements retain their existing qualification; no AWS workload was run during this refresh.

<!--
Template for future entries:

### D# — Short title

- Changed: YYYY-MM-DD
- Prior conclusion: ...
- New conclusion: ...
- Reason: ... (link to docs/evidence/... or upstream source)
-->
