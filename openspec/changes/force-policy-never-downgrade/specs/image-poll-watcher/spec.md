## MODIFIED Requirements

### Requirement: computeEvents Uses Latest + Filter

`WatchRepositoryTagsJob.computeEvents(tags []string)` SHALL execute the following sequence for each tracked image that shares the watcher's image identifier:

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
