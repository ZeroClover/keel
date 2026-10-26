## Why

Two queues in the update pipeline misbehave under load and at shutdown.

1. **Informer event buffer** (`internal/k8s/watcher.go:67-140`). All four informers (Deployments, StatefulSets, DaemonSets, CronJobs) feed one `buffer` with a 128-slot channel (`cmd/keel/main.go:190`) whose consumer is the `Translator` that keeps the resource cache. When the channel is full, `send` (`watcher.go:132-140`) logs `event channel is full, len: …, cap: …` through `logrus.Entry.Printf` (Info level) for **every** event and then blocks. A burst (the initial list of every workload in the cluster, the 30-minute resync, rollout status churn) fills the channel with several events for the same resource, each of which the `Translator` processes even though only the newest state is kept, and floods the log while it lasts. Once the workgroup stops, `loop` returns on `<-stop` (`watcher.go:114`) and nothing drains the channel: an informer handler blocked in `b.ev <- ev` never returns, so client-go's `sharedProcessor.run` (`p.wg.Wait()`) and the informer's `Run` (`defer wg.Wait()`) never return (client-go 0.31.3 `tools/cache/shared_informer.go:498,822`; same in 0.33.3), and `workgroup.Group.Run` (`internal/workgroup/workgroup.go:34-35`) waits forever.
2. **Provider event queues.** `kubernetes.Provider.Submit` (`provider/kubernetes/kubernetes.go:104-107`) and `helm3.Provider.Submit` (`provider/helm3/helm3.go:157-160`) are a plain `p.events <- &event`. After `Stop` (`providers.Stop()` runs before `teardownTriggers()`, `cmd/keel/main.go:249-250`) the event loop is gone; a webhook handler (`pkg/http/http.go:216-217`), a poll job (`trigger/poll/multi_tags_watcher.go:270`) or Pub/Sub (`trigger/pubsub/pubsub.go:197`) that submits then has its event silently queued and never processed, and once 100 events are queued it blocks forever.

Upstream fixed the first in `05fc139a` ("fix(k8s): coalesce saturated watcher events"); `cc0802c1` made `Submit` stop-aware as part of a larger provider rework. The fork's `watcher.go` is byte-identical to upstream's before `05fc139a`, so the fix ports directly.

## What Changes

- **Informer event buffer** (from `05fc139a`, trimmed; design.md → Decisions 1-4):
  - Pending events are kept in a FIFO queue with at most one entry per resource, keyed by the object's type and UID (namespace/name if the UID is empty; a `DeletedFinalStateUnknown` tombstone is keyed by the object it wraps). A new event for a resource that is already pending replaces that entry with the combined transition (add/update/delete coalescing, design.md → Decision 2) and keeps its queue position; the handler sees only the latest state. Different UIDs with the same name are never merged.
  - The handler is still called from one goroutine, one event at a time; buffer capacity stays 128 (now counted in distinct pending resources).
  - When 128 distinct resources are pending, a producer with a new resource waits until the consumer takes one (backpressure; nothing is dropped while running). The per-event Info log is replaced by one Warn `event buffer saturated; applying backpressure` at most once per minute, and one counter, `kubernetes_event_buffer_backpressure_total`, counts events that had to wait.
  - When the workgroup stops, pending events are discarded (Warn with the count), producers blocked on a full queue return, and later events are ignored, so the informers can stop.
  - Upstream's other five metrics (`kubernetes_event_buffer_events_total`, `_coalesced_total`, `_dropped_total`, `_queue_depth`, `_queue_capacity`) and its `size < 1` clamp are not adopted (design.md → Decision 3).
- **Provider `Submit`** (from `cc0802c1`, only this part): in both the Kubernetes and the Helm 3 provider, `Submit` returns a new package-level `ErrProviderStopped` immediately once `Stop` has been called, and a `Submit` waiting on a full queue returns `ErrProviderStopped` when `Stop` is called. Otherwise `Submit` still blocks until the event is queued. `DefaultProviders.Submit` already logs a provider's error and continues (`provider/provider.go:49-63`); its return value stays `nil`.
- Not adopted from `cc0802c1`: parallel plan application (`internal/concurrent`), `EVENT_BUFFER_SIZE` / chart `eventBufferSize` / `SetEventBufferSize`, the provider backpressure counter and log, and the `pkg/config` changes. Provider queues stay at 100.
- Unchanged: the trust model (`createUpdatePlans`, `checkForUpdate`, `shouldUpdateFromEvent` and the Helm 3 equivalents), the `Provider` interface, constructor signatures, `types.Event`, the `Translator`, and the resource cache.

No new configuration.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `image-update-pipeline`: ADDED requirements for the resource event buffer (one entry per resource, merge to the latest state, serial delivery, backpressure, saturation counter and throttled warning, behavior at stop) and for provider `Submit` after `Stop`. No existing requirement is modified. The informer cache has no spec today; it is the input of the pipeline this capability describes (its Purpose covers "the provider and HTTP surface that path exposes"), so it is added here rather than in a new single-purpose capability.

## Impact

- Code: `internal/k8s/watcher.go` (buffer rewrite, one Prometheus counter), new `internal/k8s/watcher_test.go`; `provider/kubernetes/kubernetes.go` and `provider/helm3/helm3.go` (`ErrProviderStopped`, `Submit`), new Submit tests in both packages; new `provider/provider_test.go` pinning the existing `DefaultProviders.Submit` behavior that a provider error does not stop delivery to the others (the "Other providers still receive the event" scenario; `provider/provider.go` itself is unchanged). `cmd/keel/main.go` is unchanged (`NewBuffer(&g, t, log.StandardLogger(), 128)` keeps its signature).
- Observability: `/metrics` gains `kubernetes_event_buffer_backpressure_total`; the Info line `event channel is full` disappears; new Warn lines `event buffer saturated; applying backpressure` (≤ 1/min) and `discarding pending events during shutdown`; after `Stop`, each late submission logs `provider.Submit: submit event failed` with `provider is stopped`.
- Memory is not newly bounded: client-go keeps an unbounded per-handler notification ring (`shared_informer.go:877` in 0.31.3), so while the buffer applies backpressure, notifications wait there as they do today. What changes is that Keel's own queue holds at most one entry per resource and the `Translator` skips superseded states.
- Docs in the same commit: `docs/agents/architecture.md` (Startup step 5, Providers). No known-issues entry covers these problems, so none is removed.
- Dependencies: none new (`container/list`, `sync`, `k8s.io/apimachinery/pkg/api/meta` and `prometheus/client_golang` are already in the module graph). Builds stay CGO-free.

## Out of scope

- **Tombstone deletes leave the resource in the cache.** `Translator.OnDelete` (`internal/k8s/translator.go:35-43`) passes the object to `NewGenericResource`, which rejects a `cache.DeletedFinalStateUnknown` (`internal/k8s/resource.go:41-50`), so a resource whose deletion the informer only learns about on relist stays in the cache (and keeps being tracked/polled) until restart. This exists without the buffer and the buffer change neither causes nor fixes it: the buffer unwraps the tombstone only to compute its queue key and delivers the event unchanged; coalescing a pending add/update with that delete delivers the delete, which the `Translator` mishandles exactly as today. A fix (unwrap `DeletedFinalStateUnknown.Obj` in `OnDelete`) belongs in its own change.
- Shutdown on SIGTERM: `main.go` only handles `os.Interrupt` (`cmd/keel/main.go:234`); the hang fixed here is reachable when the workgroup stops for another reason (SIGINT, a member returning). Signal handling is not changed.

## Interacts with

- `upgrade-go-and-dependencies` (finalized): moves client-go to 0.33.x. The design relies only on `cache.ResourceEventHandler`, `cache.DeletedFinalStateUnknown` and `meta.Accessor`, unchanged in 0.33; the prototype (design.md → Verification) passes its tests on both 0.31.3 and 0.33.3. Either order works.
- `retry-workload-update-conflicts`: edits `provider/kubernetes/implementer.go`, the provider's client type and `createUpdatePlans` in `provider/kubernetes/kubernetes.go`; this change edits only `Submit`/`ErrProviderStopped` in that file. Both ADD different requirements to `image-update-pipeline`; independent.
- `reduce-helm-release-polling`: edits `listCurrentReleases` in `provider/helm3/` and ADDs Helm release listing requirements to `image-update-pipeline`; this change edits only `Submit` in `provider/helm3/helm3.go`. Independent.
- `poll-events-respect-trigger` (`createUpdatePlans` in `provider/kubernetes/kubernetes.go`) and `poll-tags-after-current` (`TrackedImages` in `provider/kubernetes/kubernetes.go`, `provider/helm3/helm3.go`): same files, different functions; no textual overlap expected and no shared requirements.
- `chart-enable-helm3-provider`: no shared code or requirements.
