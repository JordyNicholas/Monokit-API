# Monokit-API

**A TypeScript modular-monolith boilerplate for Node.js APIs with tenant-scoped modules and enforced architecture boundaries.**

Fastify · Prisma · PostgreSQL · JWT auth · optional BullMQ/Redis · committed OpenAPI contract

[![CI](https://github.com/JordyNicholas/Monokit-API/actions/workflows/ci.yml/badge.svg)](https://github.com/JordyNicholas/Monokit-API/actions/workflows/ci.yml)
[![Node.js >=22](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Fastify 5](https://img.shields.io/badge/Fastify-5-000000?logo=fastify&logoColor=white)](https://fastify.dev/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview

Monokit-API is a starter backend, not a product API. The npm package is still named
[`ts-monolith`](package.json) (`1.0.0`). It ships three sample bounded contexts —
`users`, `auth`, and `reports` — so a fork can copy a working path for registration,
JWT login, tenant-scoped persistence, pagination, and a background job, then replace
the sample domain.

Services depend on interfaces; factories wire Prisma, hash providers, JWT, and the
queue at the edge. `npm run lint:architecture` (dependency-cruiser) blocks circular
dependencies, cross-module implementation imports, and service → HTTP DTO coupling
([ADR-009](docs/DECISIONS.md)). HTTP routes validate with Zod, call a factory, and
map the result — they do not contain domain branching.

The paired frontend is [Monokit-Web](https://github.com/JordyNicholas/Monokit-Web)
(this repo's docs still call it `nextjs-boilerplate`). It consumes the committed
contract at [`openapi/openapi.json`](openapi/openapi.json). This API does not serve
that UI.

**Current scope (honest):**

- Demo tenancy: public register/login read `x-tenant-id` or fall back to the seeded
  tenant `00000000-0000-4000-8000-000000000001`. Possession of that UUID is not
  membership authorization ([docs/SECURITY.md](docs/SECURITY.md)).
- Report processing is a placeholder: status goes `PENDING` → `PROCESSING` →
  `COMPLETED` with no file or PDF generation
  ([`processReport.service.ts`](src/modules/reports/services/processReport.service.ts)).
- `/metrics` is in-process counters, not Prometheus. OpenTelemetry is a stub
  (`OTEL_ENABLED=true` logs that tracing is on; no OTLP exporter is wired)
  ([ADR-010](docs/DECISIONS.md)).
- No email verification, password reset, lockout, or role-based authorization.
- ESLint currently ignores `src/` until `typescript-eslint` supports TypeScript 7
  ([`eslint.config.js`](eslint.config.js)). Architecture rules still run via
  dependency-cruiser.

## System Design

HTTP is Fastify with Zod as the request/response schema (and the OpenAPI source).
`users` and `reports` own routes, Zod DTOs, services, a repository contract, and
`make*Service` factories; `auth` has no repository of its own. Persistence is
Prisma 7 against PostgreSQL with a tenant extension that injects `tenantId` on
`User` and `Report` operations
([ADR-003](docs/DECISIONS.md), [ADR-005](docs/DECISIONS.md)). Password hashing
defaults to Argon2id; JWT access tokens last 15 minutes, refresh tokens 7 days,
and logout/refresh revoke JTIs. The queue is `memory` (in-process) or `bullmq`
(Redis + [`src/workers/reports.worker.ts`](src/workers/reports.worker.ts)).

```mermaid
flowchart TB
  subgraph clients [Clients]
    WEB["Monokit-Web and other HTTP clients"]
  end

  subgraph http [Fastify]
    PLUGINS["CORS, Helmet, rate limit"]
    DOCS["GET /docs — Swagger UI"]
    SYS["GET /health, /ready, /metrics"]
    AUTH["POST /auth/login, /refresh, /logout"]
    USERS["POST /users/, GET /users/me"]
    REPORTS["POST /reports/, GET /reports/"]
  end

  subgraph app [Application]
    FACT["Module factories"]
    SVC["Services on interfaces"]
  end

  subgraph infra [Adapters]
    PRISMA["Prisma + getTenantPrisma"]
    HASH["Argon2id or bcrypt"]
    JWT["JWT + JTI revocation store"]
    QUEUE["IJobQueueProducer"]
  end

  subgraph data [Data]
    PG["PostgreSQL 15"]
    REDIS["Redis 7 — optional"]
  end

  subgraph worker [Worker]
    RW["reports.worker.ts"]
  end

  WEB --> PLUGINS
  PLUGINS --> DOCS
  PLUGINS --> SYS
  PLUGINS --> AUTH
  PLUGINS --> USERS
  PLUGINS --> REPORTS
  AUTH --> FACT
  USERS --> FACT
  REPORTS --> FACT
  FACT --> SVC
  SVC --> PRISMA
  SVC --> HASH
  SVC --> JWT
  SVC --> QUEUE
  PRISMA --> PG
  QUEUE -->|QUEUE_DRIVER=memory, setImmediate in API| SVC
  QUEUE -->|QUEUE_DRIVER=bullmq| REDIS
  REDIS --> RW
  RW --> SVC
```

**Design choices in this tree:**

- **Modular monolith, not microservices.** Bounded contexts live in one process so
  they can be extracted later ([ADR-001](docs/DECISIONS.md)).
- **Local factories, no global DI container.** Each `make*Service` constructs the
  graph for that request ([ADR-004](docs/DECISIONS.md)).
- **`auth` may import the `users` repository interface.** `users` and `reports`
  must not import each other or `auth` (dependency-cruiser).
- **Queue and token revocation are independent drivers.** Omitting
  `TOKEN_REVOCATION_DRIVER` follows `QUEUE_DRIVER` (`bullmq` → Redis)
  ([`.env.example`](.env.example)).
- **Memory queue is not durable.** With `QUEUE_DRIVER=memory`, `POST /reports/`
  schedules `processNextReportJob` in-process via `setImmediate`. Use BullMQ plus
  the worker before relying on jobs across processes
  ([ADR-006](docs/DECISIONS.md)).

Full ADRs: [docs/DECISIONS.md](docs/DECISIONS.md). Module recipe:
[docs/MODULES.md](docs/MODULES.md).

## Tech Stack

Verified from [`package.json`](package.json), [`docker-compose.yml`](docker-compose.yml),
and the adapters under `src/`.

| Layer                 | Technology                                                                                                                 |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Runtime               | Node.js `>=22` ([`.nvmrc`](.nvmrc) `22`), TypeScript `^7`, ESM (`"type": "module"`), path alias `@/*`                      |
| HTTP                  | Fastify `^5`, `fastify-type-provider-zod`, `@fastify/swagger` + `@fastify/swagger-ui` (`/docs` when `NODE_ENV !== "test"`) |
| Validation / contract | Zod `^4`, committed OpenAPI 3.0.3 at [`openapi/openapi.json`](openapi/openapi.json)                                        |
| Security plugins      | `@fastify/cors`, `@fastify/helmet` (CSP in production), `@fastify/rate-limit` (process-local)                              |
| Persistence           | Prisma `^7` with `@prisma/adapter-pg` and `pg`; PostgreSQL **15** Alpine in Compose                                        |
| Auth                  | `jsonwebtoken`; Argon2id default (`argon2`), optional `bcrypt` via `HASH_ALGORITHM`                                        |
| Queue / Redis         | `bullmq`, `ioredis`; in-memory queue for local `QUEUE_DRIVER=memory`                                                       |
| Observability         | `@opentelemetry/api` helper only; JSON `/metrics` counters in-process                                                      |
| Quality               | Vitest, dependency-cruiser, ESLint (root config; `src/` ignored), Prettier, Husky + lint-staged                            |
| Tooling               | `tsx`, `tsc-alias`, `dotenv`, Prisma CLI                                                                                   |

Compose also runs **Redis 7** Alpine. The API image is **Node 22** Alpine
([`Dockerfile`](Dockerfile)).

## Quick Start

**Prerequisites:** Node.js 22 and npm, plus Docker Compose for PostgreSQL.

```bash
npm install
npm run setup
npm run dev
```

`npm run setup` copies `.env` from [`.env.example`](.env.example) when missing,
replaces the documented demo JWT secrets, starts Postgres, generates the Prisma
client, migrates, and seeds the default tenant. The API listens on
`http://localhost:3333` (`PORT` default `3333`, host `0.0.0.0`).

```bash
curl -s http://localhost:3333/health
# {"status":"ok"}

curl -s http://localhost:3333/ready
# {"status":"ready"}
```

`GET /ready` runs `SELECT 1` against PostgreSQL and returns `503` with
`{"status":"not_ready","message":"Database is unavailable"}` if the database is
down. OpenAPI UI: `http://localhost:3333/docs`.

Manual equivalent (PowerShell: `Copy-Item .env.example .env`):

```bash
cp .env.example .env
docker compose up -d postgres
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

Keep `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` / `POSTGRES_HOST_PORT`
aligned with `DATABASE_URL`. `npm run db:check-env` fails fast on drift (a common
Prisma `P1000` cause). Skip seed and `POST /users/` returns `404` Tenant not found.

Longer first-day notes: [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

## Usage

Register, login, and call a protected route (seeded tenant id shown; the header is
optional and defaults to `DEFAULT_TENANT_ID`):

```bash
curl -s -X POST http://localhost:3333/users/ \
  -H "Content-Type: application/json" \
  -H "x-tenant-id: 00000000-0000-4000-8000-000000000001" \
  -d '{"name":"John Doe","email":"john@example.com","password":"supersecret"}'
# 201 {"id":"<uuid>","email":"john@example.com","name":"John Doe"}

curl -s -X POST http://localhost:3333/auth/login \
  -H "Content-Type: application/json" \
  -H "x-tenant-id: 00000000-0000-4000-8000-000000000001" \
  -d '{"email":"john@example.com","password":"supersecret"}'
# 200 {"accessToken":"...","refreshToken":"...","user":{"id":"<uuid>","name":"John Doe"}}

curl -s http://localhost:3333/users/me \
  -H "Authorization: Bearer ACCESS_TOKEN"
# 200 {"id":"<uuid>","email":"john@example.com","name":"John Doe","tenantId":"00000000-0000-4000-8000-000000000001"}
```

Validation on register: name ≥ 5 characters, password ≥ 8, email format. Login
password body allows ≥ 6 characters. Duplicate email in the same tenant maps to
`400` (`User already exists` or Prisma `P2002` → `Resource already exists`).

Create and list reports (Bearer required). With the default memory queue, the
API processes the job in-process via `setImmediate` after create:

```bash
curl -s -X POST http://localhost:3333/reports/ \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Monthly revenue"}'
# 201 {"id":"<uuid>","title":"Monthly revenue","status":"PENDING","tenantId":"..."}

curl -s "http://localhost:3333/reports/?page=1&limit=10" \
  -H "Authorization: Bearer ACCESS_TOKEN"
# 200 {"data":[{...}],"meta":{"page":1,"limit":10,"total":1,"totalPages":1}}
```

Report `title` minimum length is 3. List query: `page` ≥ 1 (default 1), `limit`
1–100 (default 20). Status enum: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`.

Refresh rotates the refresh JTI and returns a new pair. Logout revokes the access
JTI (and the refresh JTI when the body includes `refreshToken`) and returns
**204**:

```bash
curl -s -X POST http://localhost:3333/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"REFRESH_TOKEN"}'

curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3333/auth/logout \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"REFRESH_TOKEN"}'
# 204
```

### Production-style queue locally

```bash
docker compose up -d postgres redis
# .env: QUEUE_DRIVER=bullmq
npm run dev
npm run dev:worker   # separate terminal — tsx watch src/workers/reports.worker.ts
```

Full Compose profile (API + worker images, `NODE_ENV=production`,
`QUEUE_DRIVER=bullmq`). Production env validation **rejects** the documented demo
JWT secrets and wildcard CORS — set unique `JWT_SECRET` and `JWT_REFRESH_SECRET`
in `.env` first (Compose refuses to start the profile without them):

```bash
docker compose --profile full up -d --build
```

### HTTP API

| Method | Path            | Auth                   | Notes                                                                   |
| ------ | --------------- | ---------------------- | ----------------------------------------------------------------------- |
| `GET`  | `/health`       | no                     | `{"status":"ok"}` — process up                                          |
| `GET`  | `/ready`        | no                     | Postgres connectivity; `503` if down                                    |
| `GET`  | `/metrics`      | no                     | `service`, `totalRequests`, `totalErrors`, `uptimeSeconds`, `startedAt` |
| `GET`  | `/docs`         | no                     | Swagger UI (not registered when `NODE_ENV=test`)                        |
| `POST` | `/users/`       | `x-tenant-id` optional | Register; `201`                                                         |
| `GET`  | `/users/me`     | Bearer                 | Profile                                                                 |
| `POST` | `/auth/login`   | `x-tenant-id` optional | Access + refresh                                                        |
| `POST` | `/auth/refresh` | body `refreshToken`    | Rotation                                                                |
| `POST` | `/auth/logout`  | Bearer                 | `204`; optional body `refreshToken`                                     |
| `POST` | `/reports/`     | Bearer                 | Enqueue `process-report`; `201`                                         |
| `GET`  | `/reports/`     | Bearer                 | Paginated list                                                          |

Domain errors map in [`errorHandler.ts`](src/shared/infra/http/errorHandler.ts):
Zod → `400`, `UnauthorizedError` → `401`, `ResourceNotFoundError` → `404`,
`AppError` → `400`, Prisma `P2002` → `400`, database down → `503`. Unhandled
errors log internally and return `500` `{"message":"Internal server error"}`.
Authorization headers are redacted from logs. Request ids are UUIDs (`x-request-id`
or generated).

Contract workflow: [docs/CONTRACTS.md](docs/CONTRACTS.md).

## Configuration

Application variables are validated in
[`src/shared/infra/env/index.ts`](src/shared/infra/env/index.ts). Compose bootstrap
vars (`POSTGRES_*`) are read by Docker and `npm run db:check-env`, not by that
Zod schema.

| Variable                                                                  | Required      | Role                                                                                                                                   |
| ------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`                                                                | no            | `development` (default), `production`, `test`                                                                                          |
| `PORT`                                                                    | no            | Listen port, default `3333`                                                                                                            |
| `DATABASE_URL`                                                            | yes           | Prisma/pg connection URL                                                                                                               |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST_PORT` | local Compose | Must match `DATABASE_URL` user/password/db/port                                                                                        |
| `JWT_SECRET`                                                              | yes           | Access-token secret, ≥ 32 chars; demo value rejected in production                                                                     |
| `JWT_REFRESH_SECRET`                                                      | production    | Refresh-token secret; independent, non-demo. If omitted outside production, derived as `JWT_SECRET` + `-refresh`                       |
| `DEFAULT_TENANT_ID`                                                       | no            | Seeded tenant UUID, default `00000000-0000-4000-8000-000000000001`                                                                     |
| `QUEUE_DRIVER`                                                            | no            | `memory` (default) or `bullmq`                                                                                                         |
| `TOKEN_REVOCATION_DRIVER`                                                 | no            | `memory` or `redis`. If omitted: `redis` when `QUEUE_DRIVER=bullmq`, else `memory`                                                     |
| `REDIS_URL`                                                               | no            | Default `redis://localhost:6379`                                                                                                       |
| `HASH_ALGORITHM`                                                          | no            | `argon2` (default) or `bcrypt`                                                                                                         |
| `CORS_ORIGIN`                                                             | no            | Comma-separated allowlist. Zod default `*`; [`.env.example`](.env.example) uses `http://localhost:3000`. `*` is rejected in production |
| `RATE_LIMIT_MAX`                                                          | no            | Default `100`                                                                                                                          |
| `RATE_LIMIT_WINDOW_MS`                                                    | no            | Default `60000`                                                                                                                        |
| `OTEL_ENABLED`                                                            | no            | `true` / `false`, default `false`                                                                                                      |
| `OTEL_SERVICE_NAME`                                                       | no            | Default `ts-monolith`                                                                                                                  |

Production also requires TLS on `DATABASE_URL` (`sslmode=require`, `verify-ca`,
`verify-full`, or `ssl=true`), except Compose hostname `postgres`. Demo
`user`/`password` @ `localhost` is rejected in production.

Test-only flags (not in the env schema): `E2E_TESTS=true` runs the DB happy path;
`REDIS_TESTS=true` runs the BullMQ integration spec. Both are set in
[`.github/workflows/ci.yml`](.github/workflows/ci.yml). The memory worker reads
optional `WORKER_POLL_INTERVAL_MS` (default `1000`).

Matrix and secret layout: [docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md).

## Project Structure

```text
src/
├── modules/
│   ├── auth/          # login, refresh, logout (uses users repository interface)
│   ├── users/         # register, profile
│   └── reports/       # create, list, process-report job
├── shared/
│   ├── core/          # AppError, pagination
│   ├── providers/     # hash, JWT, revocation stores
│   └── infra/         # env, Prisma, HTTP, queue, observability
└── workers/
    └── reports.worker.ts
prisma/                # migrations + seed.ts
openapi/openapi.json   # committed Fastify contract
docs/                  # setup, ADRs, security, ops
scripts/               # setup, scaffold, OpenAPI export, db env check
```

Each product module follows `http/` (routes + Zod DTOs) → `services/` →
`repositories/` (interface + Prisma + in-memory) → `factories/`. `auth` has no
`domain/` or repository of its own. Scaffold a new bounded context:

```bash
npm run scaffold:module -- billing
```

Then register the route in [`src/shared/infra/http/app.ts`](src/shared/infra/http/app.ts)
and export OpenAPI. The scaffolder does not edit the Prisma schema
([docs/MODULES.md](docs/MODULES.md)).

## Development and Testing

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) uses Node 22, Postgres
15, Redis 7, `npm ci`, `npm audit --omit=dev --audit-level=high`,
`npm run db:generate`, `npx prisma validate`, `npx prisma migrate deploy`, then:

```bash
npm run typecheck
npm run openapi:check
npm run lint
npm test
```

Local `npm test` skips the DB e2e and Redis specs unless `E2E_TESTS=true` and
`REDIS_TESTS=true` (both are set in CI).

| Script                                     | What it runs                                              |
| ------------------------------------------ | --------------------------------------------------------- |
| `npm run setup`                            | Local `.env`, Postgres, generate, migrate, seed           |
| `npm run dev`                              | `tsx watch src/shared/server.ts`                          |
| `npm run dev:worker`                       | `tsx watch src/workers/reports.worker.ts`                 |
| `npm run build`                            | `tsc && tsc-alias` → `dist/`                              |
| `npm start`                                | `node dist/shared/server.js`                              |
| `npm run start:worker`                     | `node dist/workers/reports.worker.js`                     |
| `npm test`                                 | Vitest unit + HTTP integration (`src/**/*.spec.ts`)       |
| `npm run test:e2e`                         | Register → login → profile → reports against Postgres     |
| `npm run lint`                             | ESLint + `lint:architecture`                              |
| `npm run openapi:export` / `openapi:check` | Write/diff [`openapi/openapi.json`](openapi/openapi.json) |
| `npm run db:generate`                      | `prisma generate`                                         |
| `npm run db:migrate`                       | `db:check-env` + `prisma migrate dev`                     |
| `npm run db:migrate:deploy`                | `db:check-env` + `prisma migrate deploy`                  |
| `npm run db:seed`                          | Upsert default tenant                                     |
| `npm run scaffold:module`                  | Bounded-context skeleton                                  |

Pre-commit (Husky): `npm run typecheck` and lint-staged Prettier. Layers and
tenant-isolation expectations: [docs/TESTING.md](docs/TESTING.md). Production
runbook: [docs/OPERATIONS.md](docs/OPERATIONS.md). Example one-shot migrate job:
[docs/examples/migrate.github-actions.yml](docs/examples/migrate.github-actions.yml).

## Documentation

| Document                                           | What it is                                                                    |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Clone → running API                                                           |
| [docs/FORKING.md](docs/FORKING.md)                 | Rename `ts-monolith`, tenancy, what to keep                                   |
| [docs/SECURITY.md](docs/SECURITY.md)               | Auth, tenancy, CORS, rate limit — building blocks, not a product threat model |
| [docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md)       | Env matrix, TLS, secrets                                                      |
| [docs/CONTRACTS.md](docs/CONTRACTS.md)             | OpenAPI export and frontend sync                                              |
| [docs/TESTING.md](docs/TESTING.md)                 | Unit, HTTP, e2e, isolation                                                    |
| [docs/OPERATIONS.md](docs/OPERATIONS.md)           | Compose full profile, migrate-once, probes                                    |
| [docs/MODULES.md](docs/MODULES.md)                 | `scaffold:module` and next steps                                              |
| [docs/DECISIONS.md](docs/DECISIONS.md)             | ADRs 001–012                                                                  |
| [docs/RULEBOOK.md](docs/RULEBOOK.md)               | Monolith-specific smells and practices                                        |

There is no root `CONTRIBUTING.md` or `SECURITY.md`. Pull requests use
[`.github/pull_request_template.md`](.github/pull_request_template.md);
[`.github/CODEOWNERS`](.github/CODEOWNERS) assigns `@JordyNicholas`.

## Contributing

Issues and pull requests are welcome on this repository. Before opening a PR:

```bash
npm run typecheck
npm test
npm run lint
```

If you change route schemas, run `npm run openapi:export` and commit
`openapi/openapi.json`. If you change architecture or env, update
[docs/DECISIONS.md](docs/DECISIONS.md) and [`.env.example`](.env.example). Fork
checklist: [docs/FORKING.md](docs/FORKING.md).

## License

[MIT](LICENSE). Copyright (c) 2026 Jordy Nicholas.
