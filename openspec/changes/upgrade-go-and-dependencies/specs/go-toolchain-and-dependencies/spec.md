## Purpose

Define the Go toolchain Keel declares and builds with, the Helm and Kubernetes library lines it is built against, the SDKs that must stay out of its build graph, and the vulnerability check every toolchain or dependency upgrade must pass.

## ADDED Requirements

### Requirement: Pinned Go Toolchain
Keel's `go.mod` SHALL declare `go 1.26.0`. The primary `Dockerfile` Go build stage and the CI unit-test job SHALL both build with the same exact Go patch release, and that release MUST be Go 1.26.10 or a later 1.26 patch release.

#### Scenario: go.mod declares the language floor
- **WHEN** a developer runs `go mod edit -json` and reads the `Go` field
- **THEN** the value MUST be `1.26.0`

#### Scenario: Dockerfile and CI use the same pinned patch release
- **WHEN** a developer compares the `golang:<version>-alpine` tag in the primary `Dockerfile` with the `go-version` given to `actions/setup-go` in the `test` job of `.github/workflows/ci.yml`
- **THEN** both MUST name the same exact `1.26.<patch>` version
- **AND** `<patch>` MUST be 10 or greater

### Requirement: Pinned Helm And Kubernetes Library Lines
Keel SHALL be built against `helm.sh/helm/v3` from the v3.18 line and against the release-aligned Kubernetes modules from the v0.33 line. Every `k8s.io/*` replace directive other than the one for `k8s.io/kubernetes`, and every directly required `k8s.io/*` module, SHALL resolve to the same v0.33 patch release. Independently versioned `k8s.io` modules such as `klog/v2`, `utils` and `kube-openapi` are not bound to that line.

#### Scenario: Helm resolves to the 3.18 line
- **WHEN** a developer runs `go list -m helm.sh/helm/v3`
- **THEN** the resolved version MUST be `v3.18.<patch>`

#### Scenario: Kubernetes modules resolve to one 0.33 release
- **WHEN** a developer runs `go list -m k8s.io/api k8s.io/apimachinery k8s.io/cli-runtime k8s.io/client-go`
- **THEN** every resolved version MUST be the same `v0.33.<patch>`

### Requirement: Retired SDKs Excluded From The Build Graph
The build graph of Keel's packages and their tests SHALL NOT include packages from `github.com/aws/aws-sdk-go` (AWS SDK for Go v1) or `cloud.google.com/go/pubsub` (Pub/Sub v1), and Keel source SHALL NOT call the deprecated `grpc.WithDialer`. Those modules may still appear in the module graph as requirements of other modules.

#### Scenario: Build graph has no v1 AWS or Pub/Sub module
- **WHEN** a developer runs `CGO_ENABLED=0 GOOS=linux go list -deps -test -f '{{with .Module}}{{.Path}}{{end}}' ./... | sort -u`
- **THEN** the output MUST NOT contain the line `github.com/aws/aws-sdk-go`
- **AND** the output MUST NOT contain the line `cloud.google.com/go/pubsub`

#### Scenario: Source has no deprecated gRPC dialer
- **WHEN** a developer searches Keel's Go source files for `grpc.WithDialer(`
- **THEN** no file MUST contain it

### Requirement: Upgrades Leave No Fixable Reachable Vulnerability
A change that alters the Go toolchain pin, the `go` directive or `go.mod` requirements SHALL be checked with `govulncheck` in symbol mode using the pinned toolchain. After the change, every reachable vulnerability it reports MUST be one with no fixed version.

#### Scenario: Remaining reachable findings have no fix
- **WHEN** a developer runs `GOTOOLCHAIN=go<pinned version> go run golang.org/x/vuln/cmd/govulncheck@latest ./...` in the repository root
- **THEN** every vulnerability listed under "Symbol Results" MUST report `Fixed in: N/A`
