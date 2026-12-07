# AAKAAR Backend — Implementation Notes

## Architecture Decisions
- **Database**: Supabase PostgreSQL (not SQLite). SQLite preserved as-is for reference only.
- **Auth**: Supabase Auth with `@supabase/ssr` cookie sessions. Browser uses Supabase client for Auth only; all business data via `/api/v1`.
- **HTTP layer**: Next.js 16.5.0 `src/proxy.ts` convention (not `middleware.ts`). Thin route handlers calling service layer.
- **RLS**: Enabled and forced on all 21 tables. Anon has no table grants. SECURITY DEFINER helper functions for tenant isolation.
- **Financial data**: `project_financials` table (21st table) separates `contract_value`/`cost_budget` from `projects` — RLS cannot hide single columns.
- **Service layer**: `src/server/services/` — one file per module; all business logic. Route handlers are thin wrappers.
- **Error envelope**: `{ data, meta }` for success; `{ error: { code, message, details?, request_id } }` for errors [p41].
- **Pagination**: page (default 1), page_size (default 25, max 100), sort [p33].
- **Money**: decimal strings, never floats [p12].
- **Composite FKs**: `(company_id, parent_id)` on child tables for cross-tenant isolation [p16].
- **Soft deletes**: `deleted_at`, `archived_at`, `voided_at` — no hard deletes via API [p16].

## Supabase Admin Client (named uses)
1. Company bootstrap (`create_company_with_owner`)
2. Invitation acceptance (`accept_invitation`)
3. Audit writes (`write_audit_log`)
4. Portal download signing / finance summary / payment writes (explicit pre-auth required before use)

## Rate Limits
- GET /invitations/preview: 20/min per IP
- POST /invitations/accept: 10/min per user
- POST /ai/chat: 10/min and 50/day per user
- POST /projects/:id/files: 30/min per user
- Other writes: 120/min per user
- Other reads: 300/min per user [p48-49]

## Remaining to Implement (Phase 10 onwards)
- AI Assistant [p40, p8J, p17]
- Frontend Integration & Demo [p53-55, p64]

## Phase 11 Implementation Notes
- Seed script: `scripts/seed.ts` — idempotent data population using `getSupabaseAdmin()`
- Auth users created via Supabase Auth Admin API (`auth.admin.createUser`), never direct `auth.users` inserts
- Idempotency via `upsert` with `onConflict` constraints on all 14 tables
- Stable deterministic UUIDs derived from seed strings (same IDs across runs)
- Demo credentials from environment variables (never hardcoded)
- Seed data: Sharma Interior Design company, owner/admin/pm/member/client users, Sharma Residence project, tasks, updates, files, payments, financials, expenses
- Client visibility rules: `visible_to_client` on tasks (default false), `shared_with_client` on files, `client_visible` + `voided_at IS NULL` on payments
- Integration tests: 8 test files with mocked Supabase clients (no live database available)
- Testing limitations: Docker unavailable, no live Postgres/RLS verification, mocked tests verify application logic only
- DEMO_SETUP.md: environment variables, seed execution, demo accounts, security model, testing limitations

## Phase 9 Implementation Notes
- All 9 client portal endpoints implemented using existing tables (`clients`, `projects`, `project_updates`, `tasks`, `files`, `payments`, `invitations`)
- New migration `0014_client_portal_sessions.sql`: `client_portal_sessions` table with RLS enabled + forced, all access revoked from `authenticated`
- New migration `0015_client_task_visibility.sql`: `tasks.visible_to_client` boolean column (default false — internal tasks never exposed)
- Session management: separate access tokens (invitations) from portal sessions (`client_portal_sessions`)
- Session tokens: SHA-256 hashed, `crypto.randomBytes(32)`, 24-hour expiry, revocable via `revoked_at`
- Cookies: HttpOnly, Secure (production), SameSite=Strict
- Login rate limiting: existing `rate_limit_hit()` function (5/min per IP)
- Invitation single-use: atomic `pending` → `accepted` status transition
- Invitation email must match client record email (`clients.email = invitations.email` AND `clients.company_id = invitations.company_id`)
- Only owner/admin can generate/revoke invitations (existing `invitation:create` permission)
- Centralized authorization: `withPortalAuth` validates session cookie, `validateProjectAccess` verifies `projects.client_id = ctx.clientId` AND `projects.company_id = ctx.companyId`
- File download: short-lived signed URLs (5 min) via `getSupabaseAdmin().storage.from('project-files').createSignedUrl()` after authorization
- `shared_with_client = true` required for file visibility
- `client_visible = true` AND `voided_at IS NULL` required for payment visibility
- Never exposes: expenses, budgets, contract values, profit margins, internal updates (`visible_to_client = false`), private files (`shared_with_client = false`)

## Phase 6 Implementation Notes
- `GET /dashboard`: `withAuth` + `withTenant` + `requirePermission("activity:read_all")`
- Added `"activity:read_all"` to `member` role in permissions matrix (member was unnecessarily excluded)
- Overview statistics via separate queries (no forced multi-table aggregation): projects and tasks filtered by `company_id` + `deleted_at IS NULL`
- Recent activity: `activities` table with `profiles` and `projects` joins, RLS enforces project-level visibility via `is_project_participant()`
- Task summary: by_status, by_priority, overdue list with project names
- Project progress: existing `project_progress` view filtered by company projects

## Phase 7 Implementation Notes
- All 11 finance endpoints implemented using existing tables (`project_financials`, `project_budget_lines`, `expenses`, `payments`) and view (`project_finance_summary`)
- New migration `0013_finance_budget_replace.sql`: `replace_project_budget_lines()` SECURITY DEFINER function for atomic budget line replacement (safe `search_path`, EXECUTE restricted to `authenticated`, company/project consistency validated inside)
- Finance summary: admin client used only after explicit pre-auth (withAuth → withTenant → requirePermission → project existence/company match via user-scoped client); queries `project_finance_summary` filtered by `project_id` AND `company_id`
- Payment writes: admin client used only after explicit pre-auth (project membership verified via user-scoped client); `allow_overpayment` restricted to owner/admin; `block_overpayment` trigger preserved and errors mapped to 400 responses
- Expense writes: user-scoped client with RLS; `created_by` set server-side to `ctx.userId`; pm/manager can only update their own expenses per RLS
- PATCH/void endpoints: verify record existence, tenant ownership (`company_id`), voided status, and project association before mutation
- Monetary precision: `monetaryAmountSchema` validates positive amounts, max 2 decimal places, numeric(14,2) limit; all calculations in SQL `numeric` arithmetic; no JS floating-point
- Client security: client role lacks all finance permissions; no client portal endpoints in Phase 7

## Phase 4 Implementation Notes
- Clients soft-delete via `archived_at` (no hard delete) per schema [p36]
- Projects soft-delete via `deleted_at` (DELETE endpoint) and `archived_at` (archive endpoint) per schema [p36]
- Client RLS: owner/admin can write; pm/member can read [p46-47]
- Project RLS: owner/admin can create/update; pm can update if project manager [p46-47]
- Project member RLS: owner/admin/pm can assign; trigger rejects client-role members [p46-47]
- Sharma Residence demo fields supported: name, client_id, description, site_address, city, start_date, expected_completion_date, status [p21]

## Phase 5 Implementation Notes
- Tasks use `deleted_at` for soft-delete; task_assignees replaces assignee list on PUT; task_comments includes author profile join
- Files: upload flow generates signed URL via `createSignedUploadUrl` (anon bucket), metadata stored in `files` table; download via `createSignedUrl` (admin client) with RLS-enforced access; soft-delete via `deleted_at`
- Project updates: soft-delete via `deleted_at`, `visible_to_client` boolean toggles client portal visibility
- Guard enforcement: `withAuth` + `withTenant` + `requirePermission(...)` on all endpoints; `requireProjectAccess()` available but not yet used in task/file/update routes (RLS enforces row-level access at DB level)
- `requireProjectAccess()` and `requireClient()` guards are fully implemented in `src/server/auth/guards.ts` — no stubs remain

## Phase 3 Implementation Notes
- `withGuards()` helper wraps route handlers, runs guards sequentially, returns error envelopes on failure
- Endpoints without tenant requirement (me, onboarding/company, invitations/accept) use `withAuth` only
- `create_company_with_owner` SECURITY DEFINER function called via `getSupabaseAdmin().rpc()` for company bootstrap
- `accept_invitation` SECURITY DEFINER function called via `getSupabaseAdmin().rpc()` for invitation acceptance
- Invitation tokens: 32 random bytes, base64url, SHA-256 hash stored, 7-day expiry
- Last-owner protection: cannot remove/demote the only active owner in a company
- Role assignment: only owner can assign owner role or modify existing owner role

## Unresolved Decisions / Blockers
- Docker unavailable — cannot run `supabase db reset` for live migration validation
- Exact Claude model name for AI_MODEL not set [p67 item 14]
- Supabase plan and region open [p67 item 13]

