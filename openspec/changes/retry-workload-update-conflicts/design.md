## Context

更新路径(fork 当前代码):

1. `createUpdatePlans`(`provider/kubernetes/kubernetes.go:470-509`)遍历 `p.cache.Values()`——informer 缓存的深拷贝(`internal/k8s/cache.go:20-25`)——对每个资源解析 policy / filter(`policy.GetPolicyFromLabelsOrAnnotations`),再调用 `checkForUpdate`(`provider/kubernetes/updates.go:15-171`)。后者在拷贝上就地替换匹配容器的镜像、写 pod template 的 `keel.sh/update-time`,并通过 `shouldUpdateFromEvent`(`updates.go:180-185`)实现信任划分:poll 直接放行，其他触发器调用 `policy.AllowsTag`。
2. `updateDeployments`(`kubernetes.go:330-445`)对每个 plan 发 "preparing to update" 通知、写 `kubernetes.io/change-cause`,调用 `p.implementer.Update(resource)`;出错则记日志、发失败通知、`continue`。
3. `KubernetesImplementer.Update`(`provider/kubernetes/implementer.go:123-157`)按类型做一次 typed `Update()`,携带缓存拷贝的 `resourceVersion`,没有重试。

`Implementer` 接口(`implementer.go:22-31`)没有读取单个工作负载的方法(结构体上的 `Deployment(namespace, name)` 不在接口里，也只覆盖 Deployment)。`Update` 还被 `pkg/http/policy_endpoint.go:46` 和 `pkg/http/tracked_endpoint.go:102` 用来写 annotation。

client-go 的 fake object tracker(0.31.3 与 0.33.3 的 `k8s.io/client-go/testing/fixture.go`)不校验 `resourceVersion`,不会自己产生 409;测试必须用 reactor 模拟乐观锁。

上游实现的问题见 proposal.md → Why。

## Goals / Non-Goals

**Goals:**
- 409 Conflict 后在最新对象上重试，且每次写入都保留乐观锁语义(spec:`image-update-pipeline` → "Workload Update Conflicts Are Retried On The Live Object")。
- 重试前在最新对象上重新做同一套决策，信任模型不变(spec:`provider-update-decision` → "Conflict Retries Repeat The Decision On The Live Object")。
- 复用上游 `22d02dce` 的 `kubernetes.Interface` + fake clientset 测试方式。

**Non-Goals:**
- 不给 `pkg/http` 的 `PUT /v1/policies`、`PUT /v1/tracked` 加重试;它们的冲突照旧作为错误返回给 API 调用方。
- 不改 Helm 3 provider(release 写入经 Helm storage driver,不是本路径)。
- 不改用 patch / server-side apply,不引入 field manager。
- 不改 poll 事件的信任范围(由 `poll-events-respect-trigger`、`force-policy-never-downgrade` 等变更处理)。
- 不改重试次数的可配置性：不新增环境变量或选项。

## Decisions

### D1:冲突后在最新对象上重新应用本次更新，而不是改用 patch

考虑过三种做法:

| 做法 | 并发修改的其他字段 | 并发修改的同一镜像 | 与现有结构的契合 |
|---|---|---|---|
| 上游：GET 后只拷 `resourceVersion` 到陈旧对象 | **被覆盖**(乐观锁失效) | 被覆盖，且不重新决策 | 改动小，但错误 |
| strategic merge patch(按容器名合并 `image` 与两个 annotation),不带 `resourceVersion` | 保留 | **被盲写覆盖**:决策是对缓存里的旧 tag 做的。例：缓存 `1.25.3`,别人刚升到 `1.25.5`,webhook `1.25.4` 通过了基于 `1.25.3` 的准入，patch 会把 `1.25.5` 降回 `1.25.4`,违反 `provider-update-decision` → "Latest-based admission blocks downgrade" | 需要从 `checkForUpdate` 的就地修改反推 patch(CronJob 的容器在 `spec.jobTemplate.spec.template.spec` 下);要堵上盲写，还得加 JSON patch `test` 前置条件(按容器下标，脆弱)并在失败后重新 GET + 决策——最终仍需要本方案的全部逻辑 |
| **本方案**:冲突后 GET 最新对象，在其上重跑单资源决策(`checkForUpdate` 等),带最新 `resourceVersion` 整对象 `Update()` | 保留(写入内容就来自最新对象) | 以最新 tag 重新决策 | 复用 `createUpdatePlans` 的单资源逻辑与 `checkForUpdate`;实现器只多一个 `Get` |

选本方案：它是唯一不需要额外前置条件就正确的做法，也最贴合 fork 现有的 "在 `GenericResource` 上就地修改再 `Update()`" 结构。第一次尝试不变(不预先 GET,不增加 API 请求);只有冲突时才多一次 GET。

### D2:重新决策 = 重跑整个单资源决策

把 `createUpdatePlans` 的循环体(解析 policy / filter → nil 跳过 → `checkForUpdate` → 返回 plan 或"不更新")抽成一个只依赖事件和资源的函数，例如 `planResourceUpdate(event *types.Event, resource *k8s.GenericResource) (*UpdatePlan, bool)`,`createUpdatePlans` 和冲突重试都调用它。这样:

- 重新决策和首次决策不可能出现分叉;
- policy / filter 从最新对象重新读取(别人可能改了或删了 `keel.sh/policy`);
- 当前 tag 从最新对象的容器读取，同 tag 跳过、仓库不匹配跳过、init 容器开关都与首次一致;
- 信任划分天然保持:poll 事件在 `shouldUpdateFromEvent` 中直接放行，其他触发器以最新 tag 调用 `policy.AllowsTag`。没有新增任何绕过或额外的 policy 调用。

三种结果(对应 `provider-update-decision` delta 的场景):

1. 最新对象已是事件 tag:`checkForUpdate` 的同 tag 判断使其不再需要更新 → 不写入，不发成功 / 失败通知，记 info 日志(例如 "resource no longer needs update after conflict"),不计入 `processEvent` 的返回值。
2. 最新对象镜像变成另一个 tag:poll 事件照常应用(与事件在别人修改之后才到达时的结果相同);非 poll 事件以最新 tag 重新准入，拒绝则同 1 处理。spec 场景 "Poll event stays trusted on retry" 只是把现有的 "Poll Path Trusts Watcher-Selected Tag" 与 known-issue "Poll events are trusted across resources" 延伸到重试路径，不是新的语义;今后收窄 poll 信任的变更应同步修改该场景。
3. policy 被删除 / 无效、容器或仓库不再匹配：同 1 处理(无效 policy 照旧记 error 日志，与 `createUpdatePlans` 现状一致)。

"是否还有东西要更新"以单资源决策函数的结果为准，而不是只看容器;`image-volume-updates` 若在 `checkForUpdate` 中加入镜像卷，重试会同样覆盖它。

"preparing to update" 通知在首次尝试前发出一次，不因重试重复。成功通知、成功日志和返回的资源使用最终写入的 plan(其 `CurrentVersion` 可能因最新对象而不同)。

### D3:重试循环放在 provider,实现器只负责读写

`retry.RetryOnConflict(retry.DefaultRetry, fn)` 放在 provider 中替换 `p.implementer.Update(resource)` 这一处(连同 change-cause 的设置一起移入每次尝试)。`fn` 的结构:

- 第一次：对缓存派生的 plan 资源设置 change-cause,`Update`,原样返回错误;
- 之后每次：先 `implementer.Get(上一次的资源)` 从 API server 读取最新对象(GET 出错直接返回该错误，`RetryOnConflict` 不会重试非冲突错误);再调用 D2 的函数;不需要更新就记下"已跳过"并返回 nil 结束循环;否则设置 change-cause 并 `Update`,原样返回错误。

`fn` 必须原样返回 `Update` 的错误(不能包装),否则 `apierrors.IsConflict` 判断失效。`retry.DefaultRetry` 为 5 步、10ms、factor 1.0、jitter 0.1,即最多 5 次写入、总等待约 40ms;用尽后 `RetryOnConflict` 返回最后一次的冲突错误，走现有失败路径。`updateDeployments` 需要拿到事件:`processEvent` 把 `event` 传给它(签名改为 `updateDeployments(event *types.Event, plans []*UpdatePlan)`)。

放在 provider 而不是实现器的原因：决策所需的事件、policy、filter 都在 provider;实现器保持对 API 的薄封装;`pkg/http` 的两个调用方继续得到单次写入语义。

### D4:实现器改动

- `KubernetesImplementer.client` 改为 `kubernetes.Interface`,`Client()` 仍返回 `*kubernetes.Clientset`(类型断言，`cmd/keel/main.go:192-203` 的 informer 需要具体类型),与上游 `22d02dce` 相同。测试直接构造 `&KubernetesImplementer{client: fake.NewClientset(...)}`,不调用 `Client()`。
- `Implementer` 接口新增 `Get(obj *k8s.GenericResource) (*k8s.GenericResource, error)`:按 `obj.GetResource()` 的类型对 Deployment / StatefulSet / DaemonSet / CronJob 做 typed `Get(namespace, name)`,用 `k8s.NewGenericResource` 包装;其他类型返回 "unsupported object type" 错误。读 API server 而不是 informer 缓存：冲突本身就说明缓存落后。typed GET 返回的对象 `TypeMeta` 为空不影响 `GenericResource`(其 `Kind()` / `Identifier` 按 Go 类型计算，`internal/k8s/resource.go:41-61,137-150`)。
- `Update` 保持单次写入，删除 `implementer.go:124-130` 的注释代码。
- 测试替身 `fakeImplementer`(`provider/kubernetes/kubernetes_test.go:37`)和 `FakeK8sImplementer`(`util/testing/testing.go:17`)补上 `Get`。

### D5:测试方式

- 使用 `fake.NewClientset`(0.31.3 与 0.33.3 都有;`NewSimpleClientset` 在 0.33.3 中已标记 DEPRECATED,不用它)。
- 用 `PrependReactor("update", <resource>, ...)` 模拟乐观锁：取 tracker 中当前对象(`client.Tracker().Get`),`resourceVersion` 不一致返回 `apierrors.NewConflict`;一致则深拷贝传入对象、把 `resourceVersion` 加一、`client.Tracker().Update(...)` 存入并返回 `(true, 拷贝, nil)`。并发修改通过直接 `client.Tracker().Update(...)` 一个改了字段和 `resourceVersion` 的对象来模拟。这样测试检验的是真实的乐观锁交互，而不是"第 N 次调用返回冲突"。该写法已在 fork 的依赖版本(k8s.io 0.31.3)上用 `fake.NewClientset` 做过原型验证：冲突一次后第二次写入成功，并发修改的 `replicas` 被保留。
- 403 / 持续冲突用简单的 reactor 返回固定错误，并统计 update 次数。
- provider 级测试用 `&KubernetesImplementer{client: fakeClient}` 作为实现器，`fakeSender` 记录通知;需要统计所有通知时给 `fakeSender` 增加一个记录全部事件的切片(只改测试代码)。

## Risks / Trade-offs

- [重试期间又被并发修改] → 每次写入都带本次读取到的 `resourceVersion`,再次冲突就再次读取、再次决策;最多 5 次后作为失败上报，不会无限循环。
- [poll 事件在重试时把别人刚改的镜像改回事件 tag] → 这是现有信任模型的结果(poll 事件不做 policy 检查),与事件晚一点到达、根本没有冲突时的结果相同;本变更不扩大也不缩小它。poll 投递范围与选 tag 的问题由 `poll-events-respect-trigger`、`force-policy-never-downgrade` 处理。
- [重试使 provider 单个事件的处理时间增加] → 最多 4 次 GET + 4 次额外写入，退避总计约 40ms;provider 本就串行处理事件(`kubernetes.go:294-311`),影响可忽略。
- [冲突后跳过时用户只看到 debug 级的 "preparing to update" 通知而没有结果通知] → 记 info 日志说明原因;这种情况下资源要么已是目标 tag,要么已不再受该事件约束，发失败通知会误导。
- [`Client()` 的类型断言在传入 fake 时会 panic] → 只有 `cmd/keel/main.go` 调用 `Client()`,且总是使用真实 clientset;测试不调用它。

## Migration Plan

无数据或配置迁移。随正常发布上线;回滚即回到"冲突即失败"的旧行为。
