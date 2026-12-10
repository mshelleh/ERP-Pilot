# ERP v1 — Requirements & Scope

**Phase 1 of 10 — Requirements & Scoping**
Status: draft for sign-off
Date: 30 August 2026

---

## 0. Why this document exists

Before any code, we need a written answer to one question: **how will we know v1 is finished?**

Without it, an ERP project drifts forever — there is always one more report, one more field. This document is the contract with yourself. Anything in Section 4 must work before v1 ships. Anything in Section 5 explicitly does not, no matter how tempting it is mid-build.

Two terms used throughout:

- **Module** — a self-contained area of the system with its own screens and data (e.g. Billing). We build one at a time, finish it, then move on.
- **User story** — one sentence describing something a specific person needs to do, plus the conditions that prove it works. Stories are how we test "done" without arguing about it.

---

## 1. Business context

| Fact | Value | Why it matters |
|---|---|---|
| Business type | Services / projects | No stock. The system tracks **time and deliverables**, not goods. |
| Employees | ~80 | Not a toy system. Permissions, data volume and migration are real concerns. |
| Current systems | Legacy system + Excel sheets | Data must be migrated. This is a workstream, not an afterthought. |
| Billing model | Fixed fee per project, invoiced by milestone/phase | Invoices come from **milestones reached**, not hours worked. |
| Physical goods | Occasional resold items / equipment | Needs a simple priced item list, **not** stock-level tracking. |
| Accounting depth | Transactional only | Invoices, bills, payments, outstanding balances. **No general ledger** in v1. |
| Currency | JOD only in v1 | Every money field stores a currency code from day one so v2 can add more. Note JOD carries **three** decimal places, not two. |

### The consequence worth understanding

Because billing is fixed-fee, **timesheets do not create invoices.** That is unusual and it changes the design.

In an hourly-billing firm, time entry *is* the revenue engine — hours flow directly onto invoices. Here, the fee is agreed up front. So time tracking serves a different master: it tells you whether a project you sold for 50,000 actually cost you 30,000 or 70,000 in staff effort. That is **project profitability**, and it is the number that decides whether the company's pricing is sound.

This matters because it makes time tracking *valuable but not strictly required* for invoicing to work. See the open decision in Section 8.

---

### ERP/CRM product direction

The target product is a **hybrid ERP/CRM system**, but it is **ERP-first**:

- **V1 ERP core:** clients, projects and milestones, staff time, expenses, milestone billing, receivables, vendor payables, and project profitability.
- **V2 CRM extension:** leads, contacts, opportunities, sales pipeline, proposals, quotes, follow-ups, and account activity.
- **Shared boundary:** a won CRM opportunity becomes a client/project through an explicit, controlled handoff.
- **Shared identity:** use one canonical client/account record across CRM and ERP to prevent duplicate customers and inconsistent billing details.

CRM pipeline capabilities must not be added to v1 unless this requirements document and the development plan are formally revised. A CRM opportunity is not an ERP project: an open or unqualified opportunity must not create delivery work or financial records.

---

## 2. Scope decisions and the reasoning behind them

**Inventory is out.** You initially listed it, and for most ERPs it belongs. A services company has no stock to count. The occasional resold laptop or licence is handled as a priced line item on an invoice — a name and a price, no quantity-on-hand, no reorder points, no stock movements. Full inventory is roughly a module's worth of work to serve a rare case.

**No general ledger.** A GL (chart of accounts, journal entries, trial balance) is accounting-correct and roughly doubles v1. Most SMEs look at three numbers daily: who owes us, who we owe, and is this project profitable. All three are answerable transactionally. The company's accountant can keep using existing accounting software for statutory reporting; this system feeds it.

**Approval workflow is in.** With 80 people and a real budget, an unapproved expense or a fabricated timesheet is a control failure, not an inconvenience. Approval steps are cheap to build now and expensive to retrofit.

**An audit trail is in, as a cross-cutting requirement.** Every create, update and delete on financial records records who did it and when. You will recognise this as basic control design; it is also the single most useful thing you can have when a user swears they never changed that number.

---

## 3. User roles

Four roles for v1. Each exists because it needs a *different* view of the data — not just a different menu.

| Role | Can do | Explicitly cannot |
|---|---|---|
| **Administrator** | Manage users and roles, system configuration, view everything, view the audit log | — |
| **Finance** | Create/send invoices, record payments received, enter vendor bills, record payments made, view all financial data | Approve timesheets; change user roles |
| **Project Manager** | Create and manage own projects, define milestones, assign team members, approve timesheets and expenses, view profitability of own projects | Issue invoices; see other PMs' project financials |
| **Staff** | Log own time, submit own expenses, view own project assignments | See any financial data, rates, or other people's entries |

**One deliberate separation:** the person who *approves* work (Project Manager) is not the person who *bills* for it (Finance). That is segregation of duties, and it is the reason Finance cannot approve timesheets even though it would be convenient.

A fifth read-only **Executive** role (sees all projects and financial summaries, edits nothing) is a strong v2 candidate. Left out of v1 to keep the permission matrix small while we learn.

---

## 4. v1 modules — what must work

### M1 — Users & Access Control
User accounts, the four roles above, login, password reset, deactivation of leavers, and the system-wide audit log.

### M2 — Clients & Projects
Client records (name, contact, billing details). Projects belonging to a client, each with an agreed fixed fee, start/end dates, status, an assigned Project Manager, and a team. Milestones within a project, each with a name, amount, due date and status.

### M3 — Expenses
Staff submit expenses against a project, flagged billable or non-billable, with a receipt attached. Project Managers approve or reject them. Approved billable expenses become available to Billing.

### M4 — Billing & Receivables
Generate an invoice from one or more completed milestones, plus approved billable expenses and any resold items. Issue it, record payments received against it, and see what is still outstanding and how overdue.

Invoices must carry the statutory content set out in 7.9(a), including per-line tax rates and JOD amounts to three decimal places. Electronic submission to JoFotara is **not** part of v1 — see 7.9(b) and decision 8.2.

### M5 — Purchasing & Payables
Vendor records. Vendor bills (subcontractors, software, equipment bought for resale), optionally linked to a project so the cost lands in profitability. Record payments made and see what is owed.

### M6 — Time tracking *(built last)*
Staff log hours against projects they are assigned to. Project Managers approve or reject submitted time. Approved hours, costed at an internal rate, produce project profitability (US-11).

**Build order: M1 → M2 → M3 → M4 → M5 → M6.**

Each module depends on the ones before it. You cannot invoice a project that does not exist, cannot log time or expenses against a project with no team, and cannot put a rebillable cost on an invoice before expenses exist.

Time tracking (M6) sits last by decision 8.1. Nothing depends on it — because billing is fixed-fee, invoicing works completely without timesheets — so it is the only module that can be deferred late without unpicking anything else. What it delivers is project profitability, which is why it stays in v1 rather than moving to v2.

---

## 5. Explicitly out of scope for v1

Recorded so that "can we just add…" has a written answer: **yes, in v2.**

- General ledger, chart of accounts, trial balance, P&L, balance sheet
- Stock levels, warehouses, reorder points
- Payroll and HR records
- Multi-currency invoicing (the data model will allow it; the UI will not)
- Multi-company / multi-entity
- CRM pipeline, leads, opportunities, quotes
- Client-facing portal
- Recurring/retainer invoicing
- Electronic submission of invoices to JoFotara — the UUID, QR code and digital signature (deferred to v1.1; see 7.9(b))
- Email sending of invoices (v1 produces a PDF you send yourself)
- Mobile app (the web UI will work on a phone; it will not be a native app)

---

## 6. User stories

Format: **As a** [role], **I want** [capability], **so that** [outcome]. Acceptance criteria are the conditions that must be demonstrably true.

**US-01 — Create a user**
As an *Administrator*, I want to create a user account and assign it a role, so that a new joiner can access only what their job requires.
*Accepts:* Admin creates a user with name, email, role. User receives credentials and can log in. A Staff user attempting to open an invoice page is refused, not shown an empty page.

**US-02 — Deactivate a leaver**
As an *Administrator*, I want to deactivate a departing employee, so that access ends while their historical records remain intact.
*Accepts:* Deactivated user cannot log in. Their past timesheets and expenses remain visible and attributed to them. No records are deleted.

**US-03 — Set up a project**
As a *Project Manager*, I want to create a project for a client with an agreed fee and milestones, so that the engagement is defined before work starts.
*Accepts:* Project has a client, fee, currency, dates, status and a PM. At least one milestone with name, amount and due date. Sum of milestone amounts is shown against the total fee, with a warning if they do not match.

**US-04 — Assign a team**
As a *Project Manager*, I want to assign staff to a project, so that only the right people can log time to it.
*Accepts:* Assigned staff see the project in their time entry dropdown. Unassigned staff do not, and cannot log time to it by any means.

**US-05 — Log time**
As a *Staff* member, I want to log my hours against a project for a given day, so that the true cost of the work is recorded.
*Accepts:* Entry captures date, project, hours and a description. Cannot log to a project I am not assigned to. Cannot log to a closed project. Cannot log more than 24 hours in one day. I can edit an entry until it is approved, and not after.

**US-06 — Approve time**
As a *Project Manager*, I want to review and approve or reject submitted time on my projects, so that recorded effort is verified rather than assumed.
*Accepts:* PM sees pending entries for their projects only. Approving locks the entry. Rejecting returns it to the staff member with a reason. A PM cannot approve their own entries.

**US-07 — Submit a billable expense**
As a *Staff* member, I want to submit an expense against a project with a receipt, so that costs are captured and rebillable ones reach the client.
*Accepts:* Expense has date, project, amount, category, billable flag and an attached file. Goes to the PM as pending. Approved billable expenses become available to Billing; non-billable ones affect profitability only.

**US-08 — Invoice a milestone**
As a *Finance* user, I want to generate an invoice from completed milestones plus approved billable expenses and resold items, so that the client is billed accurately and quickly.
*Accepts:* Selecting a completed milestone creates a draft invoice with a line for the milestone amount. Approved billable expenses and any added items appear as separate lines, each with description, quantity, unit price and tax rate. Net, tax and gross totals calculate correctly to three decimal places, with tax shown separately. The invoice carries every statutory field listed in 7.9. Once issued, it gets a sequential number and cannot be edited — only credited. The same milestone cannot be invoiced twice.

**US-09 — Record a payment**
As a *Finance* user, I want to record a payment received against an invoice, so that I know what is genuinely outstanding.
*Accepts:* Payment records date, amount and method. Partial payments are supported and the invoice shows a remaining balance. Invoice status moves to Paid only when the balance reaches zero. Overpayment is refused with a clear message.

**US-10 — Record a vendor bill**
As a *Finance* user, I want to enter a vendor bill and optionally link it to a project, so that external costs are tracked and reflected in project profitability.
*Accepts:* Bill records vendor, date, due date, amount and optional project. Appears in a payables list sorted by due date. Recording payment clears it. Project-linked bills appear as costs on that project.

**US-11 — See project profitability**
As a *Project Manager*, I want to see the fee, costs and margin for my project, so that I know whether we priced it correctly.
*Accepts:* Screen shows agreed fee, invoiced to date, cost of approved hours (hours × internal cost rate), non-billable expenses, project-linked vendor bills, and the resulting margin in currency and percent. A PM sees only their own projects.

**US-12 — Audit trail**
As an *Administrator*, I want to see who created or changed any financial record and when, so that errors and disputes can be investigated.
*Accepts:* Every create/update/delete on invoices, payments, bills, approvals and user roles is logged with user, timestamp, record and what changed. The log is read-only to everyone, including Administrators.

---

## 7. Non-functional requirements

These are qualities the whole system must have, not features you can point at on a screen. They are listed now because retrofitting them is expensive.

This section is deliberately structured against published standards rather than my own judgement. Two reasons: an established list is a checklist that stops us forgetting something, and it gives you a recognised frame when you present this internally — which, given the audience, matters.

### 7.1 Standards baseline

| Standard | Version | What we use it for |
|---|---|---|
| ISO/IEC 25010 | 2023 | The structure of this section — the recognised set of software quality characteristics |
| OWASP Top 10 | 2021 | The checklist for the Phase 8 security review |
| OWASP ASVS | 4.0, Level 1 | Verification standard for security requirements. Level 1 is the right bar for a first internal business application |
| NIST SP 800-63B | Rev. 3 | Password and authentication rules |
| NIST CSF | 2.0 | Framing of protect / detect / recover duties |
| ISO/IEC 27001 Annex A | 2022 | Control mapping, in case the company pursues certification later |
| COBIT 2019 | — | Governance objectives for building and operating the system |
| PEP 8 / PEP 257 | — | Python code style and docstrings |
| ISO 4217 | — | Currency codes (the field described in Section 1) |
| ISO 8601 | — | Date and timestamp format; all timestamps stored in UTC |
| WCAG 2.1 | Level AA | Accessibility baseline for the UI |

**A caveat you would raise yourself, so I will raise it first.** The mappings below are *indicative design guidance* — they tell us what good looks like and where to look it up. They are not a compliance assertion. Claiming the system "is ISO 27001 compliant" would require an audited management system around the whole company, not controls inside one application. What we can honestly say is that the design was built against these standards.

### 7.2 Security

| Requirement | Reference |
|---|---|
| Passwords stored using a modern one-way hash (Argon2 or PBKDF2), never recoverable | ASVS V2.4; NIST 800-63B §5.1.1; ISO 27001 A.8.5 |
| Minimum 8 characters, long passphrases allowed, new passwords screened against known-breached lists, **no forced periodic expiry** | NIST 800-63B §5.1.1 |
| Sessions time out on inactivity; invalidated on logout and on any role change | ASVS V3; ISO 27001 A.8.5 |
| Every access-control decision enforced server-side on every request — never by hiding a menu item | OWASP A01; ASVS V4; ISO 27001 A.8.3, A.5.15 |
| Least privilege and segregation of duties as defined in the role matrix (Section 3) | ISO 27001 A.5.3; COBIT DSS05 |
| Database access only through the ORM with parameterised queries | OWASP A03 |
| HTTPS enforced; secure and HttpOnly cookie flags; CSRF protection on all state-changing requests | OWASP A02, A05; ASVS V9 |
| Secrets held in environment variables, never committed to the repository | OWASP A05 (implemented in Phases 3 and 9) |
| Dependencies inventoried and patched; vulnerability scanning enabled on the repo | OWASP A06; ISO 27001 A.8.8 |
| Formal security review before deployment | Phase 8; COBIT BAI03; NIST CSF PR |

**Why no forced password expiry:** current NIST guidance reverses the old 90-day-rotation habit, because forced rotation drives users to predictable variations (`Summer2026!` → `Autumn2026!`) that are weaker than a stable strong passphrase. Expect to defend this one — it contradicts what many policies still say.

### 7.3 Data integrity

| Requirement | Reference |
|---|---|
| Money stored as exact decimal values, never floating point | Binary floating point (IEEE 754) cannot represent 0.10 exactly; errors accumulate across invoice lines |
| Monetary amounts stored to **three decimal places**, not two — JOD has three minor units and statutory invoices must state amounts to three | ISO 4217 (JOD minor unit = 3); see 7.9 |
| Every monetary amount carries an ISO 4217 currency code | ISO 4217 |
| Each invoice line stores description, quantity, unit price and tax rate; tax is calculated per line and shown separately from the net amount | Statutory requirement, see 7.9 |
| All dates and timestamps in ISO 8601, stored in UTC and displayed in local time | ISO 8601 |
| An issued invoice is immutable; corrections are made by credit note, never by editing | Standard accounting control |
| Invoice numbering is sequential and gapless | Statutory requirement — see 7.9 |
| The invoice table reserves nullable fields for the e-invoicing UUID, QR code, submission status and timestamp — present but unused in v1 | See 7.9(b) and decision 8.2 |
| Financial records are soft-deleted (flagged and retained), never physically removed | ISO 27001 A.8.10; supports US-12 |
| All input validated server-side, including anything the UI already validates | OWASP A03; ASVS V5 |

### 7.4 Auditability

| Requirement | Reference |
|---|---|
| Audit trail on all financial and permission changes, per US-12 | ISO 27001 A.8.15; NIST CSF DE.CM; OWASP A09 |
| Authentication events logged — successes and failures, with source | ISO 27001 A.8.15; ASVS V7 |
| Audit log is append-only and read-only to every role, Administrators included | ISO 27001 A.8.15; COBIT DSS05 |
| Log retention period defined and applied | ISO 27001 A.8.15 — **retention period to confirm with the company** |

### 7.5 Reliability and recoverability

| Requirement | Reference |
|---|---|
| Automated daily database backup, held separately from the application | ISO 27001 A.8.13; NIST CSF RC.RP; COBIT DSS04 |
| Restore procedure documented **and tested**. An untested backup is not a backup | ISO 27001 A.8.13 |
| Recovery objectives agreed: proposed RPO 24 hours, RTO 8 hours for v1 | **To confirm with the company** — these drive backup frequency and hosting cost |

### 7.6 Performance efficiency

| Requirement | Reference |
|---|---|
| 80 users on a Saturday–Thursday working week, with load concentrated on Thursday as staff close out their time entry | ISO 25010 — performance efficiency |
| Any list screen loads in under two seconds with a year of data | ISO 25010 |
| All list screens paginated; no screen loads an unbounded result set | ISO 25010 |

### 7.7 Usability and accessibility

| Requirement | Reference |
|---|---|
| One consistent layout and navigation across every module | ISO 25010 — usability |
| A staff member can log a week of time in under two minutes | ISO 25010 — operability |
| No screen requires training to use | ISO 25010 — learnability |
| Keyboard-navigable, sufficient colour contrast, all form fields labelled, errors described in text and not by colour alone | WCAG 2.1 Level AA |

### 7.8 Maintainability

| Requirement | Reference |
|---|---|
| Python code follows PEP 8; public functions carry docstrings per PEP 257; enforced by a linter and formatter in the repo | PEP 8, PEP 257 (set up in Phase 3) |
| URL and endpoint naming follows REST conventions | Phase 2 |
| All changes go through branch → pull request → merge; no direct commits to `main` | COBIT BAI06; Phase 10 |
| Automated tests cover core business logic — invoice totals, milestone status, profitability | Phase 7 |

### 7.9 Compliance — statutory invoice requirements (Jordan)

Jordanian tax rules place two separate obligations on an invoice. Keeping them apart matters, because v1 takes on one and defers the other.

**(a) Invoice content — in scope for v1.** What must appear on the invoice document itself:

| Group | Fields |
|---|---|
| Seller | Full name, address, activity number, tax registration number (or national number if unregistered) |
| Buyer | Name and tax number for B2B transactions |
| Issue | Exact date **and time** of issue |
| Line items | Description, quantity, unit price and **tax rate** for every good or service |
| Amounts | Stated in Jordanian Dinars to **three decimal places**, with tax shown separately from net |

**(b) Electronic reporting to JoFotara — deferred to v1.1.** E-invoicing has been mandatory in Jordan since 1 April 2025 for VAT-registered businesses, under the national system **JoFotara**, run by the Income and Sales Tax Department. A business connects its system to the ISTD API with a client ID and secret, submits digitally signed invoices as XML or JSON, and receives back a UUID and an official QR code that must appear on the customer-facing document.

**v1 does not do this.** Invoices continue to be reported through whatever compliant path the company uses today. This is decision 8.2.

> **Note on the boundary.** Carrying the correct tax percentage satisfies (a). It does not satisfy (b) — the digital signature, UUID and QR code come from ISTD, not from us, and no amount of correct content substitutes for them. Deferring (b) is a decision about *which system performs the submission*, not a decision that the obligation has been met. It is only safe for as long as the existing path keeps running.

**What (a) forces into the data model** — the reason it belongs in Phase 1 rather than being discovered in Phase 5:

- **Three decimal places, not two.** JOD has three minor units. A money column defined as `Decimal(12, 2)` — the default nearly every tutorial reaches for — is non-compliant and silently wrong. Section 7.3 now sets three.
- **Line items need quantity, unit price and tax rate as separate stored fields.** A milestone invoice line is quantity 1 at a unit price equal to the milestone amount, but the columns must exist and tax must be calculated and displayed per line.
- **Sales tax handling is in scope for v1.** It was not in the original module description. Rates and categories need confirming with the accountant.
- **Seller identity is system configuration**, set once by an Administrator in M1 — not typed per invoice.
- **Reserved fields for (b).** The invoice table carries `external_uuid`, `qr_code`, `submission_status` and `submitted_at` as nullable and unused in v1. They cost nothing empty, and having them from the first migration means v1.1 adds a feature rather than altering a table holding live financial records.

### 7.10 Compliance — employee personal data (deferred)

The system will hold records for around 80 people. A data-protection policy covering retention, access and disclosure will be written once the application is ready to use, and is **not a prerequisite for the build**.

Nothing in v1 waits on it. The requirements already set here are the conservative choice in every direction: records are retained rather than deleted (7.3), access is restricted by role with Staff unable to see anyone else's data (7.2, Section 3), and every access and change is logged (7.4). A policy written later can tighten these; it will not need the schema reopened.

The one setting genuinely left blank is the **log retention period** in 7.4, which currently reads "to confirm". Leaving it undefined is fine for now — logs accumulate and nothing is lost — but it becomes a live question once the policy exists.

---

## 8. Open decisions before Phase 2

### 8.1 Does time tracking belong in v1, or v2? — **DECIDED**

**Decision: keep it in v1, and build it last.** At 80 employees, staff cost is the entire cost base — without it there is no profitability, no utilisation, and no evidence for pricing decisions. Building it last means that if v1 must ship early, it is the clean thing to cut without disturbing the other modules.

**One consequence: the original M3 splits in two.** M3 bundled time and expenses together, but they have different dependencies. Billing needs approved billable *expenses* to put on an invoice; it does not need *time* at all, because the fee is fixed. Building the bundle last would have left M4 unable to invoice rebillable costs.

So expenses move earlier and time tracking goes last. See the revised build order in Section 4.

### 8.2 How do we meet the JoFotara e-invoicing obligation? — **DECIDED**

**Decision: Option C.** v1 produces invoices with fully compliant content (7.9(a)). Electronic submission to JoFotara stays on the company's existing path and is not built into the ERP. Direct integration is planned as v1.1.

| Option | What it means | Trade-off |
|---|---|---|
| A — Direct API integration in v1 | The ERP submits signed invoices to ISTD and stores the returned UUID and QR code | Cleanest end state, but a signed government API is a hard first integration, and a failure blocks the company from invoicing legally. |
| B — Route through an authorised service provider | A licensed provider handles signing, submission and the ISTD relationship | Less to build, compliance sits with a specialist. Recurring fee and a vendor dependency. |
| **C — Keep the existing compliant path for v1** *(chosen)* | The ERP produces the invoice and its data; submission continues however it happens today | Lowest risk. Go-live cannot break the company's ability to invoice. A manual step continues for a while. |

**Why:** first system, real company, and a failed submission is a compliance failure rather than a bug. Those two risks should not share a critical path. Prove the ERP works, then move submission into it deliberately with the old path still available as a fallback.

**Two conditions attached to this decision:**

1. The existing submission path must keep running through and after go-live. It is not replaced by the ERP, so it must not be switched off — confirm with whoever operates it today.
2. The reserved fields in 7.9 are built in the first migration. This keeps v1.1 an added feature rather than a schema change against live financial data.

---

## 9. Risks to carry forward

| Risk | Why it matters | Where we address it |
|---|---|---|
| **Data migration from the legacy system and Excel** | The most common cause of failed ERP rollouts. Legacy data is messier than anyone expects. | Needs its own plan in Phase 2. Assume a parallel-run period where both systems operate. |
| **First system, real users** | 80 people relying on software built by a first-time developer is genuine pressure. | Ship module by module to a small pilot group before company-wide rollout. |
| **E-invoicing compliance (JoFotara)** | Submission is legally mandatory and stays outside the ERP in v1. If the existing path lapses during rollout, the company cannot invoice legally. | Decision 8.2 (Option C) and its two conditions. Reserved fields in the first migration keep v1.1 a feature, not a schema change. |
| **Sales tax correctness** | Tax is now calculated per invoice line. Wrong rates mean wrong filings. | Confirm rates and categories with the accountant before M4. Covered by Phase 7 tests. |
| **Scope creep** | Users will ask for the general ledger the moment they see invoices. | Section 5 is the written answer. |
| **Single developer** | Bus factor of one. | Phase 3 (repo structure) and clear code documentation matter more than usual. |

---

## 10. Definition of done for v1

v1 ships when all twelve user stories in Section 6 pass their acceptance criteria, the non-functional requirements in Section 7 are met, the Phase 8 security review is complete, and one full month of real company data has been entered and reconciled against the legacy system without discrepancy.
