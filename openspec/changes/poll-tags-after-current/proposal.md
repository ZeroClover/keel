## Why

Polling lists every tag of a repository on every run (`registry/registry.go:112` → `registry/docker/tags.go:3-21`, one request per page). A repository with a very large tag list can rate-limit the walk before it finishes. Upstream `afd2c27d` reports `ghcr.io/immich-app/immich-machine-learning` (more than 150,000 tags) getting HTTP 429 around page 1,537 on every poll, so it is never updated. ghcr.io lists tags in push order, so the registry's `last` pagination cursor can list just the tags pushed after the running tag, which takes a few pages.

Upstream's port can't be copied as is. The fork's watcher selects with `Policy.Latest(candidates)` and emits whenever the result differs from the current tag (`trigger/poll/multi_tags_watcher.go:122-147`). It has no per-tag `ShouldUpdate` loop that stops at the current tag. A cursor listing never contains the current tag, so on a push-order registry a backport pushed later (`1.9.5` after `2.0.0`) is the highest tag `semver:`, `alphabetical:desc` or `numerical:desc` can see. The poll event that carries it skips the policy check in the providers, so the resource would be downgraded.

## What Changes

- New opt-in `keel.sh/pollTagsAfterCurrent: "true"` (label or annotation, case-insensitive key, as for `keel.sh/initContainers`) and the Helm 3 equivalent `keel.pollTagsAfterCurrent: true` (a YAML boolean). The watcher lists tags with the registry's `last` cursor, and doesn't list every tag, only when the tracked images taking part in tag selection for a repository watcher are non-empty, **all** opted in, and **all on the same current tag T**. Otherwise it lists every tag, as it does today. Resources that share a watcher converge on one tag, because a poll event reaches all of them. Upstream's merge of one cursor listing per distinct current tag is not ported. It can downgrade a resource (design.md D2).
- The registry client uses a cursor result only when the registry can't be listing tags lexically: a returned tag sorts before the cursor, or the first page of the plain listing isn't sorted. An empty cursor result is used only when the current tag still exists (manifest HEAD succeeds). It lists every tag when the current tag returns 404 or the registry looks lexical. Any other error is returned and doesn't trigger a full walk. The `registry.Client` interface is unchanged (`Opts` gains an `After` field).
- **Fork-specific safety:** the watcher's tag list for a cursor listing is T followed by the cursor result, so the current tag is always a candidate. A policy whose `Latest` is a maximum (`semver:`, `alphabetical:desc`, `numerical:desc`) and that admits T can then never pick a tag it ranks below T. For `force` / `force:created`, the never-downgrade rule from `force-policy-never-downgrade` already removes semver-older candidates. T at the front also stops a non-semver current tag from moving to the next tag in listing order under plain `force`. That protects the image that selected the tag. A second, watcher-side check protects the others: a selection from a cursor listing may contain only one distinct tag. It must pass `policy.AllowsTag` against T for every participating image, and for a force image on a semver T it must be a semver tag, as on the poll path. If not, the run lists every tag and selects again, which is today's behavior (design.md D4). Providers are unchanged, and poll events still skip `AllowsTag` there.
- Each watcher run calls `providers.TrackedImages()` once and uses that set both to decide the listing and to select tags. Upstream calls it twice, which would double the Helm release listing on every poll of every repository.
- Upstream's one-sided push-order check is extended. Upstream trusts a non-empty cursor result only when some returned tag sorts before the cursor. In a repository whose new tags all sort after the running tag (`v1.98.0` → `v1.99.0`), that check never passes and the poll falls back to a full walk every time. This change also checks whether the first page is sorted.
- Known limitation, documented: a newer tag pushed *before* the running tag is not seen. One example is running a backport release. Another is moving a `semver:` constraint back to an older line in order to roll back.
- Docs: a readme section, `docs/agents/policies.md` (annotation table, Helm `keel:` block, poll selection) and `docs/agents/architecture.md` (registry paragraph, Trust model sentence).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `image-poll-watcher`: three ADDED requirements. "Opt-In Source for Listing After the Current Tag" covers the annotation, label and Helm key. "Opt-In Tag Listing After the Current Tag" says when the cursor listing is used and that T heads the tag list. "Cursor Runs Submit At Most One Event That Every Participating Image Admits" adds a guard: a selection from a cursor listing may contain only one distinct tag. That tag must pass every participating image's admission check against T, which is `policy.AllowsTag` plus, for a force image on a semver T, the poll-only "semver tags only" rule. Otherwise the run lists every tag and selects again. MODIFIED "computeEvents Uses Latest + Filter": each run fetches tracked images once and passes the related set to `computeEvents`. Its per-image steps are unchanged.
- `registry-client`: ADDED "Tag Listing After a Cursor Tag" (`Opts.After`, the lexical-order check, the empty-page check, error handling). The `Client Interface` requirement is unchanged.
- `helm-chart-config`: MODIFIED "KeelChartConfig Field Set" adds `PollTagsAfterCurrent bool` (`json:"pollTagsAfterCurrent"`).

## Impact

- Code: `types/types.go` (annotation constant), `types/tracked_images.go` (`PollTagsAfterCurrent` field), `provider/kubernetes/kubernetes.go` (read the opt-in in `TrackedImages`), `provider/helm3/helm3.go` and `provider/helm3/common.go` (Helm key), `registry/registry.go` and `registry/docker/tags.go` (cursor listing, first page, lexical check), `trigger/poll/multi_tags_watcher.go` (listing decision, T heading the cursor result, a single `TrackedImages` call, and the admission guard using the existing `policy.AllowsTag`).
- No new dependency, environment variable, chart value or HTTP API field (`pkg/http/tracked_endpoint.go` uses its own struct). The behavior of resources that don't opt in is unchanged.
- Tests: `registry/docker`, `registry` (httptest registries, offline), `trigger/poll`, `provider/kubernetes`, `provider/helm3`.
- `docs/agents/known-issues.md`: nothing to add or remove.

### Depends on

- `force-policy-never-downgrade` (finalized). It defines "semver tag", the never-downgrade rule (`policy.ForceAdmitsTag`) and the poll-side force candidate steps that this change relies on. Its MODIFIED text of "computeEvents Uses Latest + Filter" is the base of this change's MODIFIED text, so archive it first.

### Interacts with

- `poll-events-respect-trigger`: it narrows `getRelatedTrackedImages` to `trigger: poll` images. "Participating images" here means whatever that function returns, so after it lands, a webhook-only resource on the same repository doesn't need to opt in or share the current tag, and doesn't block the cursor listing. Both changes edit `multi_tags_watcher.go` and its tests, so expect a textual merge. The two delta specs touch different requirements.
- `reduce-helm-release-polling`: it reduces the cost of each Helm `TrackedImages` call. This change keeps one call per watcher run.
- `image-volume-updates`: if it adds tracked images for image volumes, they come from the same resource and should carry the same `PollTagsAfterCurrent` value.
- `upgrade-go-and-dependencies`: touches the same registry packages' dependencies only; no ordering constraint.
