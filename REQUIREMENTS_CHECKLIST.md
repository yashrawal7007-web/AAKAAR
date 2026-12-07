# AAKAAR Backend — Requirements Checklist

## Phase 0 — Setup & Tooling [DONE]
- [x] `.env.example` with all required vars [p49-50, p57-58]
- [x] `src/server/config/env.ts` Zod parsing, fail-fast [p49-51, p62]
- [x] Strict TS: `noUncheckedIndexedAccess`, `noImplicitOverride` [p52]
- [x] Dependencies: `@anthropic-ai/sdk`, `server-only`, `vitest`, `tsx`, `supabase` CLI [p52]
- [x] Scripts: `test`, `test:watch`, `check-env` added

## Phase 1 — Database Migrations [DONE]
- [x] 0001: extensions, enums, set_updated_at [p16, p31]
- [x] 0002: profiles + auth.users trigger [p17-18, p31]
- [x] 0003: companies, company_members, clients, invitations [p17-20, p31]
- [x] 0004: projects, project_members [p21-22, p31]
- [x] 0005: project_budget_lines, expenses, payments, project_financials [p22-23, p45-47]
- [x] 0006: tasks, task_assignees, task_comments [p24-25, p31]
- [x] 0007: files, activities, project_updates, audit_logs [p25-27, p31]
- [x] 0008: ai_conversations, ai_messages, rate_limits [p27-28, p31]
- [x] 0009: views + SECURITY DEFINER functions [p28, p9, p45]
- [x] 0010: RLS helper functions [p46, p10]
- [x] 0011: RLS policies on all 21 tables [p46-47]
- [x] 0012: storage buckets + policies [p48]

## Phase 2 — HTTP Core & Auth [DONE]
- [x] `src/proxy.ts` — Supabase session proxy [p5]
- [x] `src/server/http/` — route wrapper, envelopes, error classes, mapper, request IDs, CSRF origin check [p41, p48]
- [x] `src/server/auth/session.ts` — getUser() [p5]
- [x] `src/server/auth/tenant.ts` — resolve company [p4]
- [x] `src/server/auth/permissions.ts` — can(), assertCan() [p7-9]
- [x] `src/server/auth/guards.ts` — withAuth (401), withTenant (403), requirePermission, requireProjectAccess (RLS-verified), requireClient, composeGuards [p5]
- [x] `src/server/db/supabase-server.ts` — user-scoped client [p4]
- [x] `src/server/db/supabase-admin.ts` — server-only, 4 named importers [p49]

## Phase 3 — Onboarding, Company, Members, Invitations [DONE]
- [x] GET/PATCH /me [p34]
- [x] GET/POST/PATCH /onboarding [p34]
- [x] POST /onboarding/company [p34]
- [x] POST /onboarding/complete [p34]
- [x] GET/PATCH /company [p35]
- [x] GET/PATCH/DELETE /company/members/:id [p35]
- [x] GET /company/members [p35]
- [x] POST/GET/DELETE /invitations [p35]
- [x] GET /invitations/preview [p35]
- [x] POST /invitations/accept [p35]

## Phase 4 — Clients & Projects [DONE]
- [x] GET/POST /clients, GET/PATCH/DELETE (archive) /clients/:id [p36]
- [x] GET/POST /projects [p36]
- [x] GET/PATCH/DELETE /projects/:id [p36]
- [x] POST /projects/:id/status|archive|unarchive [p36]
- [x] GET/POST /projects/:id/members, DELETE /projects/:id/members/:memberId [p37]
- [ ] GET/POST /projects/:id/updates [p37] (deferred to Phase 6 Dashboard & Activity)

## Phase 5 — Tasks, Files, Project Updates [DONE]
- [x] GET /projects/:id/tasks, GET /tasks [p37-38]
- [x] POST /projects/:id/tasks [p38]
- [x] GET/PATCH/DELETE /tasks/:id [p38]
- [x] POST /tasks/:id/status [p38]
- [x] PUT /tasks/:id/assignees [p38]
- [x] GET/POST /tasks/:id/comments [p38]
- [x] GET/POST /projects/:id/files [p39]
- [x] POST /files/:id/confirm [p39]
- [x] GET /files/:id/download-url [p39]
- [x] PATCH/DELETE /files/:id [p39]
- [x] GET/POST /projects/:id/updates [p37]
- [x] GET/PATCH/DELETE /projects/:id/updates/:id [p37]

## Phase 6 — Dashboard & Activity [DONE]
- [x] GET /dashboard [p36] — project overview statistics, recent activity, task summary, project progress
- [ ] GET /activities [p36] — deferred (covered by dashboard recent_activity)
- [ ] GET /audit-logs [p36] — deferred
- [ ] GET /projects/:id/activities [p36] — deferred

## Phase 7 — Finance [DONE]
- [x] GET /projects/:id/finance/summary [p38] — financial overview via project_finance_summary view (admin client with explicit pre-auth)
- [x] GET/PUT /projects/:id/budget-lines [p38] — budget line CRUD with atomic replace via SECURITY DEFINER RPC
- [x] GET/POST /projects/:id/expenses [p38] — expense list and creation
- [x] PATCH/POST(void) /expenses/:id [p38] — expense update and soft-delete (void)
- [x] GET/POST /projects/:id/payments [p38] — payment list and creation
- [x] PATCH/POST(void) /payments/:id [p38] — payment update and soft-delete (void)

Security implementation:
- Finance summary: withAuth → withTenant → requirePermission("finance:read_summary") → project existence/company match via user-scoped client → admin client query filtered by project_id AND company_id
- Budget lines PUT: atomic replace via replace_project_budget_lines() SECURITY DEFINER function (safe search_path, EXECUTE restricted to authenticated, company/project consistency validated inside)
- Payment writes: admin client only after explicit pre-auth (project membership verified via user-scoped client); allow_overpayment restricted to owner/admin; block_overpayment trigger preserved
- All monetary values: positive, max 2 decimal places, numeric(14,2); no JS floating-point calculations
- Client role lacks all finance permissions; no client portal exposure in Phase 7

## Phase 8 — Files [DONE — moved to Phase 5]
- [x] GET/POST /projects/:id/files [p39] (implemented in Phase 5)
- [x] POST /files/:id/confirm [p39] (implemented in Phase 5)
- [x] GET /files/:id/download-url [p39] (implemented in Phase 5)
- [x] PATCH/DELETE /files/:id [p39] (implemented in Phase 5)

## Phase 9 — Client Portal [DONE]
- [x] POST /portal/login — email + access token → session cookie [p39-40]
- [x] POST /portal/logout — revoke session, clear cookie [p39-40]
- [x] GET /portal/profile — client profile + company [p39-40]
- [x] GET /portal/projects — client's assigned projects [p39-40]
- [x] GET /portal/projects/:id — project overview, status, dates [p39-40]
- [x] GET /portal/projects/:id/updates — visible_to_client = true updates [p39-40]
- [x] GET /portal/projects/:id/tasks — visible_to_client = true tasks [p39-40]
- [x] GET /portal/projects/:id/files — shared_with_client = true files + signed URLs [p39-40]
- [x] GET /portal/projects/:id/payments — client_visible = true, voided_at IS NULL [p39-40]

Security implementation:
- Session management: separate access tokens (invitations) from portal sessions (client_portal_sessions)
- Session tokens: SHA-256 hashed, crypto.randomBytes(32), 24-hour expiry, revocable
- Cookies: HttpOnly, Secure (production), SameSite=Strict
- Login rate limiting: existing rate_limit_hit() function (5/min per IP)
- Invitation single-use: atomic pending→accepted status transition
- Invitation email must match client record email
- Only owner/admin can generate/revoke invitations (existing invitation:create permission)
- client_portal_sessions: RLS enabled + forced, all access revoked from authenticated
- File download: short-lived signed URLs (5 min) via admin client after authorization
- Tasks: visible_to_client = false by default — internal tasks never exposed
- Files: shared_with_client = true required
- Payments: client_visible = true AND voided_at IS NULL required
- Every project-scoped endpoint validates projects.client_id = ctx.clientId AND projects.company_id = ctx.companyId
- Never exposes: expenses, budgets, contract values, profit margins, internal updates, private files

## Phase 10 — AI Assistant
- [ ] POST /ai/chat [p40]
- [ ] GET/DELETE /ai/conversations/:id [p40]
- [ ] AI provider abstraction (Claude adapter) [p17, p56-58]
- [ ] Context builder, rate limits [p17, p56-58]

## Phase 11 — Seed, Tests, E2E [DONE — partially]
- [x] scripts/seed.ts (idempotent seed data) [p31]
- [x] vitest unit/integration/security tests [p58-59] — 109 tests across 13 files
- [ ] Playwright E2E — Sharma Residence 17-step flow [p14-15, p61-62] — deferred (no frontend)

Seed script features:
- Idempotent upserts on all tables (safe to repeat)
- Auth users via Supabase Auth Admin API (not direct auth.users inserts)
- Demo credentials from environment variables (not hardcoded)
- Company: Sharma Interior Design with owner/admin/pm/member/client
- Project: Sharma Residence with tasks, updates, files, payments, financials
- Client visibility rules respected (visible_to_client, shared_with_client, client_visible)

Testing limitations:
- All integration tests use mocked Supabase clients
- No live database available (Docker unavailable)
- RLS policies exist but cannot be verified without live Postgres
- Mocked tests verify application logic, not database-level security

## Phase 12 — Frontend Integration & Demo
- [ ] docs/frontend-integration.md [p53]
- [ ] docs/api-changelog.md [p53]
- [ ] Manual demo run [p64]

## Database Tables (21 total)
1. profiles [p17-18]
2. companies [p17-19]
3. company_members [p17-19]
4. invitations [p17-20]
5. clients [p17-20]
6. projects [p17-21]
7. project_members [p17-22]
8. project_financials [p45-47] — 21st table
9. project_budget_lines [p17-22]
10. expenses [p17-23]
11. payments [p17-23]
12. tasks [p17-24]
13. task_assignees [p17-24]
14. task_comments [p17-25]
15. files [p17-25]
16. activities [p17-26]
17. project_updates [p17-26]
18. audit_logs [p17-27]
19. ai_conversations [p17-27]
20. ai_messages [p17-28]
21. rate_limits [p28]

## Preserved Files (Do Not Modify/Delete)
- src/lib/db/index.ts
- src/lib/db/schema.ts
- src/lib/db/init.ts
- data/aakaar.db
