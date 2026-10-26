## ADDED Requirements

### Requirement: Poll Events Reach Only Poll-Triggered Resources

A provider SHALL apply an event whose `TriggerName` is `poll` only to resources whose trigger is `poll`: for Kubernetes workloads the `keel.sh/trigger` value (annotation first, then label), for Helm 3 releases the `keel.trigger` value. A resource with any other trigger, or none, MUST NOT be updated by a poll event. This check limits which resources receive the event; it is not a policy check. Non-poll events still reach every resource using the repository, whatever its trigger.

#### Scenario: Poll event skips a Deployment without trigger poll

- **GIVEN** Deployment `poll-dep` runs `registry.example.com/team/app:1.0.0` with `keel.sh/policy: "force"` and `keel.sh/trigger: "poll"`
- **AND** Deployment `webhook-dep` runs `registry.example.com/team/app:1.0.0` with `keel.sh/policy: "force"` and no `keel.sh/trigger`
- **WHEN** the Kubernetes provider processes `types.Event{Repository: {Name: "registry.example.com/team/app", Tag: "2.0.0"}, TriggerName: "poll"}`
- **THEN** `poll-dep` MUST be updated to `registry.example.com/team/app:2.0.0`
- **AND** `webhook-dep` MUST NOT be updated

#### Scenario: Poll event does not bypass the policy of a resource without trigger poll

- **GIVEN** Deployment `webhook-dep` runs `nginx:1.25.3` with `keel.sh/policy: "semver:^1.25"` and `keel.sh/trigger: "webhook"`
- **WHEN** the Kubernetes provider processes a poll event for `nginx` with tag `1.24.0`
- **THEN** `webhook-dep` MUST NOT be updated

#### Scenario: Trigger set as a label is honored

- **GIVEN** a StatefulSet with `keel.sh/policy: "force"` and label `keel.sh/trigger: "poll"` (no trigger annotation)
- **WHEN** the Kubernetes provider processes a poll event with a different tag for the StatefulSet's image
- **THEN** the StatefulSet MUST be updated to the event tag

#### Scenario: Trigger annotation takes precedence over label

- **GIVEN** a Deployment with `keel.sh/policy: "force"`, label `keel.sh/trigger: "poll"` and annotation `keel.sh/trigger: "webhook"`
- **WHEN** the Kubernetes provider processes a poll event with a different tag for the Deployment's image
- **THEN** the Deployment MUST NOT be updated

#### Scenario: Poll event skips a Helm release without trigger poll

- **GIVEN** a Helm 3 release whose values contain `keel.policy: "semver:>=1.25.0, <1.26.0"`, no `keel.trigger`, and track `image.repository: gcr.io/v2-namespace/hello-world` with `image.tag: 1.25.3`
- **WHEN** the Helm 3 provider processes a poll event for `gcr.io/v2-namespace/hello-world` with tag `1.26.0`
- **THEN** the release MUST NOT be upgraded

#### Scenario: Poll event updates a Helm release with trigger poll

- **GIVEN** the same Helm 3 release with `keel.trigger: poll`
- **WHEN** the Helm 3 provider processes a poll event for `gcr.io/v2-namespace/hello-world` with tag `1.26.0`
- **THEN** the release MUST be upgraded with `image.tag` set to `1.26.0`
- **AND** the provider MUST NOT re-evaluate the release's policy

#### Scenario: Webhook event still reaches a resource without trigger poll

- **GIVEN** Deployment `webhook-dep` runs `nginx:1.25.3` with `keel.sh/policy: "semver:^1.25"` and no `keel.sh/trigger`
- **WHEN** the Kubernetes provider processes `types.Event{Repository: {Name: "library/nginx", Tag: "1.25.4"}, TriggerName: "native"}`
- **THEN** `webhook-dep` MUST be updated to `nginx:1.25.4` after passing policy admission

#### Scenario: Webhook event still reaches a resource with trigger poll

- **GIVEN** Deployment `poll-dep` runs `nginx:1.25.3` with `keel.sh/policy: "semver:^1.25"` and `keel.sh/trigger: "poll"`
- **WHEN** the Kubernetes provider processes `types.Event{Repository: {Name: "library/nginx", Tag: "1.25.4"}, TriggerName: "dockerhub"}`
- **THEN** `poll-dep` MUST be updated to `nginx:1.25.4` after passing policy admission

## MODIFIED Requirements

### Requirement: Poll Path Trusts Watcher-Selected Tag

When a `types.Event` originates from `WatchRepositoryTagsJob` (poll trigger), the event's tag has already been selected by the configured policy. The provider MUST NOT re-evaluate the policy.

#### Scenario: Poll event flows through without re-running policy

- **GIVEN** a Deployment with `keel.sh/policy: "semver:^1.25"` and `keel.sh/trigger: "poll"` runs `nginx:1.25.3`
- **AND** the poll trigger emits `nginx:1.25.4` (already selected by policy.Latest)
- **WHEN** the provider processes the event
- **THEN** the Deployment MUST be patched to `nginx:1.25.4`
- **AND** no second call to `policy.Latest` MUST occur in the provider path
