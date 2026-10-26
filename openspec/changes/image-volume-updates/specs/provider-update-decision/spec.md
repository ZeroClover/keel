## ADDED Requirements

### Requirement: Image Volume Updates Are Opt-In

The Kubernetes provider SHALL treat the non-empty image volume references (`spec.volumes[].image.reference`) of a Deployment, StatefulSet, DaemonSet or CronJob pod template as update targets only when the workload sets `keel.sh/imageVolumes` to `"true"` as a label or an annotation. The key MUST match case-insensitively, and a label MUST take precedence over an annotation. When `keel.sh/monitorContainers` is set, only volumes whose name matches that regex SHALL be considered.

#### Scenario: Without opt-in an image volume is never updated

- **GIVEN** a Deployment with `keel.sh/policy: "force"` and no `keel.sh/imageVolumes` key
- **AND** it runs container `nginx:1.0.0` and has an image volume `data` referencing `gcr.io/team/data:1`
- **WHEN** an event for `gcr.io/team/data:2` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:1`
- **AND** the Deployment MUST NOT be updated

#### Scenario: Label opt-in with a case-variant key

- **GIVEN** a Deployment with `keel.sh/policy: "force"` and the label `keel.sh/ImageVolumes: "true"`
- **AND** it has an image volume `data` referencing `gcr.io/team/data:1`
- **WHEN** a webhook event for `gcr.io/team/data:2` is processed
- **THEN** the volume reference MUST become `gcr.io/team/data:2`

#### Scenario: Label takes precedence over annotation

- **GIVEN** a Deployment with `keel.sh/policy: "force"`, the label `keel.sh/imageVolumes: "false"` and the annotation `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume `data` referencing `gcr.io/team/data:1`
- **WHEN** an event for `gcr.io/team/data:2` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:1`

#### Scenario: Volume name excluded by monitorContainers

- **GIVEN** a Deployment with `keel.sh/policy: "force"`, `keel.sh/imageVolumes: "true"` and `keel.sh/monitorContainers: "^app$"`
- **AND** it has an image volume `data` referencing `gcr.io/team/data:1`
- **WHEN** an event for `gcr.io/team/data:2` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:1`

#### Scenario: CronJob image volume is updated

- **GIVEN** a CronJob with `keel.sh/policy: "force"` and `keel.sh/imageVolumes: "true"`
- **AND** its job template has an image volume `data` referencing `gcr.io/team/data:1`
- **WHEN** a webhook event for `gcr.io/team/data:2` is processed
- **THEN** the CronJob's image volume reference MUST become `gcr.io/team/data:2`
- **AND** the job template metadata MUST carry the `keel.sh/update-time` annotation

### Requirement: Image Volume References Use Container Admission

Each opted-in image volume reference SHALL be decided like a container image: the repository MUST match, its current tag MUST NOT be re-applied, a poll event MUST NOT re-evaluate the policy, and any other trigger MUST pass external policy admission against the reference's own current tag. An updated reference SHALL keep its registry form and stamp `keel.sh/update-time` where container updates do (CronJob: job template metadata).

#### Scenario: Webhook event outside the semver range leaves the volume unchanged

- **GIVEN** a Deployment with `keel.sh/policy: "semver:~1.25"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** a webhook event for `gcr.io/team/data:1.26.0` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:1.25.3`
- **AND** the Deployment MUST NOT be updated

#### Scenario: Webhook event inside the semver range updates the volume

- **GIVEN** a Deployment with `keel.sh/policy: "semver:~1.25"` and `keel.sh/imageVolumes: "true"`
- **AND** it runs container `nginx:1.0.0` and has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** a webhook event for `gcr.io/team/data:1.25.4` is processed
- **THEN** the volume reference MUST become `gcr.io/team/data:1.25.4`
- **AND** the container image MUST remain `nginx:1.0.0`
- **AND** the pod template MUST carry the `keel.sh/update-time` annotation

#### Scenario: Webhook event that downgrades the volume is rejected

- **GIVEN** a Deployment with `keel.sh/policy: "semver:~1.25"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** a webhook event for `gcr.io/team/data:1.25.2` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:1.25.3`

#### Scenario: Webhook event rejected by filterTags

- **GIVEN** a Deployment with `keel.sh/policy: "force"`, `keel.sh/filterTags: "^release-[0-9]+$"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `gcr.io/team/data:release-1`
- **WHEN** a webhook event for `gcr.io/team/data:dev-2` is processed
- **THEN** the volume reference MUST remain `gcr.io/team/data:release-1`

#### Scenario: Poll event updates the volume without re-running the policy

- **GIVEN** a Deployment with `keel.sh/policy: "semver:~1.25"`, `keel.sh/trigger: poll` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** a poll event for `gcr.io/team/data:1.26.0` is processed
- **THEN** the volume reference MUST become `gcr.io/team/data:1.26.0`, although external admission would reject `1.26.0` against `semver:~1.25`

#### Scenario: Event with the volume's current tag is a no-op

- **GIVEN** a Deployment with `keel.sh/policy: "force"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `gcr.io/team/data:1.25.3`
- **WHEN** an event for `gcr.io/team/data:1.25.3` is processed, from poll or from a webhook
- **THEN** the Deployment MUST NOT be updated
- **AND** no notification MUST be emitted for it

#### Scenario: Docker Hub reference keeps its short form

- **GIVEN** a Deployment with `keel.sh/policy: "force"` and `keel.sh/imageVolumes: "true"`
- **AND** it has an image volume referencing `karolisr/webhook-demo:0.0.8`
- **WHEN** a webhook event for `karolisr/webhook-demo:0.0.9` is processed
- **THEN** the volume reference MUST become exactly `karolisr/webhook-demo:0.0.9`
