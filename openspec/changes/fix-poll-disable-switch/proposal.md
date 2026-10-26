## Why

`POLL` 环境变量本应能关闭轮询 trigger,但 `cmd/keel/main.go:377` 的判断 `os.Getenv(EnvTriggerPoll) != "0" || os.Getenv(EnvTriggerPoll) != "false"` 对任何取值都为真，轮询无法关闭;chart 的 `polling.enabled: false` 会渲染出 `POLL=false`(`chart/keel/templates/deployment.yaml:77-85`),同样不生效。`docs/agents/known-issues.md` → Behavior → "`POLL` cannot disable polling" 记录了该问题。上游只在整体迁移到 `pkg/config`(envconfig)时顺带修复(`d510c534:pkg/config/config.go:41`,`Poll bool envconfig:"POLL" default:"true"`),本 fork 不引入该包，按 research 要素 8 做最小修复。

## What Changes

- `POLL` 精确等于 `0` 或 `false` 时，不启动轮询 trigger:不创建 registry client、repository watcher 与 poll manager,不产生任何 poll 事件，也不向 registry 发请求。其余取值(未设置、空串、`true`、`1`,以及 `FALSE`、`no` 等任何其他字符串)保持轮询开启。这与常量注释 "set to 0 to disable"、`docs/agents/configuration.md` 中 "Boolean switches are compared to exact strings" 的约定以及 chart 渲染的 `true`/`false` 一致。
- 关闭轮询只影响 poll trigger:HTTP 服务(webhook、健康检查、管理 API 与 UI)、Pub/Sub trigger 与各 provider 照常工作，webhook / Pub/Sub 事件照常经 policy 检查后更新资源。
- 默认行为不变：未设置 `POLL` 时轮询开启。
- 新增 `image-poll-watcher` 的 POLL 开关要求;删除 known-issue 条目，更新 `docs/agents/configuration.md` 与 `docs/agents/architecture.md` 中"轮询总是开启"的描述(与代码同一提交)。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `image-poll-watcher`:新增 "Poll Trigger Switch" 要求，规定 `POLL` 的取值如何决定轮询 trigger 是否启动，以及关闭时不得发生的行为。

## Impact

- **代码**:`cmd/keel/main.go`(`setupTriggers` 中的启用判断改为调用一个纯函数 `pollTriggerEnabled`;`EnvTriggerPoll` 常量注释)。新增 `cmd/keel/main_test.go`。不改 `trigger/poll/`、provider、chart 模板与 values。
- **用户可见行为**:设置了 `POLL=0` / `POLL=false`(含 chart `polling.enabled: false`)的部署，升级后真正停止轮询;依赖 `keel.sh/trigger: poll` 的资源在这些部署中不再被自动更新。这正是该配置原本声明的语义，不视为 BREAKING;其余部署无变化。
- **依赖**:无。不引入上游 `pkg/config` / envconfig。
- **Interacts with**:
  - `reduce-helm-release-polling`:同样修改 `cmd/keel/main.go` `setupTriggers` 的轮询启动段(它改 `if` 块内 poll manager 的构造参数并新增 `POLL_SCAN_INTERVAL`,本变更只改 `if` 的条件行),也向 `image-poll-watcher` 新增要求。两者都以独立的 ADDED 要求表达、改动相邻但不重叠的行，可以任意顺序实现与归档;后实现者只需对 `main.go:377-386` 做平凡的 rebase。
  - `poll-events-respect-trigger`:也向 `image-poll-watcher` ADDED 一条要求("Tag Selection Uses Only Poll-Triggered Images"),与本变更的要求名不同，互不影响。
