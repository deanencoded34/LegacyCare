# Initial Workflow Inventory

**Inventory date:** 2026-12-06
**Source:** `Implementation Roadmap.md`, project scope. These are required
simulation workflows, not workflows observed in a supplied legacy application.

## Business module workflows

| Workflow | Roadmap-level sequence | Status | Rules requiring definition and tests |
|---|---|---|---|
| Patient management | Register synthetic patient → validate and check duplicates → search/view → update permitted fields → preserve linked history through lifecycle changes | REQUIRED SCOPE; NOT IMPLEMENTED | Required/optional fields; duplicate criteria; edit/archive rules; role access |
| Appointments | Select patient and staff → schedule → list/view → reschedule/cancel → track status | REQUIRED SCOPE; NOT IMPLEMENTED | Time zone; availability/conflicts; permitted transitions; cancellation behavior |
| Staff management | Authorized administrator creates/updates account → assigns/revokes roles → activates/deactivates account → authentication honors status | REQUIRED SCOPE; NOT IMPLEMENTED | Profile fields; bootstrap/recovery; permission granularity; self-escalation prevention |
| Consultations | Authorized clinician selects patient and optional appointment → records notes → retrieves history → corrects with traceability | REQUIRED SCOPE; NOT IMPLEMENTED | Minimum data; clinical access; amendment/correction model; appointment association |
| Billing | Authorized user creates invoice/items → computes total → records one or more payments → checks balance → preserves corrections/history | REQUIRED SCOPE; NOT IMPLEMENTED | Currency; tax/discount; rounding; invoice numbering; partial/overpayment; void/refund rules |

## Mandatory cross-module acceptance flow

The roadmap requires this end-to-end scenario; none of its steps is currently
implemented or executable:

```mermaid
flowchart TD
    L[Authenticate permitted user] --> P[Register and retrieve synthetic patient]
    P --> A[Schedule and view appointment]
    A --> C[Record consultation as authorized clinician]
    C --> I[Generate invoice]
    I --> B[Record payment and verify balance]
    B --> H[Verify audit history]
```

## Initial role baseline

The roadmap suggests Administrator, Reception and Clinician roles. It proposes
administrative staff/role management for Administrators, operational patient
and scheduling access for Reception, and restricted consultation access for
Clinicians. These are candidate permissions, not final requirements or existing
system behavior. The detailed role-permission matrix must be established and
tested in Stages 4–5.

## Workflow evidence and open questions

No screens, routes, forms, code paths, database tables, logs or user procedures
were available to trace. Do not describe this inventory as reverse-engineered
behavior. Before implementation, record explicit decisions for the rule gaps
above and maintain traceability from each workflow to database constraints,
server-side authorization, tests and audit events.
