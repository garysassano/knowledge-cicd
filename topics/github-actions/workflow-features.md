# Workflow Features and Limits

Workflow syntax, artifact, cache, and quota changes since 2025 that change how workflows are best written. Security-related changes are in [security.md](security.md).

Reviewed 2026-12-12. Release and artifact notes updated 2026-12-29.

## Syntax

- **Parallel steps.** Use a [`parallel` group](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idsteps) for independent steps with an implicit wait at the end. Use separate jobs for incompatible runtimes or privileges. `background: true` starts a step and moves on; `wait` (named steps) or `wait-all` blocks until background steps finish; `cancel` stops one. Logs stay separate per step. Prefer it over shell `&`. ([Changelog](https://github.blog/changelog/2026-06-25-actions-steps-can-now-be-run-in-parallel/))
- **YAML anchors** work in workflow files, so repeated step or `with:` blocks can be shared within a file. ([Changelog](https://github.blog/changelog/2025-09-18-actions-yaml-anchors-and-non-public-workflow-templates/))
- **`case()` expression function** for if/else-if/else logic, replacing the `cond && a || b` workaround that fails when `a` is falsy. ([Changelog](https://github.blog/changelog/2026-01-29-github-actions-smarter-editing-clearer-debugging-and-a-new-case-function/))
- **Concurrency queues:** `queue: max` in a `concurrency` block (with `cancel-in-progress` false or unset) keeps up to 100 pending runs and processes them in order, instead of replacing the single pending run. Use it when every run must apply, such as sequential deployments; keep the default when only the latest commit matters. ([Changelog](https://github.blog/changelog/2026-05-07-github-actions-concurrency-groups-now-allow-larger-queues/))
- **Environments without deployments:** `deployment: false` on a job's environment gives access to its secrets and variables without creating a deployment record. Scheduled workflows also accept a timezone. ([Changelog](https://github.blog/changelog/2026-03-19-github-actions-late-march-2026-updates/))
- **Service containers** accept `entrypoint` and `command` overrides with Docker Compose semantics. ([Changelog](https://github.blog/changelog/2026-04-02-github-actions-early-april-2026-updates/))
- **`workflow_dispatch`** accepts up to 25 inputs, and the dispatch API returns the created run's ID and URL with `return_run_details: true`; `gh workflow run` prints the run URL since v2.87.0. ([25 inputs](https://github.blog/changelog/2025-12-04-actions-workflow-dispatch-workflows-now-support-25-inputs/), [Run IDs](https://github.blog/changelog/2026-02-19-workflow-dispatch-api-now-returns-run-ids/))

## Release workflows

Patterns from a Rust desktop app whose tag-triggered release broke on steps no pull request ever ran:

- **Exercise release inputs before the tag.** Run the build and dry run on PRs and main pushes that change those inputs. Put shared steps in CI or a reusable workflow. When a manual dispatch can target a tag, require both `github.event_name == 'push'` and `github.ref_type == 'tag'` for publishing.
- **Avoid a redundant release build.** [Promote the tested main artifact](release-efficiency.md) when its inputs match. Keep a CI result for the actual squash commit. A commit subject cannot prove a tag will follow or that the PR tested that commit.
- **Guard OS-specific steps by OS.** `if: runner.environment == 'github-hosted'` is valid on every OS, so a Windows-only step such as `Add-MpPreference` copied into a Linux job fails there; add `&& runner.os == 'Windows'`. No linter catches this, which is why the release build has to run before the tag.
- **Fold one-step checks into CI.** A lockfile verify (`github/gh-actions-lock@verify`) runs as a job in `ci.yml` rather than its own workflow, so each push reports one workflow.

## Artifacts

- **Non-zipped artifacts:** `actions/upload-artifact` and `actions/download-artifact` can transfer files without zipping, and single files can be viewed in the browser. ([Changelog](https://github.blog/changelog/2026-02-26-github-actions-now-supports-uploading-and-downloading-non-zipped-artifacts/))
- **Artifact digests.** The [original rollout](https://github.blog/changelog/2025-03-18-github-actions-now-supports-a-digest-for-validating-your-artifacts-at-runtime/) warned on mismatch. [download-artifact v8](https://github.com/actions/download-artifact/blob/v8/action.yml) defaults `digest-mismatch` to `error`. The digest covers the uploaded artifact, including its ZIP wrapper when enabled. Compare extracted files separately when publishing them.
- **Retention:** the artifact and log retention setting also deletes checks, workflow runs, and statuses since 2026-10-01; public repositories are capped at 90 days. ([Changelog](https://github.blog/changelog/2026-10-01-actions-retention-now-covers-checks-runs-and-statuses/))

## Cache limits

- Each repository gets 10 GB free; admins can raise the limit with pay-as-you-go storage and set eviction size and retention policies. ([Changelog](https://github.blog/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/))
- Eviction runs hourly instead of daily, so a repository over its limit thrashes faster. ([Changelog](https://github.blog/changelog/2025-09-29-new-date-for-enforcement-of-cache-eviction-policy/))
- New cache entries are limited to 200 uploads per minute per repository; downloads are not limited. Matrix jobs that each save many keys can hit it. ([Changelog](https://github.blog/changelog/2026-01-16-rate-limiting-for-actions-cache-entries/))

For Rust-specific cache strategy, see the cargo-cache topic.

## Other limits

- A workflow run can be re-run at most 50 times, counting partial re-runs; automatic retry loops must stop before that. ([Changelog](https://github.blog/changelog/2026-04-10-actions-workflows-are-limited-to-50-reruns/))
- Network allowlists for Actions blob storage need `productionresultssa*.blob.core.windows.net`, which the meta API extended on 2026-10-22. ([Changelog](https://github.blog/changelog/2026-10-22-meta-api-endpoints-updated-for-actions-blob-storage/))
