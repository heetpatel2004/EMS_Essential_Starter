# Architecture and engineering baseline

# Architecture proposal
Browser → Vercel React SPA → Supabase Auth/Data API/RPC/Edge Functions → PostgreSQL/private Storage. GitHub private → CI → approved Vercel deployment; separate controlled Supabase migrations. External encrypted backups for DB and files. Feature modules listed in AGENTS.md. Local synthetic data, staging separate project, production separate project. No production credentials in previews. Five users expected; no assumption about employee count. Phase 00 must deliver ERD, permission matrix, API contracts, UI flows and ADRs.


# Technology stack
Selected platforms: GitHub private, Vercel, Supabase. Proposed implementation: React, TypeScript strict, Vite, Tailwind, shadcn/ui, Lucide, React Router, TanStack Query/Table, React Hook Form, Zod, Recharts, date-fns, Sonner. Supabase Auth/TOTP, PostgreSQL NUMERIC, RPC, Edge Functions, private Storage, SQL migrations, generated TS types. Node LTS/npm, ESLint/Prettier, GitHub Actions. Vitest, React Testing Library, Playwright, pgTAP; Bruno, ZAP and Lighthouse where applicable. Pin compatible stable versions. Docker only for local Supabase if needed. No Django, Redis, Celery or separate production server.


# Proposed data model — not implemented
Entities: profiles linked to auth.users, roles, permissions, user_roles, role_permissions, employees, employment/rate history, weekly off rules, holidays/calendar versions, attendance/corrections, advances, recoveries, payroll runs, entries/revisions/snapshots, payments, audit logs, settings. Permanent employee ID; unique attendance employee/date and active payroll employee/period; nonoverlapping effective rates; foreign keys, checks, indexes, NUMERIC money. Design transaction locks, idempotency and reversal lineage. Phase 00 must produce exact ERD and dictionary.


# Security baseline
No public registration; invitations, account deactivation and revocation. Deny-by-default RLS, role checks and column/operation restrictions; no salary access for unauthorized users. Privileged TOTP MFA proposed; enforce assurance server-side. RPC checks actor, permissions and state; restrict grants, safe search_path, no direct finalized financial writes. Private photo buckets, validated uploads, short-lived authorized access. Audit actor/time/change without secrets. Test direct API bypass, RLS, privilege escalation, concurrency, session revocation and storage access. Independent security review before release.


# Deployment plan — pending validation
GitHub private, Vercel frontend, Supabase backend. Configure SPA rewrites, HTTPS, environment separation and CI gates. Apply reviewed compatible migrations and Edge Functions separately. Vercel Hobby is noncommercial; confirm eligible commercial plan before client use. Zero-cost target is not a guarantee. Verify current quotas, inactivity, billing and region. External encrypted DB and storage backups, daily proposed, restore test, monitoring and rollback. No real data or paid provisioning before explicit approval.


Phase 00: expand these outlines into reviewed design. Adapt SRS cookie/CSRF requirements to the actual SPA session model; document XSS, token storage and revocation controls. Verify current provider terms and quotas before release.
