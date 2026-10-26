## Context

动机见 proposal.md → Why。下面是决定方案的代码事实。

**什么会阻塞 `/healthz`。** `/healthz` 由 `pkg/http/http.go:198-200` 的 `healthHandler` 处理，它无条件返回 200,不检查任何内部状态。所以探针只能反映"进程是否已开始监听 `:9300`"。`cmd/keel/main.go` 中，监听之前会同步执行这些步骤:

1. `sql.New`(`main.go:109-118`,`pkg/store/sql/sql.go:25-53`)。其中的 `connect`(`sql.go:66-95`)在打不开数据库时每秒重试一次，直到 300 秒截止(`sql.go:26`);打开后执行 `DROP TABLE IF EXISTS approvals` 和 `AutoMigrate`。
2. `sender.Configure`(`main.go:150`)会同步调用每个已注册 sender 的 `Configure`(`extension/notification/notification.go:91-95`)。其中只有 Slack 会访问网络：当 `DEBUG=true` 且配置了 Slack token 时，它在 `Configure` 中同步向每个频道发送一条 "Keel has started" 问候(`extension/notification/slack/slack.go:61-82`)。所用的 slack-go client 没有设置整体超时。mail、teams、discord、webhook、mattermost 的 `Configure` 只读取环境变量、构造 client。
3. `kubernetes.NewKubernetesImplementer`(`main.go:157-182`)只构造 client,不访问 API server(`provider/kubernetes/implementer.go:55-93`)。
4. `k8s.Watch*` 只把 informer 注册到 workgroup(`main.go:190-195`),要到 `g.Run()`(`main.go:257`)才启动，而且发生在 HTTP 服务启动之后。
5. `setupProviders`(`main.go:272-312`)。kubernetes 和 helm3 provider 的 `Start()` 都在 goroutine 中运行，Helm release 列举在 helm3 provider 的循环里进行，不阻塞监听。
6. `setupTriggers`(`main.go:324-393`)。HTTP 服务在 goroutine 中 `ListenAndServe`(`main.go:344-352`),之后才启动 Pub/Sub 和轮询。

因此，首次 informer 同步、Helm release 列举和 registry 轮询都**不会**推迟 `/healthz`。上游的 `main.go`(`d510c534`)顺序相同。真正可能让 Keel 迟迟不监听的有三种情况：一是 SQLite 打开失败后进入重试循环，比如 `/data` 所在的存储暂时不可用;二是 `DEBUG=true` 且启用了 Slack 时，启动问候遇到 Slack 网络缓慢或不可达(chart 的 `debug` 和 `slack.*` value 都能开启这条路径);三是节点资源极度紧张或磁盘很慢时，体积较大的静态二进制冷启动变慢(chart 默认 `resources.limits.cpu: 100m`,`chart/keel/values.yaml:250-256`)。

**现有探针。** `deployment.yaml:197-208` 的 liveness 和 readiness 都是 `httpGet /healthz :9300`,带 `initialDelaySeconds: 5` 和 `timeoutSeconds: 10`,其余为默认值(`periodSeconds: 10`、`failureThreshold: 3`)。容器启动后，第 5、15、25 秒的三次 liveness 失败会触发重启，所以当前的启动预算约为 25 秒。

**证据**(本提案期间在仓库副本中完成，仓库本身未修改;临时文件都放在 scratchpad 中，已清理)

- 启动耗时：用 `CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build ./cmd/keel` 构建的二进制，在 alpine 容器中以 `--no-incluster` 和一个指向不可达地址的 kubeconfig 运行，不配置任何通知 sender、不设 `DEBUG`,`/data` 位于容器本地文件系统，测量从进程启动到 `/healthz` 返回 200 的时间:`--cpus=2` 时 0.10–0.20 秒,`--cpus=0.1`(相当于 chart 的 CPU limit)时 0.21–0.26 秒,`--cpus=0.05` 时 1.40–2.70 秒，各测 3 次，页缓存是热的。
- 本地 k3s(`rancher/k3s:v1.33.5-k3s1`,colima docker),helm CLI v3.18.6,镜像 `ghcr.io/zeroclover/keel:0.0.3`:
  - 按本设计修改后的 chart 安装后 Pod 一次就绪,`restartCount=0`,没有 `Unhealthy` 事件。Pod 中的探针为 `{"failureThreshold":30,"httpGet":{"path":"/healthz","port":9300,"scheme":"HTTP"},"periodSeconds":5,"successThreshold":1,"timeoutSeconds":5}`。
  - 用 `extraEnv` 把 `XDG_DATA_HOME` 设为不存在的目录，让 Keel 停在 SQLite 重试循环里、一直不监听。修改后的 chart:容器 `21:45:55` 启动,`21:48:24` 被杀(约 149 秒),事件为 `Startup probe failed ... connection refused`。当前 chart:容器 `21:48:40` 启动,`21:49:08` 被杀(约 28 秒),事件为 `Liveness probe failed`。
- Go 渲染测试原型(见 D3):`go test ./chart/keel/...` 通过;把模板还原后测试失败("no startupProbe before livenessProbe");`go vet ./chart/keel/` 和 `go build ./...` 通过;`go mod tidy` 前后 `go.mod`、`go.sum` 不变。`helm lint` 通过;`.helmignore` 加入 `*_test.go` 后，`helm package` 产物中不含测试文件，不加时会包含 `keel/render_test.go` 等文件。

## Goals / Non-Goals

**Goals:**

- 让 Keel 的启动预算显式、独立于 liveness 参数，并把它放宽到 150 秒。
- 给 chart 渲染加上可在 CI 中执行的回归测试。

**Non-Goals:**

- 不让 `/healthz` 反映 informer 同步、Helm release 列举等内部状态。这些都在监听之后的后台进行，改动 `/healthz` 语义超出本要素范围。
- 不调整 liveness/readiness。启动探针成功前二者都不运行，所以 liveness 的 `initialDelaySeconds: 5` 变得多余，但无害，保留不动。
- 不引入上游的 `auth.mode` / oauth2-proxy(`0886dadc`,research 中列为不采纳)。

## Decisions

### D1. 探针参数：沿用上游默认值,`period 5s × failureThreshold 30 = 150s`,`timeout 5s`

- `/healthz` 是常量处理函数，所以启动探针的唯一作用是给"开始监听"留一个时间上限。在上述测试配置下，实测启动不到 3 秒(包括 50m CPU 的情况),因此 150 秒只在异常时才起作用，不会拖慢正常启动:Ready 时间仍由 readiness 的 `initialDelaySeconds: 5` 决定。
- `periodSeconds: 5`:启动完成后，最多约 5 秒就能交给 liveness/readiness。`timeoutSeconds: 5` 不超过周期。`initialDelaySeconds` 不写，取 Kubernetes 默认值 0,第一次探测在容器启动后立刻进行。
- 150 秒比 SQLite 重试循环的 300 秒截止时间短。不追求两者对齐：如果 150 秒内还打不开 SQLite,重启一次并不比继续等更差，而且对齐后真正卡死时要 300 秒才能发现。150 秒与上游一致，使用上游 chart 的用户不会感到差异。
- 备选：更小的预算，比如 60 秒。这样卡死时能更早发现，但上游采用 150 秒，本 fork 也没有数据证明 60 秒足以覆盖慢存储，所以没有选。

### D2. 不新增任何 chart value(偏离上游)

上游新增了 `startupProbe.enabled/initialDelaySeconds/periodSeconds/timeoutSeconds/failureThreshold`。逐项检查，本 fork 都找不到需要它们的具体场景:

- `enabled`:关闭探针只会让启动预算回到约 25 秒，没有哪种部署因为有启动探针而出问题(`startupProbe` 自 Kubernetes 1.20 起为 GA)。
- `periodSeconds` / `timeoutSeconds` / `initialDelaySeconds`:`/healthz` 不做任何工作，这三个参数没有需要按环境调整的理由。
- `failureThreshold`:只有当某个环境的启动时间稳定超过 150 秒时才需要它，而实测冷启动不到 3 秒。真遇到这种环境，应先解决根因(存储不可用)。

现有的 liveness/readiness 同样写死在模板里，没有任何 value。AGENTS.md 要求不加投机性选项，所以探针写死。好处是 `values.yaml` 不需要改，与同样修改 `values.yaml` 的 `chart-enable-helm3-provider` 没有合并冲突。代价是从上游 chart 迁移过来的 values 文件里的 `startupProbe.*` 会被静默忽略(Helm 不校验未知 key);spec 用 "Upstream startup probe values have no effect" 场景把这一点固定下来。

### D3. 用 Go 测试渲染 chart,不依赖 helm 二进制

- CI 的 `test` job 只运行 `make test`(`.github/workflows/ci.yml:25`),runner 上没有 helm(只有 `chart-release` job 安装)。`make test` 会运行 `go list ./...` 中的所有包，所以在 `chart/keel/` 下放一个只有测试文件的 `keel_test` 包，就能把渲染测试接入 CI,不用新增 job。
- 依赖代价为零：测试用到的 `helm.sh/helm/v3/pkg/chart/loader`、`pkg/chartutil`、`pkg/engine` 与 helm3 provider 已依赖的 `helm.sh/helm/v3` 是同一模块,`go mod tidy` 不变，也不需要 cgo。
- `renderChart(t, overrides)` 直接取自 `d510c534:chart/keel/auth_mode_test.go:14-34`(loader + CoalesceValues + engine.Render),放进独立文件 `chart/keel/render_test.go`,不带入任何 auth 测试。如果 `chart-enable-helm3-provider` 已先实现并创建了同名文件，就原样复用其中的 `renderChart`,不论签名如何，本变更的测试按它的实际签名书写，不定义第二个 helper。
- 断言方式沿用上游：先截取 `startupProbe:` 到 `livenessProbe:` 之间的片段，再做字符串断言。这样既能检查探针参数，又能确认探针位于 Keel 容器、并且在 liveness 之前。同一测试用 `loader.Load` 检查默认 values 中没有 `startupProbe` key。"Upstream startup probe values have no effect" 场景用两次渲染结果的 `reflect.DeepEqual` 来断言。liveness/readiness 不变的场景用一个与当前模板逐字相同的片段(从 `livenessProbe:` 到 `resources:`)来断言。原型中三个测试都通过。spec 中的 "Slow start is not killed by liveness" 是集群行为，由 tasks.md 第 2 组(2.3)在 k3s 上验证。
- 删除上游的 `TestStartupProbeCanBeDisabled`(没有开关)和 `TestExternalProxyStartupProbeUsesProxyEndpoint`(没有 `auth.mode`)。
- 备选：在 CI 中 `helm template | grep`。需要给 test job 加 setup-helm 步骤，断言也更脆弱，所以没有选。集群行为由 tasks.md 中的 k3s 步骤人工验证，不进 CI。

### D4. `.helmignore` 排除 `*_test.go`

chart-releaser 打包整个 `chart/keel` 目录;如果不排除，测试源码会进入发布的 chart 包(已实测)。加一行 `*_test.go`;`chart-enable-helm3-provider` 会加同样的一行，后实现的一方发现已存在就跳过。

## Risks / Trade-offs

- [`DEBUG=true` 加 Slack 的启动问候卡住时，监听同样被推迟] → 启动探针不修复这条路径(改通知代码超出本要素范围),但把它的容忍时间从约 25 秒放宽到 150 秒。
- [启动后一直不监听的进程，要约 150 秒才被重启(原来约 25 秒),比如 `/data` 不可写这类配置错误] → 这是放宽预算换来的代价，也是 D1 选择 150 秒而不是 300 秒的原因。事件中的 `Startup probe failed` 加上 Keel 日志里每秒一次的 `sql store connector: can't reach DB, waiting`,足以定位问题。
- [上游 values 中的 `startupProbe.*` 被静默忽略] → 在 spec 中明确规定，并由测试固定。本 fork 的 README 参数表本来就不列这些 key。
- [`chart/keel` 成为 Go 包后，`go list ./...` 多出一个只有测试的包] → `go build ./...` 和 `go vet` 已实测不受影响。
- [Helm 3.18 升级(`upgrade-go-and-dependencies`)可能改变 engine API] → 用到的 4 个函数在 Helm 3.x 中稳定。升级后由 `make test` 立即发现问题。

## Migration Plan

升级 chart 后,Deployment 的 Pod 模板发生变化，会触发一次滚动更新，不需要其他操作。回滚就是回退到旧版 chart。
