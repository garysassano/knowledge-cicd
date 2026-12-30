# Build once on main and publish the tested package

Reviewed 2026-12-29. Use this pattern when a repository publishes the same package that its main CI already installs and tests. A tag that changes the build inputs, such as a version embedded from the tag name, needs its own build or an earlier change to how the version is supplied.

## Measure the duplicated work

A typical release touches three consecutive workflow runs: the release PR, the squash push to `main`, and the tag push on that same `main` commit. When the tag workflow reruns the full CI suite and packs a second time, it repeats every build and check that `main` already runs, often starting seconds after the `main` push before `main` finishes.

In a measured TypeScript library shipping two prebuilt Rust binaries (December 2026), eliminating the tag rebuild, scoping two-checkout comparisons to refactor PRs, and switching to `mbx` cut a full release cycle from 37 jobs and 2,423 runner-seconds to 17 jobs and 807 runner-seconds (3.0× less runner time, -67%):

| Phase      | Before (rebuild on tag) | After (promote tested main artifact) |
| ---------- | ----------------------: | -----------------------------------: |
| Release PR |  11 jobs · 743 runner-s |                7 jobs · 305 runner-s |
| Main push  |  11 jobs · 720 runner-s |                7 jobs · 252 runner-s |
| Tag push   |  15 jobs · 960 runner-s |                3 jobs · 250 runner-s |
| **Total**  |   **37 jobs · 2,423 s** |                  **17 jobs · 807 s** |

Of the tag run's 250 runner-seconds, about 206 s went to registry publication and propagation verification and only 44 s to artifact selection, attestation, and release creation. Removing another compiler invocation cannot eliminate registry wait time.

Use the [workflow jobs API](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run) to measure a repository's current runs before changing them. Capture all pages, keep the event, commit, and attempt with each measurement, and exclude skipped steps, whose timestamps may be placeholders.

```bash
gh api --paginate "repos/{owner}/{repo}/actions/runs/$run/jobs?per_page=100" |
  jq -s '
    def seconds: (.completed_at | fromdate) - (.started_at | fromdate);
    [.[].jobs[] | select(.conclusion == "success")] as $jobs |
    {jobs: ($jobs | length), runnerSeconds: ($jobs | map(seconds) | add),
     steps: [$jobs[].steps[] | select(.conclusion == "success") | {name, seconds: seconds}]}'
```

Compare similar commits, runner images, and cache states (measure both the first cold cache and a warm run). Report both total runner-seconds and wall time until the last required job finishes. Combining jobs saves runner setup but can lengthen the critical path. Keep a clean consumer install on the oldest supported runtime, especially when contributor tooling requires a newer one.

## Promote one immutable artifact

1. **Build and pack on the release branch.** Build on a trusted push to `main`, pack once, upload once, and have consumer tests install that exact file. Because a successful upload can precede a failed consumer test, require success of the entire producer **workflow** and keep essential checks mandatory. Use `concurrency` with per-run grouping on `main` pushes (`cancel-in-progress: false`) so rapid pushes never cancel a promotable commit.
2. **Keep the publishing trigger narrow.** Gate publishing jobs on `github.event_name == 'push' && github.ref_type == 'tag'` so [manual runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch) targeting a tag can only rehearse with read-only permissions and no OIDC token. Verify the tag format, package version, ancestry on `main`, authored release notes, and any signer policy under the project's [release controls](release-security.md).
3. **Select the latest matching run before checking conclusion.** Query [runs of the specific workflow](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow) in the same repository with `event=push&branch=main&head_sha=<commit>`. Verify the returned workflow path, event, branch, and SHA, then pick the latest run (`max_by(.id)`) before checking `conclusion == "success"`—filtering on success first can silently select a stale run behind a newer failure. Prefer tagging after CI finishes; bound any wait loop for an early tag and fail immediately on an unsuccessful completed run.
4. **Pin one unexpired artifact by run and artifact ID.** Require exactly one unexpired [artifact](https://docs.github.com/en/rest/actions/artifacts#list-workflow-run-artifacts) with the expected name. Set `overwrite: true` on the upload step so rerunning the trusted push workflow replaces a prior package cleanly without a `409` conflict or duplicate entry. Pass the selected run ID and artifact ID to each publishing job, grant `actions: read`, and set `github-token`, `run-id`, `artifact-ids`, and `digest-mismatch: error` on [download-artifact v8](https://github.com/actions/download-artifact/blob/v8/action.yml). Keep the artifact long enough to retry publication (for example, 14 days on `push`, 1 day on PRs and rehearsals). If it expires before release, rerun the original trusted push workflow to produce a fresh artifact; never fall back to a PR artifact or an arbitrary latest build.
5. **Verify bytes, provenance, and drafts before publishing.** Check embedded source commits, clean-build flags, package name, and version before publishing. Compare the registry's integrity against the local bytes on reruns and verify SLSA provenance. Because `download-artifact`'s digest covers the artifact ZIP wrapper when archiving is enabled, verify the extracted tarball separately against the [release asset digest](https://docs.github.com/en/rest/releases/assets#get-a-release-asset) on a draft release before publishing. Pass `--draft=false` only while `isDraft` is `true` so reruns on published or immutable releases only refresh notes. Scope registry OIDC, attestation writes, and GitHub release writes to the jobs that use them.

## Other work to remove

- **Scope two-checkout comparisons to refactors.** Run unit tests, packaging, and current-tree synthesis on ordinary PRs, and run a strict two-checkout baseline comparison only when a PR promises identical output (for example, `refactor(...)` / `refactor:` titles or an opt-in label). Committing a temporary manifest of expected differences creates cleanup commits and merge conflicts across unrelated PRs.
- **Group manual cloud smokes under one build.** Running four separate manual cloud verification workflows spent 470 of 1,205 runner-seconds compiling the same target four times; grouping them under one shared build with concurrent deployment and an independent per-group destroy loop cut that to one 498-runner-second job (a 3 s warm build step). Attempt every group's destroy even when an earlier destroy fails, and serialize overlapping cloud runs with a [concurrency queue](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#concurrency) (`queue: max`). Grouping saves setup and compilation; it still creates every selected cloud resource.
- **Return validated artifacts instead of pushing from workflows.** Keep live writers bound to their scratch destination and lock, and let completed CI runs return a read-only artifact containing the validated ledger, manifest, digests, and reports for local import and review. The trusted producer establishes origin and embedded digests catch drift without granting `contents: write` or pushing over the branch being measured.
