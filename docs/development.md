# Development

Follow the [quick start](../README.md#quick-start) to install both packages.
Keep npm lifecycle scripts enabled for the [Deepmerge patch](dependency-security.md#deepmerge-patch).
The [API and worker configuration](../backend/src/config/config-module-options.ts)
uses exported variables first, then `backend/.env`, then the root `.env`.
Check `DATABASE_URL`, `REDIS_HOST`, `REDIS_PORT`, `PORT`, `JWT_SECRET` and
`JWT_EXPIRES_IN` against the [example](../.env.example).

The React client uses [one URL](../frontend/src/services/http.ts) for HTTP and
Socket.IO. To override `http://localhost:3000`, set `VITE_API_BASE_URL` in
`frontend/.env.local` or export it before starting Vite or building the app.

## Processes

Run commands in the directory shown. Use `npm run build` in each package for a compiled build.

| Process | Directory | Development | After build |
| --- | --- | --- | --- |
| [HTTP and Socket.IO](../backend/src/main.ts) | `backend/` | `npm run start:dev` | `npm run start:prod` |
| [Matching worker](../backend/src/worker.ts) | `backend/` | `npm run start:worker:dev` | `npm run start:worker` |
| [Web app](../frontend/src/main.tsx) | `frontend/` | `npm run dev` | `npm run preview` |

The API scripts delegate to `start:api:dev` and `start:api:prod`. Both the
API and worker need PostgreSQL for durable state and Redis for jobs and
realtime updates.

## Order lifecycle

1. The API validates the order, reserves funds and saves a `QUEUED` order
   and matching intent in one transaction.
2. The [worker](matching-recovery.md#processing-and-retries) matches at the
   maker's price. Unmatched orders become `OPEN`, partial fills leave a
   `PARTIALLY_FILLED` remainder and complete fills become `FILLED`.
3. Owners can cancel any active order. Cancellation and successful rejection
   release the remaining reservation. [WalletsService](../backend/src/wallets/wallets.service.ts)
   calculates reservations and releases. [WalletsRepository](../backend/src/wallets/wallets.repository.ts)
   handles locking and balance updates.

## API

Only health and login are public. Send the JWT as `Authorization: Bearer <accessToken>`
on other requests and in `auth.token` for Socket.IO.

| Request | Inputs and result |
| --- | --- |
| `GET /health` | Returns `{"status":"ok"}` for the API process. |
| `POST /auth/login` | `{"username":"alice"}` creates or reopens an account. Returns `accessToken`, `user` and `wallet`. |
| `GET /me` | Current profile |
| `GET /wallet` | Available and reserved BTC and USD |
| `POST /orders` | `{"side":"BUY","amount":"0.1","price":"10000"}` reserves USD and queues a buy. Use `SELL` to reserve BTC. |
| `DELETE /orders/:id` | Cancels your active order and releases its remaining reservation. |
| `GET /orders/active` | Your queued, open and partially filled orders |
| `GET /trades/history` | Your fills and fees |
| `GET /market/stats` | Last price, best bid and ask, 24-hour range and volumes |
| `GET /market/order-book` | Supply `side=BUY` or `side=SELL` to list price levels. Filter by exact `price` if needed. |
| `GET /market/matches` | All market fills |

Send [monetary values](decimal-policy.md) as strings. Usernames must
contain 1–50 characters after trimming.

Lists return `items` and `pagination`. Orders, history and matches accept an
`id` prefix. Missing or empty pagination values default to `page=1&pageSize=25`.
Supply each pagination parameter once, using digits only. Pages start at 1
and page sizes range from 1 to 100. Invalid or repeated pagination parameters
return HTTP 400. Both values and the offset must be safe JavaScript integers.

## Trading in the browser

- Click an ask to prefill **Buy** or a bid to prefill **Sell**. Review the amount, price and [estimated total](decimal-policy.md) before submitting.
- **Available** is spendable. **Reserved** backs active orders. **Total** adds both for each asset. Cancelling releases the unfilled portion.
- Market and account events refresh the order book, statistics, matches, wallet, active orders and trade history. Lists offer 10, 25, 50 or 100 rows per page.

## Local checks

Run backend checks from `backend/`.

```bash
npm run lint                 # applies ESLint fixes
NODE_ENV=test npm test -- --runInBand
npm run test:e2e -- --runInBand
npm run test:e2e:runner
npm run test:security:patch
npm run build
```

Run frontend checks from `frontend/`. Vitest covers forms, retries, expired sessions and decimal precision.

```bash
npm run lint
npm test -- --run
npm run build
```

## Database tests

From `backend/`, use the [isolated runner](../backend/scripts/run-database-e2e.mjs)
with local Docker on Linux, macOS or WSL. Ordinary E2E runs skip database scenarios.

```bash
npm run test:e2e:database
npm run test:e2e:database -- --runTestsByPath test/users.e2e-spec.ts
```

Tests delete fixtures. Each run creates a separate Compose project with
temporary PostgreSQL and Redis instances on loopback ports. The runner overrides
development settings, applies migrations and runs suites serially.
Setting `RUN_DATABASE_E2E=true` alone fails the
[isolation check](../backend/test/support/database-safety.cjs).

The runner cleans up on success, failure, SIGINT (130) or SIGTERM (143).
If cleanup fails, retry with the exact project and files it printed.

```bash
docker compose --project-name "<project>" --env-file "<env-file>" --file "<compose-file>" down --volumes
```

After SIGKILL or a host crash, use `docker ps -a --filter label=com.docker.compose.project`
to identify the abandoned `exchange-e2e-<run-id>` project before cleanup.

See [monetary sequences](decimal-policy.md#monetary-invariants) and
[worker recovery](matching-recovery.md) for focused tests.

## Browser tests

From `frontend/`, run Playwright against an isolated database and fresh API,
worker and Vite processes. The [trading journey](../frontend/e2e/exchange.spec.ts)
checks two users' balances through fills and cancellation. The [mobile test](../frontend/e2e/mobile-layout.spec.ts)
checks form and table layout.

```bash
npm --prefix ../backend run build
npx playwright install chromium
npm run test:e2e
```

On Linux, use `npx playwright install --with-deps chromium` for system dependencies.
To use installed Chrome, run `PLAYWRIGHT_BROWSER_CHANNEL=chrome npm run test:e2e`.

Open the HTML report with `npx playwright show-report`. Failure screenshots and
traces are in `test-results/`. [CI](../.github/workflows/ci.yml) keeps these
and `playwright-report/` for seven days on failure.
