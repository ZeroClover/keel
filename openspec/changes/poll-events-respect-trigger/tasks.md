## 1. Kubernetes provider:poll 事件只投递给 trigger 为 poll 的资源

- [ ] 1.1 在 `provider/kubernetes/kubernetes.go` `createUpdatePlans` 的资源循环中，取得 `labels` / `annotations` 之后、调用 `policy.GetPolicyFromLabelsOrAnnotations` 之前，加入 design.md D1 的判断:`event.TriggerName == types.TriggerTypePoll.String()` 且 `policies.GetTriggerPolicy(labels, annotations) != types.TriggerTypePoll` 时 `continue`。不改 `checkForUpdate`、`shouldUpdateFromEvent` 的签名与逻辑。验证:`go build ./provider/kubernetes/...` 通过。
- [ ] 1.2 修正依赖旧行为的测试夹具(`provider/kubernetes/kubernetes_test.go`):`TestCreateUpdatePlansWithSemVerPolicy` 的 `dep-1` 和 `TestCreateUpdatePlansSkipsLegacyPolicy` 的 `dep-1` 都加上 `types.KeelTriggerLabel: "poll"`,使前者仍得到 1 个 plan、后者仍因 legacy policy 而非 trigger 得到 0 个 plan。验证：两个测试通过。
- [ ] 1.3 在 `provider/kubernetes/kubernetes_test.go` 新增测试(使用现有 `deployment(...)` / `MustParseGR` / `fakeImplementer` / `fakeSender` 辅助;StatefulSet 用 `k8s.NewGenericResource` 构造),覆盖 `provider-update-decision` delta 中的 Kubernetes 场景:
  - 同仓库两个 `force` Deployment,一个 `keel.sh/trigger: poll`、一个无 trigger;poll 事件 → `createUpdatePlans` 只返回 trigger 为 poll 的那个。
  - 无 trigger 或 `keel.sh/trigger: webhook`、`semver:^1.25`、当前 `nginx:1.25.3` 的 Deployment,收到 tag `1.24.0` 的 poll 事件 → 0 个 plan(旧行为会降级)。
  - StatefulSet 只在 **label** 中设置 `keel.sh/trigger: poll`(无 trigger annotation),`keel.sh/policy: force` 与 `keel.sh/initContainers: "true"` 放在 **annotation** 中(`checkForUpdate` 只从 annotation 读取 init 容器开关,`provider/kubernetes/updates.go:33`,见 known-issues "Init containers: label opt-in is half-supported"),普通容器与 init 容器使用同一仓库;收到 poll 事件 → 普通容器和 init 容器都更新为事件 tag。
  - label 为 `poll`、annotation 为 `webhook` 的 Deployment 收到 poll 事件 → 0 个 plan。
  - `TriggerName: "native"`、tag `1.25.4` 的事件 → 无 trigger 与 trigger 为 poll 的 `semver:^1.25` Deployment 都得到 plan;tag `2.0.0`(超出 `^1.25`)→ 两者都没有 plan(非 poll 事件投递范围与 policy 检查不变)。
  验证:`go test ./provider/kubernetes/...` 通过。

## 2. Helm 3 provider:poll 事件只投递给 `keel.trigger: poll` 的 release

- [ ] 2.1 在 `provider/helm3/updates.go` `checkRelease` 中,`getKeelConfig` 成功且 `keelCfg.Plc != nil` 之后、遍历 `keelCfg.Images` 之前，加入 design.md D2 的判断:`triggerName == types.TriggerTypePoll.String()` 且 `keelCfg.Trigger != types.TriggerTypePoll` 时 `return plan, false, nil`。不改 `shouldUpdateReleaseFromEvent`。验证:`go build ./provider/helm3/...` 通过。
- [ ] 2.2 在 `provider/helm3/updates_test.go` 新增测试(用 `mustChart` 写出不含 `trigger` 的 values;现有 `chartWithPolicy` 固定带 `trigger: poll`,不改它)。以下 values 都包含 `image.repository: gcr.io/v2-namespace/hello-world`、`image.tag: 1.25.3` 和 `keel.images: [{repository: image.repository, tag: image.tag}]`(没有 `keel.images` 时 `checkRelease` 无镜像可比，否定用例会空过):
  - `keel.policy: "semver:>=1.25.0, <1.26.0"`、无 `keel.trigger`,poll 事件 tag `1.26.0` → `update == false`。
  - 同一 values,`keel.trigger: default`,poll 事件 tag `1.26.0` → `update == false`。
  - 同一无 trigger 的 values,`"native"` 事件 tag `1.25.4` → `update == true` 且 `plan.Values["image.tag"] == "1.25.4"`。
  - 现有 `TestCheckReleasePollTrustsWatcherSelectedTag`(带 `trigger: poll`,范围外 tag 仍更新)保持不变并继续通过，证明 poll 事件仍不做 policy 检查。
  验证:`go test ./provider/helm3/...` 通过。

## 3. Poll watcher:选 tag 只考虑 trigger 为 poll 的 tracked image

- [ ] 3.1 在 `trigger/poll/multi_tags_watcher.go` `getRelatedTrackedImages` 的匹配条件中加入 `x.Trigger == types.TriggerTypePoll`(design.md D3)。保留 `b := all[:0]` 写法，不做其他改动。验证:`go build ./trigger/poll/...` 通过。
- [ ] 3.2 给未设置 `Trigger` 的 watcher 测试夹具补上 `Trigger: types.TriggerTypePoll`:`trigger/poll/multi_tags_watcher_test.go` 的 `testRunHelper` 与 `tagsJobWithCache`,`trigger/poll/watcher_test.go` 的 `TestWatchRepositoryTagsJob`。只加这一个字段(兄弟变更 `force-policy-never-downgrade`、`poll-tags-after-current` 也会改这些辅助函数)。验证:`grep -n "TrackedImage{" trigger/poll/*_test.go` 列出的每个被 job 使用的夹具都带 `Trigger: types.TriggerTypePoll`,且现有测试全部通过。
- [ ] 3.3 在 `trigger/poll/multi_tags_watcher_test.go` 新增测试(不要 cherry-pick 上游 `trigger_regression_test.go`:它依赖 fork 中不存在的 `policy.NewRegexpPolicy` 与 `approvals` 包):
  - 共享仓库：两个 `force` tracked image,当前 tag 均为 `main-0`;A 的 trigger 为 poll、filter `^main-1$`,B 的 trigger 为 default、filter `^main-2$`;registry 返回 `["main-1", "main-2"]`;以 A 为 `watchDetails.trackedImage` 运行 job → `fakeProvider.submitted` 恰好 1 个事件，tag 为 `main-1`,`TriggerName` 为 `"poll"`(旧行为会多出 `main-2`)。
  - job 的 `watchDetails.trackedImage` 为 poll 镜像，但 `fakeProvider.TrackedImages()` 只返回同仓库的 default trigger 镜像 → 不提交任何事件。
  - 用 `RepositoryWatcher.Watch` 同时传入上述 A、B(两者都设 `PollSchedule: types.KeelPollDefaultSchedule`,否则 `watch` 以 "cron schedule cannot be empty" 拒绝,`trigger/poll/watcher.go:160-162`;`fakeRegistryClient` 设 `digestToReturn` 与 `tagsToReturn: ["main-1", "main-2"]`,`addJob` 会立即运行一次 job)→ `len(watcher.watched) == 1`,提交的事件只有 `main-1`。
  验证:`go test ./trigger/poll/...` 通过。

## 4. `GetTriggerPolicy` 测试

- [ ] 4.1 新增 `util/policies/policies_test.go`,表驱动覆盖：未设置 → `TriggerTypeDefault`;annotation `poll` → `TriggerTypePoll`;annotation `webhook` → default;label `poll` → poll;label `webhook` → default;label `poll` + annotation `webhook` → default(annotation 优先)。验证:`go test ./util/policies/...` 通过。

## 5. 文档与已知问题(与代码同一提交)

- [ ] 5.1 `AGENTS.md` → Core constraints 第一条("Poll events skip the policy check."):补一句 poll 事件只投递给 trigger 为 `poll` 的资源(`keel.sh/trigger` / Helm `keel.trigger`),webhook / Pub/Sub 仍投递给所有资源，并保留"其余 trigger 必须通过 policy 与 tag filter"的原文。验证：该条仍明确 poll 不调用 `policy.AllowsTag`。
- [ ] 5.2 `docs/agents/architecture.md`:
  - Triggers 一节末段：把 "it decides whether the poll watcher tracks an image, not which webhooks are accepted" 改为 trigger 同时决定 poll watcher 是否跟踪该镜像、以及资源是否接收 poll 事件;保留 "Webhook and Pub/Sub events reach every resource regardless of its trigger setting"。
  - Trust model:在决策列表中加入"poll 事件跳过 trigger 不是 `poll` 的资源(Kubernetes `createUpdatePlans`,Helm 3 `checkRelease`),这是投递范围过滤而非 policy 检查";末段改为 poll 事件对所有使用该仓库且 trigger 为 `poll` 的资源免检，而不仅是选出该 tag 的那个资源，并指向 known-issues。
  - Providers 一节 Kubernetes 段 "`createUpdatePlans` walks every cached resource that has a valid policy" 补充 poll 事件只看 trigger 为 poll 的资源;Helm 3 段同样补充 `keel.trigger`。
  验证:`grep -n "trigger" docs/agents/architecture.md` 的每处描述与新行为一致。
- [ ] 5.3 `docs/agents/policies.md`:`keel.sh/trigger` 表格行改为 `poll` 启用轮询并且是接收 poll 事件的前提;Poll watcher → Selection 的 "for each tracked image sharing the repository" 改为 "for each tracked image with trigger `poll` sharing the repository";最后一条 "providers apply them without a policy check" 补充"只应用到 trigger 为 `poll` 的资源"。验证：文中不再出现 poll 事件投递给所有同仓库资源的说法。
- [ ] 5.4 `docs/agents/known-issues.md` → Behavior → "Poll events are trusted across resources":收窄而不删除。删去 "or one not set to `trigger: poll`",改写为：poll 事件只含仓库与 tag,两个 provider 会把它免检应用到所有使用该仓库且 trigger 为 `poll` 的资源(保留 `provider/kubernetes/kubernetes.go` `createUpdatePlans`、`shouldUpdateFromEvent` 与 `provider/helm3` 的引用);一个资源的 policy 选出的 tag 仍可能更新另一个 policy 或 filter 不同的 poll 资源;把末句 "`openspec/specs/provider-update-decision/spec.md` assumes one resource per repository" 改为 "`openspec/specs/provider-update-decision/spec.md` assumes the poll-triggered resource that receives a poll event is the one whose policy selected the tag"。验证：条目仍在，且不再声称 trigger 非 poll 的资源会被 poll 事件更新。

## 6. 整体验证

- [ ] 6.1 `gofmt -l provider/kubernetes provider/helm3 trigger/poll util/policies` 无输出。
- [ ] 6.2 `make test` 通过(`registry/`、`registry/docker/` 中访问 Docker Hub / Quay 的测试离线会失败，需联网运行或单独说明)。
- [ ] 6.3 集群内验证(kind,例如 `scripts/start-local-cluster.sh` 创建的 `keel-dev`):本地运行 `XDG_DATA_HOME=$(mktemp -d) HELM3_PROVIDER=true go run ./cmd/keel --no-incluster`。
  - 先用 `helm create` 生成的 chart 安装一个 release,values 设 `image.repository=registry.k8s.io/pause`、`image.tag=3.8`,以及 `keel.policy: "semver:~3"`、`keel.pollSchedule: "@every 30s"`、`keel.images` 指向 `image.repository` / `image.tag`,不设 `keel.trigger`。(必须显式设 `keel.pollSchedule`:当前代码不会把默认 schedule 带到 Helm 的 tracked image 上，见 `provider/helm3/helm3.go:210-216` 与 `provider/helm3/common.go:48`,空 schedule 会被 `watch` 拒绝。)
  - 再在同一命名空间创建两个使用 `registry.k8s.io/pause:3.8` 的 Deployment,都带 `keel.sh/policy: "semver:~3"`;`poll-dep` 另加 `keel.sh/trigger: poll` 与 `keel.sh/pollSchedule: "@every 30s"`,`webhook-dep` 不设 trigger。等待两个轮询周期 → `poll-dep` 升级到仓库中最新的 3.x tag,`webhook-dep` 保持 `3.8`(`kubectl get deploy -o jsonpath='{..image}'`),Helm release 的 `helm history` 仍只有 1 个 revision。
  - `helm upgrade --reuse-values --set keel.trigger=poll` → Keel 随后把 release 升级到最新 3.x tag(`helm history` 出现 Keel 发起的新 revision)。
  - `curl -X POST http://localhost:9300/v1/webhooks/native -d '{"name":"registry.k8s.io/pause","tag":"<最新 3.x tag>"}'` → `webhook-dep` 被更新(webhook 仍投递给无 trigger 的资源)。
  记录观察结果;若无法访问集群，在提交说明中写明未做集群验证。
