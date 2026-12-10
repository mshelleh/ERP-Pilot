# Noor Ala Noor ERP Pilot

A browser-only discussion prototype aligned to the supplied ERP v1 requirements for a services and project business. The design focuses on fixed-fee projects, milestone delivery, approval controls, transactional billing/payables, and project profitability—not stock management.

The target product is ERP-first with a planned CRM extension. V1 implements the ERP operational and financial core; lead, opportunity, pipeline, and quote features remain outside v1. The future CRM/ERP handoff will use one canonical client/account record and create a project only after an opportunity is won.

## Run the pilot

Open `index.html` in a modern browser. It is a self-contained HTML, CSS, and JavaScript demo; no install or server is required. All organizations, people, projects, amounts, receipts, and financial records are fictional examples. Changes made during a session reset when the page is refreshed.

Use the **Demo role** selector to preview the four v1 perspectives: Administrator, Finance, Project Manager, and Staff. In this concept, Staff can submit time and expenses, Project Managers can review submissions for their own projects, and Finance handles invoices and payments. The role switcher and disabled views are illustrative UI only—not authentication or access control.

The PoC also lets a Project Manager add fictional clients and fixed-fee projects with assigned staff and milestone schedules, Finance enter project-linked or unlinked vendor bills, and an Administrator add or deactivate demo user records. These actions only change in-memory sample data; adding a user does not create login credentials, and all changes reset when the page is refreshed.

## Requirements reflected

- Fixed-fee client projects with assigned teams and milestones, including a milestone-total versus project-fee check.
- Receipt-backed project expenses with billable/non-billable flags and Project Manager approval.
- Invoices based on completed milestones and approved billable expenses—not timesheets—with separate line tax, partial payments, balances, and sequential numbering on issue.
- JOD amounts shown to three decimal places. The displayed tax rate and seller/buyer details are placeholders; confirm rates and statutory values with the company's accountant.
- Vendor bills and payment tracking, with project-linked bills included in profitability.
- Submitted and approved time, Project Manager approval, and project margin based on approved hours, an illustrative internal cost rate, non-billable expenses, and project-linked vendor bills.
- The four role responsibilities, separation between Project Manager approvals and Finance billing, example audit events, and open company decisions.

The requirements' build order is M1 Users & Access → M2 Clients & Projects → M3 Expenses → M4 Billing → M5 Purchasing & Payables → M6 Time Tracking (built last). Time informs project profitability; it does not drive fixed-fee invoices.

The requirements also identify implementation and rollout targets that this mockup cannot verify: migrate and reconcile legacy/Excel data, support roughly 80 users, paginate lists and meet the two-second list-load goal, follow UTC/ISO 8601, test backups and restores, confirm recovery targets, and validate WCAG 2.1 AA accessibility. Security standards are design references, not a compliance claim.

## Process map

See the [Lucidchart-inspired project-to-profitability process map](docs/process-maps/erp-project-to-profitability.svg). It shows project setup, staff submissions, approval and correction paths, milestone billing, invoice/payment handling, vendor bills, and the profitability handoff. It also marks the JoFotara boundary and v1 build order.

## V1 boundaries and prototype limitations

Inventory/stock levels, general ledger, payroll, multi-currency UI, JoFotara submission, email invoice delivery, and CRM pipeline are not part of this v1 concept. The ERP's JoFotara integration is deferred; the company's existing compliant submission path must remain active.

This is a frontend concept, not a production ERP. It has no database, real user accounts, server-side authorization, persistent audit log, secure file storage, accounting ledger, or government integration. The UI does not establish compliance with Jordanian tax rules, ISO/IEC standards, OWASP, NIST, or WCAG. The prototype exists to make the requirements and workflow concrete for discussion before implementation.
