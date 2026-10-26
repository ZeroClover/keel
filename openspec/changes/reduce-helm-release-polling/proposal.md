## Why

启用 Helm 3 provider 后,Keel 会持续、高频地读取 Helm release 存储，在 release 多、历史长的集群里造成可观的 API server 负载与 Keel 自身的 CPU/内存开销：

- poll manager 每 **3 秒**重新枚举一次所有 provider 的 tracked image(`trigger/poll/manager.go:36` `scanTick: 3`,`:55` 的 ticker),而 `trigger/poll/manager.go:23` 的注释却写着 "defaults to 60 seconds"(`docs/agents/known-issues.md` → Stale comments 已记录)。
- 每次枚举 Helm provider 都调用 `ListReleases`(`provider/helm3/helm3.go:176`),它用 `action.NewList(...).Run()`(`provider/helm3/implementer.go:56-57`)。该调用在存储层只按 `owner=helm` 列出**全部**修订(Helm 3.13.1 `pkg/storage/driver/secrets.go` `List`),把每个 superseded 历史修订都下载并解码(base64 + gzip + JSON,含完整 chart),再在内存里丢弃，只保留每个 release 的最新修订。Helm CLI 默认保留 10 个修订，即绝大部分被解码的数据随后被丢弃。
- 同一个 `ListReleases` 还在每个 poll job 选 tag 时(`trigger/poll/multi_tags_watcher.go:93` → `provider.DefaultProviders.TrackedImages`)、每个事件生成更新计划时(`provider/helm3/helm3.go:272`)、`GET /v1/tracked`(`pkg/http/tracked_endpoint.go:23`)以及 Pub/Sub 扫描(`trigger/pubsub/manager.go:92`)中被调用。
- 列举失败时用 `log.Fatal`(`provider/helm3/implementer.go:58-61`):API server 的一次瞬时故障就会让整个 Keel 进程退出，连带停掉 Kubernetes provider、webhook 服务器与所有 poll job。

上游 keel-hq/keel 在 `917a0be3`(fix(helm): avoid excessive release polling)中修复了这两点。本变更移植其行为，但不引入上游的 `pkg/config` 包。

## What Changes

- **行为变化(新 workload 发现延迟)**:poll manager 的发现扫描间隔从 3 秒改为默认 **1 分钟**,可通过新的环境变量 `POLL_SCAN_INTERVAL`(Go duration,例如 `30s`、`2m`,必须 > 0)调整。启动时的首次扫描仍立即执行;此后新建(或新加上 `keel.sh/trigger: poll` 的)workload / Helm release 最多要等一个扫描间隔才会开始被轮询，删除的 workload 最多要等一个扫描间隔才会停止轮询。已在轮询中的镜像按各自的 `pollSchedule` 运行，不受影响。
- `POLL_SCAN_INTERVAL` 为空或未设置时使用默认值;值无法解析或 ≤ 0 时，在启用 poll trigger 的情况下 Keel 启动失败并给出错误信息(与上游 `config.Load` 一致，也与 `DOCKER_REGISTRY_CFG` 无效时启动失败的现有做法一致)。只在 `cmd/keel/main.go` 读取该变量，不新增配置包。
- Helm 3 provider 列举 release 时改为按 Helm 存储标签(`owner=helm`、`status=<状态>`)逐个查询除 `superseded` 以外的所有状态，不再下载、解码 superseded 历史修订。在存储不被并发修改时，返回集合与原 `action.List` 默认行为一致：每个 namespace/name 取版本号最高的非 superseded 修订，仅当其状态为 `deployed` 或 `failed` 时返回(并发写入时的差异见 design.md D3)。
- **行为变化(失败不再退出进程)**:Helm action 配置初始化成功之后，列举失败(API server 不可达、存储查询出错)时记录 `Error` 日志并把错误返回给调用方，Keel 进程继续运行(原为 `Fatal` 退出);初始化本身失败仍是致命的(见 design.md Non-Goals)。后果见 design.md(该周期内 Helm release 的镜像暂不参与轮询，下一次成功扫描后恢复)。
- 修正 `trigger/poll/manager.go` 中过时的扫描间隔注释，并从 `docs/agents/known-issues.md` 的 "Stale comments" 条目中只移除 poll manager 这一项(`types/types.go` 与 `DEBUG` 两项保留);把 "Helm failures stop Keel." 条目收窄为只描述 `UpdateReleaseFromChart` 的 `log.Fatal`。
- Chart 不新增 value:需要调整时通过已有的 `extraEnv`(`chart/keel/values.yaml:14`,`chart/keel/templates/deployment.yaml:186`)设置 `POLL_SCAN_INTERVAL`。
- E2E 测试框架启动 Keel 时设置 `POLL_SCAN_INTERVAL=2s`(上游 `48c53468` 的等价改动):`tests/acceptance_polling_test.go` 的用例在 Keel 启动后才创建 Deployment、最多等 10 秒，需要短的发现间隔。这些轮询用例目前另有与本变更无关的既有问题(使用 fork 已拒绝的 legacy policy `major` / `patch`,`tests/acceptance_polling_test.go:61` 等;`internal/policy/policy.go:110-113`),不在本变更内修复。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `image-poll-watcher`:新增 "Workload Discovery Interval" 要求(扫描间隔默认值、`POLL_SCAN_INTERVAL` 的取值与无效值处理、首次扫描立即执行)。
- `image-update-pipeline`:新增 "Helm 3 Release Listing" 要求(在存储不被并发修改时返回集合等同于 `helm list` 默认结果、不读取 superseded 修订)与 "Helm 3 Release Listing Failure Is Not Fatal" 要求(Helm action 配置初始化成功之后的列举失败不终止进程)。该 capability 的 Purpose 覆盖 "the provider and HTTP surface that path exposes",是 Helm 3 provider 行为在现有 spec 中最贴切的位置(`helm-chart-config` 只描述 `keel:` values 块)。

## Impact

- **代码**:`trigger/poll/manager.go`(扫描间隔字段、构造函数参数、注释、启动日志)、`cmd/keel/main.go`(新增 `EnvPollScanInterval` 常量;在 poll 启动段内读取并校验)、`provider/helm3/implementer.go`(`ListReleases`、新增 `listCurrentReleases`)、`tests/helpers.go`(E2E 环境变量)。
- **测试**:`trigger/poll/manager_test.go`(两个 `NewPollManager` 调用改为传入间隔)、`provider/helm3/implementer_test.go`(新增标签查询与"与 `action.List` 结果一致"的等价测试)、`cmd/keel` 新增环境变量解析测试。
- **文档**:`docs/agents/policies.md`(Discovery 一条)、`docs/agents/configuration.md`(新增 `POLL_SCAN_INTERVAL` 行)、`docs/agents/architecture.md`(Helm 3 provider 段)、`docs/agents/development.md`(`implementer_test.go` 不再是"always skipped")、`docs/agents/known-issues.md`。
- **用户可见行为**:见上文两条"行为变化"。新增一个环境变量，无新 annotation、无 chart value。
- **依赖**:无新增依赖。所用 Helm API(`driver.Queryor.Query`、`driver.ErrReleaseNotFound`、存储标签 `owner`/`status`、`release.Status` 取值、`action.List` 的默认 `StateMask`)在 Helm v3.13.1 与 v3.18.6 中相同(见 design.md D4),因此与 `upgrade-go-and-dependencies` 之间**没有先后顺序依赖**。
- **Interacts with**:
  - `upgrade-go-and-dependencies`:把 helm 升到 3.18.x 并修改 `go.mod`;本变更不改依赖。两者任意顺序合入都能编译;等价测试会在升级后的 Helm 上重新确认语义未变。
  - `fix-poll-disable-switch`:同样修改 `cmd/keel/main.go` 的 poll 启动段(它改 `if` 条件行，本变更只改块内的 `NewPollManager` 调用并在块内新增读取 `POLL_SCAN_INTERVAL` 的几行)、同样新增 `cmd/keel/main_test.go`(后合入者在已有文件中追加测试)以及 `image-poll-watcher` spec(两者各自 ADDED 不同名的要求)。`docs/agents/architecture.md:30` 的 "poll manager (always on …)" 留给该变更修改。
  - `force-policy-never-downgrade`、`poll-events-respect-trigger`、`poll-tags-after-current`:也向 `image-poll-watcher` 添加要求、修改 `trigger/poll/` 下的其他文件;本变更只碰 `manager.go` / `manager_test.go`,spec 以独立的 ADDED 要求表达，可独立归档。
  - `chart-enable-helm3-provider`:让 chart 默认启用 Helm 3 provider,会让更多安装受本变更的列举开销优化影响;两者无代码重叠。
