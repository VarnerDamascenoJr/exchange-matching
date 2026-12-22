# Exchange Matching

A local BTC/USD exchange with limit orders, partial fills and live market updates.
The NestJS API reserves funds in PostgreSQL and queues orders in Redis.
A BullMQ worker matches orders by best price, then order sequence.
The API streams updates to the React client over Socket.IO.

**Demo accounts use only a username.** Anyone who knows a username can access
that account. New accounts start with 100 simulated BTC and 100,000 simulated USD.
The app has no deposits, withdrawals or external exchange connections.

## Quick start

Use Node.js 22 (22.20.0 recommended), npm 10+ and Docker Compose with
`up --wait`. Run these commands from the repository root in Bash or Zsh.

```bash
cp -n .env.example .env
docker compose up -d --wait
npm --prefix backend ci
npm --prefix frontend ci
npm --prefix backend run prisma:generate
```

Apply migrations to your local database. Check `DATABASE_URL` first and only
source a trusted root `.env` in the [example format](.env.example).

```bash
(
  . ./.env || exit 1
  export DATABASE_URL
  npm --prefix backend run prisma:migrate:deploy
)
```

> **Optional demo data.** The [seed script](backend/prisma/seed.ts) **deletes all
> users, wallets, orders and trades** before loading examples. Only run
> `npm --prefix backend run prisma:seed` on a disposable database with Redis
> available and the API and worker stopped.

Start each process in a separate terminal from the repository root.

| Process | Command | Address or queue |
| --- | --- | --- |
| API | `npm --prefix backend run start:dev` | [Health check](http://localhost:3000/health) |
| Matching worker | `npm --prefix backend run start:worker:dev` | BullMQ queue `order-matching` |
| Web app | `npm --prefix frontend run dev` | [localhost:5173](http://localhost:5173) |

## Try a trade

On an empty book, sell **0.1 BTC at 10,000 USD**. Wait for the ask to appear.
In a private browser window, sign in with another username, click the ask
and submit the prefilled buy order. The buyer receives **0.0997 BTC** and
the seller receives **995 USD** after fees. Check both wallets and trade histories.

## Guides

- [Development](docs/development.md) — configuration, [API routes](docs/development.md#api) and tests
- [Settlement](docs/decimal-policy.md) — fees, rounding, refunds and [ledger checks](docs/decimal-policy.md#monetary-invariants)
- [Matching recovery](docs/matching-recovery.md) — retries, stuck orders and lost Redis jobs
- [Dependency security](docs/dependency-security.md) — audit history, npm overrides and the local patch
