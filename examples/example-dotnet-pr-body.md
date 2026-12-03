# Release reserved stock when an order is cancelled

Closes INV-238.

## Summary

Cancelling an order left its stock reserved until the nightly cleanup job ran, so popular items showed as sold out for up to 24 hours. Inventory now releases the reservation as soon as Orders publishes `OrderCancelled`.

- New MassTransit consumer `OrderCancelledConsumer` in `src/Inventory/Reservations/`. It loads the reservations for the order, sets them to `Released`, and adds the quantity back to `StockLevel.Available`, all in one `SaveChangesAsync`.
- The consumer is idempotent. A new unique index on `inventory.processed_messages (message_id)` (migration `20261217_AddProcessedMessages`) blocks a second run of the same message. A duplicate delivery logs at Debug and returns.
- Retries: 3 immediate attempts, then redelivery at 1, 5 and 15 minutes. After that the message goes to `order-cancelled_error`. `DbUpdateConcurrencyException` on `StockLevel` (row version) counts as retryable. `ReservationNotFoundException` does not.
- Publishing goes through the EF Core transactional outbox Orders already uses, so the event is only sent if the cancel commits.
- The nightly `ReleaseExpiredReservationsJob` stays. It now only catches reservations whose order never got a cancel event.

## Blast radius: Critical

- **Critical**: migration `20261217_AddProcessedMessages` creates one table and a unique index. Additive, no backfill. `Down()` drops the table.
- **High**: new message consumer on the `order-cancelled` queue. It changes `StockLevel.Available`, which checkout reads to decide whether an item can be added to the cart. A bug here can oversell or block sales.
- **High**: new `ProcessedMessageConfiguration` in the shared `InventoryDbContext`.
- **Medium**: `ReleaseExpiredReservationsJob` now skips reservations already in `Released`. Same pattern as before, one extra `Where`.

## Tests

![tests: 304 passed, 0 failed, 0 skipped](https://img.shields.io/badge/tests-304%20passed%20%C2%B7%200%20failed%20%C2%B7%200%20skipped-brightgreen) ![new tests: +16](https://img.shields.io/badge/new%20tests-%2B16-blue)

Measured on `7c2e0d4`.

## Coverage

![line coverage: 84.0% → 84.6%](https://img.shields.io/badge/line-84.0%25%20%E2%86%92%2084.6%25-brightgreen) ![branch coverage: 76.1% → 77.0%](https://img.shields.io/badge/branch-76.1%25%20%E2%86%92%2077.0%25-brightgreen) ![changed files: 97.1% line](https://img.shields.io/badge/changed%20files-97.1%25%20line-brightgreen)

Uncovered changed lines:
- `src/Inventory/Reservations/OrderCancelledConsumer.cs:71`: the log line for a reservation already in `Released` that has no `processed_messages` row. That only happens if someone edits the table by hand.

### Risk hotspots (CRAP)

![CRAP max: 9.8 (limit 30)](https://img.shields.io/badge/CRAP%20max-9.8%20%28limit%2030%29-brightgreen)

No changed method is over the limit. The three highest:

| Method | CRAP | Complexity | Coverage |
|---|---|---|---|
| `OrderCancelledConsumer.Consume` | 9.8 | 8 | 92% |
| `ReleaseExpiredReservationsJob.ExecuteAsync` | 6.1 | 6 | 95% |
| `StockLevel.Release` | 2.0 | 2 | 100% |

### Mutation testing (Stryker.NET)

![mutation: 93%, 65 killed, 4 survived, 1 no coverage](https://img.shields.io/badge/mutation-93%25%20%C2%B7%2065%20killed%20%C2%B7%204%20survived%20%C2%B7%201%20no%20coverage-brightgreen)

Run on `tests/Inventory.Tests`, changed files only (`--since:main`). Survivors:
- `OrderCancelledConsumer.cs:58`, `:64`, `:71` and `ReleaseExpiredReservationsJob.cs:42`: string mutations in log messages. No test asserts on log text, so they can stay.

A first run also had a survivor that flipped `>=` to `>` in the redelivery count check (`OrderCancelledConsumer.cs:33`). `MovesToErrorQueue_AfterThirdRedelivery` now kills it.

### Slopwatch

![slopwatch: 1 warning](https://img.shields.io/badge/slopwatch-1%20warning-yellow)

```
tests/Inventory.Tests/Reservations/OrderCancelledConsumerTests.cs(112,9): warning SW004: Test uses Task.Delay(1500) which may indicate a timing-dependent test
```

The redelivery test waits 1.5 s for the consumer to run. I'll replace the delay with `await harness.Consumed.Any<OrderCancelled>()` before merge.

Measured on `7c2e0d4`.

## How to try it

In the shop, cancelling an order now puts its items back on sale right away.

1. Open a product with low stock, for example "Test Mug" with 5 in stock.
2. Order 2 of them. The product page now says 3 in stock.
3. Go to My orders and cancel that order.
4. Refresh the product page. It says 5 in stock again within a couple of seconds. Before this change it stayed at 3 until the next morning.
5. In the admin panel, Inventory → Reservations shows the reservation as Released, with the cancel time.

## Rollout

Deploy Inventory first so the consumer exists before any new events arrive. Orders already publishes `OrderCancelled`, and the queue holds anything sent before the deploy. Watch the `order-cancelled_error` queue depth after release.

## Self-review

Approve, blast radius Critical. One Minor left open: the redelivery test waits on `Task.Delay(1500)` (see Slopwatch). I'll swap it for the harness wait before merge.
