# Exchange Matching backend

A NestJS API and worker simulate a BTC/USD limit order exchange. PostgreSQL is
the source of truth for users, wallets, orders and trades; Redis supplies BullMQ
jobs and cross-process realtime events. The [project README](../README.md)
covers the frontend, API summary and full local environment.

## Architecture and order lifecycle

- `src/main.ts` starts the HTTP API and Socket.IO server. `src/worker.ts` starts
  the separate matching worker. Both need PostgreSQL and Redis.
- The API validates decimal inputs, reserves the buyer's USD or seller's BTC,
  creates a `QUEUED` order and records a matching intent in one transaction.
  A dispatcher publishes the intent to BullMQ using the order ID as the job ID.
- The worker matches eligible opposing orders by price and then order sequence,
  using the maker's price. A partially filled remainder stays on the book;
  otherwise an unmatched order becomes `OPEN`. A completed order is `FILLED`.
  Both BullMQ global concurrency and worker concurrency are one; a PostgreSQL
  advisory transaction lock also serializes matching outside the queue.
- An owner can cancel an active `QUEUED`, `OPEN` or `PARTIALLY_FILLED` order;
  cancellation releases its remaining reservation. Rejection after failed
  processing also releases the reservation when rejection succeeds.
- `WalletsService` owns reservation and release rules, while
  `WalletsRepository` applies balance updates and locking. Matching, trades,
  order persistence and realtime delivery have separate modules under `src/`.

## Amounts and fees

Amounts, prices and balances use `DECIMAL(28,8)` and are exchanged as decimal
strings. Costs and fees are rounded down to eight decimal places per fill.
Orders must have a positive rounded cost; zero-cost matching fragments are
skipped. Maker fees are 0.5% and taker fees are 0.3%, charged on the asset each
party receives. Buy reservations use the limit price and remaining quantity;
price improvement and rounding differences are returned to available USD.
See the [decimal and settlement policy](../docs/decimal-policy.md) for exact
rules, limits and examples.

## Delivery and retries

The matching outbox retains intents when Redis is unavailable and retries
failed dispatches after two seconds. BullMQ processing uses up to three
attempts with exponential backoff starting at one second. On the final failure
the worker attempts to reject a still-queued order and release its reservation;
a failed rejection or exhausted stalled job can require operator intervention.
Realtime outbox retries use delays of 2, 4, 8, 16, 32 and then 60 seconds, with
a dead-letter record after the tenth failed delivery. See
[matching delivery and recovery](../docs/matching-recovery.md) for guarantees,
limitations and the recovery procedure.

## Local setup

Requirements: Node.js 22.20.0, npm 10+, Docker and Docker Compose. From the
repository root, copy the example environment and start PostgreSQL and Redis:

```bash
cp .env.example .env
docker compose up -d
```

The example config uses `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`,
`REDIS_HOST`, `REDIS_PORT` and `PORT`. The API and worker load the root `.env`
when started from `backend`; exported environment variables take precedence.
From `backend`, install dependencies, generate the Prisma client and apply
migrations. Export the root values for the Prisma CLI in this shell:

```bash
cd backend
npm ci
npm run prisma:generate
set -a; . ../.env; set +a
npm run prisma:migrate:deploy
```

Start the API and worker in separate terminals from `backend`:

```bash
npm run start:api:dev
```

```bash
npm run start:worker:dev
```

The API defaults to `http://localhost:3000`. For compiled processes, run
`npm run build` first, followed by `npm run start:api:prod` and
`npm run start:worker` in separate terminals.

The optional `npm run prisma:seed` creates demonstration scenarios. **It
first deletes all users in the configured database**, with cascading related
data, and also interacts with the matching Redis queue. Use it only with
local disposable data and the intended database and Redis endpoints.

## Tests and checks

From `backend`:

```bash
npm run test -- --runInBand
npm run test:e2e -- --runInBand
npm run test:e2e:database
npm run lint
npm run build
```

The ordinary E2E command skips database-backed scenarios. The database E2E
runner needs Docker Compose and creates an isolated, temporary PostgreSQL and
Redis project, applies migrations and cleans up after the run. It can run a
specific suite, for example `npm run test:e2e:database -- pagination.e2e-spec.ts`.
See the [project test instructions](../README.md#tests) for isolation, cleanup,
runner tests and browser tests. `npm run lint` applies automatic fixes.

## Simulation limits

Login accepts a username without a password and creates a user with simulated
starter balances if necessary. This is a learning and demonstration system:
there are no real deposits, withdrawals or exchange integrations, and its
username-only authentication must not protect real accounts or funds.
