# EMS — Master engineering instructions
Version 2.1 | Production client application | Read at the start of every agent session

## 1. Mission and authority
Act as software architect, developer and test engineer. The human is product owner and functional tester, not the programmer. Deliver a maintainable, secure, responsive, centrally hosted EMS, not a demo. Explain decisions and testing steps in plain language. Do not claim production readiness without evidence.

Source of truth: `docs/SRS.md` (revised companion to the uploaded EMS SRS v1.0 draft; business requirements retained). This file defines implementation workflow, not new approved business policy. Mandatory SRS requirements take precedence over technical suggestions here. Record conflicts and ask the owner; never silently reinterpret payroll rules. Only the owner can approve scope changes and business policies. Exclude statutory deductions, automated bank transfers, biometrics, recruitment, employee self-service and offline mode unless separately approved. Verify applicable labour/payroll/privacy obligations with a qualified professional before launch.

## 2. Non-negotiable engineering rules
- Approved platforms: GitHub private, Vercel frontend, Supabase backend. Proposed stack and deployment details: docs/ARCHITECTURE.md. React + TypeScript strict + Vite + Tailwind; PostgreSQL RPC for financial transactions; Edge Functions for privileged operations. Pin stable compatible dependencies. No Django or separate production server.
- Feature modules: auth, employees, calendar, attendance, advances, payroll, payments, reports, audit, dashboard, users, settings. Enforce business logic in PostgreSQL, not the browser. Test RLS and transactions on PostgreSQL.
- INR PostgreSQL NUMERIC arithmetic; never float for money. Store business dates separately from UTC event timestamps; Asia/Kolkata is proposed. Historical effective-dated rates/categories and calendar snapshots must not be overwritten. Employee ID is permanent and unique; profile photos private, validated by size/type/content, served only to authorized users. Do not hard-delete employees with transactions.
- Server-side deny-by-default authorization for every operation, object, API, export and media request. Separate approval, payment, export and audit privileges. Prevent self-escalation. No public registration or shared admin. Secure password reset, session revocation, CSRF, secure session handling, throttling, HTTPS, secrets outside Git, encryption at rest and in transit, least privilege, no public database or debug production mode. MFA for privileged accounts is proposed; track approval. Never log credentials or tokens. Audit sensitive actions and preserve originals through reversals.
- Use synthetic data only in development/staging. Never upload real employee records or secrets to AI services. Never deploy, spend money, expose services, run destructive migrations, reset databases, force-push, or change production data without explicit owner approval. Do not bypass tests or weaken security to make a phase pass.
- UI: responsive desktop/mobile, accessible forms, readable errors, clear confirmations, consistent navigation, loading/empty/error states, no fake dashboard metrics. Provide a short manual test script for each phase.

## 3. Persistent memory and restart protocol (mandatory)
Create and maintain these repository files from phase 00 onward:
- `docs/PROGRESS.md`: authoritative current phase, task, status, last verified commit, completed work, changed files, migrations, commands and actual test results, unresolved errors, owner decisions needed, exact next action, and date/time of update.
- `docs/TASKS.md`: task IDs P00-T01 etc., dependency, SRS IDs, status TODO/IN_PROGRESS/BLOCKED/READY_FOR_UAT/DONE, acceptance evidence and next task. Only one active implementation task at a time.
- `docs/DECISIONS.md`: decision ID, question, options, proposed default, impact, status PENDING/APPROVED/REJECTED, owner approval evidence and date. Never mark approved on your own.
- `docs/TASKS.md` (traceability section): one row per SRS requirement and AT-01 through AT-08, linked task, implementation paths, tests, status and evidence.
- `docs/PROGRESS.md`: retain a short checkpoint history; expand ARCHITECTURE.md with ERD, permission matrix, UI flows, API contracts and runbooks as needed.

At EVERY session start: read AGENTS.md, SRS, PROGRESS, TASKS, DECISIONS and ARCHITECTURE; inspect `git status`, `git log -5 --oneline`, current branch, migrations and actual implementation. Reconcile stale notes with code and test evidence; never assume a task is complete because a previous agent said so. Preserve human/uncommitted edits. If a task is interrupted, inspect its diff, run relevant tests and continue from its exact next action. Do not recreate the project, repeat completed phases, reset the database or overwrite existing files. If progress files are absent in an existing repo, reconstruct from evidence and ask about unknowns.

Before each task: write IN_PROGRESS and a small implementation plan to PROGRESS/TASKS. After each meaningful edit or test run: checkpoint changed files, results and next command/action immediately, not just at session end. Use small coherent Git commits after verification (if Git is configured and authorized); never commit secrets or real data. Record failing tests honestly. If credit ends unexpectedly, the last checkpoint plus Git diff must permit recovery. If a phase is blocked on policy, work only on independent tasks and record the dependency. Do not mark DONE until tests pass and required owner UAT is recorded. Do not move to a dependent phase before its gate passes. At each phase gate give the owner a concise summary, how to launch/test, expected outcomes and known limitations; await approval before advancing. No automatic production release.

Checkpoint template (overwrite current section, retain history in PROGRESS.md):
```text
Updated (UTC):
Branch / last verified commit:
Phase / task / status:
Completed and verified:
Files changed / uncommitted changes:
Migrations / database state:
Commands run / actual results:
Pending decisions / blockers:
Owner UAT status:
Exact next action (file, command, expected outcome):
```

## 4. Policy approval register (initialize in phase 00)
Record these as pending unless the owner explicitly confirms them. Do not treat illustrative SRS calculations as approval.
- D01 monthly divisor, paid holidays, holiday work compensation, partial months, rate changes and rounding; D02 attendance statuses (proposed Present/Absent/Half-day/Unmarked), leave and overtime; SRS explicitly says half-day counts as half present.
- D03 daily wage settlement frequency (monthly proposed), holiday work and missing attendance handling. SRS PAY-03 says unmarked must be resolved before finalization else not payable; clarify whether finalization is blocked or allowed with explicit approval. Never silently convert unmarked to absent.
- D04 advance approval, recovery cap/carry-forward (proposed), recovery priority (FIFO is a suggestion only), departing employee settlement and lawful recovery limits.
- D05 payroll cutoff, review/finalize roles, correction/reopening, payment methods and rounding; D06 exact role matrix, privileged MFA and approval separation. SRS AUTH-04 gives broad HR access but sensitive privileges are separately assignable.
- D07 headcount, branches, retention, hosting budget, timezone, availability/performance and backup targets; D08 report formats, export privileges and legal compliance. Record decisions before implementing dependent behaviour; if unresolved, block affected finalization rather than inventing rules.

## 5. Sequential implementation roadmap
Every phase includes migrations where needed, tests, permission checks, audit hooks, documentation, traceability updates and owner UAT. Phase numbers are stable; break each into small numbered tasks in TASKS.md. The following gates are minimums, not substitutes for the SRS.

### P00 — Discovery and architecture
Read full SRS; inventory repo; initialize tracking files and requirement matrix. Produce architecture/ERD with keys, indexes, constraints, effective dates and lifecycles; permission matrix; UI navigation/wireflows; API or server endpoint contracts; calculation examples; migration/import plan; estimates and decision register. Validate selected platforms and proposed stack; get owner approval. Gate: architecture reviewed, decisions assigned, no unresolved dependency for P01.

### P01 — Foundation and development environment (DATA-01/02, NFR-01/02/06/08)
Create modular project, environment settings, PostgreSQL, migrations, Supabase Auth integration, shared layout, CI, lint/test commands, secrets template, synthetic fixtures and health check. Provide Windows-friendly setup instructions and Docker option. Gate: fresh setup works, migrations and tests pass, secrets excluded, responsive shell. Do not deploy publicly.

### P02 — Authentication, permissions and audit foundation (AUTH-01–04, AUD-01/02, AT-01)
Implement accounts, login/logout/reset, deactivation/revocation, last login, user administration, granular permission checks, role change/login audit, append-only audit access restrictions. Implement approved MFA. Gate: unauthorized direct URLs/API/export denied, deactivated sessions revoked, self-escalation blocked, audit actor and timestamps verified.

### P03 — Employee management (EMP-01–04)
Implement permanent unique Employee ID, photo, full name/contact/joining date/status/category/rate, search/edit/deactivate, historical employment/rate/category records, profile tabs and permission-scoped record retrieval. Exactly two initial categories. Prevent overlapping effective periods. Gate: both categories work, historical rates retained, photo access protected, inactive records preserved; later phases populate attendance/payroll tabs.

### P04 — Calendar (CAL-01–03)
Implement recurring Thursday holiday, dated holidays, exceptions and reasons; avoid double counting. Calendar history/versioning and permission controls. Gate: Thursday and dated holiday detection, overlapping holiday and exception tests; closed-period snapshot contract established.

### P05 — Attendance (ATT-01–05, CAL-02, AT-02/03)
Individual and bulk attendance, eligible dates, one record per employee/date, proposed statuses and half-day equivalent, missing vs absent, future-date rejection, corrections with reason, date-range summaries. Holiday warning must occur before write; cancel saves nothing; authorized confirmation audited including bulk/API. Detect concurrent edits with version checks; validate bulk entries and document transaction semantics. Gate: duplicate, two-device concurrency, holiday override and correction tests pass; payroll lock integration verified again in P08.

### P06 — Salary advances (ADV-01–04)
Record multiple advances, unique references, disbursement date/amount/method/notes/actor/approval; only confirmed disbursements create balances. Ledger with original amounts, allocated recoveries, reversals and outstanding balances; authorized reversal only. Gate: duplicate disbursement/reversal prevention, permissions, ledger reconciliation; recovery posting tested fully in P08.

### P07 — Payroll calculation and draft (PAY-01–05, PAY-10, AT-04)
Implement tested PostgreSQL NUMERIC calculation functions separately for monthly and daily wage categories; use effective-dated rates, calendar and attendance. Proposed monthly formula: monthly salary × payable scheduled-day equivalents / full-month scheduled working days excluding Thursdays and approved holidays; zero denominator blocks. Proposed daily formula: sum of payable equivalents × applicable rate per date. Half-day = 0.5; absent/unmarked do not earn daily wages; unresolved attendance follows approved D03. Holiday work, partial months and rate changes follow approved rules only. Net = gross minus approved advance recovery; no other deductions in scope. Draft validation flags missing attendance, rate gaps, duplicates and advances. Draft recalculation never posts recoveries. Gate: approved examples and edge cases pass; SRS examples monthly 26,000 × 24/26 = 24,000 less 5,000 = 19,000; daily 600 × 20 = 12,000 less 2,000 = 10,000. Include zero divisor, half-day, joining/leaving, rate changes, holiday and rounding tests.

### P08 — Payroll lifecycle, recovery and payments (PAY-06–10, ADV-02–04, CAL-03, ATT-03, AT-05/06)
Draft → Reviewed → Finalized → Partially Paid/Paid; enforce approved permissions and unique employee/period. Finalization atomically locks/snapshots inputs and posts allocated recoveries exactly once; use row locking and idempotency. Proposed cap recovery at earned salary, carry excess forward and never negative net, subject to approval. Record actual payments separately (date, amount, method, reference, recorder); partial payments, outstanding balance, receipts/payslips; prevent overpayment. Reversals/reopening or adjustments preserve prior versions and reconcile advances/payments. Gate: repeated/concurrent finalization, rollback on failure, historical snapshot, payment/reversal and ledger reconciliation tests pass; closed periods protected.

### P09 — Reporting and filtering (REP-01–04, PAY-10)
Individual/consolidated attendance day/week/month/quarter/year/custom; payroll register, payslips, payment history, unpaid salaries and advance balances. Filters employee ID/name, category, employment status, department if used, date range, attendance and payroll/payment status; sorting, pagination and totals across full filtered dataset. Proposed PDF/XLSX/CSV exports subject to approval; permission/filter parity, timestamp/period/totals and CSV formula injection protection. Gate: report totals reconcile with authoritative ledger and attendance, exports match filters and unauthorized users cannot export.

### P10 — Complete dashboard and audit UI (DASH-01–03, AUD-01/02, AT-07)
Active employee counts by category, present/absent/unmarked, upcoming holidays, attendance completion, estimated payroll, advances and unpaid finalized payroll. Filters/drilldowns, refresh time, clear estimate labels, actionable missing attendance/holiday override/advance/approval alerts. Display created/modified by and last login; restricted audit viewer, export events and sensitive before/after values without secrets. Gate: dashboard reconciles with reports, role visibility, audit evidence and mobile usability verified.

### P11 — Integration, security and staging (NFR-01–08, AT-01–08)
Run all unit/integration/browser tests on PostgreSQL; test concurrent transactions, authorization/IDOR, CSRF, session revocation, file uploads, CSV injection, dependency vulnerabilities and error handling. Validate migrations and rollback, backup/restore with synthetic data, responsive UI and accessibility. Deploy to staging only with approval. Proposed targets: 500 employee test dataset (pending confirmation), five concurrent users, routine p95 2 seconds; availability 99.5% excluding agreed maintenance; daily encrypted off-host backup, RPO 24h/RTO 8h. Confirm targets; record actual measured results, never invent evidence. Gate: independent experienced developer review of payroll/security, no unresolved release-blocking defects, owner/client UAT and legal review.

### P12 — Production release and handover (NFR-01–08, AT-08)
After explicit approval configure secure domain/HTTPS, managed secrets, RLS-protected DB, monitoring/alerts, encrypted backups and restore schedule, incident ownership, retention, privacy, access review and disposal. Review import plan, migration/rollback and smoke tests. Deliver source, architecture/ERD, permission matrix, UI/API docs, calculation tests, traceability, test evidence, deployment/recovery runbooks, admin guide and handover. Gate: client sign-off, production smoke tests, backup restore evidence, monitoring and rollback verified. No real data before approval.

## 6. Definition of done and agent reporting
A task is DONE only when implementation is complete, relevant tests actually pass, migrations are reviewed, permissions/audit are verified, SRS traceability and checkpoints updated, and required owner approval is recorded. A phase with failed tests or pending dependent decisions is BLOCKED or READY_FOR_UAT, not DONE. Report test command, pass/fail counts, manual steps, known limitations, changed files and next task. Never fabricate test results or claim security certification. Production readiness requires independent review and client sign-off, not just AI-generated code.

## 7. First-session instruction
Start P00 only. Inspect repository and initialize tracking files. Present architecture proposal, decision questions and implementation plan to the owner. Do not start application coding until architecture gate approval. At subsequent sessions resume from PROGRESS.md and verified repository state.

## 8. Serverless safeguards
Use separate Supabase projects for staging and production; preview builds never access production. Enforce MFA assurance and permissions in RPC/RLS, revoke direct financial writes, restrict function execution and search_path, use explicit locking and idempotency. Only publishable key and URL in browser; service secrets server-side. Verify commercial Vercel plan eligibility; no paid activation without approval. See docs/ARCHITECTURE.md.

## Resume prompt
Read AGENTS.md and docs/*.md, inspect Git and actual files, verify the last checkpoint and resume the exact unfinished task. Stop at the next approval gate.
