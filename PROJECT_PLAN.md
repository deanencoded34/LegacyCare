# LegacyCare Project Plan

## Purpose and boundaries

LegacyCare is a simulated modernization lab for a clinic-management
application. The intended application uses Adobe ColdFusion/CFML, PostgreSQL
via JDBC, Nginx, HTML/CSS/JavaScript, Git and Linux. Docker is optional and may
be used only after its compatibility, support and licensing status is verified.
Use synthetic data exclusively. This repository does not represent actual
professional client work.

The full stage activities and exit criteria are in
[`Implementation Roadmap.md`](Implementation%20Roadmap.md). This plan is its
execution index. Unknown behavior and unsupported environment assumptions must
be documented, not invented or reported as verified.

## Stage and approval plan

| Stage | Name | Planned result | Exit gate |
|---|---|---|---|
| 0 | Project setup and governance | Controlled repository, scope, evidence, decisions and risks | Scope and governance established; assumptions distinct from verified facts |
| 1 | Discovery and legacy-system assessment | Evidence-based current-state system and risk understanding | Known system, unknowns, evidence and major risks documented |
| 2 | Architecture and environment verification | Verified runtime/dependency matrix and reproducible request path | Supported CF/Java/OS/JDBC combination verified; Nginx and PostgreSQL connectivity demonstrated |
| 3 | Database design and data foundations | Documented schema, migrations and synthetic fixtures | Clean migration/seed and integrity checks succeed |
| 4 | Application foundation and security | Running CFML shell, shared services, authentication and authorization | Login/session/access controls work and fail safely |
| 5 | Core business modules | Patient, appointments, staff, consultations and billing | Mandatory patient-to-appointment-to-consultation-to-invoice workflow passes |
| 6 | Supporting services and operations | Audit, error logging, reminders, reports and recovery procedures | Supporting capabilities tested; backup restores into a separate environment |
| 7 | Verification, repair and stabilization | Regression suite, defect disposition and acceptance evidence | Clean deployment and Phase 1 acceptance pass; no unresolved critical defects |
| 8 | Migration analysis and specification | Requirements, mappings, options, migration and transition plans | Specification is traceable, reviewed and has explicit decisions/open issues |
| 9 | Modernization and transition preparation | Target increments where in scope, rehearsal and handover | Reconciliation, readiness and rollback gates pass |

Stages execute sequentially. At each major gate, implementation pauses and the
stage is submitted for explicit user approval. Approval is recorded in
[`IMPLEMENTATION_TRACKER.md`](IMPLEMENTATION_TRACKER.md) before the next stage
starts. A submitted stage is not automatically approved or completed.

## Engineering and change process

For each stage: inspect existing evidence; refine task-level scope in the
tracker; implement only the active stage; execute the smallest relevant checks;
repair failures and rerun regression checks; update documentation, risk/defect
records and evidence; then submit for approval. Record whether verification was
static, syntax-only, unit, integration, runtime or blocked.

Use short-lived branches named `stage/<stage-id>-<slug>` or `fix/<slug>` for
future work; keep `main` as the integration branch and merge reviewed changes
through pull requests. Use conventional commit subjects (`docs:`, `feat:`,
`fix:`, `test:`, `chore:`) with a concise imperative description. These are
project working conventions, not claims that remote branch protections or
required reviews are configured. Track work and defects in the implementation
tracker unless the repository issue tracker is adopted explicitly. Record
assumptions and decisions separately from facts in `DECISION_LOG.md`.

## Initial implementation boundary

As of 2026-12-06, project governance and Stage 1 discovery documentation exist.
No CFML source, database schema, tests, runtime, or deployment configuration is
present. The roadmap is present as `Implementation Roadmap.md`; its name
differs from the filename originally cited in the task directive. Stage 1
documents available artifacts and the absence of legacy source; later work
must not claim legacy reverse engineering where no source exists.

## Source of truth

- Stage/status/task/approval/evidence record: `IMPLEMENTATION_TRACKER.md`
- Stage activities and original exit criteria: `Implementation Roadmap.md`
- Recorded decisions: `DECISION_LOG.md`
- Risk status and remediation: `RISK_REGISTER.md`
- User-facing scope and synthetic-data policy: `README.md`
