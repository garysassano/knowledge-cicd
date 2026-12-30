# GitHub Actions

Agent-oriented reference notes and copyable, `arbitre`-verified examples for GitHub Actions workflows covering IaC deployments (CDK, Terraform), container builds, and repository maintenance.

Maintenance rules for agents are in [AGENTS.md](AGENTS.md).

## Examples

| Domain       | Requirement                                                  | Start with                                                                             | Highlights                                                                                                                                     |
| ------------ | ------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| CDK          | Build Rust Lambda + Trunk UI artifacts, then CDK diff/deploy | [examples/cdk/rust-cdk-cicd.yml](examples/cdk/rust-cdk-cicd.yml)                       | RunsOn runners, Zig 0.16, `cargo lambda`, Trunk UI, Node 26 + pnpm 12, AWS OIDC, least-privilege per-job permissions                           |
| Terraform    | Plan on PR, apply when the PR closes merged                  | [examples/terraform/pr-merge-apply.yml](examples/terraform/pr-merge-apply.yml)         | Minimal `devsectop/tf-via-pr@v13` workflow tied to `pull_request.closed`, AWS OIDC, state-safe `concurrency`                                   |
| Terraform    | Plan on PR, apply on push to `main`, plus manual plan/apply  | [examples/terraform/push-main-apply.yml](examples/terraform/push-main-apply.yml)       | Adds `workflow_dispatch` (`plan`/`apply` + `tf_log`), optional SSH agent for private modules, optional commented `schedule` drift check        |
| Docker       | Reusable ECR build and push workflow                         | [examples/docker/build-push.yml](examples/docker/build-push.yml)                       | `workflow_call`, AWS OIDC, ECR login, Buildx v4, GHA cache (with commented ECR registry cache alternative)                                     |
| Maintenance  | Prune old workflow runs safely                               | [examples/maintenance/delete-workflows.yml](examples/maintenance/delete-workflows.yml) | Manual dispatch, `dry_run` defaults to `true`, retention days, minimum runs, state and conclusion filters                                      |
| GitHub repos | Provision GitHub repositories with Terraform                 | [examples/github-repos/](examples/github-repos/main.tf)                                | YAML-driven `github_repository` + `github_branch_protection` using `integrations/github ~> 6.13` and squash-only `PR_TITLE`/`PR_BODY` defaults |

## Notes

| Topic                                                                                                   | Page                                                   |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Hosted runner fleet and images, self-hosted runner versions, slow file deletion on Azure-backed runners | [runners.md](runners.md)                               |
| RunsOn stack upgrades, Flex label rules, isolation defaults, and runner changes by release              | [runs-on.md](runs-on.md)                               |
| Solo-maintainer releases, threat tiers, agent credentials, tag rules, approvals, and immutable assets   | [release-security.md](release-security.md)             |
| Measuring duplicate CI builds, promoting a tested package, and grouping manual deployments              | [release-efficiency.md](release-efficiency.md)         |
| Trigger, cache, pinning, OIDC, and token security changes                                               | [security.md](security.md)                             |
| Workflow syntax, release-workflow patterns, artifacts, cache limits, and quotas                         | [workflow-features.md](workflow-features.md)           |
| Announcement inbox from the GitHub Changelog                                                            | [news/github-actions.md](../../news/github-actions.md) |
| Announcement inbox of RunsOn releases                                                                   | [news/runs-on.md](../../news/runs-on.md)               |

## Copy Checklist

1. Copy only the example file or directory that matches your target workflow into `.github/workflows/`.
2. Replace placeholder names, paths (`app/`, `cdk/`, `terraform/`, `docker/`), regions, `vars.AWS_DEPLOY_ROLE`, runner labels, and environment names.
3. Keep top-level `permissions: { contents: read }` and grant write/OIDC permissions only on the jobs that need them.
4. Pin actions in your target repository with `gh actions-lock --no-narrow` (or commit SHAs) rather than relying on floating major tags alone.
5. Run [`arbitre`](https://github.com/jdx/arbitre) on the copied workflow before merging, as this repository's CI does; `rhysd/actionlint` stalled at 1.7.12 and rejects `parallel:` steps.
