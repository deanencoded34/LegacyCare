# LegacyCare

LegacyCare is a simulated enterprise application-modernization lab for a clinic management system.

## Scope

The project uses Adobe ColdFusion / CFML, PostgreSQL, Nginx, HTML, CSS, JavaScript, and a Linux deployment target. Docker must be used only if the selected runtime and supporting components are verified as compatible and supported.

The repository is being implemented through the stages in [`Implementation Roadmap.md`](Implementation%20Roadmap.md), with execution and approval status recorded in [`IMPLEMENTATION_TRACKER.md`](IMPLEMENTATION_TRACKER.md). The [`PROJECT_PLAN.md`](PROJECT_PLAN.md), [`DECISION_LOG.md`](DECISION_LOG.md), and [`RISK_REGISTER.md`](RISK_REGISTER.md) record governance, decisions, and risks. All test, demonstration, and seed data must be synthetic. This repository must not be represented as evidence of actual professional client work.

## Repository status

Stage 0 and Stage 1 are approved. Stage 2 — Architecture and environment verification — is blocked on exact supported ColdFusion/JDK/database compatibility evidence and an authorized runtime with PostgreSQL/Nginx services.

Current baseline:

- No ColdFusion application source is implemented yet.
- No PostgreSQL schema or migration is implemented yet.
- No supported ColdFusion/deployment stack or dependency combination has been verified. Local tool versions are recorded in the discovery dependency inventory.
- No real patient or production information is permitted.

The roadmap is named `Implementation Roadmap.md` in this repository; it is the
authoritative stage plan despite the alternate filename cited in the task
directive. The current repository does not include legacy application source
or a verified target operating environment, so legacy behavior and runtime
compatibility must not be claimed as verified.

The Stage 1 [`discovery report`](docs/discovery/DISCOVERY_REPORT.md),
[`asset inventory`](docs/discovery/ASSET_INVENTORY.md), and
[`current-state assessment`](docs/architecture/CURRENT_STATE.md) record the
repository and development-container evidence, including known limitations.

## Technology

- Adobe ColdFusion and CFML
- PostgreSQL with JDBC
- Nginx reverse proxy
- HTML, CSS, and JavaScript
- Git and Markdown
- Linux deployment, Docker only when verified

## Governance

Implementation follows the roadmap sequentially. Changes require repository evidence, tests, documentation, and tracker updates. Major stages require explicit user approval before the next stage begins.

## Synthetic-data policy

Do not commit real patient records, credentials, confidential healthcare information, or production secrets. Use only fabricated values and local development secrets in templates.
