## Why

`keel.sh/trigger`(Helm values 中为 `keel.trigger`)目前只决定 poll watcher 是否为某个镜像建立轮询任务，并不决定 poll 事件投递给谁。结果是：同一仓库下只要有一个资源设置了 `trigger: poll`,watcher 选出的 tag 就会以 `TriggerName: "poll"` 广播给**所有**使用该仓库的资源，且 provider 对 poll 事件不做 policy 检查——一个只想接收 webhook 的资源(未设 `trigger: poll`)会被别的资源的 policy 选出的 tag 免检更新，甚至被回滚到更旧的 tag。另外，watcher 选 tag 时也把未设 `trigger: poll` 的资源的 policy 算了进去，它们选出的 tag 同样以 poll 事件的身份广播。

上游 keel-hq/keel 在 `70dbc1ce`(fix(poll): honor webhook-only trigger isolation)中修复了 Kubernetes provider 与 watcher 一侧;本 fork 需要同样的修复，并补上上游遗漏的 Helm 3 provider。

现状证据:
- `provider/kubernetes/kubernetes.go:470-508` `createUpdatePlans` 遍历缓存中每个有合法 policy 的资源，不看 trigger;`provider/kubernetes/updates.go:180-185` `shouldUpdateFromEvent` 对 `TriggerName == "poll"` 直接返回 true。
- `provider/helm3/updates.go:13-124` `checkRelease` 已解析出 `keelCfg.Trigger` 但不使用;`shouldUpdateReleaseFromEvent`(`provider/helm3/updates.go:126-131`)对 poll 直接放行。
- `trigger/poll/multi_tags_watcher.go:253-261` `getRelatedTrackedImages` 只按仓库标识匹配，不看 `TrackedImage.Trigger`;而 `trigger/poll/watcher.go:119` 注册任务时已经只接受 poll 镜像，两处不一致。
- `docs/agents/known-issues.md` → "Poll events are trusted across resources" 记录了该问题。

## What Changes

- **BREAKING(行为变化)**:Kubernetes 与 Helm 3 两个 provider 只把 `TriggerName == "poll"` 的事件应用到 trigger 为 `poll` 的资源 / release 上;trigger 为默认值(未设置或任何非 `poll` 值)的资源不再被 poll 事件更新。迁移：依赖"同仓库其他资源被轮询而顺带更新"的资源，需显式设置 `keel.sh/trigger: poll`(Helm:`keel.trigger: poll`,并同时显式设置 `keel.pollSchedule`——当前代码不会把默认 schedule 带到 Helm 的 tracked image 上(`provider/helm3/helm3.go:210-216` 设的默认值没有传给 `getImages`,`provider/helm3/common.go:48`),空 schedule 会被 `trigger/poll/watcher.go:160-162` 拒绝;这是既有问题，不在本变更内修复)。
- poll watcher 为共享仓库选 tag 时，只考虑 trigger 为 `poll` 的 tracked image;未设 `trigger: poll` 的资源的 policy / filter 不再参与选 tag,也不再产生 poll 事件。
- **不变**:poll 事件仍然不经过 `policy.AllowsTag`(信任模型中"poll 跳过 policy 检查"的划分保持不变，变化只是 poll 事件的投递范围收窄);webhook、Pub/Sub 以及空或未知 `TriggerName` 的事件仍投递给所有使用该仓库的资源(不论其 trigger 设置),并照旧必须通过资源自身的 policy 与 tag filter。
- 已知问题 "Poll events are trusted across resources" 只被部分修复：多个资源都设了 `trigger: poll` 但 policy / filter 不同时，一个资源的 policy 选出的 tag 仍会免检更新另一个资源。该条目收窄而不删除。
- 同步更新 `AGENTS.md`(核心约束一句)、`docs/agents/architecture.md`(Triggers、Trust model、Providers)、`docs/agents/policies.md`(`keel.sh/trigger` 行与 Poll watcher 选 tag 描述)与 `docs/agents/known-issues.md`。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `provider-update-decision`:新增"poll 事件只投递给 trigger 为 poll 的资源"的要求(Kubernetes 与 Helm 3),并在 "Poll Path Trusts Watcher-Selected Tag" 的场景中补上资源的 `trigger: poll` 前提;poll 事件不重新评估 policy 的规则不变。
- `image-poll-watcher`:新增"选 tag 时只考虑 trigger 为 poll 的 tracked image"的要求。

## Impact

- **代码**:`provider/kubernetes/kubernetes.go`(`createUpdatePlans` 增加 trigger 判断)、`provider/helm3/updates.go`(`checkRelease` 增加 trigger 判断)、`trigger/poll/multi_tags_watcher.go`(`getRelatedTrackedImages` 增加 trigger 判断)。不改 `types.Event`、`checkForUpdate` / `shouldUpdateFromEvent` / `shouldUpdateReleaseFromEvent` 的签名与逻辑，也不改 `policy.AllowsTag`。
- **测试**:新增 provider 与 watcher 的回归测试、`util/policies` 的 `GetTriggerPolicy` 测试;修改几个原本依赖"未设 trigger 的资源也收到 poll 事件"的测试夹具(详见 tasks.md)。
- **用户可见行为**:见上文 BREAKING 条目。没有新增配置项、环境变量或 annotation。
- **依赖**:无硬依赖，可独立实现与归档。
- **Interacts with**:
  - `force-policy-never-downgrade`、`poll-tags-after-current`:同样修改 `trigger/poll/multi_tags_watcher.go` `computeEvents` 一带及 `multi_tags_watcher_test.go` 的 `testRunHelper` / `tagsJobWithCache` 夹具。本变更只改 `getRelatedTrackedImages` 的匹配条件和夹具的 `Trigger` 字段;spec 上以 ADDED 要求表达，不修改 "computeEvents Uses Latest + Filter",以免归档冲突。
  - `image-volume-updates`:trigger 判断位于 `createUpdatePlans` 的资源级别，镜像卷的更新路径自动受同一投递范围约束，无需额外处理。
  - `retry-workload-update-conflicts`、`reduce-helm-release-polling`、`event-pipeline-backpressure`:修改相邻代码(实现器 Update、Helm release 列举、事件队列),与本变更的判断点不重叠。
