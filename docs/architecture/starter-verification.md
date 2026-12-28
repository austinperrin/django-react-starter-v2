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

## Outstanding Verification

The maintainer should complete these cases and record their evidence when available:

- After merge, verify the issue chooser and policy links on the default branch.
  Review the security policy's acknowledgment target.
- Verify CODEOWNERS review requests and revisit independent approval when another
  eligible reviewer is available. Exercise fork contribution behavior when the
  first external contribution arrives.
- Inspect the first scheduled credential scan and the first applicable Dependabot
  update. Assess private vulnerability reporting and Dependabot security updates
  as the project needs them.
- Trust the inspected deletion and force-push rules for now; enforcement has not
  been separately exercised. Revisit their verification if the rules change.

## Related Documents

- [Repository settings and verification](repository-settings.md) - Controls and verification criteria.
- [Configure GitHub repository settings](../runbooks/configure-github.md) - Setup and verification procedure.
- [Milestone 0](../roadmap/milestone-0-repository-scaffolding.md) - Repository baseline and progress.
