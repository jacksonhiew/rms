# RMS MVP — Monorepo

This repo contains the RMS MVP implementation described in the design docs.

## Structure
- `backend/` — NestJS API + Prisma (MySQL)
- `frontend/` — Vue 3 + Vite UI
- `docs/` — design docs (source of truth)

## Local Development

### Prerequisites
- Node.js 20+
- MySQL database (hosted externally)

### Backend
1. Install deps:
   - `cd backend`
   - `npm install`
2. Configure env:
   - Copy `backend/.env.example` to `backend/.env` (or use repo root `.env`)
   - Set `DATABASE_URL` to your MySQL instance
3. Generate Prisma client + migrate:
   - `npm run prisma:generate`
   - `npm run prisma:migrate`
4. Seed local data:
   - `npm run prisma:seed`
5. Run API:
   - `pnpm dev` (nodemon)
   - or `pnpm start:dev` (same)

### Frontend
1. Install deps:
   - `cd frontend`
   - `npm install`
2. Configure env:
   - Copy `frontend/.env.example` to `.env`
   - Set `VITE_API_BASE_URL` to your API (default `http://localhost:3001/api`)
   - Set `VITE_DATA_MODE` to `mock` (in-memory) or `api` (backend)
3. Run app:
   - `npm run dev`

## Lark Configuration (MVP)
Backend env vars:
- `LARK_BASE_URL` (default `https://open.larksuite.com`)
- `LARK_ACCESS_TOKEN` (tenant access token)

## Supabase Runtime Env (Prototype Runtime)
Prototype runtime profile expects:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

Configure these inside the prototype runtime environment when Docker support is enabled.

## Notes
- No auth/RBAC in MVP.
- Prototype build/run uses stubs; hook real Docker commands in `backend/src/runtime/runtime.service.ts`.
- Do not commit `.env` files or `node_modules`.
