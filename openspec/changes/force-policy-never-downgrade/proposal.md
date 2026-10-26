## Why

`keel.sh/policy: force` can move a workload to an **older** image. On the poll path `Force.Latest` returns `candidates[0]` (`internal/policy/force.go:53-57`) and `computeEvents` passes plain `force` the tag list in registry order (`trigger/poll/multi_tags_watcher.go:112-122`). Registries do not list newest first: Docker Hub's `tags/list` for `confluentinc/cp-kafka` is lexicographic (`3.0.0, 3.0.1, …`), so a workload on `cp-kafka:7.9.1-1-ubi8` is "updated" to `3.0.0`, the regression upstream fixed in `9fced5ae` (keel-hq/keel#823; reports `7.9.1-1-ubi8 → 3.0.0` and `8.1.0 → 8.0.0`). On the webhook / Pub/Sub path `policy.AllowsTag` admits any tag for `force` once the filter passes (`internal/policy/policy.go:73-79`), so an event for an older version is applied too. The user decided that "never downgrade" is the correct semantics for `force`, for both the poll path and the non-poll path.

## What Changes

- Define one **never-downgrade rule** for the force policy (`force` and `force:created`): a tag that differs from the current tag is admissible unless both tags are **semver tags** (parsed by `github.com/Masterminds/semver/v3` `NewVersion`, the same parser the `semver:` policy uses) and the tag's version is not strictly greater than the current tag's version. When either tag is not a semver tag there is no ordering and the tag stays admissible. The rule is one exported function in `internal/policy`.
- **Poll path (watcher-side selection):** for force policies, `computeEvents` drops candidates that the never-downgrade rule rejects before ordering, then orders them. When the current tag is a semver tag, it also drops non-semver candidates. Otherwise a resource could go `8.3.1 → edge` on one poll and `edge → 3.0.0` on the next, a downgrade in two steps (also possible upstream in `9fced5ae`). Plain `force` orders semver tags newest first (equal versions keep their registry order), followed by non-semver tags in registry order. `force:created` keeps its created-time ordering; it gets the same never-downgrade filtering but no semver ordering, and no new option is added. The provider-side rule "poll events skip `AllowsTag`" does not change.
- **Non-poll path:** `policy.AllowsTag` rejects a force-policy event whose tag the never-downgrade rule rejects, in addition to the existing filter check. Webhook, Pub/Sub, and empty or unknown trigger names all take this path.
- **BREAKING (behavior):** a force-policy resource on a semver tag no longer moves to a lower or equal semver tag from poll or from a webhook. Pushing an older version to roll back now requires changing the resource's image directly (or using a non-semver tag). Plain `force` with semver tags now picks the highest version instead of the first tag in the registry listing. On a semver tag, neither `force` nor `force:created` moves to a non-semver tag (for example `latest`, `edge`) by poll any more. Before this change `force:created` did so when that tag was pushed later. A webhook can still move it there explicitly.
- Fix the latent out-of-range panic in the poll test helper `testRunHelper` (`trigger/poll/multi_tags_watcher_test.go:65-119`) that zero-event cases hit; the same bug is fixed upstream in `9fced5ae`.
- Update `readme.md` and `docs/agents/policies.md` / `architecture.md`, which currently describe plain `force` as following registry order and claim that registries "typically list newest first".

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `image-policy`: adds the never-downgrade rule for force policies and the definition of a semver tag (ADDED requirement). The `Force Policy Trivial Selector` requirement is unchanged: `Force.Latest` still returns the first candidate, and ordering stays the caller's job.
- `image-poll-watcher`: `computeEvents Uses Latest + Filter` changes for force policies. Both variants get never-downgrade filtering, and a semver current tag also excludes non-semver candidates. Plain `force` gets semver-first ordering. The scenario "Plain force keeps registry order" becomes specific to non-semver tags.
- `provider-update-decision`: `External Policy Admission Helper` adds the never-downgrade check to the force branch and rewrites the "asymmetry" paragraph.

## Impact

- Code: `internal/policy/force.go` (new rule function), `internal/policy/policy.go` (`AllowsTag` force branch), `trigger/poll/multi_tags_watcher.go` (force candidate filtering and semver ordering). Providers (`provider/kubernetes/updates.go`, `provider/helm3/updates.go`) are not edited; they pick up the new rule through `AllowsTag`.
- Dependencies: none new. `github.com/Masterminds/semver/v3` is already a direct dependency (`go.mod:35`, used by `internal/policy/semver.go`); upstream's v1 import is not ported (spec `image-policy` → "SemVer Implementation Uses v3").
- Tests: `internal/policy` (rule table and `AllowsTag`), `trigger/poll` (the upstream `TestWatchAllTagsJobWithForcePolicy` cases, `force:created` filtering, helper fix), `provider/kubernetes` and `provider/helm3` (webhook downgrade rejection).
- Docs: `readme.md` policy table and the force paragraph, `docs/agents/policies.md`, `docs/agents/architecture.md` trust-model bullet. `docs/agents/known-issues.md` has no entry for this bug, so none is removed or added.
- Upstream reference: `9fced5ae` (logic and unit tests) and `a324ecfb` (k3s e2e scenarios). The fork has no k3s suite, so those scenarios become a manual in-cluster check.

### Interacts with

- `poll-tags-after-current` (later batch) **depends on this change**. It lists only the tags after the current one, so the current tag may be missing from the candidates. It relies on the never-downgrade rule defined here to keep the poll path from selecting an older backport.
- `poll-events-respect-trigger` edits the same `computeEvents` loop (`getRelatedTrackedImages`) and the poll requirement of `provider-update-decision`. This change touches only the force-candidate steps of `computeEvents` and the `External Policy Admission Helper` requirement, so the two can be archived in either order; expect a textual merge in `multi_tags_watcher.go`.
- `upgrade-go-and-dependencies` may bump `Masterminds/semver/v3`; nothing here depends on a specific v3 minor.
- Not fixed here: the known issue "Poll events are trusted across resources". A poll event that one resource's policy selected can still reach another resource on the same repository without a policy check, and that can include a force-policy resource on a newer version. The never-downgrade rule holds for the resource whose policy selected the tag.
