## Why

Kubernetes provider 用 informer 缓存里的对象副本改镜像，再整对象 `Update()` 写回(`provider/kubernetes/kubernetes.go:330-445` `updateDeployments` → `provider/kubernetes/implementer.go:123-157`)。缓存副本的 `resourceVersion` 只要落后于 API server——Deployment 控制器写 status、HPA 改 replicas、有人 `kubectl` 改了 env——这次写入就以 409 Conflict 失败。fork 没有任何重试(`implementer.go:124-130` 是注释掉的重试代码):Keel 发出一条失败通知就放弃;webhook / Pub/Sub 事件因此永久丢失，poll 事件要等下一个轮询周期才再试，仍可能再次冲突。

上游 keel-hq/keel 在 `bce64410` + `22d02dce` 中用 `retry.RetryOnConflict` 包住 `Update`,但每次尝试(包括第一次)都只是 GET 最新对象，把它的 `ResourceVersion` 拷到 Keel 手里的陈旧缓存对象上再写回(上游 HEAD `d510c534` 的 `provider/kubernetes/implementer.go:137-168` 仍是如此)。这等于关掉了乐观锁：陈旧对象里的每个字段都会覆盖 API server 上的现值，别人在此期间做的修改(HPA 调过的 replicas、手工改的 env、另一个控制器写的 annotation)被静默抹掉，连 409 都不会再出现。本 fork 不能照搬这一实现。

## What Changes

- Kubernetes provider 的工作负载更新遇到 409 Conflict 时，在有界退避(`retry.DefaultRetry`:最多 5 次尝试)内重试。第一次尝试仍写缓存派生的对象及其原 `resourceVersion`(不预先 GET);冲突后直接从 API server(不是 informer 缓存)GET 最新对象，对它**重新执行这一资源的整套更新决策**(重新解析 policy / filter,重新跑 `checkForUpdate` 的镜像替换与 `keel.sh/update-time`,重新写 `kubernetes.io/change-cause`),再携带最新对象自己的 `resourceVersion` 写回。乐观锁始终有效：任何一次写入的内容都来自它所携带 `resourceVersion` 对应的那一版对象。
- 重新决策沿用现有信任模型，不做任何修改:`TriggerName == "poll"` 的事件仍跳过 `policy.AllowsTag`,其他触发器(webhook、Pub/Sub、空或未知名称)仍须让最新对象的 policy 与 tag filter 以**最新的当前 tag** 接纳事件 tag。由此:
  - 最新对象已经是事件 tag(别人 / 另一次更新已完成)→ 不再写入，不发成功或失败通知，记 info 日志;
  - 最新对象的镜像被改成另一个 tag → poll 事件照常应用;非 poll 事件按最新 tag 重新做准入，被拒则不写入(例如不会把别人刚升级到的更新版本降级回事件 tag);
  - 最新对象已不再匹配(policy 被移除或无效、容器 / 仓库不再匹配)→ 不写入。
- 非冲突错误(403、404、校验失败等)以及冲突后的 GET 失败不重试;重试用尽后仍返回冲突错误。两者都走现有的错误日志 + 失败通知路径。
- 成功通知、日志与 `processEvent` 返回的资源使用最终写入的那一版对象及其新旧版本。
- 实现器：`KubernetesImplementer.client` 改为 `kubernetes.Interface`(复用上游 `22d02dce`,便于注入 fake clientset);`Implementer` 接口新增按资源类型从 API server 读取单个工作负载的 `Get`;`Update` 保持单次写入，删除注释掉的重试代码。
- 不变:`pkg/http/policy_endpoint.go:46` 与 `pkg/http/tracked_endpoint.go:102` 通过同一 `Update` 写 annotation,保持单次写入(冲突照旧作为错误返回给 API 调用方);Helm 3 provider 经 Helm storage driver 升级 release,不在本变更范围内。没有新增配置项、环境变量或 annotation。
- 同步更新 `docs/agents/architecture.md` → Providers 中 "typed `Update()` (not a patch, no conflict retry)" 的描述。`docs/agents/known-issues.md` 中没有对应条目，无需删除。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `image-update-pipeline`:新增"工作负载写入冲突时在最新对象上重试"的要求——有界重试、保留乐观锁、不覆盖 Keel 未改动的字段、失败照旧上报。
- `provider-update-decision`:新增"冲突重试时在最新对象上重新做同一套更新决策"的要求——poll 与非 poll 的划分不变，最新对象不再需要或不再允许更新时不写入。

两者都以 ADDED 要求表达，不修改现有要求。

## Impact

- **代码**:`provider/kubernetes/implementer.go`(client 类型、`Get`、删除注释代码)、`provider/kubernetes/kubernetes.go`(把 `createUpdatePlans` 循环体抽成单资源决策函数，`updateDeployments` 接收事件并在冲突时重新决策与重试)。`checkForUpdate`、`shouldUpdateFromEvent`、`policy.AllowsTag` 的签名与逻辑不变。
- **测试替身**:`provider/kubernetes/kubernetes_test.go` 的 `fakeImplementer` 与 `util/testing/testing.go` 的 `FakeK8sImplementer` 需实现新增的 `Get`。
- **测试**:新增基于 `k8s.io/client-go/kubernetes/fake` 的实现器与 provider 测试(fake object tracker 不校验 `resourceVersion`,冲突用 reactor 模拟)。
- **依赖**:不新增 module;`k8s.io/client-go/util/retry`、`k8s.io/client-go/kubernetes/fake` 已在 `k8s.io/client-go` 中。CGO-free 不受影响。
- **用户可见行为**:以前因 409 失败(并发失败通知)的更新现在通常会成功;重试时不会覆盖并发修改(这是相对上游实现的保证;fork 现状是冲突即放弃，也不覆盖)。
- **Interacts with**:
  - `upgrade-go-and-dependencies`:把 k8s.io 升到 0.33.x。本变更使用的 `retry.RetryOnConflict`、`retry.DefaultRetry`、`fake.NewClientset`、`PrependReactor`、`apierrors.NewConflict` 在 0.31.3 与 0.33.3 中均存在且签名相同;两者可按任意顺序落地。
  - `poll-events-respect-trigger`:它在 `createUpdatePlans` 的资源循环里加入 trigger 判断。本变更把该循环体抽成单资源决策函数;后落地的一方须把 trigger 判断放进这个函数，使冲突重试的重新决策同样受投递范围约束。本变更的两个 delta 都只 ADDED 新的要求名;该兄弟变更在 `provider-update-decision` 中 MODIFIED 的是另一个要求("Poll Path Trusts Watcher-Selected Tag"),归档不会冲突。
  - `image-volume-updates`:在 `checkForUpdate` 中加入镜像卷更新;重新决策调用同一 `checkForUpdate`,镜像卷改动会在最新对象上一并重新应用，无需额外处理。
  - `event-pipeline-backpressure`:修改同一文件中的 `Submit` / 事件队列，与本变更的改动点不重叠。
  - `force-policy-never-downgrade`:修改 `policy.AllowsTag` 对 `force` 的判定;重新决策调用同一函数，自动获得其语义。
