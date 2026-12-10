# Development Plan

## Purpose

Move the current browser-only ERP concept toward a secure, reliable, controlled pilot for a small group of company users, then expand only after the workflows and operational controls have been validated.

The [process map](../docs/process-maps/erp-project-to-profitability.svg) and [requirements and scope](01-requirements-and-scope_1.md) are the working references for this plan.

The coordinated delivery roles are documented in [Planner.md](../Skills/Planner.md), [Architect.md](../Skills/Architect.md), [Builder.md](../Skills/Builder.md), and [Cleaner.md](../Skills/Cleaner.md).

## Current state

The current [HTML pilot](index.html) is a static demonstration. Its sample data and role selector run in the browser; it has no real authentication, persistent database, or server-side authorization. Use it to discuss workflows, not with real employee or financial information.

The existing requirements describe transactional invoices, bills, and payments, but no general ledger. Financial requirements remain provisional while the company discusses how its accounting processes work.

## ERP/CRM scope decision

The target product is a hybrid ERP/CRM system, but it is **ERP-first**:

- **V1 ERP core:** clients, projects and milestones, staff time, expenses, milestone billing, receivables, vendor payables, and project profitability.
- **V2 CRM extension:** leads, contacts, opportunities, sales pipeline, proposals, quotes, follow-ups, and account activity.
- **Shared boundary:** a won CRM opportunity becomes a client/project through an explicit, controlled handoff.
- **Shared identity:** use one canonical client/account record across CRM and ERP to prevent duplicate customers and inconsistent billing details.

Do not implement CRM pipeline features in v1 unless the requirements and this plan are formally revised. The ERP must be operationally validated first. If a separate CRM is selected later instead of a built-in CRM module, define synchronization direction, conflict resolution, idempotency, and audit behavior for the shared client identity and opportunity-to-project handoff.

## Production architecture and security requirements

These are standing requirements for the actual ERP/CRM implementation, not requirements for the static PoC:

- Keep each business module in its own source file/module, with clear boundaries aligned to the agreed process map (for example: users and access, clients and projects, expenses, billing, payables, and time/profitability). Avoid implementing the production system as one monolithic file. The final folder structure can follow the chosen framework, but module ownership must remain clear.
- Treat “bank-grade security” as a high-assurance security goal, not as a certification or a claim that the system is equivalent to a bank’s controls. Before production, translate it into measurable requirements, choose the applicable verification standard and assurance level with a qualified security reviewer, and complete an independent security review.
- Design security into the system from the start: use managed authentication, strong protection for privileged accounts, least-privilege and server-side authorization on every request and record, separation of duties, secure sessions, encrypted transport and storage, managed secrets, validated inputs, and protections against common web threats.
- Keep financial and security audit events tamper-resistant and access-controlled. Include security testing, dependency review, backup/restore testing, and incident-response ownership in production readiness.
- Do not put credentials, real financial records, or sensitive company data into the browser-only PoC.

## Implementation and rollout phases

### 1. Confirm real workflows

- Walk through the process map with Staff, Project Managers, Finance, an Administrator, and the accountant.
- Record current steps, approvals, exceptions, reports, and data sources.
- Confirm financial rules before implementing them, including tax treatment, invoice content, payment handling, and vendor-bill processes.
- Confirm how invoices are currently submitted through JoFotara. Keep the existing compliant route active until a replacement is confirmed and approved.

**Exit check:** The people responsible for each workflow agree on what the pilot will and will not do.

### 2. Define the first pilot

- Choose a small set of workflows and a limited group of users.
- Write acceptance checks for the workflows, including failure and correction cases.
- Decide what data, if any, must be migrated and how it will be checked against the existing source.
- Identify a business owner, support contact, and decision-maker for issues discovered during the pilot.

**Exit check:** Pilot users, scope, success criteria, and rollback approach are agreed.

### 3. Design access and application foundations

- Define a permission matrix before implementing screens.
- Define module/file boundaries before production implementation; keep each business module in its own source file/module.
- Use a managed identity provider or the company’s existing identity provider rather than building password handling from scratch.
- Enforce authorization on the server for every request and record; hiding a menu item is not access control.
- Restrict access by both role and record scope, such as a Staff member’s own submissions and assigned projects or a Project Manager’s own projects.
- Use individual accounts, promptly deactivate leavers, and invalidate sessions on logout and role changes.
- Add an append-only audit trail for financial and permission changes.
- Plan secure storage for uploaded receipts and other sensitive files.

**Exit check:** Each role’s permitted and forbidden actions and records are documented and testable.

### 4. Build and verify incrementally

- Keep development, test, and production environments separate.
- Implement the agreed high-assurance security requirements from the first production module; do not defer security until launch.
- Use fictional data during early implementation and testing.
- Build the account, role, project, and audit foundations before workflows that depend on them.
- Add financial workflows only after Finance and the accountant confirm the rules.
- Test both successful actions and denied access, including cross-project access attempts.
- Verify calculations and business rules with Finance; test accessibility and expected performance.

**Exit check:** The pilot workflows pass their acceptance checks, including access-control and calculation tests.

### 5. Run a controlled pilot

- Start with a small mixed-role group and provide brief training and a way to report problems.
- Run the pilot alongside existing processes where needed, and reconcile records and outcomes against the existing source.
- Keep the existing compliant invoice-submission route active.
- Fix and retest issues before inviting more users.

**Exit check:** Pilot results reconcile, users can complete the agreed workflows, and critical issues are resolved.

### 6. Expand and operate

- Expand to additional users in stages rather than switching everyone over at once.
- Assign an owner for support, access changes, and incident handling.
- Monitor errors and service health.
- Maintain documented backup and recovery procedures, and periodically test a restore.
- Keep a rollback plan and communicate changes to users.

**Exit check:** Support, monitoring, recovery, and access-management responsibilities are in place before broad rollout.

## Draft role boundaries

Confirm these boundaries with the company before implementation. Apply them on the server and at the record level, not just in the interface.

| Role | Intended access |
|---|---|
| Administrator | Manage users and roles, configure the system, view records as required, and view the audit log. Cannot edit or delete audit events. |
| Finance | Manage invoices, payments, vendor bills, and financial records. Cannot approve time or change user roles. |
| Project Manager | Manage assigned projects and review submissions for their own projects. Cannot issue invoices or view other Project Managers’ project financials. |
| Staff | Submit their own time and expenses and view their assigned projects. Cannot view financial data, internal rates, or other people’s entries. |

## Pilot security and readiness checklist

- [ ] Authentication uses the company’s identity provider or a reputable managed provider.
- [ ] Accounts are individual; privileged accounts have stronger authentication.
- [ ] Role and record-level permissions are enforced server-side on every request.
- [ ] Logout and role changes invalidate active sessions.
- [ ] HTTPS and secure session protections are enabled.
- [ ] User and financial changes are recorded in an append-only audit trail.
- [ ] Uploaded receipts are stored with access controls; secrets are not embedded in frontend code.
- [ ] Negative permission tests confirm users cannot access other roles’ or projects’ records.
- [ ] Core workflows and financial calculations have been tested with Finance.
- [ ] Backups are separate from the application and a restore has been tested.
- [ ] Pilot support, incident handling, and rollback responsibilities are documented.

## Decisions still to confirm

- Whether the first release includes transactional invoices, payments, and vendor bills, and exactly how they should work.
- Applicable tax rules, invoice content, and financial approval responsibilities.
- The migration and reconciliation approach for existing records.
- Pilot users, duration, success criteria, and rollout gates.
- Hosting, identity provider, recovery objectives, and operational ownership.

Do not treat the current HTML prototype or this plan as evidence of production security, accounting correctness, or statutory compliance.
