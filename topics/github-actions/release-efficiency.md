# Build once on main and publish the tested package

Reviewed 2026-12-29. Use this pattern when a repository publishes the same package that its main CI already installs and tests. A tag that changes the build inputs, such as a version embedded from the tag name, needs its own build or an earlier change to how the version is supplied.

## Measure the duplicated work

The [Shin 0.18.0 workflows](https://github.com/garysassano/shin-bucket-deployment/tree/1ccf1a4ddabc38faaf00b3f72499b3c18521adf2/.github/workflows) built a CDK library with two Rust binaries. The release PR and the squash commit had different SHAs. Main and the tag pointed at the same commit, `1ccf1a4`. The tag run started 17 seconds after the main run started, well before it finished.

| Run                                                                                          | Successful jobs | Elapsed seconds | Runner-seconds | Seconds comparing two checkouts |
| -------------------------------------------------------------------------------------------- | --------------: | --------------: | -------------: | ------------------------------: |
| [Release PR](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52596871173) |              11 |             338 |            743 |                             154 |
| [Main push](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52597963614)  |              11 |             322 |            720 |                             149 |
| [Tag push](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52598011291)   |              15 |             550 |            960 |                             113 |

Together these runs used 2,423 runner-seconds. Elapsed time includes queueing and parallel work. Runner-seconds sum successful job durations before billing adjustments. The tag spent 704 runner-seconds repeating the 11 checks, then 50 more in a second packaging job. Publication and registry verification took 167 seconds within the npm job. Removing another compiler invocation cannot eliminate that registry wait.

The [sample](data/shin-ci-2026-12-29.jsonl) covers 22 successful CI runs, two releases and four manual deployment smokes from December 22–29. It excludes failures, cancellations and AWS performance runs. The median CI comparison took 146 seconds across 22 runs. The separate current-tree synthesis took 60.5 seconds. The 44 individual provider builds had a median of 57 seconds. These are baseline observations. A new workflow needs its own measurements, especially with a different compiler cache.

Use the [workflow jobs API](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run) to repeat the measurement in a checkout. Capture all pages. Keep the event, commit and attempt with each measurement and exclude skipped steps, whose timestamps may be placeholders.

```bash
gh api --paginate "repos/{owner}/{repo}/actions/runs/$run/jobs?per_page=100" |
  jq -s '
    def seconds: (.completed_at | fromdate) - (.started_at | fromdate);
    [.[].jobs[] | select(.conclusion == "success")] as $jobs |
    {jobs: ($jobs | length), runnerSeconds: ($jobs | map(seconds) | add),
     steps: [$jobs[].steps[] | select(.conclusion == "success") | {name, seconds: seconds}]}'
```

Compare similar commits, runner images and cache states. Report both the sum and the time until the last required job finishes. Combining jobs saves runner setup but can lengthen the dependency chain. Keep a clean consumer install on the oldest supported runtime, especially when contributor tooling requires a newer one.

## Promote one immutable artifact

1. Build on a trusted push to the release branch. Pack once, upload once, and have consumers install that exact file. A successful upload can precede a failed consumer test. Require success of the producer **workflow** and make its essential checks mandatory.
2. Keep the official release trigger narrow. Use `github.event_name == 'push' && github.ref_type == 'tag'` for publication if [manual runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch) can target tags. A dry run needs no OIDC or write permissions. Verify the tag, version, authorship requirements and ancestry under the project's [release controls](release-security.md).
3. Query [runs of the specific workflow](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow) in the same repository with `event=push&branch=main&head_sha=<commit>`. Check the returned path, event, branch and SHA. Select the latest matching run before checking its conclusion. Filtering on success first can silently select a stale result. Prefer tagging after CI finishes. Bound any wait for an early tag and fail on an unsuccessful run.
4. Require exactly one unexpired [artifact](https://docs.github.com/en/rest/actions/artifacts#list-workflow-run-artifacts) with the expected name. Set `overwrite: true` on the upload step so rerunning the trusted push workflow replaces a prior package cleanly without a duplicate or conflict. Pass the selected run ID and artifact ID to both publishing jobs. With [download-artifact v8](https://github.com/actions/download-artifact/blob/v8/action.yml) set `github-token`, `run-id`, `artifact-ids` and `digest-mismatch: error`. Grant `actions: read`. Keep the artifact long enough to retry publication. If it expires before release, rerun the original trusted push checks and select the new artifact. Never fall back to a PR artifact or an arbitrary latest build.
5. Check embedded source commits and clean-build flags, package name and version before publishing. Compare the registry's integrity with the local bytes on reruns and verify provenance. The download digest normally describes the artifact ZIP. Compare the extracted file separately with the [release asset digest](https://docs.github.com/en/rest/releases/assets#get-a-release-asset). Verify a draft before publishing, and pass `--draft=false` only while the release is still a draft so reruns on published or immutable releases only refresh notes. Keep registry credentials, attestation rights and GitHub release writes scoped to the jobs that use them.

## Other work to remove

- Run tests and current-tree synthesis on ordinary changes. Use a strict two-checkout comparison when a refactor promises identical output. Explain which PRs get the extra check. Committing a temporary list of expected differences creates a cleanup commit and conflicts across unrelated PRs.
- A manual group of four deployments in this sample spent 470 of 1,205 runner-seconds compiling the same architecture four times. Build once, run independent groups concurrently and keep ordered updates within each group. Attempt every cleanup even if one fails. Serialize overlapping deployments with [a concurrency queue](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#concurrency). Grouping saves setup and compilation. It still creates every selected cloud resource.
- Separate a writable resume session from a completed report. Keep live writers bound to their destination and lock. A completed artifact can travel between runners when the importer verifies the manifest, both evidence digests, exact planned matrix and cleanup. Digests catch drift. The trusted producer establishes origin. Keep the full measurements in version control and regenerate verbose reports on demand. A read-only workflow can return the result for a reviewed change without pushing over the branch being measured.

## Shin rollout and verification

The December 29 rollout keeps the release PR and the main push independent. Each runs seven jobs, counting both bootstrap architectures. The tag runs three jobs to select the main artifact, publish to npm and attach the same tarball to the GitHub release. The resulting 17 jobs replace 37 in the 0.18.0 sequence and cut the full release cycle from 2,423 runner-seconds to 807.

- Each tree still runs tests, synthesis, a real provider against a local S3 mock and package checks on Node 26 and 22. PRs titled `refactor(...)` or `refactor: ...` and PRs carrying `verify-contract` at opening, reopening or synchronization also compare the base checkout. Use `pnpm verify:typescript-contract -- --baseline-ref origin/main` for an explicit local comparison.
- `pnpm release:prepare X.Y.Z` promotes authored upgrade notes and bumps the package. Update deployment and performance evidence when the measured boundary changes. After main succeeds, tag the tested commit. The main package has a 14-day retention period. Manual release dispatch runs only the rehearsal, even on a tag.
- `pnpm benchmark:import <actions-run-id>` imports a validated result for review. Add `--config <path>` for a targeted matrix or `--refresh` for the paired canonical result chosen for the charts. Repeating an import preserves ledger order and conflicting evidence under the same UUID fails. A manual `core` smoke groups four deployments under one build. Both AWS workflows remain opt-in.

**Local evidence.** The contributor checks passed with 513–514 Vitest (before and with parallel synthesis), 84 script and 372 Rust tests. A strict comparison covered seven declarations, 34 verification templates and two benchmark templates. Fresh arm64 and x86_64 builds, the real x86_64 lifecycle against RustFS and a single tarball tested on both Node versions passed. Replaying ten previously collected shards reproduced both pairs of ledgers byte for byte. The canonical import reproduced all nine charts. The read-only selector located run `52597963614` for `1ccf1a4`. Automated workflow tests cover the release preflight selector (rejecting a wrong SHA, event, workflow or branch, a newer failed run and missing, expired or duplicate packages), draft creation, asset digest verification, published reruns without `--draft=false`, and deploy-smoke cleanup attempting all four groups after an earlier destroy fails.

**Hosted rollout measurements.** Eight hosted runs on December 29 verified cold and warm `mbx` caches, the read-only release rehearsal, the grouped `core` AWS deploy smoke, and the complete `0.19.0` release cycle:

| Run                                                                                                   | Workflow     | Event               | Cache state     | Successful jobs | Elapsed seconds | Runner-seconds | Notes                                      |
| ----------------------------------------------------------------------------------------------------- | ------------ | ------------------- | --------------- | --------------: | --------------: | -------------: | ------------------------------------------ |
| [PR #275](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52633661325)             | CI           | `pull_request`      | Cold `mbx`      |               7 |             324 |            680 | 1-day `consumer-package` retention         |
| [Main push #275](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52635995409)      | CI           | `push` (`main`)     | Cold `mbx` save |               7 |             297 |            689 | 14-day `consumer-package` retention        |
| [Main push #274](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52636798737)      | CI           | `push` (`main`)     | Warm `mbx`      |               7 |             148 |            269 | First warm run with parallel synthesis     |
| [Release rehearsal](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52636802699)   | Release      | `workflow_dispatch` | Warm `mbx`      |               7 |             177 |            291 | Publishing jobs skipped; read-only token   |
| [Deploy smoke `core`](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52638087540) | Deploy smoke | `workflow_dispatch` | Warm `mbx`      |               1 |             504 |            498 | 4 groups on 1 arm64 build (3 s build step) |
| [0.19.0 Release PR](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52639670367)   | CI           | `pull_request`      | Warm `mbx`      |               7 |             175 |            305 | PR #276 (`39d50d4`)                        |
| [0.19.0 Main push](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52640159970)    | CI           | `push` (`main`)     | Warm `mbx`      |               7 |             141 |            252 | `b7b6fed`; artifact `18193743587`          |
| [0.19.0 Tag push](https://github.com/garysassano/shin-bucket-deployment/actions/runs/52640557262)     | Release      | `push` (`v0.19.0`)  | Promoted        |               3 |             257 |            250 | 16 s select, 206 s npm wait, 28 s release  |

Across the full `0.19.0` release cycle (`52639670367` + `52640159970` + `52640557262`), jobs fell from 37 to 17 and runner-seconds fell from 2,423 to 807 (-67%, 3.0× less runner time). On warm `main` push (`52640159970`), elapsed CI time fell from 322 s (`52597963614`) to 141 s (2.3× faster) and runner-seconds fell from 720 to 252 (-65%), with `Bootstrap (arm64)` at 20 s, `Bootstrap (x86_64)` at 19 s, and `Rust (fmt, clippy, test)` at 39 s. Even the initial cold `mbx` runs (680 and 689 runner-seconds) beat the warm 11-job baseline (720–743).

- **Release promotion (`v0.19.0`).** The tag run selected main run `52640159970` and artifact `18193743587`, published to npm with verified SLSA provenance, attested the tarball (`gh attestation verify` passed against `.github/workflows/release.yml@refs/tags/v0.19.0`), and published a single-asset GitHub release whose downloaded tarball matched both the GitHub `sha256:` release asset digest and npm's `dist.integrity` SHA-512 byte for byte. Of the tag run's 250 runner-seconds, 206 s went to npm publish and registry propagation and 44 s to selection, attestation, and GitHub release creation.
- **Release rehearsal.** Run `52636802699` skipped all three publishing jobs, ran with `Contents: read` and `Metadata: read` only, and retained its rehearsal tarball for 1 day.
- **Grouped AWS smoke (`core`).** Run `52638087540` replaced four separate smoke runs (1,205 runner-seconds, 470 s compiling arm64) with one 498-runner-second job (3 s build step on warm `mbx`, 200 s concurrent deploy, 114 s per-group destroy). An independent check with the configured test profile confirmed zero remaining verification stacks and deleted the four run-created `/aws/lambda/` log groups.
