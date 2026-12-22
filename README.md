# Monokit-API

**A TypeScript modular-monolith API boilerplate for teams that want strict module boundaries and a committed OpenAPI contract.**

Fastify 5 · Prisma 7 / PostgreSQL · JWT · BullMQ · tenant-scoped data

[![CI](https://github.com/JordyNicholas/Monokit-API/actions/workflows/ci.yml/badge.svg)](https://github.com/JordyNicholas/Monokit-API/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The npm package name in this repository is still `ts-monolith`. OpenAPI titles the service **TS Monolith API**.

## Overview

Monokit-API is the HTTP backend of the Monokit pair: a Fastify modular monolith with bounded contexts (`users`, `auth`, `reports`), Zod-validated routes, factory-wired services, and Prisma persistence. It is a starter you fork, not a finished product. Demo domains, a seeded tenant, and in-process queues exist so register → login → reports works on day one.

The paired Next.js console is [Monokit-Web](https://github.com/JordyNicholas/Monokit-Web). It consumes the committed contract at [`openapi/openapi.json`](openapi/openapi.json). Docs in this repository still call that frontend `nextjs-boilerplate`. Local CORS in [`.env.example`](.env.example) is `http://localhost:3000`, the Web app's default origin.

**In this repository today:**

- **Three modules.** `users` (register, profile), `auth` (login, refresh, logout), `reports` (create + paginated list + background processing stub).
- **Tenant-scoped rows.** `User` and `Report` use compound keys `@@id([id, tenantId])`. Public routes read `x-tenant-id` or fall back to the seeded UUID `00000000-0000-4000-8000-000000000001`.
- **JWT pair.** Access tokens expire in 15 minutes; refresh tokens in 7 days. Logout revokes JTIs.
- **Queue drivers.** `QUEUE_DRIVER=memory` (default) processes report jobs in the API process. `QUEUE_DRIVER=bullmq` uses Redis and `src/workers/reports.worker.ts`.
- **Contract as artifact.** Route Zod schemas generate OpenAPI. CI runs `npm run openapi:check` and uploads `openapi/openapi.json`.

**Not included:** email verification, password reset, membership, RBAC, or a production tenancy model. Login stamps JWT `role: "user"` only. `/metrics` is in-process counters. `OTEL_ENABLED=true` only logs that tracing is on — there is no OTLP exporter. Report processing sets `PENDING` → `PROCESSING` → `COMPLETED` with no real generation. See [docs/SECURITY.md](docs/SECURITY.md) and [docs/FORKING.md](docs/FORKING.md) before treating this as a product.

## System Design

HTTP stays thin: Zod validate → factory → service. Services depend on interfaces. Prisma, Fastify, BullMQ, and JWT live behind adapters. `dependency-cruiser` (`npm run lint:architecture`) blocks circular deps, cross-module imports, and service→HTTP DTO coupling ([ADR-001](docs/DECISIONS.md), [ADR-004](docs/DECISIONS.md), [ADR-009](docs/DECISIONS.md)).

```mermaid
flowchart TB
  subgraph clients [Callers]
    WEB["Monokit-Web / HTTP clients"]
  end

  subgraph http [Fastify HTTP]
    SEC["Helmet, CORS, rate limit"]
    CTX["x-request-id and in-process metrics"]
    ROUTES["Zod-validated routes"]
    TENANT["x-tenant-id on public routes"]
    JWT["Bearer JWT on protected routes"]
  end

  subgraph app [Application]
    FACT["Module factories"]
    SVC["Services on interfaces"]
  end

  subgraph data [Persistence and jobs]
    PRISMA["Prisma 7 + pg adapter"]
    PG[("PostgreSQL 15")]
    QMEM["In-memory queue"]
    BULL["BullMQ"]
    REDIS[("Redis 7")]
    WORK["reports.worker"]
    REV["Token revocation store"]
  end

  WEB --> SEC --> CTX --> ROUTES
  ROUTES --> TENANT --> FACT
  ROUTES --> JWT --> FACT
  FACT --> SVC
  SVC --> PRISMA --> PG
  SVC --> QMEM
  SVC --> BULL
  SVC --> REV
  BULL --> REDIS --> WORK
```

**Choices that show up in the code:**

- **Local factories, not a global DI container.** Each use case has a `make*Service` in the owning module ([ADR-004](docs/DECISIONS.md)).
- **Tenant scoping at the Prisma extension.** `getTenantPrisma(tenantId)` injects `tenantId` into `User` and `Report` queries. Possession of a tenant UUID is not authorization ([ADR-005](docs/DECISIONS.md), [docs/SECURITY.md](docs/SECURITY.md)).
- **Two queue drivers, same producer interface.** Memory is not durable and is not shared across processes. BullMQ jobs retry 3 times with exponential backoff of 1000 ms ([ADR-006](docs/DECISIONS.md)).
- **Argon2 by default, bcrypt optional.** `HASH_ALGORITHM=argon2|bcrypt` ([ADR-007](docs/DECISIONS.md)).
- **Domain errors map at the HTTP edge.** `ResourceNotFoundError` → 404, `UnauthorizedError` → 401, `AppError` → 400. Unhandled errors return `{ "message": "Internal server error" }` without a stack.

Full ADRs: [docs/DECISIONS.md](docs/DECISIONS.md). Module rules: [docs/RULEBOOK.md](docs/RULEBOOK.md).

## Tech Stack

Verified from [`package.json`](package.json) and the implementations under `src/`.

| Layer | Technology |
| --- | --- |
| Runtime | Node.js `>=22` ([`.nvmrc`](.nvmrc) `22`; CI uses 22) |
| Language | TypeScript 7, ESM (`"type": "module"`), `moduleResolution: NodeNext` |
| HTTP | Fastify 5, `fastify-type-provider-zod`, `@fastify/swagger` + `@fastify/swagger-ui` (`/docs` when `NODE_ENV !== test`) |
| Validation / contract | Zod 4; committed OpenAPI 3.0.3 at [`openapi/openapi.json`](openapi/openapi.json) |
| Database | PostgreSQL 15 (`postgres:15-alpine` in Compose and CI), Prisma 7, `@prisma/adapter-pg` + `pg` |
| Auth | `jsonwebtoken`; Argon2 (`argon2`) default, `bcrypt` optional |
| Queues | In-memory driver, or BullMQ 6 + ioredis 6 + Redis 7 |
| HTTP hardening | `@fastify/cors`, `@fastify/helmet`, `@fastify/rate-limit` (process-local) |
| Observability | In-process `/metrics` counters; `@opentelemetry/api` span helper (no OTLP exporter) |
| Quality | Vitest 5, ESLint 10, Prettier 3, dependency-cruiser, Husky + lint-staged |
| Containers | [`Dockerfile`](Dockerfile) (Node 22 Alpine, multi-stage), [`docker-compose.yml`](docker-compose.yml) (`postgres`, `redis`, `--profile full` for `api` + `worker`) |

## Quick Start

Prerequisites: **Node.js 22+**, **npm**, and **Docker Compose** (for PostgreSQL).

Automated path (creates `.env` if missing, writes unique local JWT secrets, starts Postgres, generates Prisma, migrates, seeds):

```bash
npm install
npm run setup
npm run dev
```

Manual path:

```bash
npm install
cp .env.example .env
docker compose up -d postgres
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

PowerShell:

```powershell
npm install
Copy-Item .env.example .env
docker compose up -d postgres
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

Keep `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` / `POSTGRES_HOST_PORT` aligned with `DATABASE_URL`. `npm run db:check-env` fails if they drift (a common Prisma `P1000` cause). `db:seed` upserts the default tenant; skip it and register/login return **404** `Tenant not found`.

The API listens on `http://localhost:3333` (`PORT` default, host `0.0.0.0`).

| Surface | URL |
| --- | --- |
| Health | `http://localhost:3333/health` |
| Readiness (Postgres `SELECT 1`) | `http://localhost:3333/ready` |
| In-process metrics | `http://localhost:3333/metrics` |
| Swagger UI | `http://localhost:3333/docs` |

```bash
curl -s http://localhost:3333/health
# {"status":"ok"}

curl -s http://localhost:3333/ready
# {"status":"ready"}
```

Windows: `npm run test:e2e` and `npm run openapi:export` do not use POSIX `VAR=value` prefixes. If Compose cannot bind `5432`, stop a local PostgreSQL service first.

Longer first-day notes: [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

## Usage

### Register, login, profile, reports

`name` must be at least 5 characters; `password` at least 8 on register (login body allows 6). Optional header `x-tenant-id`; omitted, the seeded tenant is used.

```bash
curl -s -X POST http://localhost:3333/users/ \
  -H "Content-Type: application/json" \
  -H "x-tenant-id: 00000000-0000-4000-8000-000000000001" \
  -d '{"name":"John Doe","email":"john@example.com","password":"supersecret"}'
# 201 {"id":"<uuid>","email":"john@example.com","name":"John Doe"}

curl -s -X POST http://localhost:3333/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"supersecret"}'
# 200 {"accessToken":"<jwt>","refreshToken":"<jwt>","user":{"id":"<uuid>","name":"John Doe"}}

curl -s http://localhost:3333/users/me \
  -H "Authorization: Bearer ACCESS_TOKEN"
# 200 {"id":"<uuid>","email":"john@example.com","name":"John Doe","tenantId":"00000000-0000-4000-8000-000000000001"}

curl -s -X POST http://localhost:3333/reports/ \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Monthly revenue"}'
# 201 {"id":"<uuid>","title":"Monthly revenue","status":"PENDING","tenantId":"<uuid>"}

curl -s "http://localhost:3333/reports/?page=1&limit=10" \
  -H "Authorization: Bearer ACCESS_TOKEN"
# 200 {"data":[...],"meta":{"page":1,"limit":10,"total":N,"totalPages":N}}
```

With `QUEUE_DRIVER=memory`, create-report schedules `process-report` via `setImmediate` in the API process. The E2E happy path in `src/shared/infra/http/app.e2e.spec.ts` covers register → login → profile → create report → list reports.

### Refresh and logout

```bash
curl -s -X POST http://localhost:3333/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"REFRESH_TOKEN"}'
# 200 {"accessToken":"<jwt>","refreshToken":"<jwt>"}

curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3333/auth/logout \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"REFRESH_TOKEN"}'
# 204
```

Refresh rotates the refresh JTI (old token is revoked). Logout revokes the access JTI (15-minute TTL in the store) and, if sent, the refresh JTI.

### Production-style queue locally

```bash
docker compose up -d redis
# .env: QUEUE_DRIVER=bullmq
npm run dev          # API
npm run dev:worker   # separate terminal
```

Or the Compose profile that builds the API and worker with `NODE_ENV=production`:

```bash
docker compose --profile full up -d --build
```

Production env validation rejects the documented demo JWT values, a missing independent `JWT_REFRESH_SECRET`, wildcard CORS, and local demo `DATABASE_URL` credentials. Set unique secrets in `.env` first; Compose interpolates `JWT_SECRET` / `JWT_REFRESH_SECRET` and refuses to start without them.

## API

Source of truth: route files under `src/modules/*/http/` and `src/shared/infra/http/`, exported as [`openapi/openapi.json`](openapi/openapi.json). Interactive docs: `/docs`.

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| `GET` | `/health` | none | `{"status":"ok"}` — process is up |
| `GET` | `/ready` | none | `{"status":"ready"}` or **503** `{"status":"not_ready","message":"Database is unavailable"}` |
| `GET` | `/metrics` | none | `{ service, totalRequests, totalErrors, uptimeSeconds, startedAt }` — process-local |
| `POST` | `/auth/login` | `x-tenant-id` or default tenant | Returns access + refresh + `{ id, name }` |
| `POST` | `/auth/refresh` | body `refreshToken` | Rotates refresh; new pair |
| `POST` | `/auth/logout` | Bearer access; optional `refreshToken` | **204** |
| `POST` | `/users/` | `x-tenant-id` or default tenant | Register; `name` ≥ 5, `password` ≥ 8 |
| `GET` | `/users/me` | Bearer | `{ id, email, name, tenantId }` |
| `POST` | `/reports/` | Bearer | Enqueues `process-report`; `title` ≥ 3 |
| `GET` | `/reports/` | Bearer | Query `page` (default 1), `limit` (default 20, max 100) |

Protected routes expect `Authorization: Bearer <accessToken>`. Request IDs: send `x-request-id` or Fastify generates a UUID. Authorization headers are redacted from logs.

`GET /ready` does not probe Redis or the worker.

## Configuration

App variables are validated in `src/shared/infra/env/index.ts`. Local Compose credentials live in [`.env.example`](.env.example) and are **not** in that Zod schema.

| Variable | Default / example | Role |
| --- | --- | --- |
| `NODE_ENV` | `development` | `development` \| `production` \| `test` |
| `PORT` | `3333` | Listen port |
| `DATABASE_URL` | `postgresql://user:password@localhost:5432/monolith_db` | Prisma + API. Production requires TLS (`sslmode=require` or `ssl=true`); Compose hostname `postgres` is the TLS exception |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` / `POSTGRES_HOST_PORT` | `user` / `password` / `monolith_db` / `5432` | Compose Postgres bootstrap only; must match `DATABASE_URL` |
| `JWT_SECRET` | min 32 chars | Access-token secret. Production rejects the documented demo value |
| `JWT_REFRESH_SECRET` | optional in development | Refresh-token secret. Required, independent, and non-demo in production |
| `DEFAULT_TENANT_ID` | `00000000-0000-4000-8000-000000000001` | Seeded tenant; public-route fallback |
| `QUEUE_DRIVER` | `memory` | `memory` \| `bullmq` |
| `TOKEN_REVOCATION_DRIVER` | follows queue driver if omitted | `memory` \| `redis` |
| `REDIS_URL` | `redis://localhost:6379` | BullMQ and Redis revocation |
| `HASH_ALGORITHM` | `argon2` | `argon2` \| `bcrypt` |
| `CORS_ORIGIN` | schema default `*`; `.env.example` `http://localhost:3000` | Comma-separated allowlist. `*` is rejected in production |
| `RATE_LIMIT_MAX` | `100` | Max requests per window (process-local) |
| `RATE_LIMIT_WINDOW_MS` | `60000` | Rate-limit window |
| `OTEL_ENABLED` | `false` | `true` logs that tracing is enabled; no exporter is wired |
| `OTEL_SERVICE_NAME` | `ts-monolith` | Tracer / `/metrics.service` name |
| `WORKER_POLL_INTERVAL_MS` | `1000` | Memory-driver worker poll interval (read by the worker, not the env schema) |
| `E2E_TESTS` | unset locally | `true` enables the DB E2E spec; CI sets it. `npm run test:e2e` also enables it |
| `REDIS_TESTS` | unset locally | `true` enables BullMQ integration tests; CI sets it |

Environment matrix and production secret layout: [docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md).

## Project Structure

```text
src/
├── modules/
│   ├── auth/          # login, refresh, logout
│   ├── users/         # register, profile; User entity + Prisma repo
│   └── reports/       # create, list, process-report consumer
├── shared/
│   ├── core/          # AppError, pagination
│   ├── providers/     # hash + JWT/revocation adapters
│   ├── infra/         # env, Prisma, HTTP app, queue, metrics
│   └── server.ts      # process entry (npm run dev / npm start)
└── workers/
    └── reports.worker.ts
```

Each module follows `http/` (routes + Zod DTOs) → `factories/` → `services/` → `repositories/` (interface + Prisma and/or in-memory). `auth` has no repository of its own; it uses the users repository through the authentication service.

Prisma schema: [`src/shared/infra/database/prisma/schema.prisma`](src/shared/infra/database/prisma/schema.prisma). Migrations and seed: `prisma/migrations`, `prisma/seed.ts`.

Scaffold a new bounded context (in-memory first; it does not edit the Prisma schema):

```bash
npm run scaffold:module -- billing
```

Then register the route in `src/shared/infra/http/app.ts`. Steps: [docs/MODULES.md](docs/MODULES.md).

## Development and Testing

| Script | What it runs |
| --- | --- |
| `npm run setup` | Local `.env`, Compose Postgres, generate, migrate, seed |
| `npm run dev` | `tsx watch src/shared/server.ts` |
| `npm run dev:worker` | `tsx watch src/workers/reports.worker.ts` |
| `npm run build` | `tsc && tsc-alias` → `dist/` |
| `npm start` | `node dist/shared/server.js` |
| `npm run start:worker` | `node dist/workers/reports.worker.js` |
| `npm test` | Vitest: unit + HTTP integration (`src/**/*.spec.ts`) |
| `npm run test:e2e` | DB happy path (`app.e2e.spec.ts`; needs Postgres) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint + `lint:architecture` |
| `npm run lint:architecture` | dependency-cruiser |
| `npm run openapi:export` | Write `openapi/openapi.json` from Fastify |
| `npm run openapi:check` | Export and `git diff --exit-code` on the contract |
| `npm run db:generate` | `prisma generate` |
| `npm run db:migrate` | `db:check-env` + `prisma migrate dev` |
| `npm run db:migrate:deploy` | `db:check-env` + `prisma migrate deploy` |
| `npm run db:seed` | `db:check-env` + `prisma db seed` |
| `npm run db:check-env` | Compose `POSTGRES_*` vs `DATABASE_URL` |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) on `push`/`pull_request` to `main`: `npm ci`, `npm audit --omit=dev --audit-level=high`, Prisma generate/validate/migrate, typecheck, OpenAPI check, lint, `npm test` (with `E2E_TESTS` and `REDIS_TESTS`). Husky pre-commit runs typecheck and lint-staged.

Testing layers: [docs/TESTING.md](docs/TESTING.md). Deploy order and health signals: [docs/OPERATIONS.md](docs/OPERATIONS.md).

## Documentation

| Document | What it is |
| --- | --- |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Clone → running API |
| [docs/FORKING.md](docs/FORKING.md) | Rename `ts-monolith`, choose tenancy, drop or keep `reports` |
| [docs/SECURITY.md](docs/SECURITY.md) | Auth, tenancy, CORS, rate limit, pre-deploy checklist |
| [docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md) | Env matrix, TLS, migrator vs app `DATABASE_URL` |
| [docs/CONTRACTS.md](docs/CONTRACTS.md) | OpenAPI export and frontend `api:sync` / `api:generate` |
| [docs/TESTING.md](docs/TESTING.md) | Unit, HTTP, E2E, Redis, architecture, tenant isolation |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Compose `--profile full`, migrations, rollback |
| [docs/MODULES.md](docs/MODULES.md) | `scaffold:module` and required follow-up |
| [docs/DECISIONS.md](docs/DECISIONS.md) | ADRs 001–012 |
| [docs/RULEBOOK.md](docs/RULEBOOK.md) | Monolith-specific smells and practices |
| [docs/examples/migrate.github-actions.yml](docs/examples/migrate.github-actions.yml) | One-shot `prisma migrate deploy` job |

## Contributing

There is no `CONTRIBUTING.md`. Default code owner is `@JordyNicholas` ([`.github/CODEOWNERS`](.github/CODEOWNERS)).

PRs against `main` should follow [`.github/pull_request_template.md`](.github/pull_request_template.md): typecheck, tests, lint, migrations and `.env.example` when those change, ADRs when the architecture changes. After new module dependencies, run `npm run lint:architecture`. After HTTP schema changes, export and check OpenAPI, then sync types in Monokit-Web.

## License

[MIT](LICENSE). Copyright (c) 2026 Jordy Nicholas.
