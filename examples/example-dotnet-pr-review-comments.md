# Example review: Release reserved stock when an order is cancelled

A review of the PR in `example-dotnet-pr-body.md`, posted as one review: the summary plus every inline comment together. Each inline comment starts with its label and sits on the line it is about.

## Inline comments

### Major

`src/Inventory/Reservations/OrderCancelledConsumer.cs:41`

> **Major:** The query loads every reservation for the order, including ones already `Released` by `ReleaseExpiredReservationsJob`. Their quantity is added back to `StockLevel.Available` a second time, so stock goes up by more than was ever reserved and checkout can oversell.

### Minor

`src/Inventory/Reservations/OrderCancelledConsumer.cs:58`

> **Minor:** `SaveChangesAsync()` is called without `context.CancellationToken`. On shutdown the save keeps running after MassTransit has given up on the message, so the redelivery can overlap it.

### Nit

`src/Inventory/Reservations/OrderCancelledConsumer.cs:64`

> **Nit:** The log message uses string interpolation, so `OrderId` ends up in the text instead of as a structured property you can query.

### Comment

`src/Inventory/Reservations/OrderCancelledConsumerDefinition.cs:19`

> **Comment:** After the last redelivery at 15 minutes the message goes to `order-cancelled_error`. Is anything alerting on that queue? If not, stock for those orders stays reserved until the nightly job.

## Summary: request changes

Round 1. The Major above blocks merge, so the review is submitted as **Request changes**.

> ## INV-238 review: Request changes
> Reviewed at `7c2e0d4`. 4 new comments: 1 Major, 1 Minor, 1 Comment, 1 Nit.
>
> ### Before approval
> Blocking:
> - [ ] Already-released reservations are released again and inflate available stock (my Major, line 41)
>
> Non-blocking:
> - [ ] Cancellation token not passed to `SaveChangesAsync` (my Minor, line 58)
>
> ### Blast radius: Critical
> The body says Critical too. My reasons:
> - Migration `20261217_AddProcessedMessages` creates a table and a unique index
> - Stock now changes on every `OrderCancelled` message, not only in the nightly job
>
> <details><summary>What the PR does</summary>
>
> - Releases reserved stock as soon as `OrderCancelled` arrives, instead of waiting for the nightly job
> </details>
>
> <!-- review: round=1 sha=7c2e0d4 -->

## Later round: correcting an earlier comment

In round 1 the reviewer asked for `ReleaseExpiredReservationsJob` to skip reservations already `Released`, and the author did that. In round 2 the reviewer's agent thinks the skip hides a real bug. It asked its user first, as the later-rounds rule says. The user picked **Raise it as a correction of my earlier comment**, so the comment links the earlier one and says it changes that advice:

`src/Inventory/Reservations/ReleaseExpiredReservationsJob.cs:33`

> **Major:** This corrects my [earlier comment](https://github.com/acme/inventory/pull/412#discussion_r1844210). Skipping `Released` rows is right, but the check runs before the row is locked. If the consumer releases the same reservation between the check and the save, both add the quantity back. My earlier suggestion didn't cover that race.

## Summary: approve with comments

Round 3. The author fixed both Majors and the Minor, and every thread is resolved. One new Nit and one Comment are left, so the review is submitted as **Approve** with its inline comments.

`src/Inventory/Reservations/ReleaseExpiredReservationsJob.cs:29`

> **Nit:** `FOR UPDATE SKIP LOCKED` is in a raw SQL string while the rest of the job uses LINQ, so it's easy to miss when the query changes.

`tests/Inventory.Tests/Reservations/ReleaseRaceTests.cs:12`

> **Comment:** This test runs the job and the consumer at the same time with a fixed seed. Does it fail on `main`? That would show it catches the race.

> ## INV-238 review: Approve
> Reviewed at `b52c7e0`, changes since `9a41f3e`: the race fix and its test. 2 new comments: 1 Comment, 1 Nit. Both Majors and the Minor are fixed.
>
> ### Blast radius: Critical
> Unchanged since round 1.
>
> <!-- review: round=3 sha=b52c7e0 -->

## Which verdict

| Comments in the review | Verdict |
|---|---|
| Any Major | Request changes |
| Minor, no Major | Reviewer's call: request changes or not |
| Only Nit and Comment, or none | Approve (with the comments) or comment; never request changes |
