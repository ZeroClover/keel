## 1. Baseline (before any edit)

- [ ] 1.1 On unmodified master, pick a scratch directory outside the repository (`WORK=$(mktemp -d)`). Build the baseline binary the way master's image builds it, with `CGO_ENABLED=0 GOTOOLCHAIN=go1.23.4 go build -o $WORK/keel-base ./cmd/keel`, and the two Helm CLIs with `GOBIN=$WORK/helm313 go install helm.sh/helm/v3/cmd/helm@v3.13.1` and `GOBIN=$WORK/helm318 go install helm.sh/helm/v3/cmd/helm@v3.18.6`. Verify: `$WORK/helm313/helm version` and `$WORK/helm318/helm version` print v3.13 and v3.18; `go version -m $WORK/keel-base` shows `go1.23.4` and `CGO_ENABLED=0`; `$WORK/keel-base --help` exits 0. The cluster runs in 8.6/8.7 use GNU `timeout` (on macOS from Homebrew `coreutils`).

## 2. Go toolchain pin

- [ ] 2.1 Run `go mod edit -go=1.26.0` and add no `toolchain` line. Verify: `go mod edit -json` shows `"Go": "1.26.0"` and no `Toolchain` field.
- [ ] 2.2 Change `Dockerfile:1` to `FROM golang:1.26.10-alpine AS go-build`, and `.github/workflows/ci.yml:22` (job `test`, step "Set up Go") to `go-version: "1.26.10"`. Leave `Dockerfile.debian`, `Dockerfile.debug`, `Dockerfile.tests` and `Dockerfile.local` untouched. Verify: `grep -n 'golang:' Dockerfile` and `grep -n 'go-version' .github/workflows/ci.yml` both show `1.26.10`, and `git diff --stat` lists no `Dockerfile.*` file.
- [ ] 2.3 In `docs/agents/development.md`, replace line 7 with ``- Go `1.26`: `go.mod` declares `go 1.26.0`; CI and `golang:1.26.10-alpine` in `Dockerfile` build with Go 1.26.10. No `vendor/` directory; modules are downloaded.``, and change line 37 to ``| `test` | `make test` on Go 1.26.10 |``. Verify: `grep -n '1\.23' docs/agents/development.md` prints nothing.

## 3. Module versions

- [ ] 3.1 Point the replace directives at the new lines: `go mod edit -replace=helm.sh/helm/v3=helm.sh/helm/v3@v3.18.6`, and for each `k8s.io/*` replace in `go.mod:5-27` (all 21 lines, not `k8s.io/kubernetes` at `go.mod:31`) `go mod edit -replace=<path>=<path>@v0.33.3`. Verify: `go mod edit -json` lists every `k8s.io/*` replacement except `k8s.io/kubernetes` at `v0.33.3`, Helm's at `v3.18.6`, and `k8s.io/kubernetes => v1.28.3` unchanged.
- [ ] 3.2 Raise the requirements in one command (the `@none` drops the separate `grpc/stats/opentelemetry` module; without it and storage v1.56.0 the build fails with "ambiguous import"):
  `go get helm.sh/helm/v3@v3.18.6 k8s.io/api@v0.33.3 k8s.io/apimachinery@v0.33.3 k8s.io/cli-runtime@v0.33.3 k8s.io/client-go@v0.33.3 github.com/aws/aws-sdk-go-v2/config@v1.32.35 github.com/aws/aws-sdk-go-v2/service/ecr@v1.60.4 cloud.google.com/go/pubsub/v2@v2.6.1 google.golang.org/grpc@v1.83.1 github.com/distribution/distribution/v3@v3.1.1 github.com/distribution/reference@v0.6.0 cloud.google.com/go/storage@v1.56.0 google.golang.org/grpc/stats/opentelemetry@none github.com/containerd/containerd@v1.7.36 golang.org/x/net@v0.60.0 golang.org/x/crypto@v0.58.0 github.com/golang-jwt/jwt/v4@v4.5.2 go.opentelemetry.io/otel/sdk@v1.45.0 oras.land/oras-go/v2@v2.6.2`.
  Verify: `go list -m helm.sh/helm/v3 k8s.io/client-go google.golang.org/grpc github.com/containerd/containerd` shows v3.18.6, v0.33.3, v1.83.1 and v1.7.36. The build is expected to fail until groups 4-6 are done.

## 4. distribution/reference

- [ ] 4.1 In `util/image/reference.go:9`, import `github.com/distribution/reference` instead of `github.com/distribution/distribution/v3/reference`. Leave the commented-out import on line 8 alone. Verify: `go test ./util/image/... ./registry/...` passes (registry tests need network to Docker Hub and Quay).

## 5. ECR credentials helper (aws-sdk-go-v2, no token in logs)

- [ ] 5.1 Rewrite `extension/credentialshelper/aws/aws.go` as in upstream `18931047`. Replace the v1 imports (lines 11-15) with `context`, `github.com/aws/aws-sdk-go-v2/config` and `github.com/aws/aws-sdk-go-v2/service/ecr`. After the cache lookup, and only on a miss, load `config.LoadDefaultConfig(ctx, config.WithRegion(region))` (return `fmt.Errorf("failed to load AWS configuration: %w", err)` on failure) and call `ecr.NewFromConfig(cfg).GetAuthorizationToken(ctx, &ecr.GetAuthorizationTokenInput{})`. On an API error, log it once with `log.WithError(err).Error(...)` and return it; the `awserr` switch and its `fmt.Println` calls go. In the loop over `AuthorizationData`:
  - skip entries whose `ProxyEndpoint` or `AuthorizationToken` is nil;
  - drop the `"token"` field from the "checking registry" debug log;
  - compare the domain parts only when both `strings.SplitN(host, ".", 2)` results have two elements;
  - return `fmt.Errorf("failed to decode authentication token: %w", err)` without the token.

  Delete `newAwsSession`. Verify: `grep -n 'aws-sdk-go/\|AuthorizationToken,\|"token"' extension/credentialshelper/aws/aws.go` finds no v1 import, no token log field, and no token in an error format.
- [ ] 5.2 Add `TestGetCredentialsDoesNotLogToken` to `extension/credentialshelper/aws/aws_test.go`.
  - Setup: an `httptest.Server` answers the ECR JSON call with `{"authorizationData":[{}, {"authorizationToken":"<tok>","proxyEndpoint":"https://localhost"}, {"authorizationToken":"<tok>","proxyEndpoint":"https://528670773427.dkr.ecr.us-east-2.amazonaws.com"}]}`, where `<tok>` is base64 of `AWS:SECRETPASSWORD`. Set with `t.Setenv`: `AWS_ENDPOINT_URL_ECR=<server URL>`, `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` test values, `AWS_CONFIG_FILE`/`AWS_SHARED_CREDENTIALS_FILE` pointing to missing files under `t.TempDir()`, `AWS_EC2_METADATA_DISABLED=true`.
  - Logs: capture with `github.com/sirupsen/logrus/hooks/test.NewGlobal()` at `DebugLevel`, and restore the level afterwards.
  - Assert: `New().GetCredentials` for `528670773427.dkr.ecr.us-east-2.amazonaws.com/webhook-demo:master` returns user `AWS` / password `SECRETPASSWORD`; the empty entry and the dot-less host are skipped without a panic; no captured entry (`entry.String()`) contains `<tok>` or `SECRETPASSWORD`.

  Add `TestGetCredentialsDecodeErrorOmitsToken`: same setup, but the matching entry's token is `!!SECRETTOKEN!!` (not base64). Assert: the returned error and every captured entry omit `SECRETTOKEN`. Verify: `go test -count=1 ./extension/credentialshelper/aws/` passes offline, with `AWS_ACCESS_KEY_ID` unset in the shell so the existing live-AWS tests skip.
- [ ] 5.3 In `docs/agents/known-issues.md:29` (Security), remove only the clause `; the ECR token is logged at debug level (`extension/credentialshelper/aws/aws.go`)`, leaving `- Secret decode failures log raw secret data (`secrets/secrets.go`).`. If `harden-notification-senders-and-credential-logs` has already landed and the bullet holds only the ECR clause, delete the whole bullet. Verify: `grep -n 'ECR' docs/agents/known-issues.md` prints nothing.

## 6. GCR Pub/Sub trigger (pubsub/v2, context dialer)

- [ ] 6.1 Rewrite `trigger/pubsub/pubsub.go` as in upstream `18931047` and `a010b200`:
  - Imports: standard `context` instead of `golang.org/x/net/context`; `cloud.google.com/go/pubsub/v2` and `.../pubsub/v2/apiv1/pubsubpb`; `google.golang.org/grpc/codes` and `.../status`.
  - Delete the unused `pubsubImplementer` interface.
  - `WithKeepAliveDialer` returns `grpc.WithContextDialer` with `net.Dialer{KeepAlive: 10 * time.Second}` and `DialContext(ctx, "tcp", addr)`.
  - `ensureTopic` `GetTopic`s `projects/<s.project>/topics/<id>`. It returns nil if the topic exists, a wrapped error unless the code is `NotFound`, and otherwise calls `CreateTopic`, treating `AlreadyExists` as success.
  - `ensureSubscription` does the same with `GetSubscription`/`CreateSubscription` for `projects/<s.project>/subscriptions/<id>`, with `Topic: projects/<s.project>/topics/<topic>` and `AckDeadlineSeconds: 10`.
  - `Subscribe` uses `s.client.Subscriber(subscription)` and sets `ReceiveSettings.NumGoroutines = 10` before `Receive`.

  Leave `manager.go` and `manager_test.go` unchanged. Verify: `grep -rn 'grpc.WithDialer\|"cloud.google.com/go/pubsub"$' trigger/` prints nothing.
- [ ] 6.2 In `trigger/pubsub/pubsub_test.go`, import `cloud.google.com/go/pubsub/v2` and standard `context`. Add upstream's `TestWithKeepAliveDialer` (from `a010b200`: a `grpc.NewClient` with insecure credentials and `WithKeepAliveDialer()` must reach a local TCP listener within 1 s). Add `TestEnsureTopicAndSubscription`: start `cloud.google.com/go/pubsub/v2/pstest.NewServer()`, build a client with `option.WithEndpoint(srv.Addr)`, `option.WithoutAuthentication()` and `option.WithGRPCDialOption(grpc.WithTransportCredentials(insecure.NewCredentials()))`, and call `ensureTopic(ctx, "gcr")` and `ensureSubscription(ctx, "sub", "gcr")` twice on `&PubsubSubscriber{project: "proj", client: client}`. Assert that both rounds return nil, and that `GetSubscription` for `projects/proj/subscriptions/sub` returns topic `projects/proj/topics/gcr` and `AckDeadlineSeconds == 10`. Verify: `go test -count=1 ./trigger/pubsub/...` passes offline (including the existing `TestCallback` and manager tests).

## 7. Module tidy and build-graph checks

- [ ] 7.1 Run `go mod tidy`. Verify: a second `go mod tidy -diff` exits 0, `go mod verify` succeeds, and `go.mod` no longer lists `github.com/aws/aws-sdk-go`, `cloud.google.com/go/pubsub` (v1), `github.com/docker/docker` or `google.golang.org/grpc/stats/opentelemetry`.
- [ ] 7.2 Check the `go-toolchain-and-dependencies` scenarios:
  - `go mod edit -json` shows `"Go": "1.26.0"` and no `Toolchain` field;
  - `go list -m helm.sh/helm/v3 k8s.io/api k8s.io/apimachinery k8s.io/cli-runtime k8s.io/client-go` resolves to `v3.18.6` and `v0.33.3` throughout;
  - `CGO_ENABLED=0 GOOS=linux go list -deps -test -f '{{with .Module}}{{.Path}}{{end}}' ./... | sort -u | grep -x -e github.com/aws/aws-sdk-go -e cloud.google.com/go/pubsub` prints nothing (exit 1);
  - `git grep -n 'grpc.WithDialer(' -- '*.go'` prints nothing.
- [ ] 7.3 Run `CGO_ENABLED=0 GOOS=linux GOTOOLCHAIN=go1.26.10 go build ./cmd/keel` and `GOTOOLCHAIN=go1.26.10 go test -c -o /dev/null ./tests`. Verify: both succeed (the cgo-free build requirement still holds, and the E2E package compiles against client-go v0.33.3).

## 8. Integration verification

- [ ] 8.1 Run `GOTOOLCHAIN=go1.26.10 make test` with network access, the toolchain CI pins. Verify: all packages pass; without network only the Docker Hub/Quay/Zalando registry tests may fail, and only for network reasons.
- [ ] 8.2 Run `GOTOOLCHAIN=go1.26.10 go run golang.org/x/vuln/cmd/govulncheck@latest ./...`. Verify:
  - no standard-library finding;
  - the reachable findings are exactly the five design.md lists (GO-2026-6791, GO-2026-5622, GO-2026-5338, GO-2026-5064, GO-2026-5932), each with `Fixed in: N/A`.

  If an advisory published after this proposal shows up with a fixed version, raise that module in task 3.2, re-run groups 7-8, and add the ID to design.md.
- [ ] 8.3 Run `docker build -t keel-deps-test .`, then:
  - `docker run --rm --entrypoint /bin/keel keel-deps-test --help`;
  - `docker create --name keel-deps-bin keel-deps-test`, `docker cp keel-deps-bin:/bin/keel $WORK/keel-image`, `docker rm keel-deps-bin`, then `go version $WORK/keel-image`;
  - `docker run --rm --entrypoint ldd keel-deps-test /bin/keel` (or an equivalent check).

  Verify: the build succeeds; `--help` exits 0; `go version` reports `go1.26.10`; `ldd` reports `Not a valid dynamic program` (no dynamic C library dependencies).
- [ ] 8.4 Start the cluster:
  - `docker run -d --name keel-deps-k3s --privileged -p 127.0.0.1:6443:6443 rancher/k3s:v1.33.5-k3s1 server --disable=traefik --disable=metrics-server`;
  - wait until `docker exec keel-deps-k3s kubectl get nodes` lists a node, then `docker exec keel-deps-k3s kubectl wait --for=condition=Ready node --all --timeout=180s`;
  - `docker exec keel-deps-k3s cat /etc/rancher/k3s/k3s.yaml > $WORK/kubeconfig && chmod 600 $WORK/kubeconfig`.

  Verify: `KUBECONFIG=$WORK/kubeconfig kubectl get nodes` shows the node Ready.
- [ ] 8.5 Write a test chart `$WORK/chart`:
  - `Chart.yaml`: `apiVersion: v2`, name `keel-helm-check`, version `0.1.0`;
  - `values.yaml`: `replicaCount: 1`, `image.repository: keelhq/push-workflow-example`, `image.tag: "0.1.0"`, and `keel: {policy: "semver:^0", trigger: poll, pollSchedule: "@every 10s", images: [{repository: image.repository, tag: image.tag}]}`;
  - `values.schema.json` (draft-07) requiring integer `replicaCount` ≥ 1 and string `image.repository` / `image.tag`;
  - `templates/deployment.yaml`: one Deployment named after the release, with `replicas: {{ .Values.replicaCount }}` and image `{{ .Values.image.repository }}:{{ .Values.image.tag }}`.

  With `KUBECONFIG=$WORK/kubeconfig`, prepare the run:
  - `$WORK/helm313/helm install rel313 $WORK/chart -n helm-check --create-namespace --set replicaCount=2`;
  - `$WORK/helm318/helm install rel318 $WORK/chart -n helm-check --set replicaCount=2`;
  - `kubectl create namespace k8s-check`, `kubectl -n k8s-check create deployment wd --image=keelhq/push-workflow-example:0.1.0`, and `kubectl -n k8s-check annotate deployment wd keel.sh/policy='semver:^0' keel.sh/trigger=poll keel.sh/pollSchedule='@every 10s'`.

  Verify: both releases are at revision 1.
- [ ] 8.6 Baseline run: `KUBECONFIG=$WORK/kubeconfig HELM3_PROVIDER=true DEBUG=true XDG_DATA_HOME=$WORK/data-base timeout -s INT 90 $WORK/keel-base --no-incluster --kubeconfig $WORK/kubeconfig --ui-dir $WORK/none > $WORK/keel-base.log 2>&1`. Keel stops on SIGINT, so the step ends when the timeout fires. Ignore its exit status and judge the run by the log and the cluster state. Record `$WORK/helm318/helm list -n helm-check`, `$WORK/helm318/helm get values <rel> -n helm-check -o json` and the Deployment image as the baseline. Then reset: `$WORK/helm318/helm uninstall rel313 rel318 -n helm-check`, `kubectl delete namespace k8s-check`, and repeat the installs and Deployment creation from 8.5. Verify: the reset leaves both releases at revision 1 and `wd` at `0.1.0`.
- [ ] 8.7 Upgraded run: build the changed tree as the image builds it, with `CGO_ENABLED=0 GOTOOLCHAIN=go1.26.10 go build -o $WORK/keel-new ./cmd/keel`, and check with `go version -m $WORK/keel-new` that it shows `go1.26.10` and `CGO_ENABLED=0`. Then run the same command as 8.6 with `$WORK/keel-new`, `XDG_DATA_HOME=$WORK/data-new` and log `$WORK/keel-new.log`. Verify, and compare with the baseline:
  - `rel313` and `rel318` are at revision 2 with status `deployed`;
  - `helm get values` for each shows `{"image":{"tag":"0.10.0"},"replicaCount":2}` (`ReuseValues` kept the user value);
  - each Deployment has 2 replicas and image `keelhq/push-workflow-example:0.10.0`;
  - `k8s-check/wd` has image `0.10.0` and a `kubernetes.io/change-cause` of `keel automated update, version 0.1.0 -> 0.10.0 …`;
  - `grep -c 'level=error\|level=fatal' $WORK/keel-new.log` is 0.

  Any difference from the baseline must be explained before finishing.
- [ ] 8.8 Clean up: `docker rm -f keel-deps-k3s`, `docker rmi keel-deps-test`, `rm -rf $WORK`. Run `gofmt -l` on the changed Go files and `openspec validate upgrade-go-and-dependencies --strict`. Verify: `gofmt -l` prints nothing, validation passes, and `git status --short` shows only the files this change names, plus the change directory.
