# Starter Verification Record

[Docs](../README.md) > [Architecture](README.md) > Starter Verification Record

This record captures setup evidence for `austinperrin/django-react-starter-v2`.
The [repository settings checklist](repository-settings.md) defines the controls
and verification cases; this record does not replace those requirements.

## Repository and Setup

The public repository was created from the scaffolding template with a new Git
history. Its default branch is `main`, and @austinperrin is the solo maintainer.
[Initialization PR #1](https://github.com/austinperrin/django-react-starter-v2/pull/1)
contains the identity changes and the one-time setup cleanup. The security and
conduct policies retain the maintainer's Git email as their reporting contact.

## Verification Evidence

On 2026-12-27, the following results were recorded for this repository:

| Area | Evidence and limits |
| :--- | :--- |
| Local checks | The repository suite passed after cleanup. Five optional real-tool integration tests were skipped locally because the pinned tools or rules were unavailable. |
| Hosted checks | The [final repository and external checks](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52189815669) and [PR title check](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52189815639) passed for commit `7187944`. Later commits require their own checks. |
| GitHub Actions | Actions were enabled and the default workflow token permissions were read-only. |
| Merge settings | Squash merging was enabled with the PR title as the default commit title; merge and rebase merging were disabled. |
| Branch rules | The active `Protect main` ruleset targets the default branch, requires PRs, resolved conversations, and the three observed checks, and includes deletion and force-push restrictions. It has no bypass actors and requires zero approvals while the project has one maintainer. |
| Required title check | An invalid title [failed the check](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52193058892) and GitHub reported the PR as blocked. Restoring the original title [passed](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52193098801), and the merge state returned to clean. No merge was attempted. |
| Security and labels | Vulnerability alerts were enabled, and the missing `dependencies`, `github-actions`, and `breaking-change` labels were created. The maintainer confirmed that the reporting address receives email and is monitored; no separate delivery test was performed. |

On 2026-12-28, after initialization merged into `main`, the following checks ran:

| Area | Evidence and limits |
| :--- | :--- |
| Issue chooser and policy links | The maintainer confirmed that the signed-in issue chooser shows the bug and feature forms and the Security Vulnerability link. The security policy, contribution guide, and Git workflow destinations returned HTTP 200. |
| CODEOWNERS | GitHub's validation endpoint reported no errors for `main`. Review requests have not been exercised. |
| Security response | The maintainer confirmed the security policy's 48-hour acknowledgment target. |
| Credential scanning | The first [scheduled scan](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52304925211) passed on the pre-merge default-branch commit. A [manual scan](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52350819095) passed on merged commit `5de7ca3`, including full-history checkout, redacted scanning, and the unchanged-checkout check. |
| Dependabot | A [GitHub Actions update job](https://github.com/austinperrin/django-react-starter-v2/actions/runs/52274000334) passed on the pre-merge default branch. No Dependabot update PR was available to review. |

## Outstanding Verification

The maintainer should complete these cases and record their evidence when available:

- Verify CODEOWNERS review requests and revisit independent approval when another
  eligible reviewer is available. Exercise fork contribution behavior when the
  first external contribution arrives.
- Inspect the first applicable Dependabot update PR. Assess private vulnerability
  reporting and Dependabot security updates as the project needs them.
- Trust the inspected deletion and force-push rules for now; enforcement has not
  been separately exercised. Revisit their verification if the rules change.

## Related Documents

- [Repository settings and verification](repository-settings.md) - Controls and verification criteria.
- [Configure GitHub repository settings](../runbooks/configure-github.md) - Setup and verification procedure.
- [Milestone 0](../roadmap/milestone-0-repository-scaffolding.md) - Repository baseline and progress.
