## ADDED Requirements

### Requirement: Poll Trigger Switch

Keel SHALL start the poll trigger at startup unless the `POLL` environment variable is exactly `0` or `false`. The comparison is exact and case-sensitive; an unset, empty or any other value leaves polling enabled. When polling is disabled, Keel MUST NOT start the repository watcher or the poll manager, MUST NOT query any registry for tags, and MUST NOT emit poll events. Other triggers and the providers MUST keep working.

#### Scenario: Unset POLL enables polling

- **GIVEN** the `POLL` environment variable is not set
- **WHEN** Keel starts
- **THEN** the poll trigger MUST start
- **AND** a Deployment with `keel.sh/trigger: poll` and a valid `keel.sh/policy` MUST be updated when its registry has a newer tag that the policy selects

#### Scenario: POLL=true enables polling

- **GIVEN** `POLL=true`, as rendered by the chart for `polling.enabled: true`
- **WHEN** Keel starts
- **THEN** the poll trigger MUST start

#### Scenario: POLL=false disables polling

- **GIVEN** `POLL=false`, as rendered by the chart for `polling.enabled: false`
- **AND** a Deployment with `keel.sh/trigger: poll`, `keel.sh/pollSchedule: "@every 30s"` and a valid `keel.sh/policy`, whose registry has a newer tag that the policy selects
- **WHEN** Keel runs for longer than two poll intervals
- **THEN** the poll trigger MUST NOT start
- **AND** no registry tag listing MUST be requested
- **AND** the Deployment MUST NOT be updated

#### Scenario: POLL=0 disables polling

- **GIVEN** `POLL=0`
- **WHEN** Keel starts
- **THEN** the poll trigger MUST NOT start

#### Scenario: Other values leave polling enabled

- **GIVEN** `POLL` is set to `FALSE`, `False`, `no`, `off` or the empty string
- **WHEN** Keel starts
- **THEN** the poll trigger MUST start

#### Scenario: Webhooks still work with polling disabled

- **GIVEN** `POLL=false`
- **AND** a Deployment running `registry.k8s.io/pause:3.8` with `keel.sh/policy: "semver:~3"`
- **WHEN** the native webhook receives an event for `registry.k8s.io/pause` with tag `3.9`
- **THEN** the Deployment MUST be updated to `registry.k8s.io/pause:3.9`
