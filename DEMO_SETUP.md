# AAKAAR Backend — Demo Setup Guide

## Overview

This document describes how to configure, seed, and demo the AAKAAR backend (Phases 1–9). All seed operations are idempotent and safe to repeat.

## Environment Variables

Create a `.env.local` file in the project root (`C:\Users\rawal\Desktop\aakaar\aakaar\.env.local`):

```bash
# Supabase (required)
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_ANON_KEY=<anon-public-key>
SUPABASE_SERVICE_ROLE_KEY=<service-role-secret-key>

# App
APP_BASE_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Demo credentials (change these for production)
DEMO_COMPANY_NAME="Sharma Interior Design"
DEMO_OWNER_EMAIL="owner@sharma.demo"
DEMO_OWNER_PASSWORD="DemoOwner123!"
DEMO_ADMIN_EMAIL="admin@sharma.demo"
DEMO_ADMIN_PASSWORD="DemoAdmin123!"
DEMO_PM_EMAIL="pm@sharma.demo"
DEMO_PM_PASSWORD="DemoPm123!"
DEMO_MEMBER_EMAIL="member@sharma.demo"
DEMO_MEMBER_PASSWORD="DemoMember123!"
DEMO_CLIENT_EMAIL="client@sharma.demo"

# AI (required for /ai/* endpoints, not used in demo)
AI_PROVIDER=anthropic
AI_MODEL=claude-sonnet-4-0
ANTHROPIC_API_KEY=<anthropic-api-key>
AI_MAX_OUTPUT_TOKENS=1024
AI_DAILY_MESSAGE_LIMIT=50
AI_TIMEOUT_MS=30000
```

> **Security**: Never commit `.env.local` to version control. Demo passwords are for development only.

## Demo Accounts

| Role | Email | Password | Access |
|------|-------|----------|--------|
| Owner | `owner@sharma.demo` | `DemoOwner123!` | Full access: company, members, projects, finance, invitations |
| Admin | `admin@sharma.demo` | `DemoAdmin123!` | Full access: company, members, projects, finance, invitations |
| PM | `pm@sharma.demo` | `DemoPm123!` | Project management: tasks, updates, files, budget lines (no finance summary) |
| Member | `member@sharma.demo` | `DemoMember123!` | Project tasks status update, file upload |
| Client | `client@sharma.demo` | (portal token) | Client portal only: assigned projects, visible updates, shared files, visible payments |

## Seed Script

### Run the seed script

```bash
npx tsx scripts/seed.ts
```

### What the seed script creates

1. **Auth users** via Supabase Auth Admin API (never direct `auth.users` inserts)
2. **Profiles** for all 5 demo users
3. **Company**: "Sharma Interior Design" (residential_interior)
4. **Company members**: owner, admin, pm, member
5. **Client**: Mr. R. Sharma (client@sharma.demo)
6. **Project**: "Sharma Residence" (in_progress, Mumbai)
7. **Project members**: all 4 team members assigned to the project
8. **Project financials**: contract_value ₹25,00,000, cost_budget ₹18,00,000
9. **Budget lines**: materials, labor, equipment, subcontractor
10. **Tasks**: 4 tasks (2 client-visible, 2 internal)
11. **Task assignees**: PM and member assigned to tasks
12. **Project updates**: 3 updates (2 client-visible, 1 internal)
13. **Files**: 3 files (2 shared with client, 1 private)
14. **Payments**: 3 payments (2 client-visible, 1 internal hidden)
15. **Expenses**: 2 expenses (cement, electrical labor)

### Idempotency

The seed script uses `upsert` with `onConflict` constraints on all tables. Running it multiple times will not create duplicate records. Stable deterministic UUIDs are derived from seed strings, ensuring the same IDs across runs.

### Safe Reset

To reset demo data:
1. Run the seed script again (idempotent — updates existing records)
2. To fully clean, manually truncate tables in the Supabase dashboard (not scripted)

## Invitation Flow (Client Portal Access)

### Generate a client invitation (owner/admin only)

```bash
# Via API (requires authentication as owner/admin)
POST /api/v1/invitations
Body: {
  "email": "client@sharma.demo",
  "role": "client",
  "client_id": "<client-uuid>",
  "project_id": "<project-uuid>"
}
```

Response includes a raw `token` (shown once). Share this token with the client.

### Client portal login

```bash
POST /api/v1/portal/login
Body: {
  "email": "client@sharma.demo",
  "token": "<raw-token-from-invitation>"
}
```

Sets an HTTP-only `portal_session` cookie. Valid for 24 hours.

### Client portal endpoints (all GET, read-only)

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/portal/profile` | Client profile + company |
| `GET /api/v1/portal/projects` | Client's assigned projects |
| `GET /api/v1/portal/projects/:id` | Project overview, status, dates |
| `GET /api/v1/portal/projects/:id/updates` | Client-visible updates only |
| `GET /api/v1/portal/projects/:id/tasks` | Client-visible tasks only |
| `GET /api/v1/portal/projects/:id/files` | Shared files + signed download URLs |
| `GET /api/v1/portal/projects/:id/payments` | Client-visible payments only |
| `POST /api/v1/portal/logout` | Revoke session, clear cookie |

## Security Model

### Client isolation

- Clients can only access projects where `projects.client_id = clients.id`
- Clients cannot access projects from other companies
- Cross-client access within the same company is blocked
- Every portal endpoint verifies `projects.client_id = session.clientId`

### Data never exposed to clients

- Expenses (internal only)
- Budget lines (internal only)
- Contract values (internal only)
- Profit margins / gross margin (internal only)
- Project updates with `visible_to_client = false`
- Tasks with `visible_to_client = false` (default)
- Files with `shared_with_client = false`
- Payments with `client_visible = false` or `voided_at IS NOT NULL`

### Session security

- Session tokens stored as SHA-256 hashes (never plaintext)
- HTTP-only, Secure (production), SameSite=Strict cookies
- 24-hour session expiry
- Login rate limited (5 attempts/min per IP)
- Invitation single-use (atomic pending→accepted transition)
- Sessions are revocable via logout

## Testing

### Run all tests

```bash
npm run test
```

### Test categories

| File | Type | Description |
|------|------|-------------|
| `tests/unit/*.test.ts` | Unit | Zod schema validation tests |
| `tests/integration/seed.test.ts` | Integration (mocked) | Seed script patterns and idempotency |
| `tests/integration/auth-flow.test.ts` | Integration (mocked) | Portal login, session validation |
| `tests/integration/permissions.test.ts` | Integration (mocked) | Role-based permissions |
| `tests/integration/project-workflow.test.ts` | Integration (mocked) | Project CRUD, tasks, updates |
| `tests/integration/file-security.test.ts` | Integration (mocked) | File visibility, signed URLs |
| `tests/integration/finance-security.test.ts` | Integration (mocked) | Financial data isolation |
| `tests/integration/client-portal.test.ts` | Integration (mocked) | Portal access restrictions |

### Important: Mocked vs Live Database Verification

**All integration tests use mocked Supabase clients.** They test application logic patterns, not live PostgreSQL/RLS enforcement.

- **No live database**: Docker is unavailable in this environment, so `supabase db reset` cannot be run.
- **No RLS verification**: Row Level Security policies exist in migrations (`0011_rls_policies.sql`) but cannot be tested without a live Postgres instance.
- **Mocked security tests**: Verify that application code enforces client isolation, but do not prove database-level security.
- **To verify RLS live**: Deploy to Supabase and run tests against a real database with `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` configured.

### Verification commands

```bash
# TypeScript strict check
npx tsc --noEmit

# ESLint
npm run lint

# Full test suite
npm run test
```

## Known Limitations

1. **No live database testing** — All integration tests use mocked Supabase clients
2. **RLS not verified at runtime** — Row Level Security policies exist but cannot be tested without live Postgres
3. **Storage not tested** — Signed URL generation is mocked; actual Supabase Storage not exercised
4. **Auth not tested live** — Supabase Auth Admin API calls are mocked; real user creation not verified
5. **AI endpoints not tested** — AI Assistant (Phase 10) is not implemented

## Remaining Work

- Phase 10: AI Assistant implementation
- Phase 12: Frontend integration and demo
- Live database RLS verification (requires Supabase instance)
- E2E tests with Playwright (Sharma Residence 17-step flow)
