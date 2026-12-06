# LegacyCare Asset Inventory

**Inventory date:** 2026-12-06
**Scope:** Files in the inspected repository, not assets in an unavailable
legacy deployment.

## Available project assets

| Path | Type / provenance | Current state | Discovery note |
|---|---|---|---|
| `Implementation Roadmap.md` | Project roadmap in repository | Present; authoritative ten-stage plan | Project requirements, not legacy application source |
| `README.md` | Project overview | Present | States simulation scope and synthetic-data policy |
| `IMPLEMENTATION_TRACKER.md` | Project execution record | Present | Holds baseline, stage/task statuses, risks and approval history |
| `PROJECT_PLAN.md` | Stage plan | Present | Governance deliverable; not application behavior evidence |
| `DECISION_LOG.md` | Decision record | Present | Separates accepted choices from pending technical decisions |
| `RISK_REGISTER.md` | Risk record | Present | Tracks known delivery and verification risks |
| `CHANGELOG.md` | Change record | Present | Tracks significant project documentation changes |
| `docs/discovery/DEPENDENCY_INVENTORY.md` | Dependency assessment | Present; updated during Stage 1 | Environment evidence and compatibility unknowns |
| `docs/discovery/ASSET_INVENTORY.md` | This inventory | Present; created during Stage 1 | No legacy assets supplied |
| `docs/discovery/DISCOVERY_REPORT.md` | Discovery assessment | Present; created during Stage 1 | Records evidence, unknowns and blockers |
| `docs/architecture/CURRENT_STATE.md` | Current-state view | Present; created during Stage 1 | Documents the repository-only state |
| `docs/workflows/WORKFLOWS.md` | Initial workflow inventory | Present; created during Stage 1 | Roadmap capabilities, not verified legacy workflows |

## Legacy/application asset search

The inspected repository contains no `Application.cfc`, `.cfm` template,
`.cfc` component, SQL schema/migration/seed, JDBC JAR, Nginx configuration,
Docker configuration, application logs, database export, or application test
source. No application routes, screens, forms, static assets, scheduled tasks,
or integrations can be inventoried from implementation evidence.

## Missing or inaccessible asset classes

| Asset class | Status | Required follow-up |
|---|---|---|
| Legacy source repository or application archive | Not supplied in repository | Record as unavailable; inspect if later provided |
| Runtime/application configuration | Not supplied | Do not infer versions or secrets |
| Database schema, export or metadata | Not supplied | No data inventory or integrity claim can be made |
| Deployment, Nginx and operations documents | Not supplied | Verify in Stage 2 only for the selected reconstruction environment |
| Application/database/system logs | No legacy host or log artifacts supplied | No operational behavior inferred |
| Real patient or production data | Not present or requested | Synthetic-only project boundary remains in force |
