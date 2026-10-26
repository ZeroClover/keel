## ADDED Requirements

### Requirement: Chart Helm Provider Switch

The Keel Helm chart SHALL render `HELM3_PROVIDER=true` exactly when `helmProvider.enabled` is true (default `true`), together with `HELM_DRIVER` and `HELM_DRIVER_SQL_CONNECTION_STRING` when `helmProvider.helmDriver` and `helmProvider.helmDriverSqlConnectionString` are set. The chart MUST NOT define or read `helmProvider.version`, `helmProvider.tillerNamespace` or `helmProvider.tillerAddress`.

#### Scenario: Default install enables the Helm 3 provider

- **WHEN** the chart is rendered with its default values
- **THEN** the Keel container MUST have the environment variable `HELM3_PROVIDER` with value `true`
- **AND** it MUST NOT have `HELM_DRIVER` or `HELM_DRIVER_SQL_CONNECTION_STRING`

#### Scenario: Disabling the Helm provider

- **WHEN** the chart is rendered with `helmProvider.enabled=false` and `helmProvider.helmDriver=configmap`
- **THEN** the Keel container MUST NOT have `HELM3_PROVIDER`, `HELM_DRIVER` or `HELM_DRIVER_SQL_CONNECTION_STRING`

#### Scenario: Legacy version value is ignored

- **WHEN** the chart is rendered with `helmProvider.version=v2`
- **THEN** the rendered manifests MUST be identical to those rendered with default values
- **AND** the Keel container MUST have `HELM3_PROVIDER=true`

#### Scenario: Storage driver is passed through

- **WHEN** the chart is rendered with `helmProvider.helmDriver=sql` and `helmProvider.helmDriverSqlConnectionString=postgres://helm`
- **THEN** the Keel container MUST have `HELM3_PROVIDER=true`, `HELM_DRIVER=sql` and `HELM_DRIVER_SQL_CONNECTION_STRING=postgres://helm`

### Requirement: Chart RBAC for Helm Release Storage

The chart's ClusterRole SHALL grant `list`, `create` and `update` on core `secrets`, through a rule appended after `rbac.clusterRole.rules`, when `rbac.enabled`, `rbac.clusterRole.create` and `helmProvider.enabled` are true and `helmProvider.helmDriver` is unset, `secret` or `secrets`. Otherwise the chart MUST NOT add secret write verbs beyond `rbac.clusterRole.rules`.

#### Scenario: Default install can upgrade a release

- **GIVEN** the chart is installed with default values in namespace `keel`
- **AND** a Helm release in namespace `demo` contains only a Deployment and has `keel.policy`, `keel.trigger: poll`, `keel.pollSchedule` and `keel.images` values that select a newer image tag
- **WHEN** Keel's Helm 3 provider upgrades the release while running as the chart's ServiceAccount
- **THEN** the upgrade MUST succeed without a `forbidden` error
- **AND** the release history MUST show the new revision `deployed` and the previous revision `superseded`

#### Scenario: Default ServiceAccount permissions on secrets

- **GIVEN** the chart is installed with default values
- **WHEN** `kubectl auth can-i <verb> secrets --as=system:serviceaccount:<release-namespace>:<serviceaccount> -n <any-namespace>` is evaluated
- **THEN** the answer MUST be `yes` for `get`, `list`, `watch`, `create` and `update`
- **AND** the answer MUST be `no` for `patch` and `delete`

#### Scenario: Helm provider disabled grants no secret writes

- **GIVEN** the chart is installed with `helmProvider.enabled=false` and otherwise default values
- **WHEN** `kubectl auth can-i` is evaluated for the Keel ServiceAccount on `secrets` in any namespace
- **THEN** the answer MUST be `no` for `create`, `update`, `patch` and `delete`

#### Scenario: Non-secret storage driver grants no secret writes

- **WHEN** the chart is rendered with `helmProvider.helmDriver` set to `configmap`, `configmaps`, `sql` or `memory`
- **THEN** the ClusterRole MUST NOT contain the Helm release storage rule

#### Scenario: User-supplied rules keep the storage rule

- **WHEN** the chart is rendered with default `helmProvider` values and a custom `rbac.clusterRole.rules` list that does not mention `secrets`
- **THEN** the ClusterRole MUST contain the user's rules followed by the rule granting `list`, `create` and `update` on `secrets`
