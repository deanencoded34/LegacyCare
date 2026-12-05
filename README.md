# LegacyCare

LegacyCare is a simulated enterprise application-modernization lab for a clinic management system.

## Scope

The project uses Adobe ColdFusion / CFML, PostgreSQL, Nginx, HTML, CSS, JavaScript, and a Linux deployment target. Docker must be used only if the selected runtime and supporting components are verified as compatible and supported.

The repository is being implemented through the stages in [`Implementation Roadmap.md`](Implementation%20Roadmap.md). All test, demonstration, and seed data must be synthetic. This repository must not be represented as evidence of actual professional client work.

## Repository status

This project is at Stage 0 — Project setup and governance. The implementation tracker is [`IMPLEMENTATION_TRACKER.md`](IMPLEMENTATION_TRACKER.md).

Current baseline:

- No ColdFusion application source is implemented yet.
- No PostgreSQL schema or migration is implemented yet.
- No runtime or dependency versions have been verified yet.
- No real patient or production information is permitted.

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
