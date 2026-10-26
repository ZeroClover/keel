## Why

chart 中 Keel 容器只有 liveness/readiness 探针(`chart/keel/templates/deployment.yaml:197-208`:`initialDelaySeconds: 5`、`timeoutSeconds: 10`,其余取 Kubernetes 默认值 `periodSeconds: 10`、`failureThreshold: 3`)。如果 Keel 在开始监听 `:9300` 之前卡住或变慢，kubelet 在容器启动后约 25 秒就会因 liveness 失败重启它;本地 k3s 实测为 28 秒(design.md → 证据)。这个启动预算没有显式声明，而是 liveness 参数的副产品。上游 `347b9aed`(fix(helm): guard startup with probe)给 chart 加了默认开启的 `startupProbe`,把启动预算放宽到 150 秒，并且在启动探针成功之前不运行 liveness/readiness。research 要素 10 采纳此提交。

上游这次提交不能直接 cherry-pick:模板里的 `{{- if eq .Values.auth.mode "external-proxy" }}` 分支来自上游的 OAuth 代理提交 `0886dadc`,本 fork 没有采纳该提交，所以 `values.yaml` 里没有 `auth` 块，按默认 values 渲染时会因空指针报错。上游的测试 helper `renderChart` 也不在这次提交里，而是在 `0886dadc` 引入的 `chart/keel/auth_mode_test.go` 中。

## What Changes

- 在 `chart/keel/templates/deployment.yaml` 的 Keel 容器中，于 `livenessProbe` 之前加入固定的 `startupProbe`:`httpGet /healthz :9300`,`periodSeconds: 5`、`timeoutSeconds: 5`、`failureThreshold: 30`(启动预算 150 秒)。这些参数与上游默认值相同。去掉上游的 `auth.mode` / oauth2-proxy 分支。
- 不新增 chart values。上游提供的 `startupProbe.enabled`、`initialDelaySeconds`、`periodSeconds`、`timeoutSeconds`、`failureThreshold` 都不引入，原因见 design.md → D2。探针与现有的 liveness/readiness 一样写死在模板里，`values.yaml` 不改。
- liveness/readiness 探针不变。
- 新增 Go 层面的 chart 渲染测试(`chart/keel/render_test.go` 中的 `renderChart` helper 和 `chart/keel/startup_probe_test.go`),由 `make test` 运行。它只用已在 `go.mod` 中的 `helm.sh/helm/v3` 包，不引入新模块。在 `chart/keel/.helmignore` 中排除 `*_test.go`,测试文件不会进入发布的 chart 包。
- 更新 `docs/agents/configuration.md` 的 Helm chart 一节和 `docs/agents/development.md` 的测试说明。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `helm-chart-config`:新增 "Chart Startup Probe" 要求，规定 chart 渲染出的 Keel 容器带有固定参数的启动探针，并且不受任何 chart value 控制。`docs/agents/configuration.md` 已把 chart 的要求指向这个 capability。

## Impact

- **Chart**:`chart/keel/templates/deployment.yaml`(只增加探针段)和 `chart/keel/.helmignore`。`values.yaml`、`chart/keel/README.md` 的参数表不变，因为没有新增 value。
- **测试**:新增 `chart/keel/render_test.go` 和 `chart/keel/startup_probe_test.go`。`go list ./...` 会包含新的 `github.com/keel-hq/keel/chart/keel` 测试包。`go build ./...`、`go vet` 和 `go mod tidy` 都不受影响(design.md → 证据)。
- **运行时行为**:正常启动时没有可见差异。Keel 在 0.1–0.3 秒内开始监听，Ready 时间仍由 readiness 的 `initialDelaySeconds: 5` 决定。只有启动阶段迟迟不监听时行为才不同：重启从约 25 秒推迟到约 150 秒。在本 fork 中，可能造成这种情况的有三种:SQLite 打开重试循环(`pkg/store/sql/sql.go:66-95`);`DEBUG=true` 且配置了 Slack 时，监听前同步发送的 Slack 启动问候;节点资源极度紧张时冷启动变慢(design.md → Context)。
- **依赖**:无新增依赖。不需要 cgo。
- **Interacts with**:
  - `chart-enable-helm3-provider`:同样修改 `chart/keel/templates/deployment.yaml`(它改 env 中的 `HELM3_PROVIDER` 段，本变更改 `ports` 之后的探针段，两段不重叠),也向 `helm-chart-config` ADDED 要求(要求名不同)。两个变更都会新增 `chart/keel/render_test.go` / `renderChart` helper,并在 `.helmignore` 中加入 `*_test.go`:先实现的一方创建，后实现的一方复用，不重复定义。本变更不修改 `values.yaml`,两者可以按任意顺序实现和归档。
  - `upgrade-go-and-dependencies`:会把 helm 升到 3.18 系列。测试用到的 `loader.Load`、`chartutil.CoalesceValues`、`chartutil.DefaultCapabilities`、`engine.Render` 在 Helm 3.x 中保持稳定(prototype 已在 v3.13.1 上通过;design.md 中的 k3s 验证用的是 helm CLI v3.18.6)。两者没有顺序依赖。
