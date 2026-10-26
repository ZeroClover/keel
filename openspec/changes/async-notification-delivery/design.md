## Context

See proposal.md → Why for the problem. Facts the design depends on:

- `cmd/keel/main.go` builds a single dispatcher: it registers the auditor (`main.go:125-126`), creates `ctx` with `defer cancel()` (`main.go:129-130`), configures `Attempts: 10` and `NOTIFICATION_LEVEL` (`main.go:132-148`), and passes the dispatcher to both providers as a `notification.Sender`. `Configure` unregisters senders that are not configured before any provider starts, so the sender set is fixed by the time the first event is sent.
- Providers call `Send` from their event loops: the Kubernetes and Helm 3 providers each run one loop goroutine (`provider/kubernetes/kubernetes.go:294-311`, `provider/helm3/helm3.go:241-256`) fed by a 100-slot channel; `Submit` blocks when that channel is full.
- The `notifications` spec pins nothing about delivery except the sentence this change rewrites; `image-update-pipeline` pins the provider constructors to `notification.Sender`, so the `Sender` interface and `notification.New(ctx)` keep their signatures.
- The auditor (`extension/notification/auditor/auditor.go:32-46`) is the only caller of `store.CreateAuditLog` in non-test code; `/v1/audit` and `/v1/stats` only read.
- `util/stopper` is imported only by `extension/notification/notification.go:10`.

## Goals / Non-Goals

**Goals:**

- `Send` never blocks the provider loops and never lets one sender affect another (spec: Non-Blocking Notification Dispatch, Independent Per-Sender Delivery).
- Keep the existing retry policy per event and the existing level filtering.
- Remove the recursive read lock.

**Non-Goals:**

- No configuration for queue size, attempts or backoff; no per-sender settings.
- No draining or persisting of queued notifications at shutdown.
- No change to sender implementations, their error handling or their logging (that is `harden-notification-senders-and-credential-logs`).
- No change to the SQLite store or its connection settings.
- No cleanup of provider code that inspects `Send`'s error.

## Decisions

1. **One worker goroutine and one buffered channel per sender, created on first use (upstream `71835318`).** `Send` copies the registry with `Senders()`, then for each sender gets or creates its worker under a dispatcher-owned mutex and does a non-blocking channel send. The worker loops on `select { case ev := <-queue: deliver(ev); case <-ctx.Done(): return }`. One deviation from upstream: `deliver` returns without calling the sender when `ctx.Err() != nil`, checked immediately before every `sender.Send(event)` call, i.e. after any backoff wait, including when its timer case won. Without it, a cancelled worker whose queue is non-empty (or whose backoff timer fires together with cancellation) can still start a delivery, because `select` picks randomly among ready cases; the spec requires that no new attempt starts after cancellation. A sender call already running is not interrupted: `Sender.Send` takes no context, so the worker exits after that call returns.
   - Alternative: a goroutine per event per sender. Rejected: unbounded goroutines during an outage and no ordering between a sender's "preparing" and "updated" messages.
   - Alternative: one shared queue and worker for all senders. Rejected: a failing sender would again delay every other sender.
   - Alternative: start workers in `Configure`. Rejected: `RegisterSender` may be called after `Configure` (the package tests do this), and lazy creation costs nothing.

2. **Queue capacity 100, drop the new event when full.** `senderQueueSize = 100` is a constant, as upstream. Blocking `Send` when the queue is full would bring back the provider stall this change removes; dropping the oldest event needs extra bookkeeping for no clear gain. Each drop logs a warning with the sender and notification name.

3. **Same retry policy, moved into the worker.** Per event: up to `Config.Attempts` attempts, `timeutil.ExpBackoff` from 1 s, cap `notifierMaxBackOff` (15 min). The wait is `select { case <-time.After(backOff): case <-ctx.Done(): return }`, which replaces `stopper.Sleep`; `util/stopper/` then has no importer and is deleted (upstream kept the orphan; the fork has no reason to). Giving up is logged at `Warn` instead of today's `Info`, because the event is now dropped silently from the provider's point of view. Retries block that sender's later events (head-of-line); this keeps per-sender order, and while an endpoint is down the later events would fail too.

4. **`Send` always returns `nil`; the `Sender` interface stays.** The dispatcher still implements `notification.Sender` for the providers. `provider/kubernetes/kubernetes.go:423-432` logs "got error while sending notification" when `Send` returns an error; after this change that branch is unreachable with the real dispatcher. It is kept because the providers are written against the `Sender` interface, which still returns `error` (individual senders and test fakes do return one); removing the check would change no behavior, and the brief asks for restraint here.

5. **Locking.** `Send` holds no registry lock while delivering: the registry `RWMutex` is held only inside `Senders()` while copying the map, so the nested `RLock` disappears. The worker map has its own `sync.Mutex`. `UnregisterSender` deletes from the registry, then deletes and cancels the worker; no lock is held while a sender's `Send` runs. A `Send` that copied the registry just before a concurrent `UnregisterSender` could recreate a worker for the removed sender; in Keel unregistering happens only in `Configure`, before any event, so this window is not reachable and is accepted, as upstream.

6. **No drain at shutdown.** The only cancellation is `defer cancel()` in `main`, which runs after `g.Run()` returns; the interrupt handler only catches `os.Interrupt` (`main.go:234`), so on SIGTERM the process exits without running it. Today an in-progress retry series is lost the same way. A drain would need a shutdown hook with a deadline and still could not cover SIGTERM; it is not worth the complexity. The spec states that queued notifications are not guaranteed at shutdown.

7. **SQLite: no persistence change.** Write concurrency goes down, not up:
   - Before: the auditor wrote on whichever provider loop called `Send`, so the Kubernetes and Helm 3 loops could insert at the same time.
   - After: all audit inserts run on the auditor's single worker, one at a time. Readers (`/v1/audit`, `/v1/stats`) are unchanged.
   - The store uses SQLite's default rollback journal with no `busy_timeout` and `SetMaxOpenConns(40)` (`pkg/store/sql/sql.go:75,88`). A commit that overlaps a reader can fail with `SQLITE_BUSY`; that exposure exists today and this change does not widen it. An error returned by `CreateAuditLog` is retried by the auditor's worker like any sender failure, now without holding up the provider.
   - Pre-existing and out of scope: `CreateAuditLog` ignores the `tx.Commit()` error (`pkg/store/sql/audit.go:23`), so a busy commit is reported as success and is not retried. If the busy window ever needs closing, the one-line fix is `?_pragma=busy_timeout(5000)` on the SQLite DSN (`modernc.org/sqlite` strips the query from a plain path, `sqlite.go:830-841` in v1.36.3) plus checking the commit error. Neither is needed for this change.

## Risks / Trade-offs

- [Notifications and audit rows can be lost: queue full, attempts exhausted, or shutdown] → queue-full drops and exhausted retries are logged at `Warn` with the sender and notification name; events discarded at shutdown are not logged (the process is exiting), and the spec states that loss. Previously the same outages stalled updates instead.
- [A down sender with 10 attempts spends about 511 s of backoff per event, so its queue fills after a burst and later events are dropped for it] → only that sender is affected; the auditor and other senders keep up.
- [Audit rows appear slightly after the update instead of before the provider continues] → the UI and API read `audit_logs` without assuming synchronous writes; `CreatedAt` is set when the row is inserted, as today.
- [Unit tests depend on real time: the first backoff is 1 s] → tests keep `Attempts` at 1–3 and wait with timeouts of a few seconds; no injectable clock is added.

## Migration Plan

No data or configuration migration. Rollback is reverting the commit.
