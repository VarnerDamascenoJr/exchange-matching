# Settlement and ledger tests

Send and read monetary values as **decimal strings**. Converting through
JavaScript `Number` or `parseFloat` can lose precision. The [frontend](../frontend/src/utils/decimal.ts)
estimates totals. The [backend](../backend/src/common/decimal.utils.ts) validates and settles orders.

## Order limits

Amounts, prices and balances use `DECIMAL(28,8)` with up to 20 integer digits
and eight fractional digits. Leading zeros do not count. The maximum is
`99999999999999999999.99999999`.

For both BUY and SELL, the minimum quantity is **0.00000001 BTC**. The price
and rounded limit cost must each reach **0.00000001 USD**. Invalid inputs
and zero or overflowing costs return HTTP 400 before funds are reserved.
For example, `0.5 × 0.00000001` rounds to zero and fails.

## Per-fill settlement

Both implementations use 56 significant digits for intermediate arithmetic.
`floor8` rounds nonnegative values down to eight places.

| Item | Calculation |
| --- | --- |
| Trade cost | `floor8(fillAmount × makerPrice)` USD |
| Maker fee (0.5%) | `floor8(grossReceived × 0.005)` |
| Taker fee (0.3%) | `floor8(grossReceived × 0.003)` |
| SELL reservation | Remaining BTC |
| BUY reservation | `floor8(remainingAmount × limitPrice)` USD |

The buyer pays fees in BTC and the seller in USD. Fees can round to zero.
If a fragment's cost rounds to zero, matching skips it without recording a
trade or charging fees. The remainder stays on the book until filled or cancelled.

For each BUY fill, [settlement](../backend/src/matching/trade-settlement.service.ts)
recomputes the reservation using the new remainder.

```text
reservation debit = previous reservation − new reservation
available USD refund = reservation debit − trade cost
```

The buyer keeps price improvement and rounding surplus. Cancellation or rejection
releases the remaining reservation, which can be zero. Insufficient funds or
a balance overflow rolls back the transaction.

## Market volume

Over 24 hours, BTC volume sums filled quantities. USD volume sums each rounded
cost before fees using `SUM(TRUNC(amount * price, 8))`. Two fills of
`0.1 × 0.33333333` contribute `0.03333333` each, or **0.06666666 USD**.

Frontend and backend tests use [shared cases](../shared/decimal-cases.json).
Reconcile legacy rounding discrepancies separately before reusing affected balances.

## Monetary invariants

The [sequence suite](../backend/test/monetary-invariants.e2e-spec.ts) checks
PostgreSQL after each operation. It replaces the two dispatchers to control
timing while keeping order, wallet, trade and outbox writes transactional.
[Pipeline tests](matching-recovery.md#verification) exercise delivery separately.

The [independent ledger](../backend/test/support/monetary-invariants.ts)
recomputes settlement from decimal strings using `BigInt`
units of 0.00000001. Integer division rounds down without calling production helpers.

```text
cost = amountUnits × priceUnits / 100000000
makerFee = receivedUnits × 5 / 1000
takerFee = receivedUnits × 3 / 1000
```

| Scope | Invariant |
| --- | --- |
| Fill | Distinct users, opposing orders, positive BTC and USD, maker price within both limits, correct fee asset, rate and amount. |
| Order | Original amount minus remainder equals total fills. Status agrees with the quantities. |
| Reservations | Sum remaining SELL quantities and individually rounded BUY limit costs for queued, open and partially filled orders only. |
| Wallet | Each component fits `DECIMAL(28,8)` and is nonnegative. Available equals opening balance plus receipts minus payments, fees and reservations, per asset. |
| Exchange | For BTC and USD separately, total available + reserved + fees equals the opening total. |

The [oracle tests](../backend/test/monetary-oracle.e2e-spec.ts) introduce
one-unit errors, duplicate fills, invalid fees and a credit to the wrong user
that still preserves the exchange total.

### Failure and concurrency checks

- Boundary cases cover multiple makers, price improvement, tiny remainders, zero fees, large values, insufficient funds and overflow.
- A database trigger fails the second fill. The first fill and realtime events must roll back. Retry settles once and replay leaves the ledger unchanged.
- Row locks and `pg_blocking_pids` establish the order of matching and cancellation for both taker sides. Concurrent cancellations release funds once.
- Each seed drives 64 operations across creation, processing, cancellation, rejection and replay. After processing queued orders and cancelling active ones, all reservations must be zero.

### Reproduce a failure

From `backend/`, run both suites with the [isolated runner](development.md#database-tests).

```bash
npm run test:e2e:database -- --runTestsByPath test/monetary-invariants.e2e-spec.ts test/monetary-oracle.e2e-spec.ts
```

Failures print the command trace and an unsigned 32-bit seed. Replace `1`
below with that seed. Defaults are `1`, `1592594996`, `12648430` and `4294967295`.

```bash
INVARIANT_SEED=1 npm run test:e2e:database -- --runTestsByPath test/monetary-invariants.e2e-spec.ts --testNamePattern 'generated operation'
```

Run the oracle tests alone without Docker.

```bash
RUN_DATABASE_E2E=false npm run test:e2e -- --runInBand --runTestsByPath test/monetary-oracle.e2e-spec.ts
```
