# ADR-0002: Secret Management

[Docs](../README.md) > [ADR](README.md) > ADR-0002

* **Status**: Accepted
* **Date**: 2026-11-07
* **Authors**: @austinperrin
* **Deciders**: @austinperrin
* **Approval Date**: 2026-12-28

## 1. Context and Problem Statement

The project needs to decide how secrets are stored, supplied to its
applications and automation, and maintained over time. Local development, CI,
and deployed environments can have different requirements.

This ADR selects OpenBao as a working reference for managed secrets, with a
replaceable integration boundary. Application and deployment integrations are not
implemented yet.

The project can defer implementation until a workload or integration requires
credentials. Repository setup alone does not require creating a secret store or
configuration file.

The repository's [ignore rules](../../.gitignore) exclude common local credential
files. They do not determine how the project must store or deliver secrets.
Security reporting follows the [security policy](../../SECURITY.md). Detailed
rotation and recovery follow the
[credential-exposure procedure](../runbooks/secret-rotation.md), independently of
the storage approach selected here.

## 2. Decision Drivers

Evaluate the options against the project's actual needs:

- Environments and workloads that need secrets, including developer machines and CI.
- Who may read, change, or revoke credentials, and how that access is removed.
- Required audit history, rotation frequency, and credential lifetime.
- Availability requirements and behavior when the secret source cannot be reached.
- Integration effort, ongoing maintenance, and cost.
- How contributors obtain authorized development credentials without sharing production access.

## 3. Considered Options

| Option | Typical use case | Pros | Cons and responsibilities |
| :--- | :--- | :--- | :--- |
| **A. Local configuration files**, such as an ignored `.env` | Local development, offline work, or a tool running on a developer's machine | Simple to inspect and use; works offline; little supporting infrastructure | Files need protection on each machine; distributing and rotating copies requires coordination; the application needs a loading mechanism. An ignore rule does not protect a file outside Git. |
| **B. Runtime injection** through CI or hosting configuration | Automated jobs and applications running on a platform with secret configuration | Separates credentials from tracked configuration; can use the execution platform's access controls | Configuration may be spread across platforms; auditing and rotation depend on platform capabilities; environment variables can be exposed through logs, diagnostics, or child processes. |
| **C. Managed secret store** | Projects needing shared access policies, auditing, or coordinated rotation across workloads | Central management; access policies; audit and rotation capabilities, depending on the service | Adds integration and an operational dependency; may add cost; workloads need an identity to retrieve secrets and a plan for service failures. |

These options describe different parts of secret handling and can be combined.
For example, a managed store can supply credentials through runtime injection.
Choose the storage source and delivery mechanism for each environment rather
than assuming one option must serve the whole project.

For supporting guidance, see [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).
[GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
illustrates platform storage and delivery for CI; it is an example, not a selected provider.

## 4. Decision Outcome

**Selected approach:** Use OpenBao for development secrets and as a reference
for deployed workloads. Keep provider-specific integration at a narrow runtime
boundary. Permit a reviewed replacement that supports scoped identities, audit,
rotation, revocation, protected transport and storage, and tested local and
deployment paths.

| Environment | Secret source and storage | Delivery mechanism | Reason for selection |
| :--- | :--- | :--- | :--- |
| Local development | OpenBao, with an individual developer identity and limited development access | An OpenBao Agent renders a restricted runtime file outside the repository; the backend reads and validates it. Prefer memory-backed storage where available and remove the file when the service stops. | Provide a working managed-secret path without a shared static manager token or project-local dotenv file. |
| CI | Disposable test values generated within each job | Supply isolated test configuration without OpenBao access or project secrets, including for fork PRs. | Keep tests reproducible and independent of a manager account; test values are not a production fallback. |
| Deployment, if applicable | OpenBao or a reviewed replacement, using a scoped workload identity | Choose and verify the delivery integration for the deployment platform. | Limit access to the service and environment; platform and identity details remain open. |
| Other environments, if applicable | Pending | Pending | Define when needed. |

- **Decision owner**: @austinperrin.
- **Reference provider**: OpenBao.
- **Alternatives**: Project-local dotenv files and default passwords do not meet
  the managed-access goal. Environment injection and direct application
  retrieval remain possible deployment choices, but require review of their
  exposure, authentication, and lifecycle trade-offs.
- **Approval date**: 2026-12-28.

Keep live values out of Git, images, command arguments, and project-local dotenv
files. Do not fall back silently to default credentials. The Django signing key
must remain stable across restarts; plan and test key rotation. If database
credentials have a limited lifetime, define and test renewal or workload restart
before expiry. Secrets can still be exposed through process memory, diagnostics,
or logging, regardless of the delivery method.

## 5. Consequences and Trade-offs

- **Potential benefits**: A managed reference path with scoped access and a
  boundary that permits a different provider after review.
- **Limitations and risks**: The manager adds local setup and availability
  dependencies. Runtime files need access controls and cleanup, and running
  processes still hold secret values in memory.
- **Operational ownership and ongoing cost**: Maintainers must plan identities,
  access policies, audit, rotation, transport, backups, and recovery. Infrastructure
  and maintenance still have costs even when self-hosted.
- **Conditions that would trigger reconsideration**: Deployment requirements,
  provider support, operating cost, or a better delivery mechanism.

## 6. Implementation and Verification

Do not create secret files or install a provider solely because this decision is
accepted. When needed, implement and document a working local OpenBao Agent path
before claiming that managed local startup is supported.
Select deployment identity and integration when a target is known.

Record the work needed to implement and verify the decision. This is a decision
checklist; put operational commands in the project's canonical runbooks
and link to them here.

| Item to resolve | Project plan or evidence |
| :--- | :--- |
| Workload authentication and authorization | Pending |
| Developer access, onboarding, and access removal | Pending |
| Separation of development, CI, and production credentials | Pending |
| Rotation, revocation, and handling existing credentials during migration | Pending |
| Safe logging and failure behavior when secrets are missing or unavailable | Pending |
| Verification that authorized workloads can access only their intended secrets | Pending |
| Documentation and checks needed to maintain the selected approach | Pending |

Complete and review this decision using the
[Architecture Decision Record (ADR) standards](../standards/architecture-decisions.md).
Track any remaining implementation work explicitly.

## Related Documents

- [Architecture Decision Records (ADRs) index](README.md) - Decision history.
- [Architecture Decision Record (ADR) standards](../standards/architecture-decisions.md) - Decision structure and status lifecycle.
- [Security policy](../../SECURITY.md) - Private reporting and immediate guidance for exposed credentials.
- [Git ignore rules](../../.gitignore) - Version-control exclusions for local credential files.
