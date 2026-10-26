## ADDED Requirements

### Requirement: Workload Update Conflicts Are Retried On The Live Object

When the API server rejects the Kubernetes provider's write of a Deployment, StatefulSet, DaemonSet or CronJob with a conflict, the provider SHALL read the workload again from the API server and retry the update on that live object, within at most 5 write attempts in total. Every write MUST carry the `resourceVersion` of the same object state its content was built from, so fields Keel does not change keep their live values.

#### Scenario: Concurrent unrelated change is preserved

- **GIVEN** a Deployment `default/app` with `keel.sh/policy: "semver:^1.25"` running `nginx:1.25.3`, cached by Keel with `replicas: 1` and `resourceVersion` `"1"`
- **AND** another client has since set `replicas: 5` and added env `FOO=bar` to the container, so the live object has `resourceVersion` `"2"`
- **WHEN** a webhook event for `nginx:1.25.4` is processed
- **THEN** the first write MUST carry `resourceVersion` `"1"` and MUST be rejected with a conflict
- **AND** the retried write MUST carry `resourceVersion` `"2"`
- **AND** the stored Deployment MUST run `nginx:1.25.4` with `replicas: 5` and env `FOO=bar`
- **AND** it MUST carry Keel's `kubernetes.io/change-cause` annotation and the pod-template `keel.sh/update-time` annotation
- **AND** exactly one success notification MUST be sent for the update

#### Scenario: Stale copy is never written over a newer object

- **GIVEN** Keel's cached copy of a workload is older than the live object
- **WHEN** the provider writes an update for it
- **THEN** no write MUST combine the cached copy's content with the live object's `resourceVersion`

#### Scenario: Persistent conflict is reported as a failure

- **GIVEN** every write of a workload is rejected with a conflict
- **WHEN** an event that qualifies for the workload is processed
- **THEN** the provider MUST stop after 5 write attempts
- **AND** it MUST log the conflict error and send the existing update-failure notification
- **AND** it MUST NOT send a success notification

#### Scenario: Non-conflict error is not retried

- **GIVEN** the write of a workload is rejected with `403 Forbidden`
- **WHEN** an event that qualifies for the workload is processed
- **THEN** the provider MUST make exactly one write attempt
- **AND** it MUST log the error and send the existing update-failure notification

#### Scenario: Workload deleted before the retry

- **GIVEN** the first write of a workload is rejected with a conflict
- **AND** reading the workload again returns `404 Not Found`
- **WHEN** the provider handles the conflict
- **THEN** it MUST NOT write again
- **AND** it MUST log the error and send the existing update-failure notification
