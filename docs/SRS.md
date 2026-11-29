Employee Management System

SOFTWARE REQUIREMENTS SPECIFICATION  /  VERSION 2.0 — Revised architecture

1. Purpose and scope

Deliver a secure, production-grade, browser-based EMS for managing employees, attendance, salary advances, payroll and reporting. Authorized users must access a single authoritative dataset from multiple devices and locations. The system is an operational business application, not a demonstration or localhost-only project.

1.1 Scope and priorities

All functional requirements below are mandatory unless marked proposed or pending approval. Scope includes authentication, authorization, dashboard, employee records, attendance, payroll, holiday calendar, reporting, audit and production operations. Statutory payroll deductions, automated bank transfers, biometric devices, recruitment and employee self-service are excluded from the initial scope unless separately agreed. 

1.2 Document map

2. Access control and dashboard
3. Employee records and attendance
4. Holiday calendar and payroll calculations
5. Advances, payments and payroll lifecycle
6. Reports, data integrity and audit
7. Architecture, security and operations

1.3 Design authority

The architect shall produce the technical design, data model, deployment plan and implementation estimates. Proposed rules and service targets in this document require client approval before implementation.

2. Access control and dashboard

AUTH-01  Provide unique user accounts, secure login, logout, password reset, account activation/deactivation and session revocation. No shared administrator accounts or public registration by default.

AUTH-02  Enforce role-based access control on every server-side operation, including direct URLs, APIs, exports and record-level access. Deny access by default.

AUTH-03  Administrators shall manage users and permissions. Record role changes and login successes/failures; show last successful login and active account status. Require MFA for privileged accounts (proposed baseline).

AUTH-04  Proposed roles: Owner/Admin (full business access); HR/Attendance Operator (employee, attendance management, salary, advances, payroll; Viewer/Auditor (authorized read-only reports).

DASH-01  Show active employees by category, present/absent/unmarked counts, upcoming holidays, attendance completion, estimated payroll, outstanding advances and unpaid finalized payroll, subject to permissions.

DASH-02  Provide date/period, employee category and employee filters; drill down from metrics to underlying records. Clearly distinguish estimates from finalized amounts and show last refresh time.

DASH-03  Provide actionable alerts for missing attendance, holiday overrides, unresolved advances and payroll awaiting approval. Dashboard totals shall reconcile with filtered reports.

Permission boundaries

Payroll approval, payment recording, export and audit viewing should be separately assignable privileges. Prevent users from escalating their own privileges.

3. Employee records and attendance

EMP-01  Create, view, search, edit and deactivate employee profiles. Assign a unique Employee ID to each employee, which shall serve as a permanent identifier for retrieving all associated records across the system, including personal details, attendance, salary, payroll, salary advances and payment history. Each employee profile shall include a profile photograph, full name, contact details, joining date, employment status, employee category (fixed monthly salary employee or daily wage worker), and applicable monthly salary or daily wage rate. Collect and securely maintain only necessary personal information.

EMP-02  Support exactly two initial categories: fixed monthly salary and daily wage. Store effective-dated rates and category changes; retain historical values. Prevent overlapping effective periods.

EMP-03  Preserve records for inactive or departed employees, including attendance, advances, payroll and payment history. Do not hard-delete employees with transactions.

EMP-04  Employee detail shall show profile, employment history, attendance summaries, salary history, advances and outstanding balances according to permissions.

ATT-01  Record attendance for every eligible employee by business date. Provide individual and bulk entry, with proposed statuses Present, Absent, Half-day and Unmarked; holiday is a calendar attribute, not automatic presence. Half-day should be considered as present for half day.

ATT-02  Enforce one attendance record per employee per date. Prevent entries outside employment dates; reject future attendance by default. Show missing records separately from absence.

ATT-03  Allow authorized corrections with reason, actor and timestamp. Protect finalized payroll periods; corrections require controlled reopening or adjustment.

ATT-04  Provide daily, weekly, monthly, quarterly, yearly and custom-range attendance views, including employee-wise and consolidated totals. Retain historical records and calendar context.

ATT-05  Bulk entry shall validate all records, report errors clearly and prevent accidental duplicates. Concurrent edits must detect conflicts rather than silently overwrite data.

4. Calendar and payroll calculation

CAL-01  Maintain a business calendar with Thursday as the recurring weekly holiday. Allow authorized users to add dated holidays and manage exceptions with reasons.

CAL-02  When attendance is entered on a holiday, display a warning before saving and require explicit confirmation by an authorized user. Apply the same rule to bulk entry and API requests; audit overrides.

CAL-03  Preserve calendar versions used in finalized payroll. Changes affecting closed periods must not silently alter historical salary.

PAY-01  Calculate payroll separately for monthly and daily wage categories using attendance, effective rates and the approved calendar. Use INR and fixed-precision decimal arithmetic; never binary floating point for money.

PAY-02  Proposed monthly formula: gross earned salary = monthly salary × payable scheduled-day equivalents ÷ scheduled working days in the full month. Exclude Thursdays and other approved holidays from denominator; approved paid holiday work, partial months and half-days require explicit rules. Block zero-denominator cases for review.

PAY-03  Proposed daily wage formula: gross earned wages = sum of payable attendance equivalents × applicable daily rate for each date. Absent and unmarked days do not earn daily wages; unmarked days must be resolved before finalization else are not considered in payable day. Holiday work payment rules require approval.

PAY-04  Net payable = gross earned amount minus approved advance recovery. No PF, ESI, tax or other deductions are included in requested calculation scope; confirm legal compliance before launch.

Illustrative calculations (proposed policy)

Monthly: INR 26,000 fixed salary, 26 scheduled days, 24 payable days → INR 24,000 earned; INR 5,000 advance → INR 19,000 net payable. Daily wage: INR 600/day × 20 payable days → INR 12,000 earned; INR 2,000 advance → INR 10,000 net payable. These examples assume no special holiday or partial-day rules.

5. Advances, payments and payroll lifecycle

ADV-01  Record multiple salary advances per employee with unique reference, disbursement date, amount, payment method, notes, actor and approval status. Only confirmed disbursements create recoverable balances.

ADV-02  Maintain an advance ledger showing original amount, recoveries, reversals and outstanding balance. Allocate each recovery to specific advances; prevent duplicate recovery.

ADV-03  Proposed rule: cap recovery at earned salary and carry forward excess advance balance; do not create negative salary. Confirm recovery priority and treatment of departing employees.

ADV-04  Corrections to posted advances or payments require authorized reversal with reason; preserve original transaction and audit history.

PAY-05  Generate draft payroll per period; validate missing attendance, rate gaps, duplicate records and outstanding advances. Preview employee-level calculation breakdown and totals.

PAY-06  Support Draft → Reviewed → Finalized → Partially Paid/Paid lifecycle. Proposed: operator prepares and authorized approver finalizes. Finalization locks attendance/rates/calendar snapshots and posts recoveries atomically.

PAY-07  Enforce unique payroll per employee and period; repeat requests must not create duplicate payroll or ledger entries. Recalculation of draft payroll must not post recovery transactions.

PAY-08  Record actual salary payments separately from payroll calculation, including date, amount, method, reference and recorder. Support partial payments, outstanding payable balance and receipts/payslips. Prevent overpayment unless handled through an approved correction.

PAY-09  Finalized payroll shall not be directly edited or deleted. Authorized reversal/reopening or subsequent-period adjustment must preserve prior versions and reconcile related advances and payments.

PAY-10  Provide employee salary history and period-wise totals of earned salary, attendance deductions (monthly), advances recovered, net payable, paid and outstanding amounts.

Proposed default: both categories settle monthly, with daily wage accrual tracked daily.

6. Reporting, integrity and audit

REP-01  Generate individual and consolidated attendance reports by day, week, month, quarter, year and custom dates; include status counts and holiday overrides.

REP-02  Generate payroll register, individual payslip, salary payment history, unpaid salary report and advance ledger/balance report. Separate employee categories and distinguish earned, recovered, payable and paid amounts.

REP-03  Filter by employee code/name, category, employment status, department (if used), date range, attendance status and payroll/payment status as applicable. Support sorting, pagination and totals for the entire filtered dataset.

REP-04  Proposed exports: PDF for printable reports/payslips and XLSX/CSV for analysis. Apply permissions and selected filters to exports; include period, generation timestamp and totals. Protect CSV exports against formula injection.

DATA-01  Use a central relational database with foreign keys, unique constraints, validation and atomic transactions. Attendance, calendar, payroll, advances and reports must share authoritative records and calculation rules.

DATA-02  Preserve historical rate/category/calendar snapshots and payroll revisions. Use consistent business timezone (proposed Asia/Kolkata) and UTC event timestamps.

AUD-01  Record actor ID and display name, timestamp, action, entity ID, before/after values where appropriate, and reason for sensitive changes. Include login events, permission changes, payroll actions, holiday overrides and exports.

AUD-02  Show created/last modified by and timestamps on relevant records; show user last successful login. Restrict audit access and prevent ordinary users from editing/deleting audit records. Never log passwords, tokens or unnecessary sensitive values.

Core data entities

User, Role, Permission, Employee, Employment/Rate History, Calendar Holiday, Attendance, Advance, Advance Recovery, Payroll Period, Payroll Item/Revision, Salary Payment, Audit Event. Architect shall define keys, constraints, indexes, lifecycle and relationships in an ER diagram.

7. Production architecture and operations

Selected platforms: GitHub private repository, Vercel frontend hosting and Supabase backend (PostgreSQL, Auth, private Storage, RPC and Edge Functions). Proposed frontend: React, TypeScript, Vite and Tailwind CSS. Separate local, staging and production environments; one authoritative production database with deny-by-default RLS and no exposed privileged credentials. Commercial hosting eligibility and backup arrangements must be verified before release.

NFR-01  Secure public domain with HTTPS, responsive desktop/mobile UI and current major browsers. No dependency on a particular office computer. Require internet connectivity; offline mode is out of scope.

NFR-02  Use strong password hashing, secure cookies, CSRF protection, parameterized database access, input validation, rate limiting, session expiry, least-privilege service accounts and managed secrets. Encrypt sensitive data at rest and in transit.

NFR-03  Implement automated encrypted backups, off-host retention, restore testing and documented disaster recovery. Proposed targets: daily backup minimum, RPO 24 hours, RTO 8 hours; confirm with client.

NFR-04  Proposed availability target 99.5% monthly excluding agreed maintenance. Monitor uptime, application errors, database health, backup success and suspicious access; define incident owner and escalation process.

NFR-05  Expected usage: approximately five authorized users and 1–5 access sessions daily. Employee headcount remains unconfirmed. Retain the proposed 500-employee test dataset and routine screen p95 target of 2 seconds pending client approval; test five concurrent users and financial concurrency. Larger exports may run asynchronously.

NFR-06  Use version control, automated tests, CI/CD, reviewed migrations, rollback plan, dependency/security scanning and production configuration without debug mode.

NFR-07  Define data retention, access review, privacy notices and secure disposal in accordance with applicable law and client policy. Restrict production access and use sanitized data in nonproduction.

NFR-08  Provide accessible labels, keyboard navigation, readable validation errors and confirmations for destructive or financial operations.

8. Acceptance and client sign-off

Minimum acceptance tests

AT-01  Unauthorized user cannot access salary data through UI, API or export; deactivated account loses access.

AT-02  Two devices see the same saved attendance; concurrent conflicting updates are rejected or resolved explicitly. Duplicate attendance is blocked.

AT-03  Thursday attendance triggers warning; cancel saves nothing, authorized confirmation saves and audits the override.

AT-04  Monthly and daily wage calculations match approved examples, including joining/leaving, rate changes, missing attendance and holiday cases.

AT-05  Multiple advances recover exactly once; excess balance follows approved policy; repeated finalization does not duplicate transactions.

AT-06  Finalized payroll is protected; partial payments and reversals reconcile with ledger and reports; historical rates remain unchanged.

AT-07  Dashboard and filtered exports reconcile with source records; audit shows actor, changes and login history.

AT-08  Production HTTPS, permission tests, backup restore, load tests and client UAT pass before launch.

Decisions required before implementation

Confirm monthly salary divisor and paid holiday policy; half-days/leave/overtime; holiday work pay; daily wage settlement frequency; advance approval and carry-forward; payroll cutoff, rounding and correction rules; user roles and approval separation; headcount, branches, retention, hosting budget and service targets. Confirm applicable labour/payroll/privacy obligations with a qualified local professional.

Architect deliverables and approval

Deliver architecture and ER diagrams, permission matrix, UI flows, API specification, calculation test cases, migration/import plan, deployment and recovery runbooks, source code, test evidence, administrator guide and handover. Client must approve business rules and UAT before production release.

Client approval: __________________   Date: __________
Architect approval: ________________   Date: __________