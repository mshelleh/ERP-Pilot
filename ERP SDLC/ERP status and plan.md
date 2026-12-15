# ERP programme: status, plan and ownership

Dec 11, 2026 · Mohammad AlKhalil

## Purpose and how to use this document

This document gives both of us one picture of the ERP programme as of 11 December 2026: what is done, what comes next, who leads each area, and what is still missing. It is built from requirements revision 4, the system design draft, the automation supplement, the discovery plan and round 1 findings, and the roadmap-site prompt.

Cells marked **[fill]** are for us to complete. Anything marked *proposed* is a suggestion to accept or change. Where the two of us disagree, leave a comment on the cell and settle it in the next sync.

## Where we stand today

We are still in design. Phases 1 and 2 are in progress, no ERP code exists beyond a navigation prototype, and the next gate is finishing the Phase 2 design pass and verifying the round 1 discovery findings with the people who run each area.

- **Scope grew.** The plan started as a six-module services-firm system. It is now 15 modules in four releases for a retailer and installer with six stock-holding places (HQ, three branches, main warehouse, two sub-warehouses), roughly 80 staff, one legal entity and a legacy ERP to replace in parallel.
- **Decided.** Django (LTS) with PostgreSQL and server-rendered pages on Bootstrap 5; Arabic and English interface with right-to-left layout; documents issued in Arabic; JOD to three decimals; a gapless invoice sequence per branch; individual staff cost rates (Finance only); weighted-average stock valuation (provisional); payroll built last; JoFotara e-invoicing deferred, with the legacy till still issuing legal receipts.
- **Not yet done.** The data design covers only the project side. Inventory, locations, purchasing, quotations, POS, warranty, ledger and payroll still need their design pass. Round 1 discovery was informal and is unverified. One legacy area ("mutual processes") is undescribed and blocks the final module list.
- **Repository.** ERP-Pilot exists on GitHub but its structure reflects the earlier seven-module services scope, so it must be reconciled before any module work.

## Reading the codes in this document

Three kinds of code appear throughout: decisions (8.x, from requirements section 8), user stories (US-xx, from section 6) and modules (M1 to M15) grouped into releases R1 to R4. The map shows which module and release each decision and story belongs to.

```mermaid
mindmap
  root((ERP plan))
    All modules
      8.1 bilingual fields
      8.9 mutual processes - blocker
    R1 Quote to install
      M1 Users
        US-01 create user
        US-02 deactivate user
        US-12 audit trail
        8.12 branch manager
      M2 Partners
        see US-17 under M15
      M3 Inventory
        US-27 count stock
        US-30 transfer stock
        US-31 check other site
        US-35 daily truck run
        8.4 valuation method
        8.6 sites and locations
        8.10 serialised items
        8.15 restocking later
      M4 Purchasing
        US-22 landed cost
      M5 Quotes
        US-18 quote a job
        US-19 quote to work
        US-36 large discount
        8.11 discount control
      M6 Projects
        US-03 set up project
        US-04 assign team
        US-11 project profit
        US-20 issue materials
        US-21 true margin
      M8 Billing
        US-08 invoice milestone
        US-09 record payment
        US-32 split fulfilment
        US-33 delivery proof
        8.2 Arabic documents
        8.5 JoFotara deferred
        8.6b delivery signature
        8.13 numbering by branch
      M9 Time
        US-05 log time
        US-06 approve time
        8.3 staff cost rates
      M10 Expenses
        US-07 submit expense
      M12 Payables
        US-10 vendor bill
      M15 Controls
        US-13 what needs me
        US-14 ready to invoice
        US-15 fee overrun
        US-16 exceptions and access
        US-17 second approval
    R2 Showroom
      M7 POS
        US-25 counter sale
        US-26 close the till
        US-34 outage back-entry
        8.14 outage fallback
      M11 Warranty
        US-23 trace a serial
        US-24 warranty claim
    R3 Accounting
      M13 Ledger
        US-28 post to ledger
        US-29 close a period
        8.7 chart of accounts
        8.16 HQ costs
    R4 People
      M14 Payroll
        8.8 payroll rules
```

Only decision 8.9 (what the legacy "mutual processes" area does) is shown in red, because it blocks the final module list. Stories US-26 to US-29 are the four one-line stories without acceptance criteria: the till close (US-26, R2), stock count (US-27, R1) and the ledger posting and period close (US-28 and US-29, R3). Decision 8.7 (chart of accounts) sits under M13 but is needed before R1, since every module records postings from the first release.

## Phase by phase

Phases 1 and 2 are open, Phase 3 is next, and Phases 4 to 10 have not started. Phases 5 to 9 repeat for each of the four releases.

| # | Phase | Status | Done so far | Still to do | Lead | Reviewer | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Requirements and scoping | In progress | Requirements revision 4 (15 modules, 36 user stories, quality requirements, 16 numbered decisions); discovery plan; round 1 findings (informal) | Verify round 1 findings with each role owner; describe the undocumented legacy area (8.9); collect volume numbers and sample documents; get accountant answers (8.2, 8.4, 8.13, 8.16) and a draft chart of accounts (8.7); write acceptance criteria for US-26 to US-29 when their release starts (US-27 with R1) | [fill] | [fill] | [fill] |
| 2 | System design | In progress | Stack chosen (Django LTS, PostgreSQL, server-rendered Bootstrap 5); bilingual architecture; project-side data design; migration approach; automation tier and control items written into the design | Design pass for locations and stock, serial tracking, purchasing and landed cost, quotations, POS, warranty, ledger, payroll; update the earlier design to revision 4 (nine roles, Finance-only cost rates, branch on every posting, journal postings from R1); extend the app list from 8 to the full set | [fill] | [fill] | [fill] |
| 3 | Repository structure | Next | ERP-Pilot repository exists; navigation prototype from the earlier scope; roadmap-site prompt written | Align the repository to the 15-module scope; folder and app skeleton; branch and pull-request rules; ignore rules and secrets handling; decide public or private for the code | [fill] | [fill] | [fill] |
| 4 | Environment setup | Not started | Python 3.14.7 and VS Code installed | Same setup on both machines: virtual environment, local PostgreSQL, formatter and linter (PEP 8), test runner; confirm the chosen Django LTS and every dependency support Python 3.14 | [fill] | [fill] | [fill] |
| 5 | Module development | Not started (repeats per release) | None | Build modules in the fixed order, one finished before the next; start with M1 then M2 | [fill] | [fill] | [fill] |
| 6 | Authentication and roles | Not started (repeats) | Role matrix and separation-of-duties rules written | Login, nine roles, site-scoped permissions (read anywhere, act at own site), audit log | [fill] | [fill] | [fill] |
| 7 | Testing | Not started (repeats) | Acceptance criteria exist for US-01 to US-25, US-30 to US-36 | Automated tests for totals, margin, stock, approvals, numbering | [fill] | [fill] | [fill] |
| 8 | Security review | Not started (repeats) | Standards baseline set (OWASP Top 10, ASVS Level 1, NIST 800-63B) | Review each release before go-live | [fill] | [fill] | [fill] |
| 9 | Deployment | Not started (repeats) | Design kept provider-neutral | Hosting decision (depends on how branches connect to HQ); backups and a tested restore; parallel run with month-long reconciliation | [fill] | [fill] | [fill] |
| 10 | Post-launch | Not started | None | Support routine; retire legacy parts release by release; add JoFotara submission before the legacy till is switched off | [fill] | [fill] | [fill] |

## Releases and modules

No module is built yet; each release is judged complete only after one full month of real data is entered in both systems and reconciled without discrepancy.

| Release | Legacy part retired | Modules | Status |
| --- | --- | --- | --- |
| R1 Quote to install | Inventory | M1, M2, M3, M4, M5, M6, M9, M10, M12, M8 (project invoicing), M15 (part) | Planned |
| R2 Showroom | Point of sale | M7, M8 (retail), M11, M15 (part) | Planned; the legacy till keeps issuing legal receipts until e-invoicing submission exists |
| R3 Accounting | Accounting | M13, M15 (part) | Planned |
| R4 People | HR; legacy ERP fully retired | M14, M15 (part) | Planned |

| Module | Release | Status | Lead | Reviewer | Notes |
| --- | --- | --- | --- | --- | --- |
| M1 Users and access control | R1 | Not started | [fill] | [fill] | [fill] |
| M2 Partners (customers, suppliers) | R1 | Not started | [fill] | [fill] | [fill] |
| M3 Products and inventory (locations, transfers, daily collection run, serials, valuation) | R1 | Not started | [fill] | [fill] | [fill] |
| M4 Purchasing (orders, goods receipt, landed cost) | R1 | Not started | [fill] | [fill] | [fill] |
| M5 Quotations (versions, discount approval, conversion) | R1 | Not started | [fill] | [fill] | [fill] |
| M6 Projects and installation (milestones, materials, margin) | R1 | Not started | [fill] | [fill] | [fill] |
| M7 Point of sale | R2 | Not started | [fill] | [fill] | [fill] |
| M8 Sales and billing (invoices, tax, payments, delivery with signed proof) | R1 and R2 | Not started | [fill] | [fill] | [fill] |
| M9 Time tracking | R1 | Not started | [fill] | [fill] | [fill] |
| M10 Expenses | R1 | Not started | [fill] | [fill] | [fill] |
| M11 Warranty | R2 | Not started | [fill] | [fill] | [fill] |
| M12 Payables | R1 | Not started | [fill] | [fill] | [fill] |
| M13 Accounting and general ledger | R3 | Not started | [fill] | [fill] | [fill] |
| M14 HR and payroll | R4 | Not started | [fill] | [fill] | [fill] |
| M15 Dashboards, reporting and controls | R1 to R4 | Not started | [fill] | [fill] | [fill] |

R1 holds eleven modules, which is large for two people in different time zones. It is worth deciding in the next sync whether to split it into two shippable steps (for example foundations, stock and purchasing first; quotes, projects, time and expenses second) while keeping the parallel-run rule for each.

### Module reference

All fifteen modules in one place, as written in the requirements (revision 4), so the codes M1 to M15 can be read without opening another document.

| Module | Area | Release | What it covers |
| --- | --- | --- | --- |
| M1 Users and access control | Foundation | R1 | Accounts, roles, login, deactivation, and the system-wide audit log |
| M2 Partners | Foundation | R1 | Customers and suppliers, with tax details |
| M3 Products and inventory | Product and supply | R1 | Catalogue; sites and stock locations; stock on hand and available per location; transfers with an in-transit state and the daily collection run; allocation; issues, adjustments and counts per location; valuation; per-unit serial tracking for flagged products, each serial carrying its current location |
| M4 Purchasing | Product and supply | R1 | Purchase orders, goods receipt, landed cost allocation |
| M5 Quotations | Selling | R1 | Quotes with product and labour lines, versioning, validity, discount approval above the threshold, conversion to a project or sales order without re-keying |
| M6 Projects and installation | Selling | R1 | Projects from accepted quotes, milestones, team, material requisition from stock, margin including materials |
| M7 Point of sale | Selling | R2 | Counter sales, payment, receipt, till open and close, cash reconciliation |
| M8 Sales and billing | Selling | R1 (project invoicing), R2 (retail) | Invoices from projects, POS and direct sales; tax; credit notes; payments received; receivables; delivery and dispatch for lines not taken at the till (allocation at sale, stock issue at dispatch, signed proof of delivery) |
| M9 Time tracking | Delivering the work | R1 | Technician and consultant hours against projects, approved and costed |
| M10 Expenses | Delivering the work | R1 | Submission with receipt, billable flag, approval |
| M11 Warranty | After the sale | R2 | Serial-to-customer record, warranty expiry, warranty claims against installed equipment |
| M12 Payables | Money and people | R1 | Supplier bills and payments made (split from M4 so purchasing and paying can be separated) |
| M13 Accounting and general ledger | Money and people | R3 | Chart of accounts, journals posted from every module, trial balance, profit and loss, balance sheet, period close |
| M14 HR and payroll | Money and people | R4 | Employee records, leave, payroll with income tax and social security; the most regulated module, built last (decision 8.8) |
| M15 Dashboards, reporting and controls | Cross-cutting | R1 to R4 | Role-based home screens, ready-to-invoice queue, receivables ageing, project margin including materials, stock and retail reporting, Excel export, exception reporting, access review export; grows with every release |

## Open decisions and blockers

One item blocks the module list (8.9), and most of the rest wait on a named person rather than on analysis. A decision left open needs a named owner and a date, so the last two columns are for us.

| Item | State | Who can settle it | Needed before | Our owner | Due | Answer |
| --- | --- | --- | --- | --- | --- | --- |
| 8.9 What the legacy "mutual processes" area does | Open, blocker | Legacy administrator; Accounting lead | Module list is final | [fill] | [fill] | [fill] |
| 8.7 Draft chart of accounts | Accountant assigned | Accountant | R1 build (every module records postings from R1) | [fill] | [fill] | [fill] |
| 8.4 Inventory valuation (weighted average, provisional) | Provisional | Accountant | First stock movement is recorded | [fill] | [fill] | [fill] |
| 8.13 Invoice sequence per branch | Decided; confirm | Accountant | M8 build | [fill] | [fill] | [fill] |
| 8.2 Arabic-only documents | Decided; confirm no English need | Accountant | Invoice, quote and receipt templates | [fill] | [fill] | [fill] |
| 8.1 Which stored fields need Arabic and English | Partly closed | Sales; Finance | Data design for products and partners | [fill] | [fill] | [fill] |
| 8.10 Which product categories are serialised | Decided in principle | Warehouse manager | M3 build | [fill] | [fill] | [fill] |
| 8.11 Who approves discounts above 25%, and per line or whole quote | Decided; details open | Sales; Finance | M5 build | [fill] | [fill] | [fill] |
| 8.12 Branch Manager permissions | Role decided; permissions proposed | A branch manager | Role matrix is finalised in M1 | [fill] | [fill] | [fill] |
| 8.6b How the delivery signature is captured (scanned paper note recommended first) | Open | Logistics; driver | M8 delivery | [fill] | [fill] | [fill] |
| 8.3 Controls on individual cost rates (Finance-only, effective-dated, two-person review) | Recommended, not agreed | Us; Finance lead | M9 and project margin | [fill] | [fill] | [fill] |
| 8.16 Branch results before or after HQ overhead | Open | Accountant | R3 | [fill] | [fill] | [fill] |
| 8.8 Payroll rules and multi-month parallel run | Decided to build; rules unspecified | HR | R4 design | [fill] | [fill] | [fill] |
| Audit log retention period; recovery targets (24 h data loss, 8 h downtime proposed); how far back migrated history goes | Unset or proposed | Executive sponsor; accountant | Deployment | [fill] | [fill] | [fill] |
| How branches connect to HQ and where the legacy system runs | Unknown | Legacy administrator | Hosting decision | [fill] | [fill] | [fill] |
| Outage frequency and duration per branch (tests the "occasional and short" assumption) | Unmeasured | Branch manager; cashier | Offline back-entry design | [fill] | [fill] | [fill] |

## Documents to reconcile before Phase 3

Requirements revision 4 is the current source of truth. Several older files still describe the earlier services-only scope, and two people working from different files will build different systems. These are the conflicts found when reading all the documents together.

| File | Conflict with revision 4 | Fix | Owner |
| --- | --- | --- | --- |
| 03-sme-discovery-plan | Written for six modules, four roles, no inventory and no ledger; a second file also starts with 03 | Retire it, keeping 04-discovery-plan as the one discovery plan; renumber the files | [fill] |
| 02-system-design | Six modules and four roles; average cost rate per role, visible to Admin only (revision 4: individual rates, Finance only); eight apps; its own decision numbers 8.1 to 8.4 clash with the requirements numbering; billing "Item" catalogue predates real stock | Update to revision 4 as part of the Phase 2 design pass | [fill] |
| 03-automation-and-efficiency | Calls the dashboards and controls module M7 (now M15, with M7 being POS); describes a services firm; cites JoFotara as decision 8.2 (now 8.5) | Update names, numbers and examples | [fill] |
| 02-system-design, sections 6 and 7 | Also cite JoFotara as decision 8.2 | Correct the cross-references | [fill] |
| ERP-Pilot repository | Navigation follows the seven-module services scope | Rebuild the structure from the 15 modules in Phase 3 | [fill] |
| User stories US-26 to US-29 | One line each, no acceptance criteria | Write criteria when each release starts: US-27 (stock count) with R1, US-26 (till close) with R2, US-28 and US-29 (ledger) with R3 | [fill] |

## How we work together across Amman and Milwaukee

Work asynchronously by default and use pull requests as the place where decisions are discussed, so nothing waits for the other person to be awake. Amman is UTC+3 all year; Milwaukee is UTC-6 in winter and UTC-5 from mid-March, so the gap is 9 hours now and 8 hours after the US clocks change.

| Slot | Amman | Milwaukee now | Milwaukee from mid-March |
| --- | --- | --- | --- |
| Daily overlap (proposed) | 17:00 to 18:00 | 08:00 to 09:00 | 09:00 to 10:00 |
| Weekly 45-minute sync (proposed) | [fill] | [fill] | [fill] |

Amman's evening is Milwaukee's morning, so one person's end-of-day push is the other's first review of the day. Agree working days too: the company week is Saturday to Thursday, Milwaukee's is Monday to Friday, so a firm overlap exists only Monday to Thursday.

### The change flow

1. **Issue.** Every task is a GitHub issue naming the module, the user stories it satisfies and its owner. The issue list and project board are the only task list.
2. **Branch.** One branch per issue, cut from `main`, named like `feature/m1-roles`. Nobody commits directly to `main`.
3. **Commit and push daily.** Small commits with a message saying why, for example `feat(m1): block approving own submission`. A push at the end of your day lets the other person see progress at the start of theirs.
4. **Open a draft pull request early.** The template asks: what changed, why, which user stories, how it was tested, and a screenshot for any screen.
5. **Review within 24 hours.** The other person reviews, comments and approves. The author never merges their own change without that approval.
6. **Preview before it reaches the real interface.** Until there is a deployed system, `main` plus the GitHub Pages roadmap site is the real interface, so the approved pull request is the gate. From Phase 9 add a staging site: merge to `main` deploys to staging, we both check it, and only then is a tagged release promoted to production.
7. **Handoff note.** One line at the end of each working day on the issue or in the chat: done, blocked, next.

### Repository rules to switch on in Phase 3

- **Shared ownership.** The repository appears to sit in one personal account. Moving it to a GitHub organization both of us belong to avoids one person being the single owner and makes access and settings symmetrical.
- **Protect `main`.** Require a pull request, one approval, passing checks and no force-pushes. On GitHub's free plans this setting works for public repositories only; a private repository needs a paid plan (Pro for a personal account, Team for an organization).
- **Code owners.** A `CODEOWNERS` file maps each module folder to its lead, so reviews are requested automatically.
- **Public versus private.** GitHub Pages on a free personal plan needs a public repository, but the ERP code, schema, seed data and requirement documents hold business detail (control weaknesses, discount thresholds, cost-rate design). Keep the public roadmap site in its own repository, or in a folder that holds nothing but public-safe content, and keep the ERP code and documents private. This is a Phase 3 decision to confirm together.
- **Secrets and dependencies.** Secrets live in environment variables and never in Git; turn on secret scanning and Dependabot alerts.
- **Automated checks.** A GitHub Actions workflow runs the formatter, linter and tests on every pull request, so review time goes to logic rather than style.

### Avoiding collisions

- **Django migrations conflict easily.** Only one of us creates migrations for a given app at a time; say so on the issue before touching a model.
- **Foundation code has one owner.** `core` and `accounts` are shared by every module, so changes to them are announced in an issue first and reviewed by both of us.
- **Design decisions go through pull requests too.** Keep the requirement and design documents in a `docs` folder of the private repository, so changes to scope are reviewed and dated like code.

## Proposed division of work

Split by module, not by layer: each module has one lead who owns validating the process, the data design, the build and the tests, and the other person is its reviewer. Pair on the parts everything depends on, then work in parallel.

1. **Pair first.** Phase 2 design pass, Phase 3 repository, Phase 4 environment, the `core` and `locations` foundations and M1 are done together, because every later module inherits their choices.
2. **Then work in parallel.** The fixed build order (M1 to M2 to M3 and on) still decides what is finished and tested first, but two clusters can progress side by side once the foundations exist.
3. **Cross-review everything.** The lead never reviews their own module, which is also the separation-of-duties rule the system itself enforces.

| Cluster | Modules | Why they group | Lead |
| --- | --- | --- | --- |
| A: foundation, money and controls | M1, M2, M8, M12, M13, M15 controls | Access, partners, billing and posting integrity, audit trail and exception reports; suits whoever is stronger on controls and accounting logic (Mohammad's audit background points this way) | [fill] |
| B: stock, selling and delivery | M3, M4, M5, M6, M7, M9, M10, M11 | Products, locations, purchasing and landed cost, quotes, projects and materials, time and expenses, till and warranty; these share the stock and project data | [fill] |
| Decide later | M14 | Payroll is last and needs rules from HR first | [fill] |

### Capacity

The release plan only means something against real hours, so each of us fills in our own row.

| Person | Time zone | Hours per week | Days and times available | Strengths and preferences |
| --- | --- | --- | --- | --- |
| Mohammad | Amman (UTC+3) | [fill] | [fill] | [fill] |
| Shelleh | Milwaukee (Central) | [fill] | [fill] | [fill] |

### Who talks to the company

Discovery depends on conversations with the people who run each area, so each group needs one of us as owner. Whoever is closer to the company can lead the conversation while the other joins by video or reviews the notes.

| Group at the company | Name and contact | Settles | Our owner | Interview done |
| --- | --- | --- | --- | --- |
| Finance and accounting lead | [fill] | Numbering, branch results, month-end, what Accounting does in the legacy system | [fill] | [fill] |
| The accountant | [fill] | Valuation, chart of accounts, document language, HQ costs | [fill] | [fill] |
| Salesperson | [fill] | Quote flow, versions, discount approval | [fill] | [fill] |
| Project or installation manager | [fill] | Fees, milestones, materials from stock | [fill] | [fill] |
| Technician | [fill] | What happens to materials; time entry habits | [fill] | [fill] |
| Main warehouse manager | [fill] | Transfers, serialised categories, counts, landed cost | [fill] | [fill] |
| Branch manager | [fill] | Branch role, outages, branch results | [fill] | [fill] |
| Cashier | [fill] | Counter sale, till close, behaviour during an outage | [fill] | [fill] |
| Driver and logistics | [fill] | Delivery signature, daily collection run | [fill] | [fill] |
| Legacy system administrator | [fill] | "Mutual processes", exports, how branches connect | [fill] | [fill] |
| Owner of the master spreadsheet | [fill] | What the legacy system does not do | [fill] | [fill] |

## Missing information to complete

Nothing below has been collected yet. The numbers size screens, load and the outage fallback; the documents become the schema and the test data.

### Numbers

| Measure | Value | Source and date |
| --- | --- | --- |
| Counter sales per day per branch (average and peak) | [fill] | [fill] |
| Active products, and how many are serialised | [fill] | [fill] |
| Quotations per month and win rate | [fill] | [fill] |
| Active projects at one time | [fill] | [fill] |
| Invoices per month by branch | [fill] | [fill] |
| Stock transfers per week | [fill] | [fill] |
| Deliveries per week | [fill] | [fill] |
| Goods receipts per month and lines per receipt | [fill] | [fill] |
| Outage frequency and duration per branch | [fill] | [fill] |
| People submitting time and how late | [fill] | [fill] |

### Documents to collect

- [ ] Chart of accounts report (accountant)
- [ ] Quote
- [ ] Purchase order
- [ ] Goods receipt
- [ ] Transfer note
- [ ] Delivery note
- [ ] Invoice
- [ ] POS receipt
- [ ] Stock count sheet
- [ ] Month-end pack
- [ ] Menu list and screen usage of the legacy "mutual processes" area

### Decision log

| Date | Decision | Decided by | Where recorded |
| --- | --- | --- | --- |
| [fill] | [fill] | [fill] | [fill] |

### Anything else

Use this space for risks, questions or ideas that do not fit above.

[fill]

## Weekly status checklist

Update this document once a week, on the same day and before the weekly sync (proposed: Thursday). Tick each item as you finish it, untick them all at the start of the next week, and add one row to the weekly log. Next update due: Dec 17, 2026.

- [ ] Set the as-of date at the top of this document to today.
- [ ] Phase by phase: update the status, what is done and what is still to do for each phase.
- [ ] Releases and modules: update status, lead and reviewer wherever they changed.
- [ ] Open decisions and blockers: close the answered ones and add new ones with an owner and a due date.
- [ ] Roadmap workbook: update the Inputs and Interviews tabs, then log new evidence, decisions and pending items.
- [ ] Playbook: read the latest Handoffs rows, answer open questions and add new Lessons.
- [ ] GitHub: check which issues closed and which pull requests are waiting for review.
- [ ] Capacity: confirm each person's hours and availability for next week.
- [ ] Add this week's row to the weekly log below.

### Weekly log

Add each new week as the top row, directly under the header, so the latest status is the first thing read.

| Week of | Focus | Done | Next week | Blockers | Decisions needed | Updated by |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-12 (baseline) | Set up the working documents | Status document, playbook, and the Inputs and Interviews tabs created | Verify round 1 findings, run the first interviews, assign leads and reviewers | 8.9 "mutual processes" not yet described | Split R1 into two steps or not; public or private repository | Mohammad |
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |