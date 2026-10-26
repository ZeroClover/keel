## ADDED Requirements

### Requirement: Conflict Retries Repeat The Decision On The Live Object

Before retrying a workload write after a conflict, the Kubernetes provider SHALL decide again, on the live object, exactly as for a newly arrived event: policy and filter from the live labels and annotations, current tags from the live object's tracked image references, poll events trusted, all other triggers through external policy admission. If that decision finds nothing to update, the provider MUST NOT write and MUST NOT send a success or failure notification.

#### Scenario: Live object already runs the event tag

- **GIVEN** Keel cached a Deployment running `nginx:1.25.3` with `keel.sh/policy: "semver:^1.25"`
- **AND** another client has already set the live Deployment to `nginx:1.25.4`
- **WHEN** a webhook event for `nginx:1.25.4` is processed and the first write is rejected with a conflict
- **THEN** the provider MUST NOT write the Deployment again
- **AND** it MUST NOT send a success or failure notification for it

#### Scenario: External event no longer admitted against the live tag

- **GIVEN** Keel cached a Deployment running `nginx:1.25.3` with `keel.sh/policy: "semver:^1.25"`
- **AND** another client has set the live Deployment to `nginx:1.25.5`
- **WHEN** a webhook event for `nginx:1.25.4` is processed and the first write is rejected with a conflict
- **THEN** the provider MUST evaluate the event tag against current tag `1.25.5`
- **AND** it MUST NOT write the Deployment again

#### Scenario: Poll event stays trusted on retry

- **GIVEN** Keel cached a Deployment running `nginx:1.25.3` with `keel.sh/policy: "semver:~1.25"` and `keel.sh/trigger: poll`
- **AND** another client has set the live Deployment to `nginx:1.25.5`
- **WHEN** a poll event for `nginx:1.26.0` is processed and the first write is rejected with a conflict
- **THEN** the provider MUST NOT re-evaluate the policy for the event tag, although external admission would reject `1.26.0` against `semver:~1.25` (`>=1.25.0 <1.26.0`)
- **AND** the live Deployment MUST be written with `nginx:1.26.0`

#### Scenario: Policy removed from the live object

- **GIVEN** Keel cached a Deployment with `keel.sh/policy: "force"` running `app:1`
- **AND** another client has removed `keel.sh/policy` from the live Deployment
- **WHEN** an event for `app:2` is processed and the first write is rejected with a conflict
- **THEN** the provider MUST NOT write the Deployment again
