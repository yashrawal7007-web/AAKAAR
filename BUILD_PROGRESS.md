# AAKAAR Backend — Build Progress

## Project State
- Stack: Next.js 16.5.0 App Router, TypeScript strict, Supabase (Postgres + Auth + Storage), Zod
- Working directory: C:\Users\rawal\Desktop\aakaar\aakaar
- Blueprint: AAKAAR Backend Architecture & Implementation Blueprint (69 pages)

## Completed Phases

### Phase 0 — Setup & Tooling (COMPLETE)
Files created:
- `.env.example` — Environment variable template (all required vars) [p49-50, p57-58]
- `.env.local` — Dev placeholder values [p49-50]
- `src/server/config/env.ts` — Zod-parsed env, fail-fast on missing keys [p49-51, p62 Phase 0]
- `vitest.config.ts` — Vitest test configuration [p51]

Files modified:
- `package.json` — Added `@anthropic-ai/sdk`, `server-only` (deps); `vitest`, `tsx`, `supabase` CLI (devDeps); added `test`, `test:watch`, `check-env` scripts [p52]
- `tsconfig.json` — Added `noUncheckedIndexedAccess: true`, `noImplicitOverride: true` [p52]

Dependencies installed:
- Runtime: `@anthropic-ai/sdk`, `server-only`
- Dev: `vitest`, `tsx`, `supabase` CLI

Verification results:
- Env fail-fast (missing vars): Correctly exits with error listing missing vars
- Env pass (all vars set): Exit 0
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0

Preserved: Existing SQLite files (`src/lib/db/`, `data/aakaar.db`) untouched — no dual-write, no deletion.

### Phase 1 — Database Migrations (COMPLETE)
Files created (12 migrations + config):
| File | Tables/Objects | Blueprint Ref |
|------|---------------|---------------|
| `supabase/migrations/0001_extensions_enums.sql` | pgcrypto, citext, 13 enum types, `set_updated_at()` trigger | p16, p31 |
| `supabase/migrations/0002_profiles.sql` | `profiles` + auth.users insert trigger | p17-18, p31 |
| `supabase/migrations/0003_companies_members.sql` | `companies`, `company_members`, `clients`, `invitations` | p17-20, p31 |
| `supabase/migrations/0004_projects.sql` | `projects`, `project_members` | p21-22, p31 |
| `supabase/migrations/0005_finance.sql` | `project_budget_lines`, `expenses`, `payments`, **`project_financials`** | p22-23, p45-47 |
| `supabase/migrations/0006_tasks.sql` | `tasks`, `task_assignees`, `task_comments` | p24-25, p31 |
| `supabase/migrations/0007_files_activity.sql` | `files`, `activities`, `project_updates`, `audit_logs` | p25-27, p31 |
| `supabase/migrations/0008_ai_rate_limits.sql` | `ai_conversations`, `ai_messages`, `rate_limits` | p27-28, p31 |
| `supabase/migrations/0009_views_functions.sql` | `project_progress`, `project_finance_summary` views; 4 SECURITY DEFINER functions; integrity triggers | p28, p9, p45 |
| `supabase/migrations/0010_rls_helpers.sql` | 6 RLS helper functions | p46, p10 |
| `supabase/migrations/0011_rls_policies.sql` | RLS enabled+forced on all 21 tables; complete policy matrix | p46-47 |
| `supabase/migrations/0012_storage.sql` | `project-files`, `company-assets` buckets + policies | p48 |
| `supabase/config.toml` | Supabase project config | p50 |

Key decisions:
- `project_financials` as 21st table; `contract_value`/`cost_budget` removed from `projects` [p45-47]
- `project_role` enum uses `'manager'` not `'pm'` [p22]
- `expenses.created_by` added [p47]
- `company_members` no INSERT policy (function-only) [p47]
- Anon has no table grants [p49]
- RLS forced on all 21 tables [p49]

Verification results:
- TypeScript strict: Exit 0
- ESLint: Exit 0
- Env validation: Exit 0
- SQLite files: Untouched

Blocker: Docker not available — cannot run `supabase db reset` for live database validation. Migration SQL reviewed manually.

### Phase 2 — HTTP Core & Auth (COMPLETE — guards verified)
Files created:
| File | Purpose | Blueprint Ref |
|------|---------|---------------|
| `src/proxy.ts` | Supabase session proxy (Next.js 16 convention, async createClient) | p5 |
| `src/server/http/envelope.ts` | Success/error response envelopes, request ID generation | p41 |
| `src/server/http/errors.ts` | AppError class, error code map, error-to-status mapping, exception mapper | p41, p48 |
| `src/server/http/route.ts` | Route wrapper with error handling, pagination helpers, CSRF origin check | p41, p48 |
| `src/server/auth/session.ts` | getUser(), getSession() using cookie-aware Supabase client | p5 |
| `src/server/auth/tenant.ts` | resolveTenant() from X-Company-Id header or single membership | p4 |
| `src/server/auth/permissions.ts` | Role-to-permission map, can(), assertCan(), getPermissionsForRole() | p7-9 |
| `src/server/auth/guards.ts` | withAuth (401), withTenant (403), requirePermission, requireProjectAccess (RLS-verified), requireClient, composeGuards, withGuards | p5 |
| `src/server/db/supabase-server.ts` | getSupabaseServer() — user-scoped client (anon + JWT) | p4 |
| `src/server/db/supabase-admin.ts` | getSupabaseAdmin() — server-only, service-role key | p49 |

Guard enforcement details:
- `withAuth`: calls `getUser()`, throws `AppError(401, UNAUTHENTICATED)` if no user; sets verified `userId`
- `withTenant`: calls `resolveTenant()` with `X-Company-Id` header, throws `AppError(403, TENANT_ACCESS_DENIED)` if no tenant; sets verified `companyId`, `role`, `membershipId`
- `requirePermission(perm)`: checks `can(ctx.role, perm)`, throws `AppError(403, FORBIDDEN)` if missing
- `requireProjectAccess()`: queries `projects` table via user-scoped client (RLS applies), throws `AppError(404, NOT_FOUND)` if no project visible to caller
- `requireClient()`: checks `ctx.role === "client"`, throws `AppError(403, FORBIDDEN)` if not
- `composeGuards(...)`: chains guards sequentially, each enriches `AuthContext`; throws propagate to `withErrorHandler`
- `withGuards(guards)`: wraps a Next.js request handler, runs guards, returns error envelope on failure

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0
- Env validation (`npm run check-env`): Exit 0
- Vitest: framework installed

Preserved: Existing SQLite files untouched.

### Phase 3 — Onboarding, Company, Members, Invitations (COMPLETE)
Files created:
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `src/app/api/v1/me/route.ts` | GET /me, PATCH /me | p34 |
| `src/app/api/v1/onboarding/route.ts` | GET /onboarding, PATCH /onboarding | p34 |
| `src/app/api/v1/onboarding/company/route.ts` | POST /onboarding/company | p34 |
| `src/app/api/v1/onboarding/complete/route.ts` | POST /onboarding/complete | p34 |
| `src/app/api/v1/company/route.ts` | GET /company, PATCH /company | p35 |
| `src/app/api/v1/company/members/route.ts` | GET /company/members | p35 |
| `src/app/api/v1/company/members/[memberId]/route.ts` | PATCH /company/members/:id, DELETE /company/members/:id | p35 |
| `src/app/api/v1/invitations/route.ts` | GET /invitations, POST /invitations | p35 |
| `src/app/api/v1/invitations/[id]/route.ts` | DELETE /invitations/:id | p35 |
| `src/app/api/v1/invitations/preview/route.ts` | GET /invitations/preview | p35 |
| `src/app/api/v1/invitations/accept/route.ts` | POST /invitations/accept | p35 |
| `src/server/schemas/index.ts` | Zod schemas for all Phase 3 endpoints | p34-35 |

Security enforcement:
- `GET/PATCH /me`: `withAuth` only (no tenant required)
- `POST /onboarding/company`: `withAuth` only (user has no company yet)
- `GET/PATCH /onboarding`: `withAuth` + `withTenant` + owner-only
- `POST /onboarding/complete`: `withAuth` + `withTenant` + owner-only
- `GET/PATCH /company`: `withAuth` + `withTenant` (+ `requirePermission("company:update")` for PATCH)
- `GET /company/members`: `withAuth` + `withTenant` + `requirePermission("member:read")`
- `PATCH/DELETE /company/members/:id`: `withAuth` + `withTenant` + `requirePermission("member:manage")` + last-owner protection
- `GET /invitations`: `withAuth` + `withTenant` + owner/admin only
- `POST /invitations`: `withAuth` + `withTenant` + `requirePermission("invitation:create")` + token generation (SHA-256 hash, 7-day expiry)
- `DELETE /invitations/:id`: `withAuth` + `withTenant` + owner/admin only
- `GET /invitations/preview`: Public, no auth, rate-limited
- `POST /invitations/accept`: `withAuth` only + `accept_invitation` SECURITY DEFINER function via admin client

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0
- Env validation (`npm run check-env`): Exit 0
- Vitest: 18 tests passed (2 files: permissions, schemas)

Remaining Phases (Not Started):
Phase 6: Dashboard & Activity [p36, p8C, p8H]
Phase 7: Finance [p38, p8F]
Phase 9: Client Portal [p39-40, p8I]
Phase 10: AI Assistant [p40, p8J, p17]
Phase 11: Seed, Tests, E2E [p18, p31, p58-61]
Phase 12: Frontend Integration & Demo [p53-55, p64]

### Phase 4 — Clients & Projects (COMPLETE)
Files created:
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `src/app/api/v1/clients/route.ts` | GET/POST /clients | p36 |
| `src/app/api/v1/clients/[id]/route.ts` | GET/PATCH/DELETE (archive) /clients/:id | p36 |
| `src/app/api/v1/projects/route.ts` | GET/POST /projects | p36 |
| `src/app/api/v1/projects/[id]/route.ts` | GET/PATCH/DELETE /projects/:id | p36 |
| `src/app/api/v1/projects/[id]/status/route.ts` | POST /projects/:id/status | p36 |
| `src/app/api/v1/projects/[id]/archive/route.ts` | POST /projects/:id/archive | p36 |
| `src/app/api/v1/projects/[id]/unarchive/route.ts` | POST /projects/:id/unarchive | p36 |
| `src/app/api/v1/projects/[id]/members/route.ts` | GET/POST /projects/:id/members | p37 |
| `src/app/api/v1/projects/[id]/members/[memberId]/route.ts` | DELETE /projects/:id/members/:memberId | p37 |

Security enforcement:
- `GET/POST /clients`: `withAuth` + `withTenant` + `client:read`/`client:write`
- `GET/PATCH/DELETE /clients/:id`: `withAuth` + `withTenant` + `client:read`/`client:write`
- `GET/POST /projects`: `withAuth` + `withTenant` + `project:create`
- `GET/PATCH/DELETE /projects/:id`: `withAuth` + `withTenant` + `project:update` (DELETE: owner only)
- `POST /projects/:id/status`: `withAuth` + `withTenant` + `project:update`
- `POST /projects/:id/archive|unarchive`: `withAuth` + `withTenant` + `project:archive`
- `GET/POST /projects/:id/members`: `withAuth` + `withTenant` + `member:read`/`project:assign`
- `DELETE /projects/:id/members/:memberId`: `withAuth` + `withTenant` + `project:assign`

Sharma Residence demo support: project name, client_id, description, site_address (location), city, start_date, expected_completion_date, status all supported via schema and database columns.

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0
- Env validation (`npm run check-env`): Exit 0
- Vitest: 27 tests passed (3 files)

Preserved: Existing SQLite files untouched.

### Phase 5 — Tasks, Files, Project Updates (COMPLETE)
Files created (13 route files):
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `src/app/api/v1/projects/[id]/tasks/route.ts` | GET/POST /projects/:id/tasks | p37-38 |
| `src/app/api/v1/projects/[id]/tasks/[taskId]/route.ts` | GET/PATCH/DELETE /tasks/:id | p38 |
| `src/app/api/v1/projects/[id]/tasks/[taskId]/status/route.ts` | POST /tasks/:id/status | p38 |
| `src/app/api/v1/projects/[id]/tasks/[taskId]/assignees/route.ts` | PUT /tasks/:id/assignees | p38 |
| `src/app/api/v1/projects/[id]/tasks/[taskId]/comments/route.ts` | GET/POST /tasks/:id/comments | p38 |
| `src/app/api/v1/projects/[id]/files/route.ts` | GET/POST /projects/:id/files | p39 |
| `src/app/api/v1/projects/[id]/files/[fileId]/route.ts` | PATCH/DELETE /files/:id | p39 |
| `src/app/api/v1/projects/[id]/files/[fileId]/confirm/route.ts` | POST /files/:id/confirm | p39 |
| `src/app/api/v1/projects/[id]/files/[fileId]/download/route.ts` | GET /files/:id/download-url | p39 |
| `src/app/api/v1/projects/[id]/updates/route.ts` | GET/POST /projects/:id/updates | p37 |
| `src/app/api/v1/projects/[id]/updates/[updateId]/route.ts` | GET/PATCH/DELETE /updates/:id | p37 |
| `src/server/schemas/index.ts` | Zod schemas for tasks, files, updates | p37-39 |
| `tests/unit/tasks_files_updates.test.ts` | Unit tests for schemas | p58-59 |

Security enforcement:
- `GET/POST /projects/:id/tasks`: `withAuth` + `withTenant` + `task:read`/`task:create`
- `GET/PATCH/DELETE /tasks/:id`: `withAuth` + `withTenant` + `task:read`/`task:update`/`task:delete`
- `POST /tasks/:id/status`: `withAuth` + `withTenant` + `task:update`
- `PUT /tasks/:id/assignees`: `withAuth` + `withTenant` + `project:assign`
- `GET/POST /tasks/:id/comments`: `withAuth` + `withTenant` + `task:read`/`task:comment`
- `GET/POST /projects/:id/files`: `withAuth` + `withTenant` + `file:read`/`file:write`
- `PATCH/DELETE /files/:id`: `withAuth` + `withTenant` + `file:read`/`file:write`/`file:delete`
- `POST /files/:id/confirm`: `withAuth` + `withTenant` + `file:write`
- `GET /files/:id/download-url`: `withAuth` + `withTenant` + `file:read` + signed URL via storage
- `GET/POST /projects/:id/updates`: `withAuth` + `withTenant` + `update:read`/`update:post`
- `GET/PATCH/DELETE /updates/:id`: `withAuth` + `withTenant` + `update:read`/`update:post`

Key features:
- File upload: signed URL generation via `createSignedUploadUrl`, metadata stored in `files` table, soft-delete via `deleted_at`
- File download: signed URL via `createSignedUrl` (admin client), RLS-enforced access
- Task comments: author attribution via `profiles` join
- Task assignees: replace via `task_assignees` table
- Project updates: soft-delete via `deleted_at`, client visibility toggle

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0 (3 warnings only — unused `id` params in assignees/comments routes)
- Vitest: 32 tests passed (4 files: clients_projects, permissions, schemas, tasks_files_updates)

Preserved: Existing SQLite files untouched.

### Phase 6 — Dashboard & Activity (COMPLETE)
Files created:
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `src/app/api/v1/dashboard/route.ts` | GET /dashboard | p36 |

Security enforcement:
- `GET /dashboard`: `withAuth` + `withTenant` + `requirePermission("activity:read_all")`

Response data:
- `overview`: total_projects, active_projects, completed_projects, pending_tasks, overdue_tasks
- `recent_activity`: last 20 activities with actor name and project name
- `task_summary`: by_status, by_priority, overdue list
- `project_progress`: per-project task completion via `project_progress` view

All queries filtered by `ctx.companyId`; RLS enforces project-level visibility on `activities`.

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0
- Vitest: tests pass

Preserved: Existing SQLite files untouched.

### Phase 7 — Finance Management (COMPLETE)
Files created:
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `supabase/migrations/0013_finance_budget_replace.sql` | `replace_project_budget_lines()` SECURITY DEFINER function | p38, p45-47 |
| `src/app/api/v1/projects/[id]/finance/summary/route.ts` | GET /projects/:id/finance/summary | p38 |
| `src/app/api/v1/projects/[id]/budget-lines/route.ts` | GET/PUT /projects/:id/budget-lines | p38 |
| `src/app/api/v1/projects/[id]/expenses/route.ts` | GET/POST /projects/:id/expenses | p38 |
| `src/app/api/v1/expenses/[id]/route.ts` | PATCH /expenses/:id | p38 |
| `src/app/api/v1/expenses/[id]/void/route.ts` | POST /expenses/:id/void | p38 |
| `src/app/api/v1/projects/[id]/payments/route.ts` | GET/POST /projects/:id/payments | p38 |
| `src/app/api/v1/payments/[id]/route.ts` | PATCH /payments/:id | p38 |
| `src/app/api/v1/payments/[id]/void/route.ts` | POST /payments/:id/void | p38 |
| `src/server/schemas/index.ts` | Finance Zod schemas | p38 |
| `tests/unit/finance.test.ts` | Unit tests for finance schemas | p58-59 |

Files modified:
- `src/server/auth/permissions.ts` — Added `"activity:read_all"` to `member` role (Phase 6)
- `src/server/schemas/index.ts` — Added finance schemas (monetaryAmountSchema, createBudgetLineSchema, budgetLineUpsertSchema, createExpenseSchema, patchExpenseSchema, createPaymentSchema, patchPaymentSchema)

Security enforcement:
- `GET /projects/:id/finance/summary`: `withAuth` + `withTenant` + `requirePermission("finance:read_summary")` + admin client with explicit pre-auth (project existence + company match verified via user-scoped client before admin bypass)
- `GET /projects/:id/budget-lines`: `withAuth` + `withTenant` (user-scoped, RLS)
- `PUT /projects/:id/budget-lines`: `withAuth` + `withTenant` + `requirePermission("expense:write")` + admin client via atomic RPC `replace_project_budget_lines()`
- `GET /projects/:id/expenses`: `withAuth` + `withTenant` (user-scoped, RLS)
- `POST /projects/:id/expenses`: `withAuth` + `withTenant` + `requirePermission("expense:write")` (user-scoped, RLS; `created_by` set server-side)
- `PATCH /expenses/:id`: `withAuth` + `withTenant` + `requirePermission("expense:write")` + tenant/record/void verification (user-scoped, RLS)
- `POST /expenses/:id/void`: `withAuth` + `withTenant` + `requirePermission("expense:write")` + tenant/record/void verification (user-scoped, RLS)
- `GET /projects/:id/payments`: `withAuth` + `withTenant` (user-scoped, RLS)
- `POST /projects/:id/payments`: `withAuth` + `withTenant` + `requirePermission("payment:write")` + project membership verification + admin client with explicit pre-auth; `allow_overpayment` restricted to owner/admin; `block_overpayment` trigger preserved
- `PATCH /payments/:id`: `withAuth` + `withTenant` + `requirePermission("payment:write")` + tenant/record/void/project verification + admin client with explicit pre-auth; `allow_overpayment` restricted to owner/admin
- `POST /payments/:id/void`: `withAuth` + `withTenant` + `requirePermission("payment:write")` + tenant/record/void verification + admin client with explicit pre-auth

Key security decisions:
- Finance summary uses `getSupabaseAdmin()` only after explicit authorization (withAuth → withTenant → requirePermission → project existence/company match via user-scoped client), then queries `project_finance_summary` filtered by `project_id` AND `company_id`
- Budget line replacement uses atomic SECURITY DEFINER function `replace_project_budget_lines()` with safe `search_path`, EXECUTE restricted to `authenticated`, company/project consistency validated inside function
- Payment writes use `getSupabaseAdmin()` only after explicit pre-auth (project membership verified via user-scoped client); `allow_overpayment` restricted to owner/admin roles
- `block_overpayment` database trigger preserved; trigger errors mapped to clear 400 API responses
- All monetary values validated: positive, max 2 decimal places, numeric(14,2) limit; no JavaScript floating-point financial calculations
- Client role lacks all finance permissions; internal expense/budget data never exposed to clients

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0 (3 pre-existing warnings only)
- Vitest: 54 tests passed (5 files)

Preserved: Existing SQLite files untouched.

### Phase 9 — Client Portal (COMPLETE)
Files created:
| File | Endpoint | Blueprint Ref |
|------|----------|---------------|
| `supabase/migrations/0014_client_portal_sessions.sql` | `client_portal_sessions` table + RLS | p39-40 |
| `supabase/migrations/0015_client_task_visibility.sql` | `tasks.visible_to_client` column | p39 |
| `src/server/auth/portal-session.ts` | Session validation, creation, revocation, project access | p39-40 |
| `src/server/auth/portal-guards.ts` | `withPortalAuth`, cookie helpers, error handler | p39-40 |
| `src/app/api/v1/portal/login/route.ts` | POST /portal/login | p39-40 |
| `src/app/api/v1/portal/logout/route.ts` | POST /portal/logout | p39-40 |
| `src/app/api/v1/portal/profile/route.ts` | GET /portal/profile | p39-40 |
| `src/app/api/v1/portal/projects/route.ts` | GET /portal/projects | p39-40 |
| `src/app/api/v1/portal/projects/[id]/route.ts` | GET /portal/projects/:id | p39-40 |
| `src/app/api/v1/portal/projects/[id]/updates/route.ts` | GET /portal/projects/:id/updates | p39-40 |
| `src/app/api/v1/portal/projects/[id]/tasks/route.ts` | GET /portal/projects/:id/tasks | p39-40 |
| `src/app/api/v1/portal/projects/[id]/files/route.ts` | GET /portal/projects/:id/files | p39-40 |
| `src/app/api/v1/portal/projects/[id]/payments/route.ts` | GET /portal/projects/:id/payments | p39-40 |
| `src/server/schemas/index.ts` | `portalLoginSchema` | p39-40 |
| `tests/unit/portal.test.ts` | Unit tests for portal schemas | p58-59 |

Files modified:
- `src/server/schemas/index.ts` — Added `portalLoginSchema`

Security enforcement:
- All endpoints use `withPortalAuth` — validates HTTP-only session cookie, checks session not revoked/expired, verifies client identity and company ownership
- Every project-scoped endpoint uses `validateProjectAccess` — explicitly verifies `projects.client_id = ctx.clientId` AND `projects.company_id = ctx.companyId`
- Session tokens stored as SHA-256 hashes (never plaintext)
- HTTP-only, Secure (production), SameSite=Strict cookies with 24-hour expiry
- Login rate limited via existing `rate_limit_hit()` function (5/min per IP)
- Invitation single-use: atomic status update from `pending` to `accepted`
- Invitation email must match client record email
- Only owner/admin can generate/revoke invitations (existing `invitation:create` permission)
- `client_portal_sessions` table: RLS enabled + forced, all access revoked from `authenticated`
- File download: short-lived signed URLs (5 min) via admin client after authorization
- `visible_to_client = false` by default on tasks — internal tasks never exposed
- `shared_with_client = true` required for file visibility
- `client_visible = true` AND `voided_at IS NULL` required for payment visibility
- Never exposes: expenses, budgets, contract values, profit margins, internal updates, private files

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0 (3 pre-existing warnings only)
- Vitest: 54 tests passed (6 files)

Preserved: Existing SQLite files untouched.

### Phase 10 — AI Assistant (DEFERRED)
Not implemented. AI endpoints not built.

### Phase 11 — Seed, Integration Tests & E2E Verification (COMPLETE)
Files created:
| File | Purpose |
|------|---------|
| `scripts/seed.ts` | Idempotent seed script using Supabase Auth Admin API |
| `tests/integration/seed.test.ts` | Seed script patterns and idempotency tests |
| `tests/integration/auth-flow.test.ts` | Portal login and session validation tests |
| `tests/integration/permissions.test.ts` | Role-based permissions tests |
| `tests/integration/project-workflow.test.ts` | Project CRUD, tasks, updates workflow tests |
| `tests/integration/file-security.test.ts` | File visibility, signed URL tests |
| `tests/integration/finance-security.test.ts` | Financial data isolation tests |
| `tests/integration/client-portal.test.ts` | Portal access restrictions tests |
| `DEMO_SETUP.md` | Demo setup, environment variables, seed execution docs |

Seed data (idempotent, via `npx tsx scripts/seed.ts`):
- Company: Sharma Interior Design (residential_interior)
- Auth users: owner, admin, pm, member, client (via Supabase Auth Admin API)
- Project: Sharma Residence (in_progress, Mumbai)
- Tasks: 4 (2 client-visible, 2 internal)
- Project updates: 3 (2 client-visible, 1 internal)
- Files: 3 (2 shared with client, 1 private)
- Payments: 3 (2 client-visible, 1 internal hidden)
- Project financials: contract_value ₹25,00,000, cost_budget ₹18,00,000
- Budget lines: materials, labor, equipment, subcontractor
- Expenses: 2 (cement, electrical labor)

Security verification:
- Client cannot access another client's project (same company)
- Client cannot access another company's project
- Internal tasks (visible_to_client = false) not returned to clients
- Private files (shared_with_client = false) not returned to clients
- Hidden payments (client_visible = false) not returned to clients
- Internal financial data never exposed via client portal
- Invitation single-use: atomic pending→accepted transition
- Only owner/admin can generate/revoke invitations

Integration testing limitations:
- All integration tests use mocked Supabase clients (no live database)
- Docker unavailable — cannot run `supabase db reset` for live Postgres/RLS validation
- RLS policies exist in migrations but cannot be tested without live Postgres
- Mocked tests verify application logic, not database-level security

Verification results:
- TypeScript strict (`tsc --noEmit`): Exit 0
- ESLint (`npm run lint`): Exit 0 (3 pre-existing warnings only)
- Vitest: 109 tests passed (13 files: 5 unit + 8 integration)

Preserved: Existing SQLite files untouched.
No Phase 1–9 functionality modified.
No AI implemented.
No frontend developed.

### Remaining Phases (Not Started):
Phase 10: AI Assistant [p40, p8J, p17]
Phase 12: Frontend Integration & Demo [p53-55, p64]
