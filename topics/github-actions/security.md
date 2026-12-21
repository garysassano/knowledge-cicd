# Security Changes

Platform changes that affect how workflows should be triggered, pinned, cached, and trusted. The examples in this topic already follow the conventions in the `github-actions` skill (least-privilege `permissions`, `persist-credentials: false`, lockfiles); this page records the platform behavior behind them.

Reviewed: 2026-12-12.

For tiered solo-maintainer release hardening when agents prepare changes for a human publisher, see [GitHub release security for a solo maintainer](release-security.md).

## Triggers and untrusted code

- **`pull_request_target` is blocked by default in public repositories** since 2026-12-02 unless an Actions event policy explicitly allows it. Private and internal repositories are not affected. Prefer `pull_request`; if a workflow needs `pull_request_target`, add an allow rule and never check out the pull request head in it. ([Announcement](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/), [Enforcement](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/))
- **`pull_request_target` always runs the default branch's workflow** since 2025-12-08: the workflow file and checkout commit come from the default branch, and `GITHUB_REF` resolves to it, whatever the pull request's base branch. Environment branch protection rules are evaluated the same way. ([Changelog](https://github.blog/changelog/2025-11-07-actions-pull_request_target-and-environment-branch-protections-changes/))
- **`actions/checkout` refuses to check out the head of a fork pull request under `pull_request_target`** by default, including backported major versions since 2026-07-20. ([Changelog](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/))
- **Workflow execution protections** (rulesets, generally available since 2026-09-17) allowlist which actors and events may start a workflow, optionally per workflow file, so a deploy workflow can be restricted to one team. ([Changelog](https://github.blog/changelog/2026-09-17-workflow-execution-protections-in-github-actions-generally-available/))
- **Public repositories hold suspicious workflow runs for approval** automatically since 2026-07-28; a collaborator with write access must approve in a web session. ([Changelog](https://github.blog/changelog/2026-07-28-github-actions-holds-potentially-malicious-workflows-for-approval/))
- **Pull requests created by `github-actions[bot]` can run workflows** after approval by a user with write access, since 2026-06-11. Before, they ran no workflows at all. ([Changelog](https://github.blog/changelog/2026-06-11-bot-created-pull-requests-can-run-workflows-if-approved/))

## Cache

- **Untrusted events get a read-only cache** for the default branch since 2026-06-26: events that can run without write access (such as `pull_request_target`, `issue_comment`, and fork-triggered `workflow_run`) can restore but not save, which closes the cache-poisoning path into `push` and `schedule` workflows. ([Changelog](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/))
- **`cache-mode`** sets cache access per workflow or job: `read`, `write`, `write-only`, or `none`. The cache service enforces it, a called reusable workflow cannot get more access than its caller, and job settings override workflow settings. Use `read` on jobs that must not publish cache entries. ([Changelog](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode/))

## Pinning

- **Workflow lockfiles** are generally available since 2026-10-28: `gh actions-lock` writes `.github/workflows/actions.lock`, workflows keep readable tags, and runs use the locked commits, transitive dependencies included. Dependabot regenerates the lockfile with its version updates. ([Changelog](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/))
- **Actions policies can block actions or versions and require full-length SHA pinning** since 2025-08-15. ([Changelog](https://github.blog/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/))
- **Self-repository references** (`uses: $/path/to/action`) resolve to the running commit of the same repository without a checkout, so local actions stay consistent with SHA-pinned callers. ([Changelog](https://github.blog/changelog/2026-07-30-reference-same-repository-actions-with-self-repository-syntax/))

## OIDC and tokens

- **Immutable subject claims.** Repositories created, renamed, or transferred after 2026-07-15 get a `sub` claim with owner and repository IDs, such as `repo:octo-org@123/octo-repo@456:ref:refs/heads/main`. A cloud trust policy matching `repo:owner/repo:*` does not match it. Older repositories keep the old format unless opted in, so renaming a repository that deploys through OIDC changes its subject and breaks such trust policies. ([Changelog](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/))
- **Extra claims for access policies:** `check_run_id` identifies the exact job, and organization admins can add repository custom properties as `repo_property_*` claims for attribute-based policies in AWS, Azure, and GCP. ([check_run_id](https://github.blog/changelog/2025-11-13-github-actions-oidc-token-claims-now-include-check_run_id/), [Custom properties](https://github.blog/changelog/2026-03-12-actions-oidc-tokens-now-support-repository-custom-properties/))
- **GitHub App installation tokens are about 520 characters** (`ghs_APPID_JWT` format) since 2026-10-02; anything storing them in a 40-character column or validating their length breaks. ([Changelog](https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out/))
- **Secret scanning covers workflow logs** (generally available since 2026-12-08) for runs completed after it is enabled. Alerts do not remove the secret from logs; rotate it. ([Changelog](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/))
