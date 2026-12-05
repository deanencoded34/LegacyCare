# LegacyCare --- Enterprise Application Modernization Lab

## End-to-End Implementation Stages and Step-by-Step Delivery Plan

**Project type:** Simulated enterprise engagement (not claimed
professional client work)\
**System:** Legacy healthcare clinic management application\
**Legacy application stack:** Adobe ColdFusion / CFML, PostgreSQL,
Nginx, HTML, CSS and JavaScript\
**Deployment target:** Linux; Docker only where the selected ColdFusion
version and supporting components are verified as compatible\
**Data policy:** Synthetic data only\
**Documentation format:** Markdown and Mermaid\
**Version control:** Git

------------------------------------------------------------------------

## 1. Project purpose

LegacyCare simulates an enterprise engagement to understand, assess,
maintain and eventually modernize an aging clinic management application
whose original developers are unavailable and whose documentation is
incomplete.

The work must not begin by assuming that the legacy application should
be replaced. The first responsibility is to establish what the system
does, how it is built, what it depends on, how its users work, and what
risks exist. Implementation and modernization decisions must be
supported by evidence.

The engagement has six outcomes:

1.  Assess the existing application and its operating environment.
2.  Document its architecture, dependencies, data structures and
    business workflows.
3.  Identify technical, security, data and operational risks.
4.  Maintain and repair existing functionality.
5.  Produce a migration specification grounded in verified requirements.
6.  Prepare for and support a controlled transition to a modern
    platform.

This plan describes the full proposed delivery lifecycle. Where the
original scenario has not specified detailed requirements for later
phases, the stages below define a practical implementation sequence
rather than claiming that undocumented client requirements already
exist.

## 2. Scope

### 2.1 Core business modules

  -----------------------------------------------------------------------
  Module                  Responsibilities        Initial capabilities
  ----------------------- ----------------------- -----------------------
  Patient Management      Patient registration    Create, view, update,
                          and records             search and validate
                                                  patient records

  Appointments            Scheduling and          Create, view,
                          appointment lifecycle   reschedule, cancel and
                                                  track appointment
                                                  status

  Staff Management        Staff accounts and      Create and manage
                          access                  users, assign roles and
                                                  control permissions

  Consultations           Clinical consultation   Record, view and
                          records                 retrieve consultation
                                                  notes linked to
                                                  patients and
                                                  appointments

  Billing                 Financial records       Generate invoices,
                                                  record payments and
                                                  calculate outstanding
                                                  balances
  -----------------------------------------------------------------------

### 2.2 Supporting capabilities

-   Authentication and session management.
-   Role-based access control (RBAC).
-   Input validation and output encoding.
-   Audit logging for significant actions.
-   Database reporting.
-   Scheduled appointment reminders.
-   Application error logging and operational diagnostics.
-   Database backup and restore procedures.
-   Configuration and secrets management.
-   Automated and manual testing.

### 2.3 Explicit boundaries

-   Use synthetic patient, staff, appointment, consultation and billing
    data.
-   Do not connect to real patient records or production healthcare
    services.
-   Do not treat this simulated project as evidence of professional
    client delivery.
-   Do not assume a particular ColdFusion container image, Java version,
    operating system or database driver is supported until compatibility
    is checked against authoritative vendor documentation.
-   Do not introduce a replacement application before the legacy system
    has been assessed and its behaviour documented.
-   Do not silently change clinical or financial business rules during
    maintenance.

------------------------------------------------------------------------

# 3. Delivery lifecycle at a glance

The work is organised into ten stages. Each stage has an objective,
ordered activities, deliverables and an exit gate.

  -----------------------------------------------------------------------
  Stage                   Name                    Main result
  ----------------------- ----------------------- -----------------------
  0                       Project setup and       Controlled repository,
                          governance              scope and working
                                                  practices

  1                       Discovery and           Evidence-based
                          legacy-system           understanding of the
                          assessment              current system

  2                       Architecture and        Verified technical
                          environment             baseline and
                          verification            reproducible
                                                  environment

  3                       Database design and     Documented, tested
                          data foundations        relational data model

  4                       Application foundation  Running CFML
                          and security            application with secure
                                                  access foundations

  5                       Core business modules   Complete patient,
                                                  appointment, staff,
                                                  consultation and
                                                  billing workflows

  6                       Supporting services and Audit, reminders,
                          operations              reporting, error
                                                  handling and backup
                                                  capabilities

  7                       Verification, repair    Tested, repaired and
                          and stabilization       demonstrably reliable
                                                  Phase 1 application

  8                       Migration analysis and  Approved target-state
                          specification           requirements and
                                                  migration plan

  9                       Modernization and       Controlled migration
                          transition preparation  implementation and
                                                  cutover readiness
  -----------------------------------------------------------------------

The stages are sequential at their major gates, but documentation,
testing and risk management continue throughout the project.

------------------------------------------------------------------------

# 4. Detailed implementation stages

## Stage 0 --- Project setup and governance

### Objective

Establish a controlled engineering workspace and define how project
work, evidence, decisions and changes will be managed.

### Step-by-step activities

1.  Create the project Git repository.
2.  Establish the initial directory structure.
3.  Add a `README.md` explaining the scenario, scope, technology stack
    and synthetic-data rule.
4.  Create a `PROJECT_PLAN.md` containing the stages and completion
    gates.
5.  Create a `DECISION_LOG.md` for architectural and implementation
    decisions.
6.  Create a `RISK_REGISTER.md` for identified risks, impact,
    likelihood, mitigation and status.
7.  Create an `ISSUES.md` or use the repository issue tracker for
    defects and tasks.
8.  Define Git branching and commit conventions.
9.  Define a change process: describe the change, assess impact,
    implement, test, document and review.
10. Record assumptions separately from verified facts.
11. Define how evidence will be captured: commands, configuration
    excerpts, test results, screenshots where useful and source
    references.
12. Confirm that all test data is synthetic.

### Suggested repository structure

``` text
legacycare/
├── README.md
├── PROJECT_PLAN.md
├── CHANGELOG.md
├── docs/
│   ├── discovery/
│   ├── architecture/
│   ├── database/
│   ├── workflows/
│   ├── security/
│   ├── operations/
│   ├── testing/
│   ├── risks/
│   └── migration/
├── app/
│   ├── Application.cfc
│   ├── index.cfm
│   ├── components/
│   ├── views/
│   ├── layouts/
│   ├── includes/
│   └── assets/
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── reports/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── acceptance/
├── infrastructure/
│   ├── nginx/
│   ├── docker/
│   └── scripts/
└── evidence/
    ├── environment/
    ├── assessment/
    └── verification/
```

Adapt this structure after confirming the actual ColdFusion project
conventions and deployment model. Do not force a directory layout that
conflicts with the application server.

### Deliverables

-   Git repository.
-   Project README and plan.
-   Initial risk register and decision log.
-   Agreed scope and synthetic-data policy.
-   Issue and evidence management approach.

### Exit gate

The repository is initialized, the scope is explicit, and project
assumptions can be distinguished from verified facts.

------------------------------------------------------------------------

## Stage 1 --- Discovery and legacy-system assessment

### Objective

Establish what exists before changing it. If source code or a running
legacy environment is available, inspect it without making unapproved
changes. If no legacy source is supplied, record that limitation and
treat the initial application as a controlled reconstruction of the
scenario rather than pretending to have reverse-engineered a real
system.

### Step-by-step activities

1.  Identify all available source repositories, application archives,
    configuration files, database exports and operational documents.
2.  Record the source and date of each artifact.
3.  Identify the ColdFusion version, edition and installed update level,
    if an environment exists.
4.  Identify the Java runtime used by the ColdFusion server.
5.  Identify the operating system, architecture, memory, storage and
    relevant system services.
6.  Identify the web-server version and current reverse-proxy
    configuration.
7.  Identify the PostgreSQL version, extensions, database names and
    connection method.
8.  Locate `Application.cfc`, `.cfm` templates, `.cfc` components, SQL
    scripts, scheduled tasks and static assets.
9.  Inventory application routes, screens, forms and user-visible
    functions.
10. Identify authentication, session, authorization and
    password-handling mechanisms.
11. Trace representative workflows through templates, CFCs, SQL and
    database tables.
12. Identify external integrations, email or messaging dependencies,
    file storage and scheduled jobs.
13. Inspect application, web-server, database and system logs where
    available.
14. Record missing documentation, unavailable credentials, inaccessible
    environments and unknown behaviour.
15. Create a current-state system context diagram.
16. Create an initial application component and dependency inventory.
17. Create a preliminary data inventory without exposing real personal
    or clinical information.
18. Record defects and operational concerns as evidence-backed findings.
19. Classify each finding as verified, inferred, unverified or blocked.
20. Produce a discovery report and prioritize follow-up investigations.

### Assessment areas

-   Application structure and code quality.
-   Runtime and infrastructure support.
-   Database schema, constraints and data integrity.
-   Authentication and authorization.
-   Input validation and output encoding.
-   Error handling and logging.
-   Backup, restore and disaster recovery.
-   Scheduled tasks and background processing.
-   Performance and capacity.
-   Maintainability and testability.
-   Operational ownership and deployment process.

### Deliverables

-   `docs/discovery/DISCOVERY_REPORT.md`
-   `docs/discovery/ASSET_INVENTORY.md`
-   `docs/discovery/DEPENDENCY_INVENTORY.md`
-   `docs/architecture/CURRENT_STATE.md`
-   Initial workflow inventory.
-   Evidence-backed findings and updated risk register.

### Exit gate

The known system, its unknowns, evidence sources and major risks are
documented. No critical behaviour is changed merely to make the code
easier to understand.

------------------------------------------------------------------------

## Stage 2 --- Architecture and environment verification

### Objective

Select and verify a technically compatible development environment for
the ColdFusion application and its supporting services.

### Step-by-step activities

1.  Select a specific Adobe ColdFusion version appropriate to the
    simulation.
2.  Consult Adobe's official support and compatibility documentation for
    that version.
3.  Verify the required Java version and supported Java distribution.
4.  Verify operating-system and architecture compatibility.
5.  Verify PostgreSQL compatibility and the appropriate JDBC driver.
6.  Verify Nginx compatibility and the intended reverse-proxy
    configuration.
7.  Determine whether the chosen ColdFusion runtime can be deployed in
    the proposed Linux environment.
8.  Investigate whether an official or vendor-supported container
    deployment option exists for the selected version.
9.  If using Docker, verify image provenance, licensing, support status,
    runtime configuration and persistence requirements.
10. Document any unsupported or experimental deployment choices
    explicitly.
11. Provision the development environment.
12. Install and configure the ColdFusion runtime using the verified
    procedure.
13. Configure the PostgreSQL service and database connectivity.
14. Configure Nginx as a reverse proxy.
15. Configure application and database network boundaries.
16. Configure environment-specific settings outside version control.
17. Configure secrets so passwords and credentials are not committed to
    Git.
18. Start the application and verify the request path from browser
    through Nginx to ColdFusion and PostgreSQL.
19. Capture runtime versions and successful connectivity checks.
20. Document environment recreation and troubleshooting procedures.

### Expected request path

``` mermaid
flowchart TD
    U[Browser: Reception, Clinician, Admin] --> N[Nginx Reverse Proxy]
    N --> CF[Adobe ColdFusion Runtime]
    CF --> DB[(PostgreSQL)]
    CF --> LOG[Application Logs]
    CF --> JOB[Scheduled Tasks]
```

### Deliverables

-   `docs/architecture/ENVIRONMENT_BASELINE.md`
-   `docs/architecture/DEPLOYMENT_ARCHITECTURE.md`
-   Verified version and compatibility matrix.
-   Nginx configuration.
-   Environment configuration template without secrets.
-   Reproducible setup instructions.
-   Runtime and database connectivity evidence.

### Exit gate

The selected ColdFusion, Java, operating-system and JDBC combination is
verified. The application can be reached through Nginx and connect to
PostgreSQL. Any unsupported deployment assumptions are documented.

------------------------------------------------------------------------

## Stage 3 --- Database design and data foundations

### Objective

Establish a relational data model that supports all five business
modules, preserves data integrity and can be documented and migrated.

### Step-by-step activities

1.  Identify entities and relationships required by the business scope.
2.  Define primary keys and foreign keys.
3.  Define column types, nullability, defaults and validation
    constraints.
4.  Define unique constraints and indexes based on expected queries.
5.  Define status values and permitted state transitions.
6.  Define how timestamps and time zones will be stored and displayed.
7.  Define how money and currency values will be represented using
    appropriate decimal types.
8.  Define patient identity and duplicate-detection rules for synthetic
    records.
9.  Define staff, role and permission relationships.
10. Define appointment-to-patient and appointment-to-staff
    relationships.
11. Define consultation relationships to patients, appointments and
    clinicians.
12. Define invoice, invoice-line and payment relationships.
13. Define audit-event storage and the actor/action/target relationship.
14. Define reminder delivery and retry tracking if reminders are
    implemented.
15. Produce an entity-relationship diagram.
16. Write version-controlled database migrations.
17. Add synthetic seed data with no real patient information.
18. Add indexes and constraints.
19. Test migrations against a clean database.
20. Test rollback or documented recovery procedures for schema changes.
21. Verify foreign-key enforcement and invalid-data rejection.
22. Document the data dictionary and retention assumptions.

### Candidate entities

  -----------------------------------------------------------------------
  Entity                              Purpose
  ----------------------------------- -----------------------------------
  `patients`                          Patient demographic and
                                      registration information

  `staff`                             Staff account and profile
                                      information

  `roles`                             Named access roles

  `permissions`                       Individual application permissions

  `staff_roles`                       Staff-to-role assignments

  `role_permissions`                  Role-to-permission assignments

  `appointments`                      Appointment schedule and status

  `consultations`                     Clinical consultation records

  `invoices`                          Invoice headers and totals

  `invoice_items`                     Individual invoice charges

  `payments`                          Payment transactions and references

  `audit_logs`                        Significant user and system events

  `reminder_jobs`                     Reminder scheduling and delivery
                                      state, if required
  -----------------------------------------------------------------------

This is a starting model, not a claim that every table is mandatory.
Refine it through workflow analysis and avoid storing the same fact in
multiple places without a clear reason.

### Deliverables

-   `docs/database/DATA_MODEL.md`
-   `docs/database/ENTITY_RELATIONSHIP_DIAGRAM.md`
-   `docs/database/DATA_DICTIONARY.md`
-   Version-controlled SQL migrations.
-   Synthetic seed scripts.
-   Database integrity test results.

### Exit gate

A clean database can be created from migrations, seeded with synthetic
data and validated against the documented relationships and constraints.

------------------------------------------------------------------------

## Stage 4 --- Application foundation and security

### Objective

Create the reusable CFML application foundation before implementing the
business modules.

### Step-by-step activities

1.  Implement `Application.cfc`.
2.  Configure application name, application lifecycle and session
    management.
3.  Configure session timeout and secure cookie settings appropriate to
    the environment.
4.  Establish request lifecycle and error-handling conventions.
5.  Configure the PostgreSQL datasource using the verified JDBC driver.
6.  Keep credentials outside source control.
7.  Establish reusable CFCs for database access and shared services.
8.  Define a consistent approach to parameterized SQL queries.
9.  Establish common layouts, navigation and view rendering.
10. Implement authentication services.
11. Implement login and logout.
12. Implement secure password hashing using an appropriate supported
    mechanism.
13. Ensure password verification uses the matching secure mechanism.
14. Implement session regeneration after successful authentication.
15. Implement session expiration and invalidation.
16. Implement role and permission checks on the server side.
17. Ensure hiding a user-interface control is never treated as
    authorization.
18. Implement request and form input validation.
19. Apply output encoding to untrusted data rendered in HTML.
20. Add CSRF protections to state-changing requests.
21. Add safe error responses that do not expose stack traces, SQL,
    credentials or internal paths to users.
22. Add structured application logging.
23. Create a consistent authorization-denied and not-found response.
24. Add initial automated tests for authentication, sessions and access
    control.

### Suggested application responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  `Application.cfc`                   Application lifecycle, session and
                                      request configuration

  Authentication CFC                  Login, logout and identity
                                      verification

  Authorization CFC                   Role and permission checks

  Database CFC/service                Shared database access conventions

  Validation CFC                      Reusable input validation

  Audit CFC/service                   Recording significant events

  Error/logging service               Consistent diagnostics and error
                                      handling
  -----------------------------------------------------------------------

### Deliverables

-   Running CFML application shell.
-   `Application.cfc`.
-   Database connectivity.
-   Authentication and authorization services.
-   Shared layouts and navigation.
-   Security design notes.
-   Initial automated security tests.

### Exit gate

A user can authenticate, access only permitted areas, maintain a valid
session and log out. Unauthorized requests are rejected server-side, and
application errors are handled safely.

------------------------------------------------------------------------

## Stage 5 --- Core business modules

### Objective

Implement the five business modules and connect them into an end-to-end
clinic workflow.

Implement each module in the sequence below. For every module, follow
the same engineering cycle:

1.  Confirm business requirements and user roles.
2.  Define the workflow and state transitions.
3.  Define or verify database structures.
4.  Implement server-side CFC business logic.
5.  Implement parameterized SQL operations.
6.  Implement CFML views and forms.
7.  Add validation and authorization.
8.  Add audit events for important actions.
9.  Add unit and integration tests.
10. Verify the workflow through the user interface.
11. Document the implemented behaviour and known limitations.

### 5.1 Patient Management

**Step-by-step implementation**

1.  Define the synthetic patient registration fields.
2.  Define required and optional fields.
3.  Define validation and duplicate-detection rules.
4.  Implement patient creation.
5.  Implement patient list and search.
6.  Implement patient detail view.
7.  Implement patient update.
8.  Define whether records can be archived or deactivated; avoid
    destructive deletion where linked clinical or financial records must
    remain traceable.
9.  Enforce role permissions for patient access and modification.
10. Record patient creation and updates in the audit log.
11. Test valid, invalid, duplicate and incomplete records.

**Completion criteria**

-   Authorized users can register a synthetic patient.
-   Users can search and view patient records.
-   Authorized users can update permitted fields.
-   Invalid and duplicate records are handled consistently.
-   Access and changes are auditable.

### 5.2 Appointments

**Step-by-step implementation**

1.  Define appointment fields and permitted statuses.
2.  Define scheduling rules and required patient/staff relationships.
3.  Define how appointment dates, times and time zones are handled.
4.  Define conflict and double-booking rules.
5.  Implement appointment creation.
6.  Implement appointment list and calendar or schedule view.
7.  Implement appointment detail view.
8.  Implement rescheduling.
9.  Implement cancellation.
10. Implement status tracking.
11. Enforce permissions for reception and clinical users.
12. Record scheduling changes in the audit log.
13. Test conflicts, invalid dates, cancellation and rescheduling.

**Completion criteria**

-   Authorized users can schedule an appointment for a registered
    patient.
-   The appointment is linked to the appropriate patient and staff
    member.
-   Scheduling conflicts are handled according to documented rules.
-   Status changes and cancellations are recorded.

### 5.3 Staff Management

**Step-by-step implementation**

1.  Define staff profile fields.
2.  Define the initial roles, such as Administrator, Reception and
    Clinician.
3.  Define permissions for each role.
4.  Implement staff account creation.
5.  Implement staff profile updates.
6.  Implement role assignment and revocation.
7.  Implement account activation and deactivation.
8.  Prevent unauthorized users from managing accounts or permissions.
9.  Define safe administrator recovery procedures.
10. Record account and permission changes in the audit log.
11. Test each role against allowed and denied operations.

**Completion criteria**

-   Administrators can manage staff accounts and role assignments.
-   Users cannot grant themselves additional permissions.
-   Deactivated accounts cannot authenticate.
-   Role restrictions are enforced on the server.

### 5.4 Consultations

**Step-by-step implementation**

1.  Define consultation fields and the minimum required information.
2.  Define how a consultation is associated with a patient and
    appointment.
3.  Define which roles may create, view or amend consultation records.
4.  Implement consultation creation.
5.  Implement consultation list and patient consultation history.
6.  Implement consultation detail view.
7.  Define amendment and correction rules.
8.  Preserve traceability of changes to clinical records.
9.  Avoid exposing clinical notes to roles without permission.
10. Record consultation creation and permitted changes in the audit log.
11. Test missing relationships, unauthorized access and record
    retrieval.

**Completion criteria**

-   Authorized clinicians can record a consultation.
-   Consultation records are linked to the correct patient and, where
    applicable, appointment.
-   Clinical information is restricted to authorized roles.
-   Changes are traceable.

### 5.5 Billing

**Step-by-step implementation**

1.  Define the billing rules and supported currency for the simulation.
2.  Define invoice headers, invoice items and payment records.
3.  Define how totals, taxes, discounts and adjustments are calculated,
    if applicable.
4.  Define invoice numbering and uniqueness rules.
5.  Implement invoice generation.
6.  Implement invoice item management under the documented lifecycle
    rules.
7.  Implement invoice detail and printable view.
8.  Implement payment recording.
9.  Define partial-payment and overpayment behaviour.
10. Calculate outstanding balances from consistent financial records.
11. Define cancellation, void and correction rules without silently
    deleting financial history.
12. Restrict billing functions to authorized users.
13. Record invoice and payment events in the audit log.
14. Test totals, rounding, partial payments, zero balances and invalid
    payments.

**Completion criteria**

-   An authorized user can generate an invoice.
-   Invoice totals are calculated consistently.
-   Payments are recorded without losing transaction history.
-   Outstanding balances are accurate.
-   Financial changes are auditable.

### Deliverables for Stage 5

-   Five implemented modules.
-   Module-specific CFCs, views and SQL operations.
-   Module workflow documentation.
-   Role-permission matrix.
-   Unit, integration and workflow test results.

### Exit gate

A user can log in, register a patient, schedule an appointment, record a
consultation and generate an invoice. This is the mandatory Phase 1
business completion gate.

------------------------------------------------------------------------

## Stage 6 --- Supporting services and operational capabilities

### Objective

Complete the shared services needed to make the application
maintainable, observable and operationally credible.

### Step-by-step activities

#### 6.1 Audit logging

1.  Define which actions require audit events.
2.  Define event fields: actor, action, target, timestamp, outcome and
    relevant context.
3.  Record authentication and authorization events where appropriate.
4.  Record patient, appointment, staff, consultation and billing
    changes.
5.  Restrict audit-log access.
6.  Prevent ordinary application users from modifying or deleting audit
    history.
7.  Avoid copying unnecessary sensitive clinical or personal information
    into logs.
8.  Test that important actions produce the expected audit events.

#### 6.2 Application error logging

1.  Define error categories and severity levels.
2.  Implement centralized exception handling.
3.  Generate correlation or request identifiers where practical.
4.  Log useful diagnostic context without passwords, tokens or
    unnecessary patient data.
5.  Return safe user-facing error messages.
6.  Configure log rotation and retention.
7.  Test expected and unexpected failures.

#### 6.3 Scheduled appointment reminders

1.  Define reminder timing and business rules.
2.  Define the delivery channel for the simulation.
3.  Define reminder templates using synthetic data.
4.  Implement scheduled task execution using the verified ColdFusion
    scheduling capability or a documented supported alternative.
5.  Track pending, sent, failed and retried reminders.
6.  Prevent duplicate reminders.
7.  Implement retry and failure handling.
8.  Provide a way to inspect reminder status.
9.  Test schedule execution and failure recovery.

#### 6.4 Database reporting

1.  Identify operational reporting questions.
2.  Define report filters and date ranges.
3.  Implement appointment reports.
4.  Implement patient registration reports.
5.  Implement consultation activity reports with appropriate access
    restrictions.
6.  Implement invoice and outstanding-balance reports.
7.  Parameterize report queries.
8.  Test report totals against known synthetic records.
9.  Document report definitions and permissions.

#### 6.5 Backup and restore

1.  Define database backup scope and frequency for the simulation.
2.  Choose PostgreSQL-native backup procedures.
3.  Store backup files outside the database container's ephemeral
    writable layer.
4.  Restrict backup access.
5.  Document encryption and retention expectations.
6.  Perform a test backup.
7.  Restore into a separate test database.
8.  Verify schema, row counts and representative relationships.
9.  Record the restore procedure and result.
10. Define recovery objectives as project assumptions, not as agreed
    client service levels.

### Deliverables

-   Audit logging service and event catalogue.
-   Error-handling and logging documentation.
-   Reminder scheduler and delivery-state tracking.
-   Reporting queries and report definitions.
-   Backup and restore runbook with test evidence.

### Exit gate

Supporting capabilities work, are permission-controlled and have been
tested. A backup can be restored into a separate environment and
verified.

------------------------------------------------------------------------

## Stage 7 --- Verification, repair and stabilization

### Objective

Demonstrate that the application meets its defined requirements, repair
defects safely and establish a repeatable release process.

### Step-by-step activities

1.  Convert requirements and workflows into test cases.
2.  Create unit tests for isolated business logic.
3.  Create integration tests for CFML-to-PostgreSQL operations.
4.  Create authorization tests for every role.
5.  Create validation tests for all major forms.
6.  Create end-to-end tests for the complete clinic workflow.
7.  Test appointment conflict and status handling.
8.  Test consultation access restrictions.
9.  Test invoice calculations and payment handling.
10. Test audit event generation.
11. Test reminder scheduling, retries and duplicate prevention.
12. Test reporting totals against synthetic fixtures.
13. Test application behaviour when PostgreSQL is unavailable.
14. Test session expiry and logout.
15. Test malformed input and unauthorized requests.
16. Review application logs for unexpected errors.
17. Review database constraints and query performance.
18. Run dependency and configuration checks.
19. Perform a security review of authentication, authorization, SQL
    handling, output encoding, CSRF and secrets.
20. Classify defects by severity and impact.
21. Fix defects in small, reviewable changes.
22. Add regression tests for every significant repair.
23. Repeat affected tests after each repair.
24. Perform a clean deployment from documented instructions.
25. Run the acceptance test suite in the clean environment.
26. Record unresolved defects and accepted limitations.

### Minimum end-to-end acceptance scenario

``` mermaid
flowchart TD
    A[Authenticate as authorized user] --> B[Register synthetic patient]
    B --> C[Find and open patient]
    C --> D[Schedule appointment]
    D --> E[View appointment]
    E --> F[Authenticate as clinician if needed]
    F --> G[Record consultation]
    G --> H[Generate invoice]
    H --> I[Verify invoice and balance]
    I --> J[Verify audit history]
```

### Deliverables

-   `docs/testing/TEST_STRATEGY.md`
-   `docs/testing/TEST_CASES.md`
-   `docs/testing/ACCEPTANCE_RESULTS.md`
-   Defect and repair log.
-   Regression test suite.
-   Security review findings.
-   Clean deployment verification evidence.

### Exit gate

The Phase 1 completion workflow passes in a clean environment. No
unresolved critical defect remains. Other defects and limitations are
documented with an explicit disposition.

------------------------------------------------------------------------

## Stage 8 --- Migration analysis and specification

### Objective

Use the verified legacy baseline to define what a future platform must
preserve, improve or retire. Do not choose a target technology merely
because it is newer.

### Step-by-step activities

1.  Consolidate the current-state architecture.
2.  Consolidate the data dictionary and entity relationships.
3.  Consolidate the five module workflows.
4.  Identify business rules embedded in CFML, SQL, scheduled tasks and
    user procedures.
5.  Identify data-quality issues and legacy constraints.
6.  Identify features that must be preserved.
7.  Identify features that can be simplified or retired, subject to
    business approval.
8.  Identify security and operational requirements for the target
    platform.
9.  Define functional requirements by module.
10. Define non-functional requirements such as availability,
    performance, security, maintainability, accessibility, observability
    and recoverability.
11. Define target integration and deployment requirements.
12. Compare modernization options: maintain in place, incrementally
    modernize, re-platform or replace.
13. Evaluate candidate target architectures against requirements and
    constraints.
14. Define data mapping from legacy entities to target entities.
15. Define transformation and validation rules.
16. Define treatment of identifiers, timestamps, financial values,
    statuses and historical records.
17. Define migration sequencing and dependencies.
18. Define coexistence and synchronization needs, if any.
19. Define cutover, rollback and reconciliation strategies.
20. Estimate complexity, risk and dependencies.
21. Record decisions, assumptions and open questions.
22. Produce and review the migration specification.

### Required migration documents

-   `docs/migration/LEGACY_BASELINE.md`
-   `docs/migration/FUNCTIONAL_REQUIREMENTS.md`
-   `docs/migration/NON_FUNCTIONAL_REQUIREMENTS.md`
-   `docs/migration/DATA_MAPPING.md`
-   `docs/migration/TARGET_ARCHITECTURE_OPTIONS.md`
-   `docs/migration/MIGRATION_PLAN.md`
-   `docs/migration/CUTOVER_AND_ROLLBACK.md`

### Exit gate

The migration specification is traceable to verified legacy behaviour
and documented requirements. Target architecture and migration choices
have recorded reasoning, risks and unresolved decisions.

------------------------------------------------------------------------

## Stage 9 --- Modernization and transition preparation

### Objective

Prepare and, when the simulation scope permits, implement a controlled
transition from the legacy application to a modern platform.

This stage should begin only after the migration specification has been
reviewed. The target stack is intentionally not prescribed here.

### Step-by-step activities

1.  Confirm the approved target architecture and technology choices.
2.  Define target application boundaries and module responsibilities.
3.  Define target database schema and data ownership.
4.  Define API contracts and integration boundaries.
5.  Establish target repository and delivery pipeline.
6.  Implement the target platform incrementally, prioritizing a vertical
    business workflow.
7.  Implement authentication and authorization in the target
    architecture.
8.  Implement patient, appointment, staff, consultation and billing
    capabilities according to approved requirements.
9.  Build data extraction and transformation tooling.
10. Build repeatable migration scripts.
11. Validate mappings using synthetic legacy fixtures.
12. Compare source and target record counts and key financial totals.
13. Validate relationships and referential integrity.
14. Run functional regression tests against the target.
15. Test security, performance, backup and restore.
16. Define how legacy and target systems coexist during transition, if
    required.
17. Rehearse migration and cutover in a separate environment.
18. Measure migration duration and record issues.
19. Rehearse rollback and recovery.
20. Prepare operational documentation and support procedures.
21. Define user training and adoption materials.
22. Complete a formal readiness review.
23. Execute a simulated cutover only after all gates pass.
24. Reconcile migrated data and verify critical workflows.
25. Record lessons learned and update the final architecture
    documentation.

### Deliverables

-   Target-state architecture.
-   Modernized application increments, if included in the simulation.
-   Data extraction, transformation and validation scripts.
-   Migration rehearsal results.
-   Cutover and rollback runbooks.
-   Operational handover documentation.
-   Final lessons-learned report.

### Exit gate

The target platform and migration process meet the agreed acceptance
criteria, data reconciliation passes, operational procedures exist and
rollback has been rehearsed.

------------------------------------------------------------------------

# 5. Cross-cutting engineering practices

These practices apply to every stage and must not be postponed until the
end.

## 5.1 Security

-   Use synthetic data only.
-   Keep credentials and secrets out of Git.
-   Use parameterized SQL.
-   Hash passwords with an appropriate secure mechanism.
-   Enforce authorization on the server.
-   Validate input and encode output.
-   Protect state-changing requests against CSRF.
-   Secure session cookies and session lifecycle.
-   Avoid leaking internal errors.
-   Restrict access to clinical and financial records.
-   Record significant actions in audit logs.
-   Review dependencies and deployment configuration.

## 5.2 Data integrity

-   Use database constraints as well as application validation.
-   Preserve relationships between patients, appointments and
    consultations.
-   Use decimal types for financial values.
-   Define consistent time-zone handling.
-   Preserve financial transaction history.
-   Avoid destructive deletion of records that must remain traceable.
-   Test migrations and restore procedures.
-   Reconcile record counts and financial totals during migration.

## 5.3 Maintainability

-   Keep presentation, business logic and data access responsibilities
    distinct.
-   Use reusable CFCs for shared business operations.
-   Keep SQL understandable and parameterized.
-   Avoid duplicated business rules.
-   Document non-obvious legacy behaviour.
-   Make small, reviewable Git changes.
-   Add regression tests when repairing defects.
-   Record architectural decisions and trade-offs.

## 5.4 Observability and operations

-   Use consistent application logs.
-   Capture actionable errors without logging secrets or unnecessary
    sensitive data.
-   Monitor scheduled tasks and failures.
-   Document service dependencies.
-   Test backup restoration, not just backup creation.
-   Document deployment and recovery procedures.
-   Keep environment configuration reproducible.

------------------------------------------------------------------------

# 6. Role and permission baseline

The following is an initial role model for the simulation. Final
permissions must be validated against the defined workflows.

  ----------------------------------------------------------------------------
  Capability               Administrator          Reception          Clinician
  ------------------- ------------------ ------------------ ------------------
  Manage staff and                   Yes                 No                 No
  roles                                                     

  Register patients                  Yes                Yes        Limited, if
                                                                      required

  View patient                       Yes   Yes, operational      Yes, clinical
  records                                             scope              scope

  Edit patient                       Yes     Yes, permitted            Limited
  demographics                                       fields 

  Schedule                           Yes                Yes      View assigned
  appointments                                                    appointments

  Cancel/reschedule                  Yes                Yes        Limited, if
  appointments                                                        required

  Record                      Authorized                 No                Yes
  consultations          clinical access                    
                                    only                    

  View clinical notes  Authorized access                 No                Yes
                                    only                    

  Generate invoices                  Yes   Yes, if assigned      No by default

  Record payments                    Yes   Yes, if assigned                 No

  View audit logs        Yes, restricted                 No                 No
  ----------------------------------------------------------------------------

A role name alone is not sufficient. Implement explicit permissions and
verify them at the server-side operation or route boundary.

------------------------------------------------------------------------

# 7. Documentation register

Maintain these documents as the project develops.

  ----------------------------------------------------------------------------------
  Document                           Purpose                 Primary stage
  ---------------------------------- ----------------------- -----------------------
  `README.md`                        Project introduction    0
                                     and setup               

  `PROJECT_PLAN.md`                  Scope, stages and gates 0

  `DECISION_LOG.md`                  Architectural decisions All

  `RISK_REGISTER.md`                 Risks and mitigations   All

  `DISCOVERY_REPORT.md`              Existing-system         1
                                     assessment              

  `ASSET_INVENTORY.md`               Application and         1
                                     infrastructure          
                                     inventory               

  `DEPENDENCY_INVENTORY.md`          Runtime and external    1--2
                                     dependencies            

  `CURRENT_STATE.md`                 Current architecture    1--2

  `ENVIRONMENT_BASELINE.md`          Verified environment    2

  `DEPLOYMENT_ARCHITECTURE.md`       Deployment and request  2
                                     flow                    

  `DATA_MODEL.md`                    Data model overview     3

  `DATA_DICTIONARY.md`               Table and field         3
                                     definitions             

  `ENTITY_RELATIONSHIP_DIAGRAM.md`   Data relationships      3

  `SECURITY_DESIGN.md`               Authentication,         4
                                     authorization and       
                                     security controls       

  `WORKFLOWS.md`                     Business processes and  1, 5
                                     state transitions       

  `ROLE_PERMISSION_MATRIX.md`        Role-to-permission      4--5
                                     mapping                 

  `OPERATIONS_RUNBOOK.md`            Routine operations and  6
                                     troubleshooting         

  `BACKUP_RESTORE.md`                Backup and recovery     6
                                     procedures              

  `TEST_STRATEGY.md`                 Verification approach   7

  `TEST_CASES.md`                    Detailed test cases     7

  `ACCEPTANCE_RESULTS.md`            Evidence of completion  7

  `LEGACY_BASELINE.md`               Consolidated legacy     8
                                     behaviour               

  `FUNCTIONAL_REQUIREMENTS.md`       Target functional       8
                                     requirements            

  `NON_FUNCTIONAL_REQUIREMENTS.md`   Target quality          8
                                     requirements            

  `DATA_MAPPING.md`                  Legacy-to-target data   8
                                     mapping                 

  `TARGET_ARCHITECTURE_OPTIONS.md`   Modernization options   8
                                     and trade-offs          

  `MIGRATION_PLAN.md`                Migration sequencing    8

  `CUTOVER_AND_ROLLBACK.md`          Transition and recovery 8--9
                                     procedures              

  `LESSONS_LEARNED.md`               Final findings          9
  ----------------------------------------------------------------------------------

------------------------------------------------------------------------

# 8. Quality gates and definition of done

A stage is not complete because code has been written. It is complete
only when its outputs have been reviewed and its exit criteria have been
demonstrated.

For every significant feature, verify:

-   [ ] The requirement and intended user workflow are documented.
-   [ ] The responsible role and permissions are defined.
-   [ ] The data model and constraints are appropriate.
-   [ ] Server-side validation is implemented.
-   [ ] Database operations use parameterized SQL.
-   [ ] Errors are handled safely and logged appropriately.
-   [ ] Important actions are audited.
-   [ ] Unit or focused logic tests pass.
-   [ ] Integration tests pass where applicable.
-   [ ] The user workflow is verified.
-   [ ] Documentation reflects actual implementation.
-   [ ] No secrets or real patient data have been committed.

## Phase 1 mandatory completion gate

Phase 1 is complete only when all of the following are demonstrated:

1.  The application starts in the documented environment.
2.  A user can log in and log out.
3.  Role-based access is enforced.
4.  A synthetic patient can be registered and retrieved.
5.  An appointment can be scheduled for that patient.
6.  A consultation can be recorded and retrieved by an authorized
    clinician.
7.  An invoice can be generated and its total verified.
8.  Database relationships and validation rules are enforced.
9.  Errors are handled without exposing internal details.
10. Important actions are recorded in audit logs.
11. The complete workflow passes in a clean test environment.
12. Setup, architecture, database and workflow documentation are
    current.

Supporting services such as reminders and reports should be completed
and verified in Stage 6. They must not be falsely reported as complete
merely because the core Phase 1 workflow passes.

------------------------------------------------------------------------

# 9. Recommended implementation order

Use the following order to avoid building modules on unstable
foundations:

1.  Establish repository, scope and evidence practices.
2.  Discover and document the available legacy system.
3.  Verify the ColdFusion, Java, operating-system, PostgreSQL and Nginx
    combination.
4.  Establish the database schema and synthetic seed data.
5.  Build `Application.cfc` and application lifecycle configuration.
6.  Establish database access and reusable CFC conventions.
7.  Implement authentication and session management.
8.  Implement authorization and role management.
9.  Implement patient management.
10. Implement appointment management.
11. Implement consultation records.
12. Implement invoice generation and payment records.
13. Integrate audit logging and centralized error handling.
14. Implement reminders and reporting.
15. Implement and rehearse backup and restore.
16. Complete security, integration and end-to-end testing.
17. Repair defects and verify regressions.
18. Publish the Phase 1 acceptance evidence.
19. Consolidate the legacy architecture and workflow baseline.
20. Produce and review the migration specification.
21. Build and test the target platform incrementally, if included.
22. Rehearse migration, cutover, reconciliation and rollback.

------------------------------------------------------------------------

# 10. Project completion outcomes

The engagement should produce more than a working application.

At completion, LegacyCare should contain:

-   A functioning, documented CFML clinic management application.
-   A verified technical and deployment baseline.
-   A documented PostgreSQL schema and data dictionary.
-   Five implemented business modules.
-   Authentication, session management and role-based access control.
-   Audit logging, error logging, reporting and scheduled reminders.
-   Automated and documented acceptance tests.
-   A defect and risk history.
-   Reproducible setup, deployment, backup and restore procedures.
-   A current-state architecture and business workflow catalogue.
-   A migration specification with data mapping, target architecture
    options, cutover and rollback planning.
-   Evidence distinguishing implemented, tested, unverified and deferred
    capabilities.

**Guiding principle:** Understand first. Document second. Repair third.
Modernize with evidence.