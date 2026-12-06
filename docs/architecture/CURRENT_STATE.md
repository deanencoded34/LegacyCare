# LegacyCare Current State

**As of:** 2026-12-06
**Assessment boundary:** Repository and current development container only.
This is not a diagram of a deployed legacy clinic system.

## Verified state

The repository contains a roadmap and documentation. It contains no running
ColdFusion application, database schema/service, Nginx reverse proxy, browser
application, authentication, business modules, scheduled jobs, or application
logging configuration. The development container has Ubuntu 24.04.5 LTS
(x86_64), OpenJDK 25.0.5.0.2, Git 2.56.0 and Docker CLI 29.9.2. ColdFusion,
PostgreSQL client/service, and Nginx were not observed locally. No compatibility
or deployment conclusion follows from those observations.

## Repository-only context

```mermaid
flowchart LR
    R[Git repository] --> D[Roadmap and project documentation]
    R -. no application source .-> CF[ColdFusion application absent]
    CF -. no configured datasource .-> DB[(PostgreSQL absent or unverified)]
    U[Browser] -. no proxy configuration .-> N[Nginx absent or unverified]
```

The dotted relationships indicate missing/unverified integration, not a live
request path.

## Intended target request path (not yet implemented)

The following is a roadmap requirement, not a verified current-state
architecture:

```mermaid
flowchart TD
    U[Browser: permitted staff roles] --> N[Nginx reverse proxy]
    N --> CF[Adobe ColdFusion runtime]
    CF --> DB[(PostgreSQL via JDBC)]
    CF --> LOG[Application logs]
    CF --> JOB[Scheduled reminders]
```

Each component, supported version, network boundary and operational behavior
requires verification in later stages.

## Component status

| Component | Current evidence | Status |
|---|---|---|
| CFML application lifecycle and templates | No `Application.cfc`, `.cfm`, or `.cfc` source | NOT IMPLEMENTED |
| Authentication, sessions and RBAC | No application source or configuration | NOT IMPLEMENTED |
| Business modules | Roadmap requirements only | NOT IMPLEMENTED |
| PostgreSQL schema/data | No migrations, seeds, driver, or connection configuration | NOT IMPLEMENTED |
| Nginx | No local executable/process/config | NOT PRESENT LOCALLY / NOT VERIFIED AS DEPLOYMENT |
| Audit/error logs | No application logging configuration or logs | NOT IMPLEMENTED |
| Reminders and reports | Roadmap requirements only | NOT IMPLEMENTED |
| Backup/restore | No database or procedure | NOT IMPLEMENTED |

See the [discovery report](../discovery/DISCOVERY_REPORT.md) for evidence and
limitations.
