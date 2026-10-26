## Context

See proposal.md → Why. Facts the design depends on:

- One `buffer` serves all four informers (`cmd/keel/main.go:190-195`). Its only consumer is `Translator` (`internal/k8s/translator.go`): `OnAdd` and `OnUpdate` both do `GenericResourceCache.Add(newObj)` (replace by identifier `kind/namespace/name`), `OnDelete` does `Remove(identifier)`. Nothing observes individual events: `Cond.Notify` in `internal/k8s/cache.go:106` has no caller, and `isInInitialList` is ignored. So for this consumer, delivering only a resource's latest state is equivalent to delivering every intermediate state.
- A blocked handler does not push back on the API server. client-go gives every handler its own unbounded `pendingNotifications` ring (`tools/cache/shared_informer.go`, comment at :877 in 0.31.3, :965 in 0.33.3); a slow handler makes that ring grow, today and after this change. The buffer's bound limits Keel's own queue, not total memory.
- Informer `Run` waits for its handler goroutines before returning (`shared_informer.go:498,822` in 0.31.3; `RunWithContext` :574-581 and `sharedProcessor.run` :909 in 0.33.3), and `workgroup.Group.Run` waits for every member (`internal/workgroup/workgroup.go:34-35`). A handler that never returns therefore keeps Keel from exiting.
- Fork `internal/k8s/watcher.go` is identical to upstream's `05fc139a^:internal/k8s/watcher.go` (checked with `diff`), and upstream's `watcher_test.go` uses only package-internal names, no metrics.

## Goals / Non-Goals

**Goals:** the per-event "channel full" log flood stops; superseded states of one resource are not processed; stopping the workgroup cannot hang on the buffer; `Submit` on a stopped provider returns instead of queuing into a dead loop or blocking.

**Non-Goals:** bounding client-go's notification memory; changing buffer (128) or provider queue (100) sizes or making them configurable; parallel plan application; signal handling in `main.go`; the `Translator` tombstone bug (proposal.md → Out of scope); any change to how providers choose updates.

## Decisions

### 1. Port upstream's buffer structure as is

The buffer becomes a `container/list` FIFO of `queuedEvent{key, ev}` plus `pending map[string]*list.Element`, guarded by one `sync.Mutex`; `space *sync.Cond` wakes waiting producers; `wake chan struct{}` (capacity 1) wakes the loop; `done chan struct{}` closed once by `shutdown` (`sync.Once`). `loop` drains the queue with `pop` on every wake and returns on `done`; a goroutine started by `loop` calls `shutdown` on `<-stop`. `send` under the lock: return if `done` is closed; merge into the pending entry if the key exists; push if `queue.Len() < capacity`; otherwise wait on `space`. `pop` removes the front entry, deletes its key and `Signal`s one producer. `shutdown` empties the queue and map, closes `done`, `Broadcast`s, and logs `discarding pending events during shutdown` with the count when it is not zero.

Keys (`eventKey`): unwrap `cache.DeletedFinalStateUnknown`, then `meta.Accessor`; `"<Go type>/uid/<uid>"`, else `"<Go type>/name/<ns>/<name>"`, else a unique `"unkeyed/<n>"` that is never merged. The Go type is part of the key so a Deployment and a StatefulSet can never collide. The tombstone itself is still what the handler receives.

Alternatives: keep the channel and only throttle the log and select on `stop` in `send`. That fixes the log flood and the hang but keeps processing every superseded state, which is the larger part of what saturates the buffer (resync and rollout status updates); upstream's coalescing removes it with little code. The user adopted element 13 as upstream's coalescing buffer, so the port keeps it; Decisions 3-4 list what is trimmed.

### 2. Merge rules

`coalesce(previous, next)` exactly as upstream:

| previous \ next | add | update | delete |
|---|---|---|---|
| add | add(next.obj), previous initial-list flag | add(next.newObj), previous flag | next |
| update | update(previous.old, next.obj) | update(previous.old, next.newObj) | next |
| delete | update(previous.obj, next.obj) | update(previous.obj, next.newObj) | next |

The merged entry keeps its queue position. Ordering across resources does not matter to the `Translator` because it is last-writer-wins per identifier. Two keys that map to the same identifier (same name, different UID) are not merged and keep their arrival order; a UID's events are contiguous in the informer's per-name order (delete of the old UID before add of the new one, or a relist `Update(old, new)` keyed by the new UID), so the cache ends in the right state.

### 3. Keep one metric, drop five

Each upstream metric was kept only if it tells an operator something the throttled log does not:

| Metric | Kept? | Reason |
|---|---|---|
| `kubernetes_event_buffer_backpressure_total` | yes | The warning is logged at most once a minute, so the log cannot show how often or how long the buffer saturates; the counter's rate can be graphed and alerted on. |
| `kubernetes_event_buffer_events_total{event}` | no | Informer event volume, not backpressure; nothing in Keel acts on it. |
| `kubernetes_event_buffer_coalesced_total{event}` | no | Measures an internal optimization; merging only happens while the consumer lags, which the backpressure counter and log already show. |
| `kubernetes_event_buffer_dropped_total{reason}` | no | Its only reason is `shutdown`, incremented as the process exits, after the last scrape; the shutdown warning carries the count. |
| `kubernetes_event_buffer_queue_depth` | no | Changes faster than a scrape interval and is ~0 except while saturated, which the counter already shows. |
| `kubernetes_event_buffer_queue_capacity` | no | A constant (128 in `main.go`). |

The counter keeps upstream's name and help text and is registered in `init()` like the fork's other counters (`provider/kubernetes/kubernetes.go:41-44`). It is a package global; production has one buffer, and the one test that reads it compares before/after values in a non-parallel test.

### 4. Other trims and the log

- The throttled warning (`event buffer saturated; applying backpressure`, fields `capacity` and `event`, at most once per minute, logged once per waiting `send`) replaces the per-event Info line. Kept: it is the operator-facing signal, and throttling is what fixes the flood.
- Upstream's `if size < 1 { size = 1 }` in `NewBuffer` is dropped: the only caller passes the constant 128 (AGENTS.md: trust internal code).
- Upstream also switched `buffer` from `logrus.StdLogger` to `logrus.FieldLogger` with `Info`/`Warn`/`Errorf`; kept as part of the port. `NewBuffer`'s signature is unchanged.

### 5. Stop-aware `Submit`, nothing else from `cc0802c1`

In `provider/kubernetes` and `provider/helm3`:

```go
// ErrProviderStopped is returned by Submit after Stop has been called.
var ErrProviderStopped = errors.New("provider is stopped")

func (p *Provider) Submit(event types.Event) error {
	select {
	case <-p.stop:
		return ErrProviderStopped
	default:
	}
	select {
	case p.events <- &event:
		return nil
	case <-p.stop:
		return ErrProviderStopped
	}
}
```

The first `select` makes a stopped provider fail deterministically: with only the second one, Go picks randomly between a free queue slot and the closed `stop`, so an event could still be queued after `Stop`. A `Submit` racing with `Stop` may still queue its event just before `stop` closes; that event is lost with the loop, as today. The error is defined per package, as upstream did, rather than in `provider/` (no shared caller needs to match it; `DefaultProviders.Submit` only logs it). No backpressure counter or log for providers, no `SetEventBufferSize`, no `internal/concurrent`, no `pkg/config`.

Calling `Stop` twice still panics on the double `close`; that is unchanged and not reachable from `main.go` except through a second SIGINT, which is out of scope.

## Risks / Trade-offs

- [Coalescing hides intermediate states from the handler] → The only handler keeps the latest state per identifier (Context). Any future handler that needs every transition must not be put behind this buffer; the `NewBuffer` doc comment states the coalescing.
- [Events pending at stop are discarded] → They only update the in-memory cache of a process that is exiting.
- [Late `Submit` now logs `provider.Submit: submit event failed … provider is stopped` at Error] → Only during shutdown; before, the event was silently lost or the caller hung.
- [Merge rule `delete` then `add` → `update`] → With UID keys this only happens for objects without a UID (not produced by the API server); upstream's test covers it, and the `Translator` treats update and add the same.
- [Metric trimmed relative to upstream] → Dashboards built on upstream's other five series get no data from the fork; the kept counter has upstream's name.

## Migration Plan

None. Behavior changes on upgrade: the log line and metric above. Rollback is reverting the commit.

## Verification done for this proposal

A prototype (upstream `watcher.go`/`watcher_test.go` from `05fc139a` with the metric and clamp trims above, a before/after assertion on the backpressure counter read through `prometheus.DefaultGatherer`, and the `Submit` change with tests) was built in a scratch copy of the fork: `go test -race -count=5 ./internal/k8s/ ./provider/...` passed on client-go 0.31.3, and `go test -race -count=3` of the same packages passed after applying the `upgrade-go-and-dependencies` feasibility patch (client-go 0.33.3). `go mod tidy -diff` was empty (reading the counter through the gatherer avoids importing `prometheus/client_model`, which would turn it into a direct requirement). The prototype is not part of the change.
