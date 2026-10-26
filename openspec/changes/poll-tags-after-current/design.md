## Context

See proposal.md (Why) for the motivation. The code involved:

- `trigger/poll/multi_tags_watcher.go:41-90` `Run`: builds `registry.Opts` with the watcher's credentials and calls `registryClient.Get` (`:62`), which lists every tag. It then calls `processTags` → `computeEvents(tags)`.
- `computeEvents` (`:92-156`) calls `providers.TrackedImages()` itself (`:93`) and narrows the result with `getRelatedTrackedImages` (`:101`, `:253-261`; that function filters `all` in place through `all[:0]`). For each related image it builds candidates, calls `Policy.Latest` once and emits a `poll` event if the result differs from the current tag (`:122-147`). There is no per-tag check against the current tag: whatever `Latest` returns wins.
- `force-policy-never-downgrade` (finalized, archived before this change) changes the force branch. Candidates that `policy.ForceAdmitsTag` rejects are removed, and non-semver candidates too when the current tag is a semver tag. The rest are ordered: semver tags highest first, then non-semver tags in list order for plain `force`, created time for `force:created`. Non-force policies are not touched by that change.
- `registry/registry.go:102-125` `Get`: an HTTPS→HTTP retry loop around `hub.Tags`. `registry/docker/tags.go` follows `Link` headers with `getPaginatedJSON` (`registry/docker/json.go:36-58`). `docker.Registry.ManifestDigest` (`registry/docker/manifest.go:20-50`) sends HEAD first. The transport is `drc.WrapTransport` (`registry/docker/registry.go:84`), whose `ErrorTransport` turns every status ≥ 400 into `*drc.HttpStatusError`. `http.Client` wraps that error in `*url.Error`, which unwraps, so `errors.As` finds the status code.
- `provider/kubernetes/kubernetes.go:189-206` reads `keel.sh/initContainers` from labels or annotations with a case-insensitive key. `TrackedImages` (`:209-290`) builds `types.TrackedImage` (`types/tracked_images.go:14-28`).
- `provider/helm3/helm3.go:109-120` `KeelChartConfig` is decoded with `sigs.k8s.io/yaml` (`:437`, unknown keys are ignored). `provider/helm3/common.go:46-52` `getImages` copies `Trigger` and `PollSchedule` onto each tracked image.
- Helm 3 `TrackedImages` lists releases on every call (`provider/helm3/helm3.go:176`). `reduce-helm-release-polling` cites the watcher's per-poll call as one of its costs.

Upstream `afd2c27d` adds `Opts.After`, `docker.Registry.TagsAfter` / `FirstTagsPage`, `registry.tagsAfter` (the push-order check), `WatchRepositoryTagsJob.getRepository` / `pollTagsAfter`, the `PollTagsAfterCurrent` field and the annotation. Its watcher calls `TrackedImages()` once for the listing decision and again in `computeEvents`. Its `computeEvents` loops over the filtered tags with `Policy.ShouldUpdate(current, tag)` and stops at the current tag, so a missing current tag can't make it pick an older one. The fork has no such loop.

## Goals / Non-Goals

**Goals:**
- An opt-in that lists only tags after the running tag on registries that list tags in push order, so very large repositories can be polled.
- With the opt-in, no policy picks a tag it ranks below the current tag just because the cursor listing left the current tag out.
- No extra `TrackedImages()` call per poll, and no change for resources that don't opt in.

**Non-Goals:**
- No global switch, environment variable, chart value, page-size setting, or a cache of the registry's order. The opt-in is per resource, like `keel.sh/initContainers`.
- No change to the trust model: poll events still skip `AllowsTag`. The known issue "Poll events are trusted across resources" is unchanged (see Risks).
- No attempt to find newer tags pushed before the running tag (see Risks).

## Decisions

### D1. Opt-in source: annotation or label, plus a Helm key

`types.KeelPollTagsAfterCurrentAnnotation = "keel.sh/pollTagsAfterCurrent"`. The Kubernetes provider reads it the way it reads `keel.sh/initContainers`: label or annotation, key matched case-insensitively, value `"true"` exactly. Upstream factors this into `getBoolFromMeta(key, labels, annotations)`, which `getInitContainerTrackingFromMeta` then calls. Port that refactor as is. It keeps the init-containers lookup behavior byte for byte. `types.TrackedImage` gets `PollTagsAfterCurrent bool`.

Helm 3: add `PollTagsAfterCurrent bool \`json:"pollTagsAfterCurrent"\`` to `KeelChartConfig`. `getImages` copies it onto every tracked image, as it does for `Trigger` and `PollSchedule`. Upstream didn't add a Helm key, but the fork needs one:
- The cursor listing is used only when *every* participating image opted in and is on the same tag (D2). Without the key, a Helm release that polls a repository always reads `false`. It then turns the cursor listing off for every Deployment sharing that repository, without any message. A Helm user also couldn't opt in at all.
- `KeelChartConfig` already carries the other per-resource poll settings (`trigger`, `pollSchedule`). This field matches them, and the fork has precedent for Helm parity where upstream did Kubernetes only (`poll-events-respect-trigger`).
- The cost is one field and one assignment. A string value (`"true"`) fails to decode into `bool`, so the whole `keel:` block fails to parse, like an invalid `trigger`. The docs say to use a YAML boolean.

*Alternative:* no Helm key, with the veto documented. Rejected because of the silent veto above.

### D2. Watcher: one `TrackedImages()` call per run, and a cursor only for one shared current tag

`Run` becomes:

```go
trackedImages, err := j.providers.TrackedImages()   // once per run
// on error: log and return
related := getRelatedTrackedImages(j.details.trackedImage, trackedImages)
tags, err := j.listTags(registryOpts, pollTagsAfter(related))
// on error: log and return (as today)
// metrics + debug log as today
events := j.computeEvents(tags, related)  // no longer calls TrackedImages
// submit as today
```

- `pollTagsAfter(related)` returns the shared current tag T. It returns "" when `related` is empty, when any image in it isn't opted in, or when the images don't all have the same current tag.
- `listTags` makes one plain `registryClient.Get` when T is "". Otherwise it makes one `Get` with `opts.After = T` and returns T followed by that result, with any other occurrence of T dropped (D3).
- "Participating images" means exactly `related`, the set `computeEvents` iterates. Once `poll-events-respect-trigger` narrows `getRelatedTrackedImages` to `trigger: poll` images, a webhook-only resource no longer has to opt in or share T. Before that change it does, because its policy still takes part in selection.

**Why one shared current tag, not upstream's merge.** Upstream makes one cursor listing per distinct current tag and merges them. In the fork that can downgrade a resource. Take push order `2.0.0, 1.9.5, 1.9.6`, with A on `2.0.0` and B on the backport `1.9.5`, both opted in and both `semver:>=1.0.0`. The merged list is `[1.9.5, 1.9.6]`. B's policy emits `1.9.6`, and the poll event reaches A without a policy check, so A goes from `2.0.0` to `1.9.6`. With the full listing B would have emitted `2.0.0` and A would be untouched. For `force` that breaks the user's never-downgrade decision. With one shared T, every candidate list starts at T, so for a policy that admits T every emitted tag ranks above T, and no resource on T goes below it (D3).

The restriction costs little. A poll event reaches every resource of the repository (every poll-triggered one after `poll-events-respect-trigger`), so resources sharing a watcher converge on one tag after the first update. They diverge only after a manual edit, and then the full listing is the right behavior anyway.

*Alternatives:*
- Merge per-tag listings and add every resource's current tag to the shared list. B would then see `2.0.0` and the downgrade is gone. But a resource's current tag that was deleted from the registry would be offered to the others, and they could be moved to a tag that doesn't exist, which the full listing never does.
- Keep upstream's merge and document the downgrade. That contradicts the never-downgrade decision for `force`.

**Why one call.** Upstream's second `TrackedImages()` would double the Helm release listing on every poll of every repository, whether or not anything opted in. The listing decision has to come before the listing, so the watcher fetches the tracked images first and passes `related` to `computeEvents`. `getRelatedTrackedImages` is also called only once per run, because it filters `trackedImages` in place. A second call on the same slice would see entries the first call overwrote.

*Alternative:* decide at scan time in `RepositoryWatcher.Watch`, which already sees every tracked image, and store the result in `watchDetails`. That keeps `computeEvents(tags)` as it is, but the decision is up to one scan interval stale. A resource that joins between scans then gets a cursor listing it didn't opt in to. It also splits the logic across two places. Rejected.

### D3. T heads the cursor listing

A cursor result never contains the cursor tag. Without T, a policy whose `Latest` is a maximum (`semver:`, `alphabetical:desc`, `numerical:desc`) would take a backport pushed after T as the maximum. The event skips `AllowsTag`, so the resource would be downgraded. The fork has no per-tag `ShouldUpdate` loop that stops at the current tag, as upstream's has. With T among the inputs, `Latest` returns T (no event) or something the policy ranks above it, as long as the filter and the constraint admit T. `computeEvents` itself is unchanged, apart from taking `related`. When no cursor is used (`pollTagsAfter` returns ""), nothing changes at all.

| Policy | Cursor result without T | With T at the front |
|---|---|---|
| `semver:<c>`, T satisfies `c` | can pick a later-pushed lower version | T or higher |
| `semver:<c>`, T outside `c`, or the filter rejects T | (same) | T is not a candidate, so the policy picks among later-pushed tags. The full listing also picks a lower in-constraint tag here. The D4 guard stops this from reaching other resources unless they admit it |
| `alphabetical`/`numerical` `:desc` | can pick a later-pushed lower tag | T or higher |
| `alphabetical`/`numerical` `:asc` | the lowest later tag | T or lower, by the policy's own definition, as with the full listing |
| `force` / `force:created`, semver T | already safe: `ForceAdmitsTag` removes lower or equal semver tags, and non-semver tags are removed too | same result |
| plain `force`, non-semver T | first later tag in list order (no ordering is defined) | T first, so it stays unless a semver tag is listed |
| `force:created`, non-semver T | newest created tag | same: created-time order decides |

T goes into the raw tag list, so the filter still applies. `numerical` with `extract` gets T's extracted key and not the raw tag, which might not parse as an integer.

T goes at the *front* because, in push order, T comes before everything listed after it, so the list reads like the registry's listing from T onward. The position matters only for plain `force` with non-semver candidates, which keep list order (`force-policy-never-downgrade` D3). There, putting T first means a resource on `main` doesn't move to whichever non-semver tag was pushed next. Users who want push-order following use `force:created`.

If the registry fell back to a full listing, T is normally in it already and is dropped from its old position. If T was deleted (manifest 404), the full listing lacks it and the resources on T stay where they are. They don't move to a lower tag. That is the safe direction, and it only happens with the opt-in.

### D4. Cursor runs submit at most one event, which every participating image admits

T at the front protects the image whose policy selected the tag. It doesn't protect the others: the event reaches every participating resource without a policy check, and the cursor hides tags pushed before T. Two cases in which the full listing is safe and the cursor isn't (r-astra, round 2), with T = `2.0.0` in both:
- Push order `3.0.0, 2.0.0, 1.9.5`. A uses `force`. B uses `semver:>=1.0.0` with filter `^[13]\.`, which excludes T. Full listing: both select `3.0.0`. Cursor list `[2.0.0, 1.9.5]`: A selects nothing, B emits `1.9.5`, and A is downgraded.
- Push order `9.0.0, 2.0.0, 2.0.0-rc1`. A uses `semver:>=1.0.0`. B uses `alphabetical:desc`, and both admit T. Full listing: B emits `9.0.0`. Cursor list: B emits `2.0.0-rc1`, which sorts above `2.0.0`, and A is moved to a pre-release.

A third case (r-astra, round 3) involves more than one event. Push order is `9.0.0, 2.0.0, 2.9.0, 2.10.0`, A uses `force` and B uses `alphabetical:desc`. The cursor list `[2.0.0, 2.9.0, 2.10.0]` makes A select `2.10.0` and B select `2.9.0`. Each is admissible against T for both images. Both events are submitted in order, so A goes `2.0.0 → 2.10.0 → 2.9.0`. The full listing gives one event, `9.0.0`.

A fourth case (r-astra, round 4) spans two polls. Push order is `3.9.0, 2.0.0, edge-1`. A uses `force`. B uses `numerical:desc` with filter `^(?:[0-9]+\.(?P<n>[0-9]+)\.0|edge-(?P<e>[0-9]+))$` and extract `$n$e`. From the cursor list `[2.0.0, edge-1]`, B selects `edge-1` and A selects nothing. `AllowsTag` admits `edge-1` for A, because the never-downgrade rule has no ordering for a non-semver tag. So both move to `edge-1`. Once `1.2.0` is pushed, both move to it, and A has gone `2.0.0 → edge-1 → 1.2.0`. The poll path prevents exactly this. `force-policy-never-downgrade` D7 drops non-semver candidates when the current tag is semver, but the external-event helper deliberately doesn't. The full listing gives `3.9.0` for both.

Rule: when the run used a cursor and selected an event, `Run` accepts the selection only if it contains **exactly one distinct event tag** E and every image in `related` that has a policy admits E (`computeEvents` skips nil policies too). Admitting E means two things. First, E passes `policy.AllowsTag(img.Policy, img.Filter, T, E)`, the external-event admission helper. Second, for a force policy (`force`, `force:created`) on a semver T, E is also a semver tag. That second clause is the poll-only rule from `force-policy-never-downgrade` D7, and the admission then matches what the image's own poll selection allows. A `false` or an error counts as a rejection. A selection without events needs no check, so an idle poll never falls back. Otherwise `Run` logs once at Info why it is falling back (repository, the selected tags, and for a rejection the image's namespace and image string, never credentials). It then lists every tag with `listTags(opts, "")` and runs `computeEvents` again, and only that second selection is submitted. That is exactly today's full-listing path, so a cursor run is never worse than not opting in. When a cursor selection is accepted, every resource on T moves to the same E, which its own policy admits, so no resource is moved twice in one run.

- **Homogeneous resources never fall back.** If every image has the same policy and filter, they all make the same selection, so there is at most one distinct tag. That E is the policy's pick over a list that contains T. Then `semver:`/`:desc` gives `Latest([T, E]) = E` because E ranks above T. `:asc` gives E as the minimum, and `Latest([T, E]) = E`. `force` on a semver T has E > T, so `ForceAdmitsTag` passes. `force` / `force:created` on a non-semver T has no ordering, so it passes. The same reasoning shows that an image's own event always passes its own check. So the guard costs nothing in the case the opt-in is for.
- **Diverging resources fall back every poll.** For example A has filter `^2\.` and B has none, and later tags are `[2.1.0, 3.0.0]`. A selects `2.1.0` and B selects `3.0.0`, which also fails A's filter, so the run lists every tag. Full mode then submits the same two events as today. A config like that gets no savings and pays a cursor walk plus a full walk per poll. Its resources already update each other without a policy check (known issue), and the readme says the opt-in saves requests only when every resource on the repository accepts the selected tag.
- **Not dropping the event.** Dropping a rejected event would differ from the full listing too (A and B would stay on `2.0.0` instead of moving to `3.0.0`). Falling back reproduces today's behavior exactly.
- **Why not "fall back when an image's filter or constraint excludes T"** (r-astra's round-2 proposal). It doesn't catch the second case above, where both images admit T. The admission check covers the first two cases with an existing function. The one-tag condition covers the third. The force clause covers the fourth. Apart from that clause, `AllowsTag`'s force branch (filter + never-downgrade) and its non-force branch (`Latest([T, E]) = E`) admit what the poll path would rank above T, so no other poll/non-poll difference is left to mirror.
- **Trust model.** Providers are untouched. Poll events still skip `AllowsTag` there, and `types.Event` doesn't change. The watcher uses `AllowsTag` only to decide which listing a run's selection is based on. `trigger/poll` already imports `internal/policy` (after `force-policy-never-downgrade`), so there is no import cycle. `AllowsTag` calls `filter.Apply`, which resets the filter's state. The filters are per-resource objects from this run's `TrackedImages()` call, and a recomputation applies them again, so that is harmless.
- With the guard, D2's shared-T rule is still worth keeping. It means one cursor listing, and T once at the front. The guard would also catch the round-1 merge downgrade, but only by falling back on every poll.

### D5. Registry: when a cursor result can be trusted

`docker.Registry` gets `TagsAfter(repository, after string)` (cursor walk, following `Link`) and `FirstTagsPage(repository string)` (one page, no cursor). Both are upstream's, with one deviation: `FirstTagsPage` logs `registry.tags.first url=…` and not `registry.tags url=…`, so a log can tell the probe apart from a full walk. `registry.Opts` gets `After string`. In `DefaultClient.Get`, inside the existing `INIT_CLIENT` retry loop, a non-empty `After` calls `tagsAfter(hub, name, after)` in place of `hub.Tags(name)`:

1. `result := hub.TagsAfter(name, after)`; return any error.
2. If `result` is non-empty and some tag in it is `< after` (byte order): return `result`. A lexical listing returns only tags greater than the cursor.
3. If `result` is empty: `hub.ManifestDigest(name, after)`. On a 404 (`errors.As` → `*drc.HttpStatusError`), return `hub.Tags(name)`, because the registry doesn't know the tag. On any other error, return the error. Otherwise continue.
4. `first := hub.FirstTagsPage(name)`; return any error (no full listing). If `sort.StringsAreSorted(first)`, return `hub.Tags(name)`, because the registry may be lexical. Otherwise return `result` (which may be empty).

**What the check proves.** Both tests show only that the registry is *not* listing in ascending byte order, which is what the distribution spec's lexical order means for `sort.Strings`. They can't prove push order. A registry with some third order (reverse push order, unordered) would pass, and the cursor would then mean something else. With T heading the list (D3) and the never-downgrade rule, the worst case is then a missed update, never a downgrade. The readme states that the opt-in is for registries known to list in push order (ghcr.io).

**Why a check at all.** On a lexical registry (Docker Hub, `distribution`) the cursor skips newer versions that sort lower: `v1.10.0` comes before `v1.9.0`. A resource that opted in there would never see that update and nothing would show it. The check makes that case fall back to the full listing. It costs one extra request when step 2 doesn't settle the question.

**Why it goes further than upstream.** Upstream checks the first page only when the result is empty. A non-empty result without a tag `< after` goes straight to the full listing. In a push-order repository whose new tags all sort after the running tag (`v1.98.0` followed only by `v1.99.0`; or upstream's own fixture, after `pr-1` → `[v1.1.0, v1.0.1]`), upstream falls back to the full walk on every poll, and that is the 429 the feature is meant to avoid. Step 4 applies the first-page test to that case too. In the immich case (PR and `main` tags sort before `v…`), step 2 still settles it in one request, as upstream does.

**Why not a stronger proof.** A sorted first page from a push-order registry (the first 100 tags happened to be pushed in byte order) leads to a full listing every poll. That is safe but gives no savings. Caching the decision per registry or adding a "trust push order" switch would avoid it. Both add state or a knob for a hypothetical case and are left out.

**Steady-state cost on a push-order registry:** one cursor page plus, depending on the tags, one first page. With nothing new it is a cursor request, a manifest HEAD and a first page. Either way it is a few requests, against thousands of pages for a full walk.

`ManifestDigest` falls back to GET when HEAD carries no digest header. Either way, a 404 is an `*drc.HttpStatusError`. The manifest check reuses the same `hub` and credentials.

### D6. Spec placement

- `image-poll-watcher`: three ADDED requirements (opt-in source; when the cursor listing is used and that T heads it; the D4 admission guard). The existing "computeEvents Uses Latest + Filter" is MODIFIED only because its first sentence names `computeEvents(tags []string)`, and D2 changes the signature to `(tags, related)` and fetches tracked images once per run. The MODIFIED text is `force-policy-never-downgrade`'s MODIFIED text with that first sentence replaced and one scenario added ("Tracked images are fetched once per run"). Its steps are unchanged. That change must be archived first (proposal: Depends on). `poll-events-respect-trigger` deliberately expressed its change as an ADDED requirement and doesn't touch this one, so no third change collides.
- `registry-client`: ADDED requirements only. `Client Interface` (three methods) still holds, because the cursor goes through `Opts.After`.
- `helm-chart-config`: "KeelChartConfig Field Set" lists the struct exactly, so adding a field is a MODIFIED.
- `image-policy` is not touched. Its "Annotation Schema" covers only the policy keys. The other `keel.sh/*` keys (trigger, pollSchedule, initContainers) aren't in specs, and this key's behavior belongs to the poll watcher.

### D7. Tests

Upstream's tests depend on code the fork doesn't have (`approvals`, `NewSemverPolicy`, upstream `fakeRegistryClient` fields, `NewWatchRepositoryTagsJob` without a cache). Port them into the fork's helpers:
- `registry/docker/tags_test.go`: upstream's `TestTagsAfterFollowsCursorAcrossPages` and `TestTagsAfterEmptyPage` (httptest, offline).
- `registry/tags_after_test.go`: upstream's `tagListRegistry` fixture and table, plus the D5 case "push order, later tags all sort higher", the sorted-first-page push-order case, and the 429 manifest and first-page cases.
- `trigger/poll`: extend `fakeRegistryClient` with `tagsAfterToReturn map[string][]string` and `getOpts []registry.Opts`, and count `TrackedImages` calls on `fakeProvider`. Then port `TestWatchTagsAfterCurrent` (with the D2 change: images on different tags get the full listing), add the D3 regressions, and add the D4 guard cases (the four counterexamples and the homogeneous no-fallback case).

## Risks / Trade-offs

- [Newer tags pushed *before* the running tag are never seen.] A resource running a backport (`1.9.5`, pushed after `2.0.0`) won't be offered `2.0.0`. Narrowing a `semver:` constraint to roll back to an older line finds nothing. The full listing could find it, possibly moving downward. → Documented in the readme as a limitation of the opt-in (upstream documents the first case). Roll back by editing the image.
- [Some registry sorts with a collation other than Go byte order.] Step 2 or 4 might then take a lexical listing for non-lexical. → Missed updates for tags that sort lower than T, never a downgrade (D3). The opt-in is per resource and documented for push-order registries.
- [Opting in on a lexical registry costs more than not opting in.] Each poll makes a cursor walk, a first page and then the full listing. → The readme says not to opt in there.
- [Resources of one repository on different tags get no savings.] The full listing is used until they converge (D2). → Documented. A poll event converges them on its own.
- [Cross-resource poll events (known issue).] An event that one resource's policy selected still reaches the other resources of the repository without a policy check. With the cursor, every submitted event has passed every participating resource's own admission against T (D4). Anything else lists every tag, which is today's path. So the known issue is unchanged and the cursor listing doesn't make it worse.
- [The guard's fallback costs more than not opting in.] A configuration that falls back pays a cursor walk and a full walk per poll. On a lexical registry it pays the registry client's own full listing as well. → The readme says the opt-in saves requests only when every resource on the repository accepts the selected tag.
- [`numerical` without a filter, on a non-integer current tag that doesn't exist in the registry.] D3 puts T at the front, `numerical`'s `Latest` fails on the non-integer candidate, and the resource is skipped on every poll. The full listing would pick the highest number instead. → This only happens when the resource runs a tag that isn't in the repository's listing: any non-integer tag in a listing already makes `numerical` fail without a filter (image-policy "Numerical fail-fast"). Use `keel.sh/filterTags` with `numerical`, as the readme example does.
- [Helm value given as a string.] `keel.pollTagsAfterCurrent: "true"` fails to decode and the release's `keel:` block is rejected with an ERROR log. → Documented. This matches the existing `trigger` handling.

## Migration Plan

Nothing changes unless a resource opts in. Ship code, tests and docs in one commit after `force-policy-never-downgrade`. To roll back, revert the commit. Opt-in annotations left behind are then ignored, and polling lists every tag again.
