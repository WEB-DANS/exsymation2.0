# Exsymation 2.0

Examination management system for the CSE Department, Jahangirnagar University. Manages teachers, courses, batches, exam committees, invigilation duties, and examiner assignments for three roles: **Teacher**, **Department Chairman**, and **Admin**.

## Live Site & Login

URL: https://exsymation.me/login

**Exam Committee Chairman**
- Email: `mostafizur@gmail.com`
- Password: `choyon1234`

## Stack & Layout

- `server/` — Express 5 REST API, Mongoose 9 / MongoDB, Zod validation, Winston logging
- `client/` — React 19 + Vite 7 + Tailwind CSS 4 SPA
- `nginx/nginx.conf` — reverse proxy (`/api` → `app:3000`, `/` → `client:80`)
- `Dockerfile`, `docker-compose.yml` — three read-only containers: `app`, `client`, `nginx`
- `DATABASE.md` — original design notes; `server/src/models/` is the source of truth

## What Each Role Can Do

- **Admin** (`/admin/login`): create/manage teachers (single or bulk), courses, semester course lists, batches; hand over the chairman role (transactional, password-confirmed); deactivate/reactivate teachers.
- **Chairman** (`/chairman`): dashboard for teachers, batches, and exam committees; create/update/deactivate committees with distinct-member and overlap checks; guarded creation reserves teachers via `TeacherCommitteeClaim` to prevent double-booking; view upcoming exams.
- **Teacher** (`/login`): forced first-login password change, own profile (masked NID), duties/assignments, verified email change, forgot/reset password.

Auth uses separate teacher/admin JWT secrets and audiences (15 min / 5 min access tokens in memory), rotating httpOnly refresh cookies, bcrypt, rate limiting + account/IP lockout, AES-256-GCM encrypted NID, and an audit log. Roles (`teacher`, `chairman`, `committee`, `examiner`, `invigilator`) are derived from DB records, not stored on the teacher.

## Setup

Requires **Node.js 22** and **MongoDB** (replica set needed for chairman handover transactions).

```bash
cp .env.example .env          # fill MONGO_URI, JWT_SECRET, JWT_ADMIN_SECRET, ENCRYPTION_KEY
cd server && npm ci
cd ../client && npm ci
```

Secrets (JWT secrets must differ; `ENCRYPTION_KEY` is 64 hex chars):
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Bootstrap accounts (no signup; run from `server/`):
```bash
node scripts/seed-admin.js <username> <password>
node scripts/seed-chairman.js "<name>" <email> <tempPassword> [phone]
node scripts/unlock-account.js <email|username>   # clear a locked account
```

Run locally:
```bash
cd server && npm run dev     # API on :3000
cd client && npm run dev     # SPA on :5173, proxies /api to :3000
```

Other commands: `cd server && npm run lint`, `cd client && npm run build`.

## Deployment

```bash
docker compose up -d --build
```
Serves on ports 80/443; `.env` at repo root is required. `.github/workflows/ci.yml` audits deps, builds both images, runs Trivy scans, and deploys pushes to `release` to Azure over SSH.

## Configuration (`.env`)

| Variable | Purpose |
| --- | --- |
| `MONGO_URI`, `JWT_SECRET`, `JWT_ADMIN_SECRET`, `ENCRYPTION_KEY` | Required: DB, distinct JWT secrets, NID encryption key |
| `PORT`, `TRUST_PROXY` | API port (3000), proxy hops (1) |
| `FRONTEND_URL` | Production CORS / CSRF origin; empty for same-origin |
| `APP_TIMEZONE` | Committee day boundaries (default `UTC`, e.g. `Asia/Dhaka`) |
| `COOKIE_SAMESITE`, `COOKIE_DOMAIN` | Refresh cookie policy (`Strict` default; `None` forces `Secure` + CSRF check) |

Frontend build arg `VITE_API_BASE` is empty by default (same-origin `/api`).

## Known Gaps

- No email delivery yet: reset and email-change tokens are only logged outside production.
- `npm test` references `server/tests/security.test.js`, which is not in the repo.
- Client teacher change-password omits `email`, required by the server validator.
- `/api/exams`, `/api/routines`, `/api/proceedings`, `/api/remunerations`, `/api/notifications` return `501` (not implemented).
- `nginx/nginx.conf` has no TLS listener despite port 443 being published.
