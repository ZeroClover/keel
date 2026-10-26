## Context

See proposal.md (Why) for the bug. The current code involved:

- `internal/policy/force.go:53-57`: `Force.Latest` returns `candidates[0]`. The `image-policy` spec ("Force Policy Trivial Selector") keeps it that way and makes ordering the caller's job. "Policy Interfaces" forbids adding `ShouldUpdate` / `Filter` to the `Policy` interface, so upstream's method-based fix (`ForcePolicy.ShouldUpdate`, `ForcePolicy.Filter` in `9fced5ae`) can't be ported as is.
- `trigger/poll/multi_tags_watcher.go:112-138`: for force, candidates are the original tags that pass the filter (`originalTagsForForce`). Only `force:created` sorts them (`sortByCreatedTime`). The watcher then calls `Latest` once and emits if the result differs from the current tag. Unlike upstream, it has no loop that checks each candidate, so ordering alone can't stop a downgrade when the current tag is missing from the candidates (deleted from the registry, hidden by `filterTags`, or omitted by the cursor listing that the later `poll-tags-after-current` change adds).
- `internal/policy/policy.go:68-80`: `AllowsTag`, used only for non-poll events (`provider/kubernetes/updates.go:180-185`, `provider/helm3/updates.go:126-131`), admits any force tag that passes the filter.
- `github.com/Masterminds/semver/v3 v3.3.1` is already a direct dependency (`go.mod:35`).

## Goals / Non-Goals

**Goals:**
- Apply one definition of "downgrade" on both the poll path and the non-poll path, for `force` and `force:created`.
- Make plain `force` independent of how the registry orders its tag listing when tags are semver.

**Non-Goals:**
- No new policy value, option, annotation or Helm `keel:` key, and no switch to turn the rule off.
- No change to the provider rule that poll events skip `AllowsTag`.
- No change to the known issue "Poll events are trusted across resources". `poll-events-respect-trigger` narrows that issue. A complete fix would need the provider to check poll events, which this change does not do.
- No change to `force:created`'s ordering, caching or credential handling (known issue "`force:created` ignores registry credentials" is unchanged).

## Decisions

### D1. One rule function in `internal/policy`, the `Policy` interface unchanged

Add to `internal/policy/force.go`:

```go
// ForceAdmitsTag reports whether the never-downgrade rule admits tag for a
// resource currently on currentTag.
func ForceAdmitsTag(currentTag, tag string) bool {
	if tag == currentTag {
		return true
	}
	cur, err := semver.NewVersion(currentTag)
	if err != nil {
		return true
	}
	next, err := semver.NewVersion(tag)
	if err != nil {
		return true
	}
	return next.GreaterThan(cur)
}
```

`AllowsTag`'s force branch returns false when `!ForceAdmitsTag(currentTag, eventTag)`, then keeps the existing filter check. The poll watcher calls the same function. `trigger/poll` already depends on `internal/policy` in its tests, and `internal/policy` does not import `trigger/poll`, so there is no import cycle.

*Alternatives:* a `ShouldUpdate`-style method on `Force`, which the `image-policy` spec forbids on the interface and which would need a type assertion; or the comparison duplicated in the watcher and in `AllowsTag`, which lets the two paths drift apart.

### D2. Poll side: remove rejected candidates, then order, then `Latest`

For force policies, `computeEvents` becomes: original tags that pass the filter → keep only `ForceAdmitsTag(current, tag)` → if the current tag is a semver tag, also drop non-semver candidates (D7) → order (`force:created`: `sortByCreatedTime`; plain `force`: semver ordering, D3) → `Latest` → emit if different from the current tag (unchanged).

Apart from the D7 clause, this gives the same result as upstream's loop (walk the ordered list, skip tags that `ShouldUpdate` rejects, stop at the current tag) while keeping the fork's `Latest`-then-compare structure. The one difference: with a semver current tag and only non-semver tags remaining (current `8.3.1`, listing `[3.0.0, edge]`), upstream selects `edge`, and this change emits nothing. The current tag is always kept. So when it is listed and is the highest semver tag, it comes first and nothing is emitted. When it isn't listed, older semver tags are already gone and can't be picked.

*Alternative:* check the rule only after `Latest` and skip the image if the winner is rejected. That is simpler but wrong for `force:created`: with current `2.0.0`, a later-pushed backport `1.9.5` would win the created-time sort, be rejected, and the valid `2.0.1` would never be chosen. Filtering first also skips created-time lookups for removed tags.

### D3. Plain `force` ordering lives in the watcher

Add a watcher helper next to `sortByCreatedTime`. It splits candidates into semver tags and non-semver tags, then stable-sorts the semver tags by version, highest first (`sort.SliceStable` with `GreaterThan`, so equal versions keep their registry order). It returns the semver tags followed by the non-semver tags in their registry order. `Force.Latest` stays `candidates[0]`.

*Alternative:* sorting inside `Force.Latest`. That would undo `force:created`'s created-time order unless `Latest` checked `sortByCreated`, and it would change the "Force Policy Trivial Selector" requirement for no gain, since `AllowsTag` never calls `Latest` for force.

### D4. A semver tag is whatever the `semver:` policy's parser accepts

Use `semver.NewVersion` (lenient), the same call as `internal/policy/semver.go:39-42`. Measured with v3.3.1: `v1.2.3`, `1.2`, `8`, `v1`, `7.9.1-1-ubi8`, `1.2.3-alpine`, `1234567`, `20240101` parse; `latest`, `main-123`, `0123456`, `1.2.3.4`, `1e10` don't. Keel then has a single definition of a "version" tag.

*Alternative:* `StrictNewVersion`. It rejects `v1.2.3` and two-part tags like `1.25`, which are common image tags; those would lose ordering and the downgrade protection.

### D5. Strictly newer, equal versions rejected

A different tag with the same version (`1.2.3` vs `v1.2.3`, `1.2` vs `1.2.0`) is rejected, as upstream does (`GreaterThan` in `9fced5ae` `ForcePolicy.ShouldUpdate`). The user's decision is "never downgrade", adopting upstream #823's semantics. user-intent.md describes the non-poll half as rejecting "older" tags, and this rule rejects equal versions too, which is a superset. Poll can't move between two spellings of one version, and a webhook can't trigger a no-op rollout. The identical tag counts as admissible so that the current tag survives D2's filtering. Providers already skip same-tag events before `AllowsTag` (`provider/kubernetes/updates.go:66`, `:134`; `provider/helm3/updates.go:80`).

### D6. `force:created` and the new ordering

`force:created` is the opt-in for "order by push time, not by name", so it keeps created-time ordering and gets no semver ordering. It gets the never-downgrade rule, because the user's decision is about the force policy as a whole and both variants are `PolicyTypeForce`. That falls out of D1/D2 without a new option.

### D7. Non-semver tags

The never-downgrade rule (shared by both paths) gives a non-semver tag, or a non-semver current tag, no ordering: such a tag is always admissible. For plain `force` on the poll path, non-semver tags keep their registry position behind all semver tags. This keeps `TestForcePolicyDefaultSkipsCreatedTime` (`tag-A/B/C`, current `current`, expects `tag-A`, no created-time calls) valid without edits. Every existing `force:created` test also uses a non-semver current tag (`tag-A`, `a`, `release-1`).

On the poll path only, if the current tag is a semver tag, non-semver candidates are removed too. Without that, the rule alone allows a downgrade in two polls when the current tag is missing from the listing (deleted, hidden by `filterTags`, or omitted by a cursor listing): on `8.3.1` with `[3.0.0, edge]`, the first poll picks `edge`. On `edge` nothing has an ordering, so the next poll picks `3.0.0`. Upstream `9fced5ae` has the same path, because its `ShouldUpdate` returns true for a non-semver current tag. For plain `force` the clause changes nothing when the current tag is listed, because ordering already puts the current tag ahead of every non-semver tag. For `force:created` it does change behavior: a resource on `1.2.3` no longer follows a later-pushed `latest` (proposal: BREAKING). The clause applies to both variants because the user's decision covers the force policy as a whole, and one rule for both variants closes the two-step path without a new option.

The webhook / Pub/Sub path doesn't get this clause: user decision (b) is about semver-older tags, and an external event names its tag explicitly, so `8.3.1 → latest` by webhook is still allowed.

### D8. Trust boundary

The providers' `TriggerName == "poll"` early return (`shouldUpdateFromEvent`, `shouldUpdateReleaseFromEvent`) is not touched. The poll-side work is selection inside the watcher, and the non-poll check is part of `AllowsTag`. `types.Event` doesn't change.

### D9. Test helper

`testRunHelper` (`trigger/poll/multi_tags_watcher_test.go:65-119`) indexes `fp.submitted[i]` for every test case. A case that expects no event, alone or mixed with others, panics or compares the wrong events. Upstream's fix iterates `fp.submitted` but still pairs event `i` with test case `i`. The fork version collects the expected tags of the cases where `currentTag != expectedTag`, in order, and compares them with the submitted events.

## Risks / Trade-offs

- [All-digit tags parse as versions (`20240101`, build numbers, and the ~4% of 7-character hex commit SHAs that contain no letters)] → In a repository that mixes them with dotted versions, they rank as huge major versions, and a webhook for a digit-only SHA that is numerically smaller than a digit-only current SHA is rejected. The `semver:` policy already parses them this way. readme.md tells force users with such tags to narrow them with `keel.sh/filterTags`.
- [Variant suffixes parse as pre-releases (`1.26.0-alpine` < `1.26.0`)] → Plain `force` without a filter can switch variants. The readme already recommends `filterTags`, and the force paragraph will say so explicitly.
- [Rolling back through a webhook stops working] → **BREAKING**: an event for an older semver tag is rejected for force resources. Roll back by changing the workload's image directly. If the resource also polls, Keel moves it forward again on the next poll, as it does today.
- [Plain `force` users whose registry happened to list tags in push order] → They now get the highest version instead of the most recently pushed tag. A backport such as `1.9.5`, pushed after `2.0.0`, is no longer selected. Users who want push order use `force:created`, which still never goes to a lower version than the current one.
- [A webhook can still start a downgrade] → An explicit webhook `8.3.1 → edge` is admitted (D7). A later poll on `edge` picks the highest admissible semver tag, which is lower than `8.3.1` if the 8.x tags were deleted. This only happens after an explicit external event to a non-semver tag. readme.md documents it.
- [Cross-resource poll events] → Unchanged (known issue). The rule protects the resource whose policy selected the tag.

## Migration Plan

No data or configuration migration. Ship code, tests and docs in one commit. To roll back, revert that commit.
