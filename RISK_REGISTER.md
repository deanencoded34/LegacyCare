# LegacyCare Risk Register

Severity reflects potential impact on project integrity or delivery, not a
claim that an unimplemented feature has a discovered vulnerability. Risks and
remediation status are mirrored in summary form in
[`IMPLEMENTATION_TRACKER.md`](IMPLEMENTATION_TRACKER.md).

| ID | Category | Severity | Likelihood | Risk / evidence | Mitigation and verification | Status |
|---|---|---|---|---|---|---|
| R-001 | Compatibility / delivery | HIGH | MEDIUM | Adobe docs list CF 2025 Update 14 and Ubuntu 24 LTS, but the linked support matrix is for Update 8 and its Java/database details could not be extracted. The local JDK is Microsoft OpenJDK 25.0.5.0.2; no full supported combination is verified. | Obtain/verify the current Adobe matrix for exact JDK/database/JDBC/web-server support before selecting or provisioning; document workarounds as unsupported. | OPEN |
| R-002 | Operations / verification | HIGH | MEDIUM | No authorized CF runtime, PostgreSQL service, Nginx service, or target deployment is available in the inspected environment. Runtime claims could be fabricated or impossible to validate. | Obtain an authorized local Developer/runtime environment and database/proxy services; mark dependent checks BLOCKED until available. | OPEN |
| R-003 | Discovery / requirements | HIGH | HIGH | No legacy application source, schema, operational documents or legacy-environment evidence exists in the repository. | Preserve the reconstruction boundary; inspect any later-supplied artifacts and do not invent legacy behavior. | OPEN |
| R-004 | Governance / source naming | LOW | LOW | Task directive names `LegacyCare_Implementation_Stages.md`; repository contains the complete roadmap as `Implementation Roadmap.md`. | Treat existing roadmap as authoritative by matching scope/content; avoid duplicate sources and note filename discrepancy. | RESOLVED |
| R-005 | Security / data | HIGH | MEDIUM | No application security implementation or tests exist yet; clinical/financial information requires strict controls. | Security begins in schema/application foundation; enforce server-side authorization, safe logs and synthetic-only data, with staged security tests. | OPEN |
| R-006 | Integrity / business rules | HIGH | MEDIUM | Duplicate criteria, time-zone behavior, financial currency/tax/rounding and record correction rules are undecided. | Document decisions with evidence/assumptions before database and module implementation; add integrity and workflow tests. | OPEN |
| R-007 | Operations / recovery | MEDIUM | MEDIUM | Backup storage, retention, encryption and recovery objectives are not defined or tested. | Establish simulation assumptions in Stage 6; test restore to a separate database and record evidence. | OPEN |
| R-008 | Scope / target migration | MEDIUM | MEDIUM | Stage 9 target platform and whether implementation is in simulation scope are intentionally unspecified. | Do not choose prematurely; compare options and confirm scope in Stage 8 with approval before Stage 9. | OPEN |

## Current blockers

- Runtime/deployment verification cannot begin until a supported and licensed
  environment and dependency combination are established.
- Discovery of legacy behavior is blocked by absence of legacy artifacts; the
  reconstruction can proceed only with that limitation explicit.
