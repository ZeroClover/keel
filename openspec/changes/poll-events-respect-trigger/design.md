## Context

动机见 proposal.md。与设计相关的现状:

- 事件流:poll watcher(`trigger/poll/multi_tags_watcher.go`)为每个仓库(`registry/short-name`)维护一个共享 cron 任务;任务运行时调用 `providers.TrackedImages()` 取全部 tracked image,用 `getRelatedTrackedImages` 选出同仓库的那些，逐个用其 policy / filter 选 tag,发出 `TriggerName: "poll"` 的 `types.Event`(只含仓库名和 tag)。`provider.DefaultProviders.Submit` 把事件交给每个已启用的 provider。
- trigger 的来源:Kubernetes 资源用 `util/policies.GetTriggerPolicy(labels, annotations)`(先 annotation 后 label,`"poll"` 以外的值都视为 default),`provider/kubernetes/kubernetes.go:248` 的 `TrackedImages` 已用它填 `TrackedImage.Trigger`。Helm 3 release 用 `KeelChartConfig.Trigger`(`provider/helm3/helm3.go:113`,JSON 反序列化只接受 `"default"` / `"poll"`,缺省为 default),`provider/helm3/common.go` `getImages` 用它填 `TrackedImage.Trigger`。
- 注册与选 tag 不一致:`RepositoryWatcher.Watch`(`trigger/poll/watcher.go:118-121`)只为 trigger 为 poll 的镜像注册任务;但任务运行时 `getRelatedTrackedImages`(`multi_tags_watcher.go:253-261`)不看 trigger,把同仓库的 webhook-only 镜像也拿来选 tag。
- provider 侧:`createUpdatePlans`(Kubernetes,`kubernetes.go:470-508`;Helm 3,`helm3.go:269-296` → `updates.go` `checkRelease`)对每个资源调用 `shouldUpdateFromEvent` / `shouldUpdateReleaseFromEvent`,两者对 poll 事件直接返回 true,其他事件走 `policy.AllowsTag`。
- 上游 `70dbc1ce` 只改了 Kubernetes provider 和 watcher;fork 的 `createUpdatePlans` 已直接接收 `*types.Event`,不需要上游新增的 `createUpdatePlansForEvent` / `createUpdatePlansForTrigger` 包装。

## Goals / Non-Goals

**Goals:**

- poll 事件只更新 trigger 为 `poll` 的 Kubernetes 资源和 Helm 3 release。
- poll watcher 选 tag 时只考虑 trigger 为 `poll` 的 tracked image,与任务注册条件一致。
- 保持信任模型的划分:poll 事件仍不调用 `policy.AllowsTag`;非 poll 事件(包括空和未知 `TriggerName`)仍投递给所有资源并必须通过 policy 与 filter。

**Non-Goals:**

- 不解决"多个 trigger 为 poll、但 policy / filter 不同的资源共享仓库时，一个资源选出的 tag 免检更新另一个资源"。这需要让 poll 事件携带目标资源身份，或在 provider 侧对 poll 事件重新做 policy 判断，都会改动 `types.Event` 或信任模型，超出本变更范围;known-issues 中该条目收窄后保留。
- 不改 Helm `keel.trigger` 只接受 `default` / `poll`、其他值导致整个 `keel:` 块解析失败的现有行为(`docs/agents/policies.md` 已记录)。
- 不移植上游的 k3s E2E 套件(`tests/e2e_*`、`.test/e2e-k3s.sh`),fork 没有这套基础设施。

## Decisions

### D1. Kubernetes:在 `createUpdatePlans` 的资源循环里判断 trigger

在 `provider/kubernetes/kubernetes.go` `createUpdatePlans` 取到 `labels` / `annotations` 之后、解析 policy 之前加入:

```go
if event.TriggerName == types.TriggerTypePoll.String() &&
	policies.GetTriggerPolicy(labels, annotations) != types.TriggerTypePoll {
	continue
}
```

- 用 `GetTriggerPolicy` 而不是自己读 annotation,保证与 `TrackedImages` 判定 trigger 的方式(annotation 优先、label 其次、非 `poll` 即 default)完全一致。
- 放在资源级别而非 `checkForUpdate` 内:不改 `checkForUpdate` / `shouldUpdateFromEvent` 的签名和逻辑(spec "checkForUpdate Helper Signature" 不受影响),同时一个资源内所有被更新的镜像(普通容器、init 容器，以及将来 `image-volume-updates` 引入的镜像卷)都受同一投递范围约束。
- 这是投递范围的过滤，不是 policy 评估：被过滤掉的资源根本不进入 tag 比较;通过过滤的资源仍按 `shouldUpdateFromEvent` 对 poll 事件直接放行。

替代方案：在 `shouldUpdateFromEvent` 里加 trigger 参数。否决：会把"是否投递"和"是否通过 policy"混在一个函数里，并改动 spec 约束的 helper 签名。

### D2. Helm 3:在 `checkRelease` 中、取得 keel 配置之后判断 trigger

在 `provider/helm3/updates.go` `checkRelease` 中，`getKeelConfig` 成功且 `keelCfg.Plc != nil` 之后、遍历 `keelCfg.Images` 之前加入:

```go
if triggerName == types.TriggerTypePoll.String() && keelCfg.Trigger != types.TriggerTypePoll {
	return plan, false, nil
}
```

- `keelCfg.Trigger` 已由 `getKeelConfig` 解析，且正是 `getImages` 写入 `TrackedImage.Trigger` 的同一字段，注册、选 tag、投递三处判定一致。
- 放在 `checkRelease` 而非 `createUpdatePlans`:values 的合并与解析发生在 `checkRelease` 内，而且现有 Helm 单元测试都直接测 `checkRelease`,不需要 fake implementer。

### D3. Watcher:`getRelatedTrackedImages` 增加 trigger 条件

匹配条件改为 `x.Trigger == types.TriggerTypePoll && getImageIdentifier(x.Image) == getImageIdentifier(ours.Image)`。`computeEvents` 其余步骤不动。这样 webhook-only 资源的 policy / filter 既不参与选 tag,也不会让 watcher 发出它选出的 tag。

**关于 `b := all[:0]` 的切片别名**:上游顺带把它改成 `make([]*types.TrackedImage, 0, len(all))`。在 fork 中这不是缺陷，本变更保留原写法:

- `all` 来自 `computeEvents` 里刚调用的 `j.providers.TrackedImages()`。`j.providers` 的类型是 `provider.Providers` 接口(含 `List()`),生产代码与测试都传入 `*DefaultProviders`(测试里的 `fakeProvider` 没有 `List()`,只能经 `provider.New(...)` 包装);`DefaultProviders.TrackedImages`(`provider/provider.go:66-81`)每次从 nil 切片 `append` 出新切片，因此 `all` 不与任何 provider 内部状态或测试 fake 的 `images` 字段共享底层数组。
- 单遍原地过滤中写入下标永远不超过已读下标，结果正确;`computeEvents` 之后不再使用 `trackedImages`。
- 按 AGENTS.md "no drive-by refactors",不做与本行为变化无关的改写。

### D4. Spec 表达:新增要求为主，只对一个场景做 MODIFIED

- `image-poll-watcher`:用 ADDED 要求 "Tag Selection Uses Only Poll-Triggered Images" 收窄 `computeEvents` 迭代的集合，而不是 MODIFY "computeEvents Uses Latest + Filter"。同批的 `force-policy-never-downgrade`、`poll-tags-after-current` 都要改那条要求的步骤，三方同时 MODIFY 会在归档时互相覆盖。
- `provider-update-decision`:ADDED "Poll Events Reach Only Poll-Triggered Resources";MODIFIED "Poll Path Trusts Watcher-Selected Tag" 只给场景中的 Deployment 补上 `keel.sh/trigger: "poll"`,否则按新行为该场景字面上不成立。要求正文(poll 事件不重新评估 policy)不变。

### D5. 测试移植而非 cherry-pick

上游测试用了 fork 没有的 `policy.NewRegexpPolicy`、`regexp:` policy 和 `approvals` 包，不能直接拿来。fork 中改用 `force` + `keel.sh/filterTags`(或 `semver:`)构造"两个资源会选出不同 tag"的场景，并用 `provider.New([]provider.Provider{fp})`。具体用例见 tasks.md。

## Risks / Trade-offs

- [行为变化：未设 `trigger: poll`、过去靠同仓库其他资源被轮询而"顺带"更新的资源，不再自动更新] → proposal 标为 BREAKING 并给出迁移方法(设置 `keel.sh/trigger: poll` / `keel.trigger: poll`;Helm release 还需显式设置 `keel.pollSchedule`,因为当前代码不会把默认 schedule 带到 Helm 的 tracked image 上，见 proposal.md);`docs/agents/architecture.md` 与 `docs/agents/policies.md` 同步说明。
- [同为 poll 但 policy 不同的资源之间仍互相免检更新] → 已列为 Non-Goal,known-issues 条目收窄保留，后续另开变更。
- [与同批兄弟变更修改同一文件 / 测试夹具，产生文本冲突] → 本变更只改匹配条件和夹具中的 `Trigger` 字段，冲突时按字段合并即可;spec 侧见 D4。

## Migration Plan

无数据或配置迁移。升级后检查依赖 poll 自动更新的资源都显式设置了 `trigger: poll`;Helm release 还需显式设置 `keel.pollSchedule`(既有问题:`provider/helm3/helm3.go:210-216` 设的默认值没有传给 `provider/helm3/common.go:48`,空 schedule 会被 `trigger/poll/watcher.go:160-162` 拒绝)。回滚即回退该提交，行为恢复为 poll 事件广播给所有同仓库资源。
