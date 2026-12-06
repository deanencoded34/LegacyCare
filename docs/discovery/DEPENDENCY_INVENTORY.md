# LegacyCare Dependency Inventory

**Inventory date:** 2026-12-06
**Evidence boundary:** Repository contents, the current Ubuntu development
container, and vendor documentation reviewed during Stage 2. This container is
not a selected or verified deployment environment.

## Runtime and platform dependencies

| Dependency | Observed evidence | Version / status | Assessment |
|---|---|---|---|
| Adobe ColdFusion | No `cfusion`/`coldfusion` executable or matching process; no `Application.cfc`, `.cfm`, or `.cfc` files. Adobe current update page lists 2025 Update 14 | Candidate: 2025 Update 14; not installed | BLOCKED — exact Java pairing and authorized runtime/license not verified |
| Java | `java -version`; Adobe support matrix link reviewed but PDF has no extractable text in available tools | Microsoft OpenJDK 25.0.5.0.2 LTS locally; supported CF JDK unknown | PRESENT in development container; do not assume ColdFusion compatibility |
| Operating system | `/etc/os-release`, `uname -a`; Adobe CF2025 system requirements | Ubuntu 24.04.5 LTS; Linux x86_64, kernel 6.8.0-1070-azure | Ubuntu 24 LTS is listed by Adobe; deployment host and full stack remain unverified |
| PostgreSQL | `psql` is not on PATH; no PostgreSQL process observed; Adobe FAQ lists PostgreSQL generally | Server version/service unknown | BLOCKED — exact Adobe-supported version and connectivity not verified |
| PostgreSQL JDBC driver | No JAR or datasource/application configuration found; pgJDBC download page lists `42.7.15`, Java 8+ and PostgreSQL 8.4+ | Candidate only; not deployed | BLOCKED — must match Adobe-supported JDK and database versions |
| Nginx | `nginx` is not on PATH; no Nginx process/config; generic Nginx proxy module documented | Version not selected | BLOCKED — Adobe-specific integration and live request path unverified |
| Docker | `docker --version`; Adobe docs mention containerization, but no selected official image/support/license evidence | Client 29.9.2; daemon status unknown | NOT SELECTED — do not infer Adobe support from CLI presence |
| Git | `git --version` | 2.56.0 | PRESENT; repository is hosted on GitHub |
| HTML/CSS/JavaScript | Repository inventory | No application assets | NOT IMPLEMENTED |
| Tests / test framework | Repository inventory | No test source, runner or framework | NOT IMPLEMENTED |
| Markdown / Mermaid | Roadmap and project documentation | Present in Markdown | PARTIAL — no application architecture or runtime diagram is evidence of a deployed system |

The current container reports 15 GiB memory and a 32 GiB workspace filesystem
(19 GiB available at inspection). These are transient development-environment
measurements, not capacity requirements or target infrastructure specifications.

## External integrations and operational dependencies

No email/messaging provider, identity provider, external API, file storage
service, deployed scheduled-job service, or production/legacy database
connection is documented or configured in the inspected repository. Their
existence in any external system is **unknown**, not disproved.

## Compatibility and deployment gates

- Adobe documents Ubuntu 24 LTS for ColdFusion 2025; its linked support matrix
  points to the Update 8 PDF while the updates page lists Update 14. The exact
  current Java/database matrix remains unverified.
- Do not infer Adobe ColdFusion compatibility from the locally installed Java
  25 or Docker CLI version.
- A native Ubuntu deployment is the current candidate; Docker is not selected.
  No exact JDK, PostgreSQL version, deployed pgJDBC, or Nginx integration is
  approved.
- Stage 2 remains blocked until an authorized runtime/services and exact
  supported matrix are available and the actual request path is tested.
- See [`DISCOVERY_REPORT.md`](DISCOVERY_REPORT.md),
  [`ENVIRONMENT_BASELINE.md`](../architecture/ENVIRONMENT_BASELINE.md), and
  [`DEPLOYMENT_ARCHITECTURE.md`](../architecture/DEPLOYMENT_ARCHITECTURE.md).
