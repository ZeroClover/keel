## Why

Notification delivery runs synchronously on the provider event loops, so one slow or unreachable sender stalls image updates and can starve the other senders. `DefaultNotificationSender.Send` (`extension/notification/notification.go:122-174`) walks the senders one after another and, for each, retries up to `Config.Attempts` (10, `cmd/keel/main.go:145`) with exponential backoff (1 s doubling, cap 15 min) by sleeping on the calling goroutine (`notification.go:146-157`). The callers are the provider loops themselves (`provider/kubernetes/kubernetes.go:347,381,408`, `provider/helm3/helm3.go:301,326,351`), so a down Slack/webhook endpoint holds an update for about 8.5 minutes of backoff (1+2+…+256 s) per notification, during which the provider's 100-slot event channel fills and `Submit` blocks triggers. When one sender exhausts its attempts, `Send` returns an error at `notification.go:142` and the remaining senders, including the auditor, never see the event (known issue "One sender failure stops the rest"). `Send` also takes `sendersM.RLock` (`notification.go:127`) and then calls `Senders()`, which takes the same read lock again (`notification.go:110`); a recursive `RLock` can deadlock when `RegisterSender`/`UnregisterSender` is waiting for the write lock, and the outer lock is held for the whole retry series.

Upstream fixed this in `71835318` ("fix(notification): avoid blocking update pipeline") with one worker and one bounded queue per sender. This change adopts that design for the fork.

## What Changes

- `Send` filters by `NOTIFICATION_LEVEL` as today, then enqueues the event on a per-sender FIFO queue (capacity 100) and returns `nil` immediately. It never waits for delivery and never returns a delivery error.
- Each registered sender gets one delivery worker goroutine, created on first use, that delivers its queue in order. The existing retry policy (`Config.Attempts` attempts, `timeutil.ExpBackoff` from 1 s, capped at 15 min) runs inside that worker, per event. Giving up on one event is logged as a warning and the worker moves on to the next event.
- A sender that is failing, retrying or blocked delays only its own queue; it does not block or delay delivery to any other sender, including the auditor, each of which is subject only to its own queue.
- When a sender's queue is full, the event is dropped for that sender only, with a warning naming the sender and notification.
- When the context passed to `notification.New` is cancelled, no new delivery attempt starts: a pending backoff is abandoned and queued events are discarded. A sender call already in progress is not interrupted (`Sender.Send` takes no context). Delivery of notifications still queued at shutdown is not guaranteed.
- `UnregisterSender` also stops that sender's worker.
- The nested `sendersM.RLock` in `Send` is removed; the registry lock is held only while copying the sender map.
- Observable consequences, stated explicitly:
  - **Behavior change**: `Send` always returns `nil`. The provider's "got error while sending notification" log (`provider/kubernetes/kubernetes.go:423-432`) becomes unreachable; it is left in place (see design.md).
  - **Behavior change**: notifications can be dropped (queue full, attempts exhausted, shutdown) without the provider knowing; queue-full drops and exhausted retries are logged at `Warn`, events discarded at shutdown are not logged.
  - **Behavior change**: the auditor is a sender like the others, so `audit_logs` rows are written asynchronously by its worker. A row appears shortly after the update instead of before the provider continues, and a row is lost if the auditor's queue is full or the row is still queued at shutdown. `image-update-pipeline`'s scenario "Poll trigger update flows directly to deployment" (one `deployment update` audit entry, no approval entries) therefore holds when the auditor keeps up, as it already depended on the auditor's write succeeding; that spec is not modified.
- `util/stopper/` loses its only importer and is deleted.

No new configuration: queue size and attempts stay fixed in code (`main.go` keeps `Attempts: 10`).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `notifications`: the "Notification Sender Registry" requirement no longer forbids changing retry mechanics (its change-scoped "MUST NOT change" sentence is replaced by a description of level filtering and registration); a new requirement defines asynchronous per-sender delivery (non-blocking `Send`, per-sender queue and worker, retries in the worker, drop on full queue, stop on context cancel).

`persistence` is not modified: the store, its schema and its write path are unchanged, and the change reduces concurrent audit writers from up to two provider goroutines to one worker (design.md → SQLite).

## Impact

- Code: `extension/notification/notification.go` (dispatcher rewrite), `extension/notification/notification_test.go` (channel-based fakes, new tests), deletion of `util/stopper/stopper.go`. No change to the `Sender` interface, `notification.New(ctx)`, sender implementations, providers, or `cmd/keel/main.go`.
- Docs in the same commit: `docs/agents/architecture.md` (Notifications and audit), `docs/agents/extending.md` (Notification sender, step 4), and removal of "One sender failure stops the rest" from `docs/agents/known-issues.md`.
- Operations: a broken notification endpoint no longer delays updates or other senders; instead its notifications may be dropped after the queue fills, with warnings in the log.
- Upstream reference: `71835318`. Later upstream edits to this file (`98468c95`, `d3bb6d53`) belong to the `pkg/config` refactor, which the fork does not adopt.

## Interacts with

- `harden-notification-senders-and-credential-logs` also changes the `notifications` spec and the sender implementations. This change edits only the dispatcher (`notification.go`) and, in "Notification Sender Registry", only rewrites the description after its first sentence (scenarios unchanged); everything new is in a separate ADDED requirement. If both changes MODIFY "Notification Sender Registry", whichever is archived second must re-base its MODIFIED block on the main spec as it then stands, keeping the other change's edits. Neither change depends on the other; both can be implemented and archived in either order.
