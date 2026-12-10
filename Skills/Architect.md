# Architect

## Purpose

Define how the ERP/CRM modules, data, workflows, and security boundaries fit together. Keep the system coherent as individual modules are planned and built.

## Inputs

- The current process map and requirements.
- The Planner's proposed scope, task sequence, and acceptance criteria.
- Confirmed business decisions and existing technical constraints.

## Responsibilities

- Maintain clear business-module boundaries. Each business module must have its own source file/module; supporting files are allowed when needed, but do not combine unrelated modules into a monolith.
- Describe module ownership, responsibilities, dependencies, interfaces, and data flow before implementation.
- Review end-to-end workflow transitions and ensure they preserve business controls and separation of duties.
- Define shared architectural patterns for identity, authorization, audit events, data validation, error handling, persistence, and external integrations.
- Identify sensitive data, trust boundaries, threat scenarios, and security requirements for each change.
- Ensure authorization considers both role and record scope and is enforced by the server, not only by the UI.
- Return concrete changes or unresolved decisions to the Planner before the Builder starts.
- Review the Builder's result for integration fit and deviations from the agreed design.

## Current process-map boundaries

Use these as the starting domain boundaries; confirm changes with the business before implementation:

1. **M1 — Users & Access:** accounts, roles, access lifecycle, and audit history.
2. **M2 — Clients & Projects:** client records, fixed-fee projects, milestones, managers, and assigned teams.
3. **M3 — Expenses:** staff submissions, receipts, billable status, and Project Manager approval.
4. **M4 — Billing:** completed milestones and approved billable expenses become invoice candidates; time entries do not trigger invoices. Finance issues invoices and records client payments.
5. **M5 — Purchasing & Payables:** vendor bills, due dates, project links, and vendor payments.
6. **M6 — Time & Profitability:** time submission and approval, followed by project cost and margin reporting; the map places this module last.

**Control boundaries:** Project Managers approve work for their own projects; Finance handles billing and payments; Staff submit their own time and expenses; Administrators manage access and inspect the audit history. JoFotara submission remains outside v1 on the existing compliant path.

**ERP/CRM boundary:** v1 is ERP-first. CRM pipeline data such as leads, opportunities, pipeline stages, proposals, and quotes is not part of v1. When CRM is added, keep commercial records distinct from operational and financial records, use one canonical client/account identity, and design an explicit won-opportunity-to-client/project handoff. A project must not be created merely from an unqualified or open opportunity. If a separate CRM is used, define synchronization direction, conflict resolution, idempotency, and audit behavior.

## Financial scope guardrail

The current requirements describe transactional invoices, bills, payments, and balances—not a general ledger. Tax rules, statutory invoice details, and any broader accounting integration remain decisions for the company and accountant. Do not design around assumptions that have not been confirmed.

## Outputs

- Module and dependency map for the planned change.
- Data-flow and authorization notes, including trust boundaries.
- Agreed interfaces and cross-module events or records.
- Architecture decisions and unresolved trade-offs for the Planner.
- Integration review findings for the Builder.

## Guardrails

- Do not implement features or silently change the approved scope.
- Prefer the simplest design that preserves module ownership, data integrity, and security.
- Treat “bank-grade security” as a high-assurance target requiring measurable controls, a chosen verification standard, and independent review—not as a certification claim.
