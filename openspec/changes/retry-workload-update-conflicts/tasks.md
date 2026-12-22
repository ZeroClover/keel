## 1. 实现器：可注入的 client 与 `Get`

- [ ] 1.1 `provider/kubernetes/implementer.go`:`KubernetesImplementer.client` 改为 `kubernetes.Interface`;`Client()` 保持返回 `*kubernetes.Clientset`,改为 `return i.client.(*kubernetes.Clientset)`(同上游 `22d02dce`);删除 `Update` 开头注释掉的重试代码(`implementer.go:124-130`),`Update` 其余逻辑不变(单次写入)。验证:`go build ./...` 通过。
- [ ] 1.2 在 `Implementer` 接口和 `KubernetesImplementer` 上新增 `Get(obj *k8s.GenericResource) (*k8s.GenericResource, error)`(design.md D4):按 `obj.GetResource()` 的类型对 Deployment / StatefulSet / DaemonSet / CronJob 调用 typed `Get(context.TODO(), name, meta_v1.GetOptions{})`,结果用 `k8s.NewGenericResource` 包装;其他类型返回 `fmt.Errorf("unsupported object type")`。给 `provider/kubernetes/kubernetes_test.go` 的 `fakeImplementer` 与 `util/testing/testing.go` 的 `FakeK8sImplementer` 补上 `Get`(都返回传入对象的 `DeepCopy()`)。验证:`go build ./... && go vet ./provider/kubernetes/... ./util/testing/... ./pkg/http/...` 通过。
- [ ] 1.3 新增 `provider/kubernetes/implementer_test.go`,用 `k8s.io/client-go/kubernetes/fake` 的 `fake.NewClientset`(不要用在 0.33.x 中已 DEPRECATED 的 `NewSimpleClientset`)构造 `&KubernetesImplementer{client: client}`:
  - `TestImplementerGet`:表驱动，四种工作负载各放一个对象进 fake clientset,`Get(MustParseGR(带相同 namespace/name 的旧拷贝))` 返回的资源 `Kind()`、`Identifier` 与预期一致，且其 `resourceVersion` 与容器镜像是 clientset 中的值而不是旧拷贝的值;
  - `TestImplementerGetNotFound`:对象不存在 → `Get` 返回的错误满足 `apierrors.IsNotFound`;
  - `TestImplementerUpdateConflictIsNotRetried`:`Update` 遇到 reactor 返回的 409 时只调用一次 update 并原样返回冲突错误(`apierrors.IsConflict`),确认重试不在实现器里。
  验证:`go test ./provider/kubernetes/... -run 'TestImplementer' -v` 通过，且输出中三个测试都显示 `--- PASS`(防止过滤器没匹配到任何测试)。

## 2. Provider:单资源决策函数与冲突重试

- [ ] 2.1 `provider/kubernetes/kubernetes.go`:把 `createUpdatePlans` 的循环体(从取 labels / annotations、解析 policy,到 `checkForUpdate` 及其错误日志)原样抽成 `planResourceUpdate(event *types.Event, resource *k8s.GenericResource) (*UpdatePlan, bool)`(design.md D2),`createUpdatePlans` 改为遍历缓存并调用它;不改 `checkForUpdate`、`shouldUpdateFromEvent`、`policy.AllowsTag`。若 `poll-events-respect-trigger` 已落地，其 trigger 判断随循环体一起移入该函数。验证：现有 `TestCreateUpdatePlans*`、`TestCheckForUpdate*` 不改即通过。
- [ ] 2.2 `processEvent` 把事件传给 `updateDeployments(event *types.Event, plans []*UpdatePlan)`。把原来"设置 `kubernetes.io/change-cause` + `p.implementer.Update(resource)`"替换为 `retry.RetryOnConflict(retry.DefaultRetry, fn)`(design.md D3):第一次对 plan 资源设置 change-cause 后 `Update`;之后每次先 `p.implementer.Get(上一次的资源)`(出错原样返回)、记一条 info 日志说明因冲突在最新对象上重试，再 `planResourceUpdate(event, latest)`,不需要更新时记录"已跳过"并返回 nil,否则设置 change-cause 后 `Update`;`fn` 原样返回 `Update` 的错误。"preparing to update" 通知仍在循环前发一次;`kubernetesVersionedUpdatesCounter` 仍对每个 plan 递增一次：在 `RetryOnConflict` 返回之后、判断结果之前，不论成功、跳过还是出错(与现在"`Update` 之后、判断错误之前"一致)。
  - 出错：沿用现有错误日志与失败通知并 `continue`;
  - 已跳过：记 info 日志(含 namespace、name、kind、事件 tag),不发成功 / 失败通知，不加入返回的 `updated`,`continue`;
  - 成功：成功通知、`images` 列表、成功日志与 `updated` 使用最终写入的 plan 及其资源。
  验证:`go build ./... && go vet ./provider/kubernetes/...` 通过，现有 `TestProcessEvent` 不改即通过。
- [ ] 2.3 在 `provider/kubernetes/kubernetes_test.go`(或新文件 `provider/kubernetes/conflict_test.go`)新增 provider 级测试。实现器用 `&KubernetesImplementer{client: fake.NewClientset(...)}`,按 design.md D5 加一个模拟乐观锁的 update reactor(`resourceVersion` 不一致 → `apierrors.NewConflict`;一致 → 深拷贝、`resourceVersion` 加一、`Tracker().Update`、返回 `(true, obj, nil)`),并统计每次 update 携带的 `resourceVersion`;缓存用 `k8s.GenericResourceCache` 放入旧版本对象，并发修改用 `client.Tracker().Update(...)` 放入新版本对象。`fakeSender` 增加记录全部通知的切片(仅测试代码)。除特别注明外，事件一律用 `TriggerName: "native"`(对应 spec 场景中的 webhook 事件;不要沿用现有测试的 `"poll"`,否则 `poll-events-respect-trigger` 落地后这些用例会因投递范围过滤得到 0 个 plan)。逐条覆盖 spec delta 的场景:
  - `image-update-pipeline` "Concurrent unrelated change is preserved":`semver:^1.25` 的 Deployment,缓存 `nginx:1.25.3`、`replicas: 1`、rv `"1"`;tracker 中 rv `"2"`、`replicas: 5`、容器多了 env `FOO=bar`;`TriggerName: "native"` 事件 `1.25.4` → update 恰好 2 次，携带的 rv 依次为 `"1"`、`"2"`;最终对象镜像 `nginx:1.25.4`、`replicas: 5`、env 保留、有 `kubernetes.io/change-cause` 与 pod template 的 `keel.sh/update-time`;恰好 1 条 `LevelSuccess` 通知;`processEvent` 返回 1 个资源。
  - "Stale copy is never written over a newer object":在上一条测试中断言第一次写入携带缓存的 rv `"1"`,且第一次写入之前没有 `get` action(用 `client.Actions()` 检查)。
  - "Persistent conflict is reported as a failure":reactor 对每次 update 都返回冲突 → update 恰好 5 次，有 1 条 `LevelError` 通知，没有 `LevelSuccess` 通知，`processEvent` 返回 0 个资源。
  - "Non-conflict error is not retried":reactor 返回 `apierrors.NewForbidden` → update 恰好 1 次，没有 `get` action,有 1 条 `LevelError` 通知。
  - "Workload deleted before the retry":update reactor 在返回冲突的同时调用 `client.Tracker().Delete(gvr, ns, name)`(`processEvent` 是同步的，测试主体无法在中途删除),随后的 `Get` 得到 404 → update 恰好 1 次，有 1 条 `LevelError` 通知。
  - `provider-update-decision` "Live object already runs the event tag":tracker 中对象已是 `nginx:1.25.4`(rv 不同)→ update 恰好 1 次，没有 `LevelSuccess` / `LevelError` 通知，返回 0 个资源。
  - "External event no longer admitted against the live tag":tracker 中对象为 `nginx:1.25.5` → update 恰好 1 次，tracker 中镜像仍为 `nginx:1.25.5`,没有成功 / 失败通知。
  - "Poll event stays trusted on retry":资源的 policy 为 `semver:~1.25`(`>=1.25.0 <1.26.0`;不能用 `^1.25`,Masterminds/semver 的 `^1.25` 是 `>=1.25.0 <2.0.0`,会接纳 `1.26.0`,测试就区分不出 poll 免检),并带 `keel.sh/trigger: poll`(使测试不依赖 `poll-events-respect-trigger` 的落地顺序),tracker 中为 `nginx:1.25.5`,`TriggerName: "poll"` 事件 `1.26.0` → update 2 次，最终镜像 `nginx:1.26.0`,1 条成功通知。
  - "Policy removed from the live object":`force` 资源，tracker 中对象删掉了 `keel.sh/policy` → update 恰好 1 次，没有成功 / 失败通知。
  - 再加一个 CronJob 用例(容器路径不同):缓存旧 rv、tracker 中改了 `spec.schedule` → 最终镜像更新且 `schedule` 保留。
  验证:`go test ./provider/kubernetes/...` 通过;`go test -race ./provider/kubernetes/...` 通过。

## 3. 文档(与代码同一提交)

- [ ] 3.1 `docs/agents/architecture.md` → Providers → Kubernetes 段：把 "then the implementer does a typed `Update()` (not a patch, no conflict retry) after setting `kubernetes.io/change-cause`" 改为：设置 change-cause 后做 typed `Update()`(不是 patch);遇到 409 时最多共 5 次尝试，每次从 API server 读取最新对象并重新执行同一套单资源决策(poll 仍免检，其他触发器仍走 `policy.AllowsTag`),最新对象不再需要更新时不写入;`PUT /v1/policies`、`PUT /v1/tracked` 仍是单次写入。验证:`grep -n "conflict" docs/agents/architecture.md` 只出现新描述，不再有 "no conflict retry"。
- [ ] 3.2 确认 `docs/agents/known-issues.md` 中没有关于更新冲突的条目(当前没有),无需修改;`AGENTS.md` 的信任模型描述不变。验证:`grep -ni "conflict" docs/agents/known-issues.md AGENTS.md` 无输出。

## 4. 整体验证

- [ ] 4.1 `gofmt -l provider/kubernetes util/testing` 无输出;`CGO_ENABLED=0 go build ./...` 通过。
- [ ] 4.2 `make test` 通过(`registry/`、`registry/docker/` 中访问 Docker Hub / Quay 的测试离线会失败，需联网运行或在提交说明中单独说明)。
- [ ] 4.3 集群内尽力验证(kind,例如 `scripts/start-local-cluster.sh` 创建的 `keel-dev`;409 依赖时序，不能保证每次复现):本地以 `DEBUG=true XDG_DATA_HOME=$(mktemp -d) go run ./cmd/keel --no-incluster` 运行 Keel;创建 `registry.k8s.io/pause:3.8`、`keel.sh/policy: "semver:~3"` 的 Deployment;在后台以紧密循环(约 200 次)不断 `kubectl annotate --overwrite deploy/<name> test/tick=$i`(制造 `resourceVersion` 变化)的同时，执行 `kubectl scale deploy/<name> --replicas=3`,再 `curl -X POST http://localhost:9300/v1/webhooks/native -d '{"name":"registry.k8s.io/pause","tag":"<最新 3.x tag>"}'`。期望(循环结束后检查):镜像更新为该 tag,`replicas` 仍为 3,`test/tick` 等于循环最后写入的值;若日志出现冲突重试的 info 日志，说明重试路径被实际执行。记录观察结果;未触发冲突或无法访问集群时，在提交说明中如实写明。

## Workflow follow-up

- 实现完成并通过验证后，按项目流程归档本变更(`openspec-archive-change`)。
