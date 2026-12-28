# ADR-0005: Django and React Application Baseline

[Docs](../README.md) > [ADR](README.md) > ADR-0005

* **Status**: Proposed
* **Date**: 2026-12-28
* **Authors**: @austinperrin
* **Deciders**: @austinperrin

## 1. Context and Problem Statement

The project needs a reproducible Django REST Framework API and React/Vite
TypeScript frontend. Its [README](../../README.md) describes that direction,
though the application baseline is not implemented yet. Developers need a
consistent local setup while the backend and frontend can run independently.
The [secret management decision](0002-secret-management.md) owns private
configuration and credential delivery. Identity and authorization requirements
need their own review before implementation.

## 2. Decision Drivers

- Keep the starter understandable and maintainable by a small team.
- Make local and CI database behavior representative of the intended deployment.
- Allow backend and frontend services to run independently.
- Make clean installs reproducible using committed dependency-resolution files.
- Avoid selecting a hosting provider or requiring cross-origin access locally.
- Choose mutually compatible, supported runtime and package versions before implementation.

## 3. Considered Options

### Repository and Service Boundaries

| Option | Use case | Pros | Cons and responsibilities |
| :--- | :--- | :--- | :--- |
| `services/backend/` and `services/frontend/` | Separate applications in one repository that may gain services | Keeps code, dependencies, and tests within service boundaries | Requires coordinating two processes and their integration. |
| Root `backend/` and `frontend/` | A small repository with two applications | Short paths and a simple initial layout | Additional services or shared components expand the root. |
| React built into Django static output | A single deployment unit | One server-facing application | Couples frontend packaging and releases to the backend. |

### Development and CI Database

| Option | Use case | Pros | Cons and responsibilities |
| :--- | :--- | :--- | :--- |
| PostgreSQL in local development and CI | A starter targeting PostgreSQL deployments | Exercises migrations and queries against the intended database family | Requires a database service, driver, and credential setup. |
| SQLite locally, PostgreSQL later | Quick local setup with minimal services | Easy initial setup | Database-specific behavior can differ from deployment; a separate PostgreSQL test path is needed. |

### Browser-to-API Boundary

| Option | Use case | Pros | Cons and responsibilities |
| :--- | :--- | :--- | :--- |
| Same origin with an `/api/` route | Browser and API presented through one public origin | A local Vite proxy can forward API requests without requiring cross-origin browser access | A deployment must configure routing and any applicable cookie settings. |
| Separate browser and API origins | A deployment requiring separate public domains | Independent public endpoints | Requires an explicit cross-origin and authentication design. |

### Dependency Resolution

| Option | Use case | Pros | Cons and responsibilities |
| :--- | :--- | :--- | :--- |
| Python project managed by `uv` and frontend package managed by `npm` | Independently runnable services with committed lockfiles | Supports reproducible installs with a separate dependency boundary per service | Adds a Python tooling prerequisite and two dependency update paths. |
| Python `pip` with compiled requirements and frontend `npm` | A familiar Python installation workflow | Uses established ecosystem tools | Needs a separate resolution step and dependency files for a locked backend. |
| Shared workspace tooling | Multiple applications sharing packages | Centralizes dependency coordination and commands | Adds a workspace layer before a need for shared packages is established. |

## 4. Decision Outcome

**Pending review.** The proposed baseline is:

- Django REST Framework for the backend and React/Vite with TypeScript for the
  frontend, in `services/backend/` and `services/frontend/`.
- PostgreSQL for local development and CI.
- A same-origin `/api/` path, with a Vite proxy during local development.
- `uv` for backend dependencies and `npm` for frontend dependencies, with
  service-local lockfiles committed to the repository.

Production hosting and routing, identity design, UI and testing tools, and
specific runtime and package versions remain open. Before implementation, review
supported versions and verify that the selected framework and tool versions work
together. Exact resolved versions belong in manifests and lockfiles, not this
record alone. The [release versioning decision](0004-release-versioning.md)
remains Proposed.

## 5. Consequences and Trade-offs

- **Potential benefits**: Reproducible installations, production-relevant database
  tests, and clear boundaries for independently running services.
- **Costs and risks to assess**: PostgreSQL and OpenBao setup, two runtime
  ecosystems, dependency maintenance, and deployment routing work.
- **Reconsideration triggers**: Changes in supported versions, incompatible
  dependencies, or new deployment and application requirements.

## 6. Implementation and Verification

After the decision is approved, plan and verify clean locked installations,
PostgreSQL migrations, independent service starts, and frontend-to-API access.
Evaluate dependencies under the [dependency standard](../standards/dependencies.md)
before adding them. Follow the accepted
[secret management decision](0002-secret-management.md) when the application
needs secrets. Record implementation evidence in the relevant project work.

## Related Documents

- [Architecture Decision Records (ADRs) index](README.md) - Decision history.
- [Architecture Decision Record (ADR) standards](../standards/architecture-decisions.md) - Decision lifecycle.
- [Dependency management](../standards/dependencies.md) - Package selection and updates.
- [Repository roadmap](../roadmap/README.md) - Project progress and future work.
