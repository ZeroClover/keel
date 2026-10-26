## Context

动机见 proposal.md → Why。与本设计相关的现状:

- 轮询 trigger 的全部组件都在 `cmd/keel/main.go:377-386` 这一个 `if` 块里创建并启动:`registry.New()`、`poll.NewRepositoryWatcher`、`poll.NewPollManager`,以及 `go watcher.Start(ctx)` / `go pollManager.Start(ctx)`。仓库中除测试外，只有 `cmd/keel/main.go` 与 `trigger/poll/`(`watcher.go`、`multi_tags_watcher.go`)导入 `github.com/keel-hq/keel/registry`,provider 与 HTTP 层不访问 registry。因此跳过这个块就等于完全不轮询、不访问 registry,无需改动其他组件。
- 跳过该块后仍会创建的组件：两个 provider(webhook / Pub/Sub 事件需要它们)、HTTP 服务(`/v1/tracked` 仍会列出 tracked image,`PUT /v1/tracked` 仍能写 `keel.sh/trigger: poll`,只是不再有人轮询)、credentials helpers 注册、`DOCKER_REGISTRY_CFG` 解码(非法 JSON 仍会在启动时 fatal)。这些都与 POLL 开关无关，本变更不改。
- fork 中其他布尔开关都按精确字符串比较:`HELM3_PROVIDER`(`== "1" || == "true"`,`cmd/keel/main.go:292`)、`DEBUG`、`AUTHENTICATED_WEBHOOKS`、`INSECURE_REGISTRY` 只认 `true`;`docs/agents/configuration.md` 明确写着 "Boolean switches are compared to exact strings; the accepted values are listed per variable."
- chart 只渲染两种值：`polling.enabled` 为真时 `POLL="true"`,否则 `POLL="false"`(`chart/keel/templates/deployment.yaml:77-85`,默认 `polling.enabled: true`,`chart/keel/values.yaml:26-28`)。
- `cmd/keel/` 目前没有测试文件;`setupTriggers` 会启动 HTTP 服务器，不能直接做单元测试。

## Goals / Non-Goals

**Goals:**
- `POLL=0` / `POLL=false`(含 chart `polling.enabled: false`)确实关闭轮询;未设置时保持开启。
- 开关判断可单元测试，并有集群内验证覆盖"关闭后确实不轮询"和"默认开启"。

**Non-Goals:**
- 不引入上游 `pkg/config` / envconfig,也不统一其他环境变量的解析方式。
- 不为非法取值新增报错、告警或启动失败路径。
- 不在关闭轮询时新增日志、指标或 API 提示;不改变 `/v1/tracked` 等接口在关闭轮询时的行为。
- 不改 `POLL_SCAN_INTERVAL`(属于 `reduce-helm-release-polling`)。

## Decisions

### D1:精确匹配 `0` / `false`(把 `||` 改为 `&&`),而不是 `strconv.ParseBool`

关闭条件为 `POLL` 精确等于 `"0"` 或 `"false"`;其余一切取值(未设置与空串在 `os.Getenv` 下相同、`true`、`1`、`FALSE`、`False`、`no`、`off`、前后带空格的值等)都保持开启。

理由:
- 与 fork 现有布尔开关的约定一致(精确、区分大小写),也与 `EnvTriggerPoll` 常量注释、`configuration.md` 中 "`0`/`false`" 的既有描述一致。若 `POLL` 单独改成 `ParseBool` 的大小写不敏感语义，会成为唯一例外。
- chart 只会渲染 `true` / `false`,两种方案对 chart 用户等价。
- 不新增错误路径：原来任何取值都开启轮询，修复后只有本来就意图关闭的两个值改变行为;此前写了 `POLL=no` 之类值的部署行为不变(fail-open,对默认开启的功能最安全)。

备选 `strconv.ParseBool`:可额外识别 `FALSE`/`False`/`f`/`F`,但空串与非法值会返回错误，需要额外决定"非法值是报错退出、告警后开启还是关闭"。报错退出会让现有写了非常规值、目前仍在轮询的部署在升级后无法启动;告警后开启则多出一个分支和一条日志，收益只是多认几种大小写。故不采用。

与上游的差异(有意为之):上游 `d510c534:pkg/config/config.go:41` 用 envconfig 解析 `POLL`(`strconv.ParseBool` 语义，默认 `true`),所以上游 `POLL=FALSE` 或 `POLL=f` 会关闭轮询，非法值会让配置加载失败;本 fork 中这些值保持开启。这一差异在 spec 场景 "Other values leave polling enabled" 中写明，并在 `docs/agents/configuration.md` 的 `POLL` 行列出可接受的值。

### D2:把判断抽成纯函数以便测试

在 `cmd/keel/main.go` 中新增

```go
// pollTriggerEnabled reports whether the POLL value leaves the poll trigger on.
func pollTriggerEnabled(value string) bool {
	return value != "0" && value != "false"
}
```

`setupTriggers` 中的条件改为 `if pollTriggerEnabled(os.Getenv(EnvTriggerPoll)) {`,块内代码不变。新增 `cmd/keel/main_test.go`(package `main`)做表驱动测试。这是让修复可单元测试的最小改动，不是重构：不移动、不重组 `if` 块里的组件创建。`make test` 已经通过 `go list ./...` 包含 `cmd/keel`。

"关闭后不启动任何轮询组件"无法在不拆分 `setupTriggers` 的前提下做单元测试，由集群内验证覆盖(tasks.md 第 3 组):关闭时日志中不出现 poll manager 启动时必打的 `trigger.poll.manager: polling trigger configured`(`trigger/poll/manager.go:45`)与任何 `trigger.poll` 日志，带 `keel.sh/trigger: poll` 的 Deployment 不被更新;默认时该日志出现且 Deployment 被更新。

## Risks / Trade-offs

- [`POLL=FALSE`、`POLL=no` 之类的值不会关闭轮询，可能与用户直觉或上游行为不符] → 在 `configuration.md` 的 `POLL` 行写明只认 `0` / `false`(区分大小写);spec 场景固定该行为，避免后人误当 bug 修改。chart 用户不受影响。
- [此前设置了 `POLL=false` / `polling.enabled: false` 但实际依赖轮询更新的部署，升级后停止自动更新] → 这是配置原本声明的语义;在提交说明中提示该变化，受影响者把 `polling.enabled` 改回 `true`(或删除 `POLL`)即可恢复。
- [关闭轮询时 `/v1/tracked` 仍显示 poll trigger 与 schedule,UI 可能让人误以为仍在轮询] → 现状如此(该接口从不反映轮询是否运行),不在本变更范围内。

## Migration Plan

无数据迁移。回滚即回退该提交：轮询恢复为总是开启。
