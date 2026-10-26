## ADDED Requirements

### Requirement: Chart Startup Probe

The Keel Helm chart SHALL render a `startupProbe` on the `keel` container of the Keel Deployment: an HTTP GET of `/healthz` on port `9300` with `periodSeconds: 5`, `timeoutSeconds: 5` and `failureThreshold: 30`, giving Keel 150 seconds to start listening before the kubelet restarts it. The probe MUST be rendered for every set of chart values; chart values MUST NOT remove or change it. The `livenessProbe` and `readinessProbe` of the container MUST stay as they are.

#### Scenario: Default install guards startup

- **WHEN** the chart is rendered with its default values
- **THEN** the `keel` container MUST have a `startupProbe` with `httpGet.path: /healthz`, `httpGet.port: 9300`, `periodSeconds: 5`, `timeoutSeconds: 5` and `failureThreshold: 30`
- **AND** the default values MUST NOT define a `startupProbe` key

#### Scenario: Upstream startup probe values have no effect

- **WHEN** the chart is rendered with `startupProbe.enabled=false` and `startupProbe.failureThreshold=3`
- **THEN** the rendered manifests MUST be identical to those rendered with default values

#### Scenario: Liveness and readiness probes are unchanged

- **WHEN** the chart is rendered with its default values
- **THEN** the `keel` container's `livenessProbe` and `readinessProbe` MUST each be an HTTP GET of `/healthz` on port `9300` with `initialDelaySeconds: 5` and `timeoutSeconds: 10`, and no other fields set

#### Scenario: Slow start is not killed by liveness

- **WHEN** Keel is installed from the chart into a cluster and its container does not answer `/healthz` for the first 60 seconds after starting
- **THEN** the kubelet MUST NOT restart the container during those 60 seconds
- **AND** MUST report startup probe failures, not liveness probe failures, as the reason for any restart before `/healthz` first succeeds
