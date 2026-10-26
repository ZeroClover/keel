## MODIFIED Requirements

### Requirement: External Policy Admission Helper

The helper used for non-poll events SHALL enforce these rules:

- nil Policy means updates are disabled and MUST reject the event tag.
- Force policy (`force` and `force:created`) SHALL allow a different tag from the same repository only when `filterTags` admits the event tag (if a filter is configured) AND the never-downgrade rule (see the image-policy specification) admits the event tag against the current tag. It MUST NOT fetch image created-time on the external-event path.
- Non-Force policies SHALL evaluate the configured Filter against `[currentTag, eventTag]`; if the event tag is filtered out, reject it. If the current tag is filtered out but the event tag remains, the helper MUST continue with the remaining candidate set.
- Non-Force policies SHALL call `Policy.Latest(candidates)` and allow the update only when the selected original tag equals the event tag.

The Force-policy asymmetry is intentional: poll events are selected by the watcher from the registry tag list (semver tags highest first for plain `force`, image created-time for `force:created`, never-downgrade rule applied to both), while webhook/pubsub events are explicit external candidates and only need filter admission and the never-downgrade rule.

#### Scenario: Latest-based admission blocks downgrade

- **GIVEN** policy `semver:>=1.0.0`
- **AND** current tag `1.2.0`
- **AND** event tag `1.1.9`
- **WHEN** the helper evaluates `[currentTag, eventTag]`
- **THEN** `Policy.Latest(...)` MUST select `1.2.0`
- **AND** the helper MUST reject the event tag

#### Scenario: Current tag filtered out does not block admitted event tag

- **GIVEN** policy `numerical:desc`
- **AND** filterTags `^main-(?P<n>[0-9]+)$` with extract `$n`
- **AND** current tag `legacy-100`
- **AND** event tag `main-200`
- **WHEN** the helper evaluates `[currentTag, eventTag]`
- **THEN** the filtered candidates MUST contain only extracted key `"200"`
- **AND** `Policy.Latest(...)` MUST select `"200"`
- **AND** the helper MUST allow the event tag

#### Scenario: Force external admission does not fetch created-time

- **GIVEN** policy `force`
- **AND** current tag `old`
- **AND** event tag `manual`
- **WHEN** the helper evaluates the external event
- **THEN** the helper MUST NOT call `GetCreatedTime`
- **AND** the helper MUST allow the event tag when no filter is configured

#### Scenario: Force external event with an older semver tag is rejected

- **GIVEN** policy `force` or `force:created`, no filter
- **AND** current tag `8.1.0`
- **AND** event tag `8.0.0`
- **WHEN** the helper evaluates the external event
- **THEN** the helper MUST reject the event tag

#### Scenario: Force external event with a newer semver tag is allowed

- **GIVEN** policy `force`, no filter
- **AND** current tag `7.9.1-1-ubi8`
- **AND** event tag `7.9.1`
- **WHEN** the helper evaluates the external event
- **THEN** the helper MUST allow the event tag

#### Scenario: Force external event with a non-semver tag is allowed

- **GIVEN** policy `force`, no filter
- **AND** current tag `8.1.0`
- **AND** event tag `latest`
- **WHEN** the helper evaluates the external event
- **THEN** the helper MUST allow the event tag

#### Scenario: Force external event must pass both the filter and the never-downgrade rule

- **GIVEN** policy `force` with filterTags `^release-.*$`
- **AND** current tag `release-2.0.0`, which is not a semver tag
- **WHEN** the helper evaluates event tag `dev-3.0.0`
- **THEN** the helper MUST reject it because the filter rejects it
- **AND** with policy `force`, filterTags `^[0-9.]+$`, current tag `2.0.0`, the helper MUST reject event tag `1.0.0` although the filter admits it

#### Scenario: Force webhook event that downgrades a Deployment is rejected

- **GIVEN** a Deployment runs `confluentinc/cp-kafka:8.1.0` with `keel.sh/policy: "force"`
- **AND** a Docker Hub webhook posts `{repository: "confluentinc/cp-kafka", tag: "8.0.0"}`
- **WHEN** the provider processes the event
- **THEN** the Deployment MUST NOT be patched
