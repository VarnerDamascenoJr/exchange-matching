# Matching delivery and recovery

In one PostgreSQL transaction, the API reserves funds, creates a `QUEUED`
order and records a request to match it. This request is the **matching intent**.
The dispatcher uses the order ID as the BullMQ job ID and deletes the intent
once Redis acknowledges the job.

**Once the intent is gone, only Redis holds the job.** Review Redis persistence,
backups and eviction settings. No periodic scan recreates lost jobs.

## Diagnose a stuck order

Check the order and reservation in PostgreSQL, its `order_matching_outbox` row
and the job in the application's Redis queue `order-matching`. Inspect
`claimed_at`, `next_attempt_at`, `attempt_count` and `last_error` if the row exists.

| State | Action |
| --- | --- |
| Order has left `QUEUED` | Review its history. Never restore its intent. |
| Intent pending | Restore Redis connectivity and allow the retry deadline or claim lease to expire. |
| Job waiting, delayed or active | Restore workers and wait for processing or stalled-job recovery. Never delete active jobs. |
| Failed job | Fix the cause, then call `job.retry('failed')`. Adding the same ID leaves a retained failed job untouched. |
| Completed job with a queued order | Investigate. Stop all consumers and confirm inactivity before removing the retained job and restoring the intent. |
| Both intent and job missing | Confirm Redis job loss before recovery. |

Users can cancel active orders through `DELETE /orders/:id`. Never manually
credit wallets, change order status or flush the queue to repair an order.

## Restore lost jobs

1. Stop all API and worker processes. Preserve PostgreSQL and Redis data.
2. Review **every** queued order lacking an intent. The [repair script](../backend/scripts/restore-matching-intents.sql)
   selects across the whole database. It cannot check Redis or target a single order.

   ```sql
   SELECT o.id, o.sequence, o.side, o.remaining_amount, o.price, o.created_at
   FROM orders o
   WHERE o.status = 'QUEUED'
     AND NOT EXISTS (
       SELECT 1 FROM order_matching_outbox b WHERE b.order_id = o.id
     )
   ORDER BY o.sequence;
   ```

3. Check each ID in Redis. Proceed only if the entire batch needs recovery.
   Set `PGURL` to the reviewed database's libpq URL, omitting Prisma's
   `schema` parameter. Run the script from the repository root.

   ```bash
   psql "${PGURL:?Set PGURL to the reviewed database}" -v ON_ERROR_STOP=1 \
     -f backend/scripts/restore-matching-intents.sql
   ```

4. Keep dispatchers stopped. Repeat for each reviewed batch until zero rows are inserted.
   Each run inserts up to 100 missing intents in sequence order, leaving balances
   and statuses unchanged.
5. Restart the API and workers. Verify intents drain, orders leave `QUEUED` and
   [reservations](decimal-policy.md) match remaining active orders.

## Processing and retries

[Workers](../backend/src/queue/order-matching.worker.ts) set local and global
concurrency to one. A PostgreSQL transaction advisory lock serializes BTC/USD
matching even outside BullMQ. Concurrent submissions and retries can arrive out of order.

[Maker selection](../backend/src/matching/matching-order-book.service.ts)
considers other users' crossing orders by best price, then sequence. It waits
for each row lock and rechecks eligibility. A committed cancellation removes
that maker. A rollback preserves priority. Selection stops when executable
fills cover the taker or candidates run out. Order locks precede wallet updates.

| Failure | Behavior |
| --- | --- |
| Enqueue or intent deletion fails | Retry after two seconds. BullMQ deduplicates retained IDs. |
| Worker crashes | Uncommitted changes roll back together. Stalled-job recovery can redeliver, but matching skips orders that have left `QUEUED`. |
| Processing fails | Three attempts with exponential backoff starting at one second. On final failure, rejection releases reserved funds and completes the job. |
| Rejection fails or stall limit is reached | A failed job can leave funds reserved. Inspect promptly. BullMQ retains only the last 100 failed and 100 completed jobs. |
| Realtime publication fails | Retry after 2, 4, 8, 16, 32, then 60 seconds maximum. The tenth failure sends the event to dead letter. |

The API and worker poll both outboxes every two seconds and honor stored retry
deadlines. Producers time out Redis connections and commands after two seconds
and reconnect on retry. If releasing a claim fails, the batch continues and
the row becomes eligible again when its 30-second lease expires.

Pollers log errors and resume on the next cycle. Realtime cleanup retries
without overlapping runs. Shutdown drains claimed work and active cleanup
before disconnecting.

## Verification

From `backend/`, run the [pipeline suite](../backend/test/matching-pipeline.e2e-spec.ts)
with [isolated PostgreSQL and Redis](development.md#database-tests).

```bash
npm run test:e2e:database -- --runTestsByPath test/matching-pipeline.e2e-spec.ts
```

Allow several minutes for real worker crashes and stalled-job detection.
The suite also covers two workers, Redis outages, acknowledgement failures,
rollback, retry exhaustion, cancellation, replay and lost-job recovery.
