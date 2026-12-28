# Milestone 0: Repository Scaffolding

[Docs](../README.md) > [Roadmap](README.md) > Milestone 0

* **Status**: <span style="color: green;">Completed</span>
* **Owner**: Repository maintainers
* **Target**: No recorded target
* **Scope**: Establish the repository's identity, policies, documentation, tooling,
  and maintenance practices.

This milestone records the completed repository baseline. Its schedule dates
mark when this baseline was established; the estimate describes the typical
effort to build these practices. Plan the next project goal as Milestone 1 using the
[milestone planning template](milestone-template.md).

## Completed Scope

| Area | Result |
| :--- | :--- |
| Identity and file hygiene | The root README, license, reporting contacts, ownership guidance, editor settings, Git attributes, and exclusions are in place. |
| Documentation and decisions | The documentation hub, standards, and Architecture Decision Records (ADRs) provide navigation and record established and open choices. |
| Contribution and security | Contribution guidance, issue and pull request forms, security reporting, and the Code of Conduct are available. |
| Local and hosted checks | Developer helpers, repository checks, and GitHub workflows provide the initial validation paths. |
| Maintenance | Runbooks cover issue triage, dependencies, releases, credential exposure, and GitHub settings. |

## Verification

The [starter verification record](../architecture/starter-verification.md) links
this repository's setup evidence and outstanding checks. Recheck GitHub controls when ownership,
workflows, or review policy changes by following the
[GitHub configuration runbook](../runbooks/configure-github.md). A copied workflow
does not activate repository settings on its own.

[ADR-0002](../adr/0002-secret-management.md) records the accepted secret
management approach. [ADR-0004](../adr/0004-release-versioning.md) remains
Proposed until the project decides its release policy.

## Related Documents

- [Roadmap index](README.md) - Plan Milestone 1 and later project work.
- [Documentation hub](../README.md) - Find standards, decisions, and runbooks.
- [Repository settings](../architecture/repository-settings.md) - Controls to verify for this repository.
