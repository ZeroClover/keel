## ADDED Requirements

### Requirement: Workload Discovery Interval

When the poll trigger is enabled, Keel SHALL ask the providers for tracked images once at startup and then once per discovery interval, and update the set of watched repositories from the result. The interval SHALL be 1 minute unless `POLL_SCAN_INTERVAL` is set to a non-empty Go duration greater than zero. A non-empty value that does not parse, or is zero or negative, MUST stop Keel at startup with an error naming the variable.

#### Scenario: Default interval

- **GIVEN** the poll trigger is enabled and `POLL_SCAN_INTERVAL` is unset or empty
- **WHEN** Keel starts
- **THEN** tracked images MUST be discovered immediately
- **AND** discovery MUST then repeat every 1 minute

#### Scenario: Custom interval

- **GIVEN** the poll trigger is enabled and `POLL_SCAN_INTERVAL=30s`
- **WHEN** Keel starts
- **THEN** tracked images MUST be discovered immediately
- **AND** discovery MUST then repeat every 30 seconds

#### Scenario: Workload created after startup waits for the next discovery

- **GIVEN** Keel is running with the default interval
- **WHEN** a Deployment with `keel.sh/trigger: poll` and a valid policy is created
- **THEN** its image MUST be handed to the poll watcher at the next discovery, at most 1 minute after creation
- **AND** a repository that is already watched MUST keep running on its own poll schedule regardless of the discovery interval

#### Scenario: Invalid interval stops startup

- **GIVEN** the poll trigger is enabled
- **WHEN** Keel starts with `POLL_SCAN_INTERVAL` set to `soon`, `0s` or `-1m`
- **THEN** Keel MUST exit with an error that names `POLL_SCAN_INTERVAL`
- **AND** Keel MUST NOT start polling with a fallback interval
