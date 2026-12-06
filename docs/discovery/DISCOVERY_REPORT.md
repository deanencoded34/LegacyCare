# LegacyCare Discovery Report

**Assessment date:** 2026-12-06
**Repository:** `deanencoded34/LegacyCare`, branch `main`
**Latest inspected repository commit:** `0772aad`
**Assessment type:** Repository and current development-container inventory;
not a production or legacy-system assessment.

## Executive summary

The repository contains a complete ten-stage modernization roadmap and project
governance documentation, but no legacy application implementation or running
clinic system. There are no CFML templates/components, database schema or
exports, Nginx configuration, deployed application logs, or business-workflow
screens. Therefore no legacy behavior, security control, data integrity,
performance characteristic, or operational procedure can be confirmed.

Per the roadmap, the project must be treated as a controlled reconstruction of
the scenario, not as reverse engineering of an existing system. The available
Linux development container has Java 25 and Docker CLI, but no observed
ColdFusion, PostgreSQL client/process, or Nginx. These observations do not
establish a supported target environment. Stage 2 must verify the ColdFusion
release, Java pairing, OS, JDBC/PostgreSQL compatibility, licensing, and proxy
deployment before provisioning.

## Scope and method

Inspected the complete repository file inventory and Git state, read the
project README, roadmap, tracker, and dependency inventory, and searched for
CFML, SQL, JDBC, Nginx, Docker, and configuration artifacts. Checked current
container OS/architecture, memory and workspace disk snapshot, Java/Git/Docker
CLI versions, relevant executable availability, and application/database/web
server processes.

Environment observations are limited to this development container on the
assessment date. They must not be generalized to the target deployment or
assumed stable.

## Findings

| ID | Finding | Classification | Evidence / consequence |
|---|---|---|---|
| F-001 | The repository has governance and a roadmap, but no clinic application source. | VERIFIED | Asset inventory and targeted file search found no `Application.cfc`, `.cfm`, `.cfc`, or application assets. |
| F-002 | No database schema, migration, seed, JDBC driver, export or configured datasource is present. | VERIFIED | Repository inventory and targeted artifact search; no database integration can be tested. |
| F-003 | No ColdFusion runtime or process is observed in the development container. | VERIFIED for inspected container | `cfusion`/`coldfusion` not on PATH and no matching process; a separate licensed environment is unknown. |
| F-004 | PostgreSQL server availability is unknown; `psql` is absent and no PostgreSQL process is observed locally. | VERIFIED local observation; external availability UNKNOWN | No connectivity test or server version can be claimed. |
| F-005 | Nginx is not installed/observed locally and no proxy configuration exists in the repository. | VERIFIED local observation | No reverse-proxy behavior is implemented or verified. |
| F-006 | Local environment is Ubuntu 24.04.5 LTS, x86_64, Linux kernel 6.8.0-1070-azure; OpenJDK 25.0.5.0.2; Git 2.56.0; Docker CLI 29.9.2. | VERIFIED development-container observation | Docker daemon and ColdFusion/Java compatibility are not verified; no deployment choice follows from these versions. |
| F-007 | The roadmap defines five business modules and a mandatory end-to-end workflow, but their behavior is not present in the repository. | VERIFIED as project scope; NOT IMPLEMENTED as functionality | See [`../workflows/WORKFLOWS.md`](../workflows/WORKFLOWS.md); no legacy workflow has been traced. |
| F-008 | No authentication, session, RBAC, validation, output encoding, CSRF, audit, error-handling, reminder, reporting, or backup implementation is present. | VERIFIED repository state | These remain requirements and risks, not observed controls or defects in an existing application. |
| F-009 | No external integration or operational ownership is documented. | VERIFIED documentation state; external reality UNKNOWN | Email/messaging, identity, storage, scheduled job and production services remain unconfirmed. |
| F-010 | The requested roadmap filename differs from the repository filename. | VERIFIED | `Implementation Roadmap.md` contains the complete matching ten-stage plan; no duplicate is needed. |

## Current asset, environment and workflow records

- [`ASSET_INVENTORY.md`](ASSET_INVENTORY.md) lists supplied project artifacts
  and missing legacy assets.
- [`DEPENDENCY_INVENTORY.md`](DEPENDENCY_INVENTORY.md) records observed tools
  and unverified compatibility questions.
- [`../architecture/CURRENT_STATE.md`](../architecture/CURRENT_STATE.md)
  diagrams the repository-only current state.
- [`../workflows/WORKFLOWS.md`](../workflows/WORKFLOWS.md) labels all module
  workflows as roadmap scope rather than observed system behavior.

## Risks and follow-up

The principal blockers are lack of legacy artifacts and lack of a verified,
licensed ColdFusion/PostgreSQL/Nginx environment. These are tracked in the
root [`RISK_REGISTER.md`](../../RISK_REGISTER.md). The business rules for
duplicate detection, time zones, clinical amendments, billing/currency and
reminder delivery remain open decisions.

Stage 1 establishes what is and is not available; it does not select or install
the application stack. Stage 2 must verify compatibility from official vendor
sources. Stage 3 must derive the relational model from documented workflows
without representing it as recovered legacy schema.

## Stage 1 conclusion

The known repository state, evidence boundary, missing artifacts, local
environment facts and major follow-up risks are documented. No behavior has
been changed and no legacy-system functionality is claimed. Stage 1 exit review
is ready for user approval.
