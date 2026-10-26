## Context

动机见 proposal.md → Why。与设计相关的现状:

- `trigger/poll/manager.go`:`DefaultManager` 用 `scanTick int`(秒)驱动 ticker,`NewPollManager(providers, watcher)` 写死 `scanTick: 3`(`:31-38`);`Start` 先立即 `scan` 一次，再按 ticker 循环(`:47-70`)。`scan` 调 `providers.TrackedImages()` 后把结果交给 `RepositoryWatcher.Watch`(`:73-86`)。`mu` 字段未被使用。
- `cmd/keel/main.go:377-386`:poll 启动段在 `if os.Getenv(EnvTriggerPoll) != "0" || ... != "false"` 块内创建 watcher 与 manager。该 `if` 条件由兄弟变更 `fix-poll-disable-switch` 修改。fork 没有 `pkg/config`,其余环境变量都在 `main.go` / `constants` 中直接读。
- `provider/helm3/implementer.go:54-65`:`ListReleases` = `action.NewList(cfg).Run()`,失败 `log.Fatal`。`action.NewList` 默认 `StateMask = ListDeployed | ListFailed`,`Run` 先 `KubeClient.IsReachable()`,再 `Releases.List(...)` 取回所有 `owner=helm` 的修订、`filterLatestReleases` 取每个 namespace/name 的最大版本、再按 `StateMask` 过滤(Helm v3.13.1 `pkg/action/list.go`)。
- `ListReleases` 的调用方：`Provider.TrackedImages`(`provider/helm3/helm3.go:176`,被 poll manager 扫描、每个 poll job 的 `computeEvents`(`trigger/poll/multi_tags_watcher.go:93`)、`GET /v1/tracked`、Pub/Sub 扫描经由 `provider.DefaultProviders.TrackedImages` 调用)与 `createUpdatePlans`(`provider/helm3/helm3.go:272`,每个事件一次)。
- `provider.DefaultProviders.TrackedImages`(`provider/provider.go:66-80`)对单个 provider 的错误只记日志并 `continue`,返回其余 provider 的结果和 `nil` 错误。
- `applyPlans` 把列举得到的 `release.Chart` 原样交给 `UpdateReleaseFromChart`(`provider/helm3/helm3.go:318`),所以列举结果的"新旧"直接决定 Keel 升级时使用的 chart。

## Goals / Non-Goals

**Goals:**

- 把 poll manager 的发现扫描默认降到每分钟一次，并允许用 `POLL_SCAN_INTERVAL` 调整。
- Helm release 列举不再读取 superseded 修订，同时在存储不被并发修改时返回集合与 `action.List` 默认结果一致(并发情形见 D3),在 Helm v3.13.1 与 v3.18.x 上都成立。
- Helm action 配置初始化成功之后，Helm release 列举失败不再终止进程(初始化失败仍致命，见 Non-Goals)。

**Non-Goals:**

- `UpdateReleaseFromChart` 失败时的 `log.Fatal`(`provider/helm3/implementer.go:85-89`),以及每次列举前 `generateConfig` 初始化 Helm action 配置时的致命路径：`actionConfig.Init` 返回错误时 `os.Exit(1)`(`:105-108`);`HELM_DRIVER=sql` 时 `Init` 内部 `driver.NewSQL` 连接数据库失败：Helm v3.13.1 直接 `panic`(`pkg/action/action.go:403-410`),v3.18.6 返回错误(`pkg/action/action.go:411-419`)后由上述 `os.Exit(1)` 退出——两个版本下都是致命的。上游 `917a0be3` 也未改，属于初始化 / 升级路径而非列举本身，留给后续变更。因此 spec 中"列举失败不终止进程"只覆盖初始化成功之后的失败(API server 不可达、存储查询出错)。
- Helm `keel.pollSchedule` 默认值实际不生效(`provider/helm3/helm3.go:210-212` 设的默认值没有传到 `getImages`,`provider/helm3/common.go:48`):既有问题，与列举无关。
- `DefaultProviders.TrackedImages` 吞掉单个 provider 错误的语义(见 D5)、Pub/Sub manager 自己的扫描周期、在多次调用之间缓存 release 列表。
- 不引入上游的 `pkg/config` 包，不新增 chart value,不删 `DefaultManager` 中未使用的 `mu` 字段。

## Decisions

### D1 发现间隔：默认 1 分钟，`POLL_SCAN_INTERVAL` 在 `main.go` 读取，无效值启动失败

- 在 `trigger/poll/manager.go` 定义导出常量 `DefaultScanInterval = time.Minute`,`DefaultManager` 用 `scanInterval time.Duration` 取代 `scanTick int`,ticker 直接用它;`Start` 的 "polling trigger configured" 日志带上 `scan_interval` 字段，便于确认实际生效值。
- `cmd/keel/main.go` 在 `EnvTriggerPoll` 旁新增常量 `EnvPollScanInterval = "POLL_SCAN_INTERVAL"`,并新增一个小函数 `pollScanInterval(value string) (time.Duration, error)`:空串返回 `poll.DefaultScanInterval`;否则 `time.ParseDuration`,解析失败或 `<= 0` 返回错误，错误信息包含变量名。poll 启动段在**块内**调用它，出错时 `log.Fatal`;不改 `if` 条件行(留给 `fix-poll-disable-switch`)。
- 为什么启动失败而不是记日志后回退默认值：这与上游一致(`config.Load` 对 `POLL_SCAN_INTERVAL <= 0` 返回错误，`main` 以 `Fatal` 退出),也与 fork 中 `DOCKER_REGISTRY_CFG` 无效、`PUBSUB` 缺 `PROJECT_ID` 时启动失败的做法一致;静默回退会让一个打错的 `30` (缺单位)在没有任何可见后果的情况下被忽略。`NOTIFICATION_LEVEL` 的"记日志并回退"是历史行为，不扩展到新变量。
- 只在 poll trigger 启用时解析：poll 关闭时该变量无意义，不应阻止启动。
- 为什么不放进 `types/types.go`(`POLL_DEFAULTSCHEDULE` 在那里用 `init` 读取):那是包级变量 + 无校验的模式，无法在启动时报错;`main.go` 是 fork 读取其余开关的位置。

### D2 `NewPollManager` 显式接收间隔

签名改为 `NewPollManager(providers provider.Providers, watcher Watcher, scanInterval time.Duration) *DefaultManager`。调用方只有 `cmd/keel/main.go` 与 `trigger/poll/manager_test.go` 的两处(`:83`、`:154`,改为传 `DefaultScanInterval`;这两个测试直接调用 `scan`,不依赖 ticker)。manager 信任调用方传入的正值(校验在系统边界 `main.go` 完成)。

备选：上游的可变参数 `intervals ...time.Duration`、`<= 0` 时静默回退默认值。不采用：它把必填配置做成可选参数，并在内部再做一次与 `main.go` 重复的校验。

### D3 按存储标签查询非 superseded 状态

新增包内函数 `listCurrentReleases(storage releaseQuerier) ([]*release.Release, error)`,`releaseQuerier` 是只含 `Query(map[string]string) ([]*release.Release, error)` 的小接口(`*storage.Storage` 通过内嵌的 `driver.Driver` 满足它，测试可用假实现)。`ListReleases` 变为：`generateConfig("")` → `KubeClient.IsReachable()`(保留 `action.List.Run` 的同一前置检查)→ `listCurrentReleases(actionConfig.Releases)`。

`listCurrentReleases`:

1. 对每个非 superseded 状态依次调用 `Query({"owner": "helm", "status": <status>})`。`driver.ErrReleaseNotFound`(驱动在无匹配时返回)视为空结果;其他错误立即返回。
2. 以 `namespace + "\x00" + name` 为键，保留版本号最大的修订;跳过 `nil` 项。
3. 只返回最终状态为 `deployed` 或 `failed` 的修订(与 `ListDeployed | ListFailed` 相同);`Info == nil` 的跳过。
4. 按 name、再按 namespace 排序，使结果确定(调用方不依赖顺序;`action.List` 默认也按 name 排序)。

**查询顺序与上游相同**:`unknown`、`deployed`、`uninstalled`、`failed`、`uninstalling`、`pending-install`、`pending-upgrade`、`pending-rollback`;同一 release 只有版本号严格更大的修订才覆盖已记录的修订。

多次查询不是一个一致快照，列举与随后的升级之间也不是原子的。例如一次 `helm upgrade` 恰好跨越了 `deployed` 与 `pending-upgrade` 两次查询，新修订 N 可能两次都没被看到，结果返回旧修订 N-1;或者列举结束后、Keel 升级之前有人完成了升级。此时 `applyPlans` 会用 N-1 的 chart 发起升级(chart 回退);若 Keel 升级时 N 仍处于 pending,Helm 返回 `errPending`(Helm v3.13.1 `pkg/action/upgrade.go:202-205`),进而触发 `UpdateReleaseFromChart` 的 `log.Fatal`(Non-Goals)。列举与升级之间的这一窗口在现有的单次 `action.List` 下同样存在;多次查询只是把列举本身的时长加进窗口。调整查询顺序只能移动而不能消除这类交错，因此不偏离上游，作为已知限制记录在 Risks 中。

备选:

- 只查 `deployed` 与 `failed` 两个状态：查询更少，但最新修订为 `pending-upgrade` / `pending-rollback` / `uninstalling` 的 release 会以较旧的 `deployed` 修订出现在结果中，与 `helm list` 不一致，Keel 可能在别人升级途中用旧 chart 发起升级。不采用。
- 一次 `status!=superseded` 集合选择器：Helm 的 `Queryor.Query` 只接受等值标签(各驱动用 `kblabels.Set` / SQL `Eq`),要做到就得绕过 Helm 存储层、自己按驱动解码 release(`decodeRelease` 未导出)。不采用。
- 保留 `action.List`、只调大扫描间隔：poll job、事件与 `/v1/tracked` 每次仍会下载全部历史。不采用。

### D4 与 Helm 版本无关(与 `upgrade-go-and-dependencies` 无先后依赖)

在模块缓存中对比 `helm.sh/helm/v3@v3.13.1` 与 `@v3.18.6`:

- `pkg/storage/driver/driver.go`:`Queryor.Query(labels map[string]string) ([]*rspb.Release, error)` 与 `ErrReleaseNotFound` 相同;`pkg/storage/storage.go` 的 `Storage` 都内嵌 `driver.Driver`。
- secrets / configmaps 驱动都写入 `owner=helm` 与 `status=<状态>` 标签(`secrets.go` `newSecretsObject`、`cfgmaps.go` `newConfigMapsObject`),`Query` 无匹配时都返回 `ErrReleaseNotFound`;memory 驱动的 `newRecord` 设同样的标签;SQL 驱动的 `labelMap` 都包含 `owner` 与 `status`。
- `pkg/release/status.go` 的 9 个状态值相同;`pkg/action/list.go` 中 `NewList` 的默认 `StateMask`、`Run`、`filterLatestReleases`、`filterStateMask` 逐字相同。
- 唯一差异是 v3.18 的 `Query` / `List` 给 `rls.Labels` 赋值时不再过滤系统标签，Keel 不读取该字段。

在临时副本中把 D3 的实现与 tasks 中的等价测试分别放到 helm v3.13.1(当前 fork)与 v3.18.6(依赖升级后的树)上运行，二者都通过。因此两个变更可以任意顺序合入;依赖升级后等价测试会再次确认语义。

### D5 列举失败：`Error` 日志并返回错误

`ListReleases` 在 `IsReachable` 或 `listCurrentReleases` 失败时 `log.Error("helm3: failed to list releases")` 并返回 `nil, err`。调用方行为不变:

- 发现扫描:`DefaultProviders.TrackedImages` 记录该 provider 的错误并继续，所以本轮扫描只包含 Kubernetes provider 的镜像;`RepositoryWatcher.Watch` 随后对不在结果中的仓库 `unwatch`(`trigger/poll/watcher.go:135`、`:144-156`),只被 Helm release 使用的仓库的 poll job 会被删除，下一次列举成功的扫描(默认至多 1 分钟后)再加回，加回时 job 会立即运行一次。与 Kubernetes workload 共享的仓库不受影响。
- poll job 的 `computeEvents`:Helm release 本轮不参与选 tag,不产生事件。
- 事件处理:`createUpdatePlans` 返回错误，`startInternal` 记录 "failed to process event",该事件对 Helm provider 丢弃。poll 事件会在下一次 job 运行时重新产生;webhook 事件不会重放——原来 `Fatal` 退出同样会丢掉它，而且还丢掉进程内所有排队中的事件。

接受上述后果，不修改 `DefaultProviders.TrackedImages` 的部分失败语义(让它返回错误会改变 `/v1/tracked` 与 Pub/Sub 扫描的行为，超出本要素)。

### D6 Chart 不新增 value

`chart/keel/values.yaml:14` 的 `extraEnv` 由 `chart/keel/templates/deployment.yaml:186` 原样渲染为容器环境变量，已能设置 `POLL_SCAN_INTERVAL`。默认值对大多数安装合适，新增专门的 value 只是多一个旋钮。`docs/agents/configuration.md` 中注明可通过 `extraEnv` 设置。

### D7 Spec 放置

- 扫描间隔是 poll watcher 的行为，作为 `image-poll-watcher` 的 ADDED 要求 "Workload Discovery Interval"。`fix-poll-disable-switch`、`force-policy-never-downgrade`、`poll-events-respect-trigger`、`poll-tags-after-current` 也修改该 spec,用独立的新要求名保证各自可以独立归档。
- Helm release 列举放进 `image-update-pipeline`(Purpose 含 "the provider and HTTP surface that path exposes",已包含 `helm3.NewProvider` 签名要求)。`helm-chart-config` 只描述 `keel:` values 块，不合适;为一条要求新建 capability 没有必要。

### D8 E2E 环境

`tests/helpers.go` `KeelCmd.Start` 的进程环境(`:90-93`,当前只有 `DEBUG=true`)加入 `POLL_SCAN_INTERVAL=2s`。E2E 框架的轮询用例在 Keel 启动后才创建 Deployment,并只等 10 秒(`tests/acceptance_polling_test.go:99` 等),依赖短的发现周期;上游在 `48c53468` 中做了同样的处理。这些用例目前还因使用 legacy policy(`major` / `patch`,`tests/acceptance_polling_test.go:61,122,180,238,371,486`)被 fork 拒绝(`internal/policy/policy.go:110-113`、`:176-182`)而无法通过，这是与本变更无关的既有问题，不在此修复;因此该项改动只用编译(`go test -c`)与 grep 验证(`go vet ./tests/` 在基线上已因 fixture 中未加字段名的 `apps_v1.Deployment` 字面量报 `composites` 错误，不能作为验收条件)，发现间隔的实际效果由 tasks 3.3 的集群验证覆盖。

## Risks / Trade-offs

- [新 workload 最多晚 1 分钟才开始被轮询] → 这是本变更的目的;需要更快发现的安装用 `POLL_SCAN_INTERVAL`(chart 的 `extraEnv`)调小。行为写入 spec 与 `docs/agents/policies.md`。
- [每次列举从 1 次 LIST 变成 8 次带标签选择器的 LIST] → 每次返回的数据只含非 superseded 修订，Keel 不再下载、解码历史修订;发现扫描本身的频率从每分钟 20 次降到 1 次。在不能从 watch cache 提供一致 LIST 的旧 API server 上，每次带选择器的 LIST 仍会在服务端读取全部 secret 后再过滤，poll job 与事件路径上的服务端读取次数会上升;接受这一点，因为传输与解码(上游 `917a0be3` 针对的开销)大幅下降。若以后证明服务端读取成为瓶颈，可另行评估绕过 Helm 存储层的单次 LIST。
- [多次查询不是一致快照;列举与升级之间存在 TOCTOU] → 与外部 `helm upgrade` 并发时，可能用已被取代的修订的 chart 升级(chart 回退),或在对方仍 pending 时触发 `UpdateReleaseFromChart` 的 `Fatal`(见 D3)。列举与升级之间的窗口现状已存在，本变更只把列举时长(8 次查询)加进窗口;接受为已知限制，不在本要素内引入重新校验或加锁。
- [列举失败后 Helm-only 仓库的 poll job 被暂时移除] → 见 D5;失败恢复后的第一次扫描即恢复，且会立即运行一次。
- [手工改动或缺失 `status` 标签的 Helm 存储对象不再被列出] → Helm 3 的所有驱动在写入时都设置该标签(D4);`action.List` 的列举同样依赖 `owner=helm` 标签。

## Migration Plan

无数据迁移。升级后发现间隔默认变为 1 分钟;需要旧的近实时发现时设置 `POLL_SCAN_INTERVAL=3s`(chart:`extraEnv`)。回滚即恢复旧镜像。
