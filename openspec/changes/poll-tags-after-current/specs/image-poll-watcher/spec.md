## ADDED Requirements

### Requirement: Opt-In Source for Listing After the Current Tag

A Kubernetes resource SHALL opt its tracked images in when its label or annotation `keel.sh/pollTagsAfterCurrent` (key matched case-insensitively) is `"true"`. Any other value, or no key, MUST leave them not opted in. A Helm 3 release SHALL opt its tracked images in when its values set the YAML boolean `keel.pollTagsAfterCurrent: true`. A non-boolean value fails the release's `keel:` block, as an invalid `keel.trigger` does (see the helm-chart-config specification).

#### Scenario: Annotation opts in

- **GIVEN** a Deployment with annotation `keel.sh/pollTagsAfterCurrent: "true"` and a valid policy
- **WHEN** the Kubernetes provider lists tracked images
- **THEN** the Deployment's tracked image MUST be opted in

#### Scenario: Label opts in

- **GIVEN** a Deployment with label `keel.sh/pollTagsAfterCurrent: "true"` and a valid policy
- **WHEN** the Kubernetes provider lists tracked images
- **THEN** the Deployment's tracked image MUST be opted in

#### Scenario: Other values do not opt in

- **GIVEN** a Deployment whose `keel.sh/pollTagsAfterCurrent` is `"false"`, or that has no such key
- **WHEN** the Kubernetes provider lists tracked images
- **THEN** the Deployment's tracked image MUST NOT be opted in

#### Scenario: Helm release opts in

- **GIVEN** a Helm 3 release whose values contain `keel.policy: semver:>=1.0.0`, `keel.trigger: poll` and `keel.pollTagsAfterCurrent: true`
- **WHEN** the Helm 3 provider lists tracked images
- **THEN** every tracked image of the release MUST be opted in

### Requirement: Opt-In Tag Listing After the Current Tag

A watcher run SHALL use a cursor listing when the tracked images taking part in tag selection are non-empty, all opted in, and all on one current tag T. Its tag list is T followed by what the registry client returns for `After` = T, which may be every tag (see the registry-client specification), with any other occurrence of T dropped. Otherwise the run MUST list every tag, as without the opt-in.

#### Scenario: Opted-in image lists only after its current tag

- **GIVEN** one poll-triggered tracked image of `ghcr.io/team/app` at tag `1.1.1`, opted in
- **AND** the registry returns `["pr-9", "1.2.0"]` after `1.1.1`
- **WHEN** the watcher job runs
- **THEN** the watcher MUST request one cursor listing, of the tags after `1.1.1`, and no plain listing
- **AND** the tag list passed to tag selection MUST be `["1.1.1", "pr-9", "1.2.0"]`

#### Scenario: Registry fallback keeps every tag with T first

- **GIVEN** one opted-in tracked image at tag `v1.9.0`
- **AND** the registry client returns every tag, `["v1.0.0", "v1.10.0", "v1.9.0"]`, for `After` = `v1.9.0`
- **WHEN** the watcher job runs
- **THEN** the tag list passed to tag selection MUST be `["v1.9.0", "v1.0.0", "v1.10.0"]`
- **AND** `v1.10.0` MUST remain a candidate

#### Scenario: Images on the same tag list once

- **GIVEN** two opted-in tracked images of the same repository, both at tag `1.1.1`
- **WHEN** the watcher job runs
- **THEN** exactly one cursor listing, after `1.1.1`, MUST be requested

#### Scenario: Images on different current tags keep the full listing

- **GIVEN** two opted-in tracked images of the same repository at tags `2.0.0` and `1.9.5`
- **WHEN** the watcher job runs
- **THEN** the watcher MUST list every tag of the repository
- **AND** no cursor listing MUST be requested

#### Scenario: One image that did not opt in keeps the full listing

- **GIVEN** two tracked images of the same repository taking part in tag selection, both at the same tag, one opted in and one not
- **WHEN** the watcher job runs
- **THEN** the watcher MUST list every tag of the repository
- **AND** no cursor listing MUST be requested

#### Scenario: Later-pushed older tag does not win

- **GIVEN** an opted-in tracked image at tag `2.0.0` with policy `semver:>=1.0.0`
- **AND** the registry returns `["1.9.5"]` after `2.0.0`, a backport pushed after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** `policy.Latest` MUST be called with candidates that include `2.0.0`
- **AND** no event MUST be emitted

#### Scenario: Newer tag from the cursor listing wins

- **GIVEN** an opted-in tracked image at tag `2.0.0` with policy `semver:>=1.0.0`
- **AND** the registry returns `["1.9.5", "2.0.1"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** exactly one event MUST be emitted, carrying tag `2.0.1`

#### Scenario: Descending alphabetical policy keeps the current tag

- **GIVEN** an opted-in tracked image at tag `build-200` with policy `alphabetical:desc`
- **AND** the registry returns `["build-100"]` after `build-200`
- **WHEN** the watcher job runs
- **THEN** no event MUST be emitted

#### Scenario: Plain force on a non-semver tag stays when only later non-semver tags are listed

- **GIVEN** an opted-in tracked image at tag `main` with policy `force` and no filter
- **AND** the registry returns `["pr-5"]` after `main`
- **WHEN** the watcher job runs
- **THEN** no event MUST be emitted

#### Scenario: Plain force on a non-semver tag still prefers semver tags

- **GIVEN** an opted-in tracked image at tag `main` with policy `force` and no filter
- **AND** the registry returns `["v2.0.0", "pr-5"]` after `main`
- **WHEN** the watcher job runs
- **THEN** exactly one event MUST be emitted, carrying tag `v2.0.0`

#### Scenario: Force keeps the never-downgrade rule with a cursor listing

- **GIVEN** an opted-in tracked image at tag `2.0.0` with policy `force:created`
- **AND** the registry returns `["1.9.5", "2.0.1"]` after `2.0.0`
- **AND** the created times are ordered `2.0.0` < `2.0.1` < `1.9.5`
- **WHEN** the watcher job runs
- **THEN** `GetCreatedTime` MUST NOT be called for `1.9.5`
- **AND** exactly one event MUST be emitted, carrying tag `2.0.1`

### Requirement: Cursor Runs Submit At Most One Event That Every Participating Image Admits

A cursor-based selection with an event SHALL be submitted only if it has one distinct tag E, and every participating tracked image admits E with T as current: by the external-event admission rule (see provider-update-decision), and for a force policy on a semver T only if E is a semver tag, as on the poll path. Otherwise the run MUST list every tag, select again, and submit that. Providers still skip policy checks for poll events.

#### Scenario: Image whose filter excludes T cannot downgrade a sibling

- **GIVEN** the registry lists tags in push order `["3.0.0", "2.0.0", "1.9.5"]`
- **AND** two opted-in tracked images at tag `2.0.0`: A with policy `force`, B with policy `semver:>=1.0.0` and filter `^[13]\.`
- **AND** the registry returns `["1.9.5"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** the cursor selection's event `1.9.5` MUST be rejected by A's admission check
- **AND** the run MUST then list every tag
- **AND** exactly one event MUST be submitted, carrying tag `3.0.0`

#### Scenario: Different policy orders cannot downgrade a sibling

- **GIVEN** the registry lists tags in push order `["9.0.0", "2.0.0", "2.0.0-rc1"]`
- **AND** two opted-in tracked images at tag `2.0.0`: A with policy `semver:>=1.0.0`, B with policy `alphabetical:desc`
- **AND** the registry returns `["2.0.0-rc1"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** the cursor selection's event `2.0.0-rc1` MUST be rejected by A's admission check
- **AND** exactly one event MUST be submitted, carrying tag `9.0.0`

#### Scenario: Force image on a semver tag rejects a non-semver event

- **GIVEN** the registry lists tags in push order `["3.9.0", "2.0.0", "edge-1"]`
- **AND** two opted-in tracked images at tag `2.0.0`: A with policy `force`, B with policy `numerical:desc`, filter `^(?:[0-9]+\.(?P<n>[0-9]+)\.0|edge-(?P<e>[0-9]+))$` and extract `$n$e`
- **AND** the registry returns `["edge-1"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** the cursor selection's event `edge-1` MUST be rejected for A, because A's current tag is a semver tag and `edge-1` is not
- **AND** exactly one event MUST be submitted, carrying tag `3.9.0`

#### Scenario: Two different admitted tags fall back

- **GIVEN** the registry lists tags in push order `["9.0.0", "2.0.0", "2.9.0", "2.10.0"]`
- **AND** two opted-in tracked images at tag `2.0.0` without filters: A with policy `force`, B with policy `alphabetical:desc`
- **AND** the registry returns `["2.9.0", "2.10.0"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** the cursor selection has two distinct tags, `2.10.0` (A) and `2.9.0` (B), so the run MUST list every tag
- **AND** exactly one event MUST be submitted, carrying tag `9.0.0`

#### Scenario: Homogeneous images do not fall back

- **GIVEN** two opted-in tracked images at tag `2.0.0`, both with policy `semver:>=1.0.0` and no filter
- **AND** the registry returns `["1.9.5", "2.0.1"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** exactly one listing, the cursor listing after `2.0.0`, MUST be requested
- **AND** exactly one event MUST be submitted, carrying tag `2.0.1`

#### Scenario: Policy that excludes T selects among later tags

- **GIVEN** one opted-in tracked image at tag `2.0.0` with policy `semver:~1.9`
- **AND** the registry returns `["1.9.5"]` after `2.0.0`
- **WHEN** the watcher job runs
- **THEN** `2.0.0` MUST NOT be a candidate because the constraint rejects it
- **AND** the event `1.9.5` passes the image's own admission check, so it MUST be submitted without a full listing

## MODIFIED Requirements

### Requirement: computeEvents Uses Latest + Filter

Each run of `WatchRepositoryTagsJob` SHALL call `providers.TrackedImages()` exactly once and use the tracked images that share the watcher's image identifier both to choose the tag listing (see "Opt-In Tag Listing After the Current Tag") and as the `related` argument of `WatchRepositoryTagsJob.computeEvents(tags []string, related []*types.TrackedImage)`, which SHALL execute the following sequence for each tracked image in `related`:

1. If a `Filter` is configured: call `filter.Apply(tags)`; let `candidates = filter.Items()` for non-Force policies.
2. Otherwise: let `candidates = tags`.
3. If the tracked image's policy is `Force` (`force` or `force:created`):
   1. Build the candidate set from original tag names that pass the filter (not extracted keys).
   2. Remove every candidate that the never-downgrade rule (see the image-policy specification) rejects against `trackedImage.Image.Tag()`. If the current tag is a semver tag, also remove every candidate that is not a semver tag. The current tag itself is never removed.
   3. Order the remaining candidates. For `force:created` (`SortByCreated()` is true), sort them by image-created-time descending using `registry.GetCreatedTime`. Tags whose created time cannot be fetched MUST be sorted to the tail of the list and MUST NOT be cached as zero-time results. Plain `force` MUST NOT fetch created time; it orders semver tags by version, highest first, with equal versions keeping their registry tag-list order, followed by the non-semver tags in registry tag-list order.
4. Call `latestKey, err = policy.Latest(candidates)`. On error, skip the tracked image (log at debug level).
5. Let `latestTag = filter.GetOriginalTag(latestKey)` if a filter is configured on a non-Force policy, else `latestTag = latestKey`.
6. If `latestTag != trackedImage.Image.Tag()`, emit a `types.Event` with the new tag.

Step 3.2 runs before created-time lookups, so `force:created` does not fetch created time for removed tags. As a result, polling moves a force resource that is on a semver tag only to a higher semver tag, whether or not the registry listing includes the current tag. Poll events produced this way still skip policy admission in the providers (see the provider-update-decision specification).

#### Scenario: Force policy with created-time sort

- **GIVEN** policy `force:created`, no filter, candidate tags `["tag-A", "tag-B", "tag-C"]`
- **AND** `GetCreatedTime` returns: `tag-A=2024-01-01`, `tag-B=2024-03-01`, `tag-C=2024-02-01`
- **WHEN** `computeEvents` runs
- **THEN** the sorted candidate list MUST be `["tag-B", "tag-C", "tag-A"]`
- **AND** `policy.Latest` MUST be called with `["tag-B", "tag-C", "tag-A"]`
- **AND** the emitted event MUST carry `tag-B`

#### Scenario: Force policy with missing created-time

- **GIVEN** policy `force:created`, candidates `["a", "b", "c"]`
- **AND** `GetCreatedTime` returns valid time for `a` (2024-01-01) and `b` (2024-02-01) but errors for `c`
- **WHEN** `computeEvents` runs
- **THEN** the sorted candidate list MUST be `["b", "a", "c"]` (c at tail)
- **AND** the failed result for `c` MUST NOT be stored in the created-time cache

#### Scenario: Force policy with equal created-time uses deterministic tie-breaker

- **GIVEN** policy `force:created`, candidates `["b", "a", "c"]`
- **AND** `GetCreatedTime` returns the same timestamp for `a` and `b`, and a newer timestamp for `c`
- **WHEN** `computeEvents` runs
- **THEN** the sorted candidate list MUST put `c` before `a` and `b`
- **AND** tags with equal created time MUST be ordered by a deterministic tie-breaker independent of registry tag-list order

#### Scenario: Force policy with filter and extract uses original tags

- **GIVEN** policy `force:created`, `filterTags="^release-(?P<n>[0-9]+)$"`, `extract="$n"`, and tags `["release-1", "release-2", "dev-3"]`
- **AND** `GetCreatedTime` returns `release-1=2024-01-01` and `release-2=2024-02-01`
- **WHEN** `computeEvents` runs
- **THEN** created-time lookup MUST be invoked for original tags `release-1` and `release-2`, not for extracted keys `"1"` or `"2"`
- **AND** the emitted event MUST carry `release-2`

#### Scenario: Plain force keeps registry order

- **GIVEN** policy `force`, no filter, and the registry lists tags `["tag-A", "tag-B", "tag-C"]`, none of which is a semver tag
- **WHEN** `computeEvents` runs
- **THEN** no call to `GetCreatedTime` MUST occur
- **AND** the emitted event MUST carry `tag-A`

#### Scenario: Plain force picks the highest semver tag from a lexicographic listing

- **GIVEN** policy `force`, no filter, current tag `7.9.1-1-ubi8`
- **AND** the registry lists tags in lexicographic order `["3.0.0", "3.0.1", "5.0.0", "7.9.1-1-ubi8", "8.0.0", "8.3.1", "latest"]`
- **WHEN** `computeEvents` runs
- **THEN** the emitted event MUST carry `8.3.1`
- **AND** no call to `GetCreatedTime` MUST occur

#### Scenario: Plain force on the highest semver tag emits nothing

- **GIVEN** policy `force`, no filter, current tag `8.3.1`
- **AND** the registry lists `["3.0.0", "5.0.0", "8.3.1", "latest"]`
- **WHEN** `computeEvents` runs
- **THEN** no event MUST be emitted

#### Scenario: Force does not downgrade when only older tags exist

- **GIVEN** policy `force`, no filter, current tag `7.9.1-1-ubi8`
- **AND** the registry lists `["3.0.0", "5.0.0"]`, so the current tag is not in the listing
- **WHEN** `computeEvents` runs
- **THEN** no event MUST be emitted

#### Scenario: Force does not downgrade when the filter hides the current tag

- **GIVEN** policy `force`, `filterTags="^8\\.0\\."`, current tag `8.1.0`
- **AND** the registry lists `["8.0.0", "8.0.1", "8.1.0"]`
- **WHEN** `computeEvents` runs
- **THEN** no event MUST be emitted

#### Scenario: Semver tags come before non-semver tags

- **GIVEN** policy `force`, no filter, current tag `latest`
- **AND** the registry lists `["1.0.0", "2.0.0", "latest", "main"]`
- **WHEN** `computeEvents` runs
- **THEN** the emitted event MUST carry `2.0.0`

#### Scenario: Force on a semver tag does not move to a non-semver tag

- **GIVEN** policy `force`, no filter, current tag `8.3.1`
- **AND** the registry lists `["3.0.0", "edge"]`, so the current tag is not in the listing
- **WHEN** `computeEvents` runs
- **THEN** `3.0.0` MUST be removed by the never-downgrade rule and `edge` MUST be removed because the current tag is a semver tag
- **AND** no event MUST be emitted, so a later poll cannot go from `edge` to `3.0.0`

#### Scenario: force:created on a semver tag ignores later-pushed non-semver tags

- **GIVEN** policy `force:created`, no filter, current tag `2.0.0`
- **AND** the registry lists `["2.0.0", "edge"]`
- **AND** `edge` was created after `2.0.0`
- **WHEN** `computeEvents` runs
- **THEN** no call to `GetCreatedTime` MUST occur for `edge`
- **AND** no event MUST be emitted

#### Scenario: force:created never selects an older semver tag

- **GIVEN** policy `force:created`, no filter, current tag `2.0.0`
- **AND** the registry lists `["1.9.5", "2.0.0", "2.0.1"]`
- **AND** `GetCreatedTime` returns `2.0.0=2024-01-01`, `2.0.1=2024-02-01`, `1.9.5=2024-03-01`
- **WHEN** `computeEvents` runs
- **THEN** `1.9.5` MUST be removed before created-time lookup, and `GetCreatedTime` MUST NOT be called for it
- **AND** the emitted event MUST carry `2.0.1`

#### Scenario: Non-force policy bypasses created-time fetch

- **GIVEN** policy `semver:>=0.0.0`, candidates `["1.0.0", "1.1.0"]`
- **WHEN** `computeEvents` runs
- **THEN** no call to `GetCreatedTime` MUST occur
- **AND** the resulting event tag MUST be `1.1.0`

#### Scenario: Tracked images are fetched once per run

- **GIVEN** a watcher job, whether or not its tracked images are opted in to listing after the current tag
- **WHEN** the watcher job runs once
- **THEN** `providers.TrackedImages()` MUST be called exactly once during that run
