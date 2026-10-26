## ADDED Requirements

### Requirement: Opted-In Image Volume References Are Tracked

For a Kubernetes workload with a valid policy and `keel.sh/imageVolumes: "true"` (as defined in the provider-update-decision specification), the Kubernetes provider SHALL report each considered image volume reference as a tracked image carrying the same policy, filter, trigger, poll schedule and pull secrets as the workload's container images. Without the opt-in, image volume references MUST NOT be reported.

#### Scenario: Opted-in volume reference is tracked with the workload's settings

- **GIVEN** a Deployment with `keel.sh/policy: "semver:~1.25"`, `keel.sh/trigger: poll`, `keel.sh/imageVolumes: "true"` and `imagePullSecrets: [regcred]`
- **AND** it runs container `nginx:1.0.0` and has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** the provider's tracked images are listed
- **THEN** the list MUST contain `gcr.io/team/data:1.25.3` and `nginx:1.0.0`
- **AND** the `gcr.io/team/data` entry MUST carry the `semver:~1.25` policy, the `poll` trigger and the `regcred` secret

#### Scenario: Volume reference without opt-in is not tracked

- **GIVEN** a Deployment with `keel.sh/policy: "force"`, no `keel.sh/imageVolumes` key, container `nginx:1.0.0`, and an image volume referencing `gcr.io/team/data:1`
- **WHEN** the provider's tracked images are listed
- **THEN** the list MUST contain `nginx:1.0.0`
- **AND** it MUST NOT contain `gcr.io/team/data:1`

#### Scenario: Volume without an image reference is ignored

- **GIVEN** a Deployment with `keel.sh/policy: "force"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an `emptyDir` volume and an image volume whose reference is empty
- **WHEN** the provider's tracked images are listed
- **THEN** neither volume MUST contribute a tracked image
