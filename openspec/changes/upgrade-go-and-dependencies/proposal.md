## Why

The fork builds with Go 1.23 (`go.mod:3` `go 1.23.0`, `Dockerfile:1` `golang:1.23.4-alpine`, `.github/workflows/ci.yml:22` `go-version: "1.23"`) on a dependency set that is more than a year old. `govulncheck` on fork master reports 35 reachable vulnerabilities in 10 modules (containerd, x/net, helm 3.13.1, otel sdk, grpc, docker, distribution, x/text, x/crypto, jwt), and a package scan of Go 1.23.4 lists 69 standard-library advisories, fixed in releases up to go1.26.10 (the newest is GO-2026-6809). Keel also still uses the AWS SDK for Go v1 (end of support) and the Pub/Sub v1 client, and the ECR credentials helper writes the ECR authorization token into a debug log and into an error message (known issue, `docs/agents/known-issues.md:29`). Upstream fixed the SDK and gRPC part in `99c9ba40`, `18931047` and `a010b200`. The user decided to do the upstream-equivalent work and the Helm and Kubernetes library upgrades together ("一起升级").

## What Changes

- Raise `go.mod` to `go 1.26.0` and build with Go 1.26.10 in the primary `Dockerfile` (`golang:1.26.10-alpine`) and in the CI unit-test job.
- Move the ECR credentials helper from `github.com/aws/aws-sdk-go` to `aws-sdk-go-v2` (`config.LoadDefaultConfig` + `ecr.NewFromConfig`), as in upstream `18931047`. The helper stops logging the ECR authorization token and stops putting it into error text. It also skips authorization entries that have no endpoint or token, and endpoint hosts without a dot.
- Move the GCR Pub/Sub trigger from `cloud.google.com/go/pubsub` to `cloud.google.com/go/pubsub/v2`, as in upstream `18931047`. Topic and subscription are still created when missing, with the same project, names and 10 s ack deadline. "Already exists" now counts as success. Receive keeps 10 streaming-pull goroutines (the v1 default; v2 defaults to 1).
- Replace the deprecated `grpc.WithDialer` keep-alive dialer with `grpc.WithContextDialer`, as in upstream `a010b200`. Move `google.golang.org/grpc` to v1.83.1, the first release with the newest gRPC advisory's fix (upstream moved to v1.82.1).
- Move `helm.sh/helm/v3` from v3.13.1 (`go.mod:29` replace; `go.mod:70` requires v3.16.3) to v3.18.6 in both places, and every `k8s.io/*` replace and require from v0.31.3 to v0.33.3, the version Helm v3.18.6 itself requires.
- Switch `util/image/reference.go` from `github.com/distribution/distribution/v3/reference` to `github.com/distribution/reference`, because distribution v3.1.x no longer ships that package. Move distribution v3 to v3.1.1.
- Raise the vulnerable transitive modules to versions with fixes: containerd v1.7.36, x/net v0.60.0, x/crypto v0.58.0, otel sdk v1.45.0, jwt/v4 v4.5.2, oras-go/v2 v2.6.2. `github.com/docker/docker` leaves the module graph.
- Update `docs/agents/development.md:7` and `:37` to the new Go version, and remove the ECR clause from `docs/agents/known-issues.md:29`.

No configuration, annotation, Helm value, HTTP route or event semantics change. Existing ECR credentials (env keys, IRSA) and the Pub/Sub env vars keep working. The AWS SDK v2 default chain also reads `~/.aws/config` without `AWS_SDK_LOAD_CONFIG`.

## Capabilities

### New Capabilities
- `go-toolchain-and-dependencies`: the Go toolchain Keel declares and builds with, the Helm and Kubernetes library lines it is built against, the SDKs that must stay out of its build graph, and the vulnerability check that every toolchain or dependency upgrade must pass.

### Modified Capabilities
(none)

## Impact

- Code: `extension/credentialshelper/aws/aws.go`, `trigger/pubsub/pubsub.go`, `trigger/pubsub/pubsub_test.go`, `util/image/reference.go`, plus new tests in `extension/credentialshelper/aws/` and `trigger/pubsub/`.
- Build: `go.mod`, `go.sum`, `Dockerfile` (Go stage only), `.github/workflows/ci.yml` (`test` job). The legacy `Dockerfile.*` files are not touched.
- Docs: `docs/agents/development.md`, `docs/agents/known-issues.md`.
- Runtime: the Helm 3 provider runs Helm v3.18.6 library code (list, upgrade with `Force` and `ReuseValues`), and the Kubernetes provider and informers run client-go v0.33.3. The tasks include a check on a real cluster.
- Depends on: none.
- Interacts with:
  - `harden-notification-senders-and-credential-logs`: both changes edit the same bullet at `docs/agents/known-issues.md:29` (Security). This change removes only the ECR clause.
  - Every sibling that edits `go.mod`/`go.sum` or Go code built against client-go or Helm: `force-policy-never-downgrade`, `poll-events-respect-trigger`, `async-notification-delivery`, `harden-notification-senders-and-credential-logs`, plus `reduce-helm-release-polling`, `retry-workload-update-conflicts`, `event-pipeline-backpressure` and `image-volume-updates` from the next wave. Whichever lands second rebases onto the other's `go.mod`/`go.sum` and runs `go mod tidy`.
  - `chart-enable-helm3-provider`: the in-cluster Helm 3 provider needs that change's RBAC fix, so this change checks Helm out of cluster.
