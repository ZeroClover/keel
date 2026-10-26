## MODIFIED Requirements

### Requirement: KeelChartConfig Field Set

The Go struct `provider/helm3.KeelChartConfig` SHALL contain the following fields and no fields related to approvals, matchTag, or matchPreRelease:

```go
type KeelChartConfig struct {
    Policy               string         `json:"policy"`
    FilterTags           string         `json:"filterTags"`
    Extract              string         `json:"extract"`
    Trigger              types.TriggerType `json:"trigger"`
    PollSchedule         string         `json:"pollSchedule"`
    PollTagsAfterCurrent bool           `json:"pollTagsAfterCurrent"`
    Images               []ImageDetails `json:"images"`
    NotificationChannels []string       `json:"notificationChannels"`
    Plc                  types.Policy   `json:"-"`
    Filter               types.Filter   `json:"-"`
}
```

`PollTagsAfterCurrent` is the Helm 3 form of the `keel.sh/pollTagsAfterCurrent` opt-in (see the image-poll-watcher specification) and MUST be copied to every tracked image of the release.

#### Scenario: Removed fields produce compile errors

- **WHEN** a developer references `KeelChartConfig{}.MatchTag` or `KeelChartConfig{}.MatchPreRelease`
- **THEN** the Go compiler MUST reject the access with "undefined field"

#### Scenario: Approval-related fields are absent

- **WHEN** a developer inspects `KeelChartConfig`
- **THEN** no field named `Approvals` or `ApprovalDeadline` MUST be declared

#### Scenario: pollTagsAfterCurrent reaches the tracked images

- **GIVEN** release values with `keel.policy: semver:>=0.0.0`, `keel.trigger: poll`, `keel.pollTagsAfterCurrent: true` and one entry under `keel.images`
- **WHEN** the Helm 3 provider builds the release's tracked images
- **THEN** the tracked image MUST be opted in to listing after the current tag
- **AND** without `keel.pollTagsAfterCurrent` the tracked image MUST NOT be opted in

#### Scenario: Non-boolean pollTagsAfterCurrent fails the keel block

- **GIVEN** release values with `keel.policy: semver:>=0.0.0` and the quoted string `keel.pollTagsAfterCurrent: "true"`
- **WHEN** the Helm 3 provider reads the release's `keel:` block
- **THEN** reading the block MUST fail, as for an invalid `keel.trigger`
- **AND** the release MUST NOT contribute tracked images
