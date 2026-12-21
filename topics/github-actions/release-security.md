# GitHub release security for a solo maintainer

Reviewed 2026-12-21. Use this when a coding agent prepares changes while a person retains release authority.

Do not apply every control on this page to every repository. Match the posture to the blast radius of a bad release, and add heavier layers only where the risk justifies the ongoing friction.

## Choose controls proportional to blast radius

| Tier                     | Fits                                                                              | Controls worth the friction                                                                                                                                                                                                                                                                                                                                |
| ------------------------ | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Baseline                 | Docs repos, experiments, personal tools, internal utilities                       | Standard repository settings (squash-only merges, secret scanning, read-only default `GITHUB_TOKEN`, minimal per-job permissions, pinned actions, no force-push or deletion on `main`).                                                                                                                                                                    |
| Standard public releases | Public libraries and routine CLIs publishing GitHub Releases or registry packages | Baseline plus build provenance attestations, [release immutability](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes) (once draft-then-publish replaces `--clobber`), `v*` tag protection, and optionally a protected environment for irreversible registry publishes. |
| High-assurance releases  | Credential managers, signing tools, installers, and widely depended-upon binaries | Standard plus the full isolation below: fork-only agent credentials, isolated OS/sandbox sessions, hardware or passphrase-protected release signing keys, signed-tag allowlist verification, and disposable-repo validation.                                                                                                                               |

Skip fork-only agent workflows, custom tag-signer allowlists, dedicated release keys, and disposable mirror repositories unless the repository genuinely needs human-only publishing guarantees.

**When an agent must never publish upstream, keep upstream write access out of its session.** Give it write access to a fork and have the maintainer review and merge upstream. Check how the pull request will be opened, since a fork-only credential may need a separate handoff for that step. This costs an extra review and branch sync. It also removes a publishing path that a tag workflow cannot control.

## Choose the credential before designing the workflow

| Agent access                                                   | What it buys                                                                                                                 | What still needs attention                                                                                                            |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Read upstream, write only to a fork                            | Can build and push candidate changes without upstream release permissions                                                    | Keep privileged CI and secrets away from untrusted PR code. Review the upstream handoff.                                              |
| Separate non-admin identity with upstream write                | Can push feature branches. Rules can distinguish it from the maintainer.                                                     | It may still publish releases directly. Protect important refs and decide whether this residual access is acceptable.                 |
| Fine-grained personal access token belonging to the maintainer | Narrows repositories and API permissions. Can omit workflow editing, administration, deployments and account key management. | The actor is still the maintainer. An actor-based bypass can still apply to permitted operations.                                     |
| Maintainer OAuth token with `repo` and `workflow`              | Broad compatibility with Git and the GitHub CLI                                                                              | Anyone who can use it can act with the account's granted powers, including workflow edits. Keep it outside an isolated agent session. |

GitHub uses **Contents write** for both [Git reference writes](https://docs.github.com/en/rest/git/refs#create-a-reference) and [creating releases](https://docs.github.com/en/rest/releases/releases#create-a-release). A token that pushes ordinary branches can also have permission to publish via the Releases API without running Actions. Removing Workflows or Administration write is useful, but neither removes that permission. Check [fine-grained token limitations](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) before relying on one for another owner's repository or an outside collaborator.

## Protect each publishing path

1. **Main branch.** Require a PR and a stable required CI check that runs on every relevant PR. Block force pushes and deletion. A sole maintainer who authors PRs needs a viable merge path, such as a PR requirement with zero mandatory approvals. Test that the agent cannot merge its own changes if human review is required. Review changes to workflows, release scripts and signer files together.
2. **Release tags.** Restrict creation of `v*` to a trusted release actor. Protect updates and deletion separately so a creation bypass does not automatically grant those powers. Inspect the effective [rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) and [bypass list](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository). Administrator status alone does not guarantee a ruleset bypass. Anyone able to change the policy can weaken it. A tag creation rule does not cover unrelated names or establish who may publish a release for an existing tag.
3. **Release workflow.** A tag push uses the [workflow at the event ref](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows). A trusted signer file on protected main helps only if the workflow that reads it is enforced. Verify the signed annotated tag against that file, bind its signed name and direct target to the expected tag and tested commit, and recheck the tag object ID before publishing. Build from the verified commit. Keep write and OIDC permissions confined to the jobs that use them.
4. **Approvals.** Check both the GitHub Release job and each registry publisher. A required reviewer on the registry job leaves earlier GitHub publication untouched. A tag filter only selects eligible refs. Jobs must reference their [protected environment](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), and the registry trust policy should require the intended workflow and environment. Keep `prevent_self_review` off when the only eligible reviewer also triggers the deployment. Review administrator bypass separately. A credential acting as an eligible reviewer can [approve via REST](https://docs.github.com/en/rest/actions/workflow-runs#review-pending-deployments-for-a-workflow-run) with the necessary permissions. Keep that authority out of the agent session.
5. **Published artifacts.** Enable [release immutability](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes) after checking the upload and recovery procedure. It applies to future releases. Stage a draft, attach and verify every expected asset, then publish. [Immutability locks the tag and assets](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) after publication. It cannot authorize the first publication. Replace any post-publication `--clobber` recovery step with a new patch release for defective binaries. Notes can still be corrected.

## Keep the human authority separate

A key fingerprint proves which key signed. A passwordless file or an [unlocked SSH agent socket](https://man.openbsd.org/ssh-agent) available to the same OS user can allow unattended signing. A hardware key requiring touch or a passphrase-protected release key kept outside that session reduces this risk. The maintainer should review the exact commit and release notes before signing. Keep browser sessions, credential stores, configuration, signing sockets and recovery credentials out of the agent's reach using a separate OS user or an enforced sandbox.

When introducing signer verification, pin the independently verified existing release key for continuity. Treat it as an interim measure if automation can use it. Provision the replacement in a trusted session, test a disposable annotated tag locally, merge its public key into the protected signer list, verify the publishing path, then retire the old key. Keep a tested recovery route. Never rely on an empty allowlist as a rollout plan.

### Omnifob example

The December 2026 design separates [credential filtering for agents](https://github.com/garysassano/omnifob/pull/335), [release tag verification](https://github.com/garysassano/omnifob/pull/336) and [interactive signing setup](https://github.com/garysassano/omnifob/pull/337). Review and merge each independently after its CI passes. Keep the v0.34.0 signer for continuity while provisioning a dedicated release key. Treat hardening main, release tags, publishing environments and release recovery as separate repository decisions. Check the live settings to determine which protections are enforced.

Start with the existing [GitHub integration](https://github.com/garysassano/omnifob/blob/v0.34.0/docs/providers/github.md) in the agent's isolated environment. Choose only the repositories and permissions the task needs on GitHub. Verify the actual grant after creation. A separate account needs its own integration.

```toml
[integrations.contributor]
type = "github"
username = "octocat"
sign_in = "token"
token = "fine-grained"
```

The [v0.34.0 defaults](https://github.com/garysassano/omnifob/blob/v0.34.0/crates/omnifob-core/src/providers/github.rs#L29-L73) request `repo` and `workflow` for OAuth. The fine-grained form omits workflow and administration writes but includes Contents write. Review account key permissions separately. For SSH signing enrollment, a human can add the public key in GitHub Settings and software can check the [public signing key list](https://docs.github.com/en/rest/users/ssh-signing-keys#list-ssh-signing-keys-for-a-user) without a write grant.

Omnifob's [agent detection and profile filters](https://github.com/garysassano/omnifob/blob/v0.34.0/docs/guides/agents.md#what-changes-under-an-agent) help prevent mistakes. An agent running as the same user may change its environment or reach the same unlocked keychain. Prefer existing integrations and isolation before adding configuration. A new setting earns its place only if it can enforce a distinct permission or prevent a specific recurring mistake.

## Validate before enforcing

Use a disposable repository with the same actor roles, rules and environment policies. Avoid testing publication on a production tag.

- From the agent session, verify the intended branch or fork push succeeds. Check direct pushes to main, release tag creation and modification, publication for existing and unrelated tags, policy edits and deployment approvals independently. Record which operations succeed. Any upstream publishing success rules out a claim of human-only publishing.
- From the maintainer session, exercise the normal PR, tag, approval and draft release path. Confirm a second reviewer is available before requiring one. Confirm a wrong signer, renamed tag and changed target all fail.
- Recheck after changes to token grants, repository roles, ruleset exemptions, release workflows or signing agents.
