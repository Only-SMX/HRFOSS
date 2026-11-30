# Architecture and delivery plan

## Objective and current state

Build a Persian-first HR platform for freelancers, employees, managers and HR. The repository currently contains a local-only interactive prototype. It is deliberately not connected to a production backend and is not a security boundary. The prototype validates layout and task interaction only; sample numbers are illustrative. No claims of production readiness are made.

## Target architecture

- Next.js App Router, React and TypeScript for the web app; server components by default, client components for interaction. Server actions or route handlers own all business operations.
- PostgreSQL with Drizzle migrations and transaction-aware repositories. Supabase Auth supplies identity; a separate application profile is linked to the identity. Supabase Storage uses private buckets and short-lived authorized downloads. Never expose service credentials.
- Zod validates untrusted input on the server. Permissions are checked there on every read and mutation and enforced again with PostgreSQL row-level security (RLS). Use organization-scoped keys and queries everywhere.
- Translation dictionaries for Persian and English; document direction per locale, use logical properties, test mixed-direction text. Persian uses Vazirmatn, `Intl` number formatting and Jalali presentation. Store Gregorian dates, UTC timestamps and currency amounts as integers in an explicitly identified unit. Define Toman/Rial conversion explicitly; never infer units.
- The present prototype uses CSS and local state to explore the interface. Tailwind, shadcn/ui, Supabase, Drizzle, Zod, forms, English translation, Jalali input and exports are **not implemented** and should be introduced only with the relevant production feature.

## Planned entity relationship model

All tenant-owned records include `organization_id`, UUID primary keys, created/updated timestamps and foreign keys. Composite foreign keys must enforce that referenced records belong to the same organization. Add indexes for tenant, membership, status and common date queries.

```text
identity (Supabase Auth) 1─1 profile
organization 1─N membership N─1 profile
membership N─M role N─M permission
organization 1─N department 1─N team 1─N team_member N─1 membership
organization 1─N project 1─N project_member N─1 membership
project 1─N task 1─N task_comment / task_attachment
membership 1─N time_entry N─1 project
membership 1─N timesheet 1─N time_entry
membership 1─N contract 1─N contract_attachment
membership 1─N compensation_profile / payment_request / payment / invoice
membership 1─N performance_review / notification
organization 1─N workflow_definition 1─N workflow_step
workflow_instance 1─N approval_decision
organization 1─N audit_event / settings
```

A task can reference a parent task; project membership and task assignment are explicit. Timesheets reference their submitting member and approval instance. A payment has its own immutable ledger/transaction events; approvals alone never initiate external transfers. Use object keys scoped by tenant and authorize downloads against owning records. Soft deletion must not destroy financial or audit history. Define retention before production.

## Initial permission matrix (proposed, not implemented)

| Resource/action | Freelancer / employee | Manager | HR | Admin |
|---|---|---|---|---|
| Own profile | read/edit allowed fields | same | same | same |
| Team and people | authorized project peers only | assigned team | organization | organization |
| Projects / tasks | assigned projects; update assigned tasks | manage assigned team/projects | organization as granted | organization |
| Timesheets | submit/read own | review assigned team | review organization as granted | organization |
| Contracts and payments | read own | limited, explicitly granted | manage as granted | manage as granted |
| Users / roles / settings | none | none | limited delegated administration | organization administration |

Permissions are explicit grants, scoped to an organization and resource; no client-supplied role or organization is trusted. Avoid automatically giving managers financial access. Prevent users approving their own sensitive requests. Super-admin/platform access needs separate, audited controls. Configurable policies must never allow a tenant to escape its isolation boundary.

## Security risks and controls

1. **Cross-tenant access / IDOR:** check authenticated membership, tenant and resource scope in every operation; implement RLS and integration tests using different tenants and roles. Use composite foreign keys.
2. **Privilege escalation:** server-side role assignment only, least privilege, audit all permission changes and protect platform-level administration.
3. **Sensitive records/files:** private storage, authorized access, short-lived URLs, encryption and retention policy. Never place employee or financial information in localStorage, logs or client bundles.
4. **Financial integrity:** integer amounts and explicit currency units, transactions, idempotency keys, immutable audit events, separation of duties and approval checks on the server. Integrations require independent reconciliation.
5. **Authentication and abuse:** trusted sessions, CSRF protection where applicable, rate limits, validated inputs, safe file type/size handling, security headers, secret management and incident response.
6. **Workflow races:** state transitions must be transactional, authorized and concurrency-safe. Audit actor, previous and next states, reason and UTC time.
7. **Localization:** test Arabic/Persian character normalization in search, bidirectional text, Jalali leap dates, time zones, and Persian PDF fonts and exports.

## Roadmap and acceptance gates

1. **Discovery / architecture (current):** document entities, permissions, risks, assumptions and unanswered questions. Interactive sample is for product feedback only.
2. **Foundation:** initialize production database/migrations, Auth and private storage, tenant membership, translations, design system, deployment configuration and automated isolation tests. No real data until security reviewed.
3. **Identity and dashboards:** registration/recovery, organization membership, permission checks, audit trail and role-specific dashboards using real scoped queries.
4. **People, projects, tasks:** validated CRUD, assignment and approval, project membership, documents and tests for access boundaries.
5. **Time and approvals:** entries, timesheets, configurable approval steps and transactional state transitions.
6. **Contracts and finance:** protected contracts, explicit currency handling, payment requests and approval ledger; real transfers only after integration and financial/security review.
7. **Reports and operations:** localized exports, notifications, performance, observability, backups, recovery tests, threat review and deployment readiness.

Each phase requires type checking, linting, automated unit/integration tests for its critical behavior, migration review and updated documentation. The prototype is not a substitute for these gates.

## Assumptions and open business decisions

- One organization initially, with tenant-aware design for future multi-company use; no billing/subscription model assumed.
- Confirm whether public self-registration is permitted, how organizations are created and whether users can join multiple organizations.
- Define exact manager scopes, configurable roles, approval steps, delegation, separation of duties and audit retention.
- Clarify worker classification, working-hour rules, overtime, holidays, payroll/tax and local legal requirements.
- Decide base currency/unit, exchange or conversion policy, banking integration, payment reconciliation and who may approve/execute payments.
- Determine storage region, privacy/consent, document retention, required integrations, hosting, backup and recovery requirements.
- Define English/Persian language selection, number format preferences, date/time zone, calendar picker, PDF and spreadsheet export requirements.
