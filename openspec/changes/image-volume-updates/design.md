## Context

动机见 proposal.md → Why。与设计相关的现状(fork `1231d8cb`):

- `internal/k8s.GenericResource` 封装 Deployment / StatefulSet / DaemonSet / CronJob,有 `Containers()` / `InitContainers()` / `GetImages(filter)` / `GetInitImages(filter)` / `UpdateContainer` / `UpdateInitContainer`(`internal/k8s/resource.go:266-354`),没有任何卷相关方法。`p.cache.Values()` 返回深拷贝(`internal/k8s/cache.go`),provider 在拷贝上就地修改。
- `checkForUpdate(plc, filter, repo, triggerName, resource)`(`provider/kubernetes/updates.go:15-171`)对 init 容器(仅 annotation opt-in,`:33`)和容器逐个做：解析引用 → 仓库不同跳过(`:58,:126`)→ tag 相同跳过(`:66,:134`)→ `shouldUpdateFromEvent`(`:180-185`,poll 直接放行，其他走 `policy.AllowsTag`)→ `setUpdateTime` → 按 Docker Hub 短名或完整仓库名写回 → 记下 plan 的新旧版本。
- `TrackedImages`(`provider/kubernetes/kubernetes.go:209-292`)把容器(及 opt-in 的 init 容器)镜像各列为一个 `TrackedImage`,共享该资源的 policy、filter、trigger、schedule、secrets。消费者:poll watcher(`trigger/poll/manager.go:74`、`multi_tags_watcher.go:93`)、GCR Pub/Sub 订阅(`trigger/pubsub/manager.go:92`)、`GET /v1/tracked`(`pkg/http/tracked_endpoint.go:23`)。
- `updateDeployments`(`kubernetes.go:330-445`)在通知里列出资源的镜像(`:342-345`)。
- `k8s.io/api` v0.31.3 已有 `core/v1.Volume.Image *ImageVolumeSource`,其 `Reference` 为可选字段(可为空，交给上层配置管理填充)。

上游实现(`02203f53` + `a0998551`)的结构可以沿用，但其卷循环调用 fork 不存在的 `plc.ShouldUpdate`,且没有同 tag 跳过。

## Goals / Non-Goals

**Goals:**

- 开启 `keel.sh/imageVolumes` 后，镜像卷引用在发现(tracked images)与更新两条路径上与容器镜像行为一致。
- 镜像卷的更新决策与容器走同一个 `shouldUpdateFromEvent`,信任模型的 poll / 非 poll 划分不变。

**Non-Goals:**

- 不改 Helm 3 provider(见 D5)。
- 不做集群版本或特性门探测(见 D6)。
- 不修 init 容器的 label opt-in 半支持、不统一 `GetMonitorContainersFromMeta` 的参数顺序、不改 `GET /v1/resources` 与 UI(见 proposal.md → 不在本变更内)。
- 不为卷引入独立于 `keel.sh/monitorContainers` 的名称过滤键。

## Decisions

### D1. 卷循环复用 `shouldUpdateFromEvent`,而不是移植 `plc.ShouldUpdate`

`checkForUpdate` 新增一个卷循环，步骤与现有容器循环逐项相同:

1. `getImageVolumeTrackingFromMeta(labels, annotations)` 为 false 时整段跳过;
2. 遍历 `resource.Volumes()`,跳过 `Image == nil`、`Reference == ""` 与卷名不匹配过滤器的卷;
3. `image.Parse(reference)`,失败记 error 并跳过;
4. 仓库不同 → 跳过;tag 相同 → 跳过;
5. `shouldUpdateFromEvent(plc, filter, volumeRef.Tag(), eventRef.Tag(), triggerName)`,出错记 error 并跳过，false 跳过;
6. `setUpdateTime`(与容器相同的位置:Deployment / StatefulSet / DaemonSet 写 pod template,CronJob 写 `spec.jobTemplate.metadata`,见 `internal/k8s/resource.go:186-211`;本变更不改该位置),`UpdateImageVolume(idx, …)` 按 Docker Hub 短名 / 完整仓库名写回(与容器 `:157-161` 相同),记 plan。

否决的替代方案:

- 照搬上游 `plc.ShouldUpdate`:fork 的 `Policy` 接口按 `image-policy` → "Policy Interfaces" 不得声明 `ShouldUpdate`,无法编译;为它加回接口方法会违反该 spec。
- 只比较仓库与 tag、不调 policy:webhook / Pub/Sub 可绕过 policy 与 filter 改写卷，违反 AGENTS.md 信任模型。
- 把三段循环抽成一个通用 helper:可以减少重复，但会改写现有 init 容器 / 容器循环，属于顺带重构;本变更按上游结构新增一段，保持现有代码不动。

卷循环放在 init 容器与容器循环之前(与上游相同)。一个资源同时有多处引用命中时，`UpdatePlan.CurrentVersion` / `NewVersion` 取最后处理的那一处——这是现有 init 容器与容器之间已有的行为;卷放在最前，使同仓库的容器(若有)决定通知里显示的版本。每一处引用都以**自己的**当前 tag 独立准入，不会因为别的引用被接纳而被顺带改写。

已用 fork 代码做过原型验证(在仓库副本中实现 D1–D3 并新增测试):`go build ./...` 通过，`go test ./provider/kubernetes/ ./internal/k8s/` 通过，覆盖 webhook 区间外拒绝、区间内更新、降级拒绝、poll 免检、同 tag no-op、无 opt-in、label opt-in(大小写变体)、Docker Hub 短名、`monitorContainers` 过滤、CronJob、`TrackedImages` 列出卷引用。

### D2. opt-in 读取:label 或 annotation,label 优先，键名大小写不敏感

新增 `getImageVolumeTrackingFromMeta(labels, annotations)`,与现有 `getInitContainerTrackingFromMeta`(`kubernetes.go:189-206`)写法相同：先遍历 label、再遍历 annotation,键名 `strings.ToLower` 比较，命中即返回 `v == "true"`。因此 label `false` + annotation `true` 为关闭(上游 `a0998551` 的测试也这样断言)。这与 `keel.sh/policy` 的"annotation 优先"相反，但与同类的 `keel.sh/initContainers`、`keel.sh/monitorContainers`、`keel.sh/imagePullSecret` 一致;`docs/agents/policies.md` 中这几行本来就写"label or annotation, case-insensitive key"。

`TrackedImages`、`checkForUpdate`、`updateDeployments` 三处都调用这个函数(上游 `02203f53` 在 `checkForUpdate` 只看 annotation,`a0998551` 才改正;fork 直接采用改正后的写法)。所以镜像卷不会出现 init 容器那样"被轮询但永不更新"的半支持。

### D3. 卷名过滤复用 `keel.sh/monitorContainers`

新增 `GetMonitorVolumesFromMeta(labels, annotations) k8s.VolumeFilter`,内部用现有 `getMonitorContainersFromMeta` 编译同一正则，对 `volume.Name` 匹配;未设置时为 `.*`。

参数顺序：每个调用点与相邻的容器过滤器保持相同的参数顺序(`TrackedImages` 与 `checkForUpdate` 传 `(annotations, labels)`,`updateDeployments` 传 `(labels, annotations)`),这样同一资源上容器与卷由同一个正则值选择。现有的顺序不一致只在 label 与 annotation 同时设置且值不同时可见，是既有问题，不在本变更修正。

### D4. `GenericResource` 新增方法

`internal/k8s/resource.go`:`type VolumeFilter func(core_v1.Volume) bool`;`Volumes()`(四种类型的 pod template volumes,CronJob 在 `spec.jobTemplate.spec.template.spec`);`GetImageVolumeReferences(filter)`(跳过 `Image == nil` 与空引用);`UpdateImageVolume(index, image)`(按类型写 `Volumes[index].Image.Reference`)。`internal/k8s/converter.go` 增加对应的 `getImageVolumeReferences` 与四个 `update*ImageVolume` 函数，写法与现有 `update*InitContainer` 一致。`UpdateImageVolume` 不做额外的下标或 nil 检查：唯一调用方在同一次 `Volumes()` 遍历中已跳过 `Image == nil` 的卷，与 `UpdateContainer` / `UpdateInitContainer` 的约定相同(AGENTS.md:信任内部代码)。

### D5. Helm 3 provider 不改

Helm 3 provider 不读 pod spec,而是按 `keel.images[]` 中 `repository` / `tag` 指定的 values 路径改值再升级 release(`provider/helm3/common.go:19-80`)。chart 若从 values 渲染 `volumes[].image.reference`,把对应 values 路径写进 `keel.images` 即可被跟踪和更新(`tag` 留空时 `repository` 路径可直接放完整引用，见 `getPlanValues`)。这条路径已经走 `shouldUpdateReleaseFromEvent` 的同一信任划分，不需要新增 `keel:` 键。上游也只改了 Kubernetes provider。

### D6. 集群版本与不支持时的行为

`ImageVolume` 特性门(kubernetes.io feature-gates 表):1.31–1.32 Alpha 默认关;1.33–1.34 Beta 默认关;1.35 Beta 默认开;1.36 起 GA。另需容器运行时支持镜像卷。

Keel 不探测版本：它只读写 API server 返回的对象。

- API server 未开启特性门时，`pkg/api/pod/util.go` 的 `dropImageVolumes`(kubernetes release-1.33)在创建 / 更新时删除整个带 `image` 来源的卷条目及引用它的 `volumeMounts`,除非旧对象已在使用镜像卷;所以 Keel 看到的对象里没有镜像卷，开关不产生任何效果，也不会报错。
- 1.31 之前的 API server 不认识该字段，同样不会把它返回给 Keel。
- 特性门在对象创建后被关闭:旧对象已在使用时 API server 保留该字段，Keel 的整对象 `Update()` 也原样带回;Keel 只改引用字符串。
- API server 开启但节点 kubelet / 运行时不支持：Pod 无法启动，这与 Keel 是否更新引用无关;Keel 不对此做额外处理。

readme 按上表写明要求(上游 `a0998551` 的 readme 段落与该表一致)。

## Risks / Trade-offs

- [镜像卷与容器共享 poll 信任模型] → 开启后，卷引用作为 tracked image 参与该仓库的 poll 选 tag,poll 事件对同仓库的所有命中引用免检应用;这与容器之间现有的行为相同(known-issue "Poll events are trusted across resources" 所描述的问题对卷同样成立，条目文字按"使用该仓库的资源"表述，已涵盖)。收窄由 `poll-events-respect-trigger` 等变更处理，本变更不扩大也不缩小它。
- [`keel.sh/monitorContainers` 同时过滤容器名与卷名] → 设了 `^app$` 只选容器 `app` 时，卷名不是 `app` 的镜像卷不会被更新。这是上游的设计;readme 与 policies.md 写明，用户可用 `^(app|data)$` 之类的正则同时覆盖。
- [与 `retry-workload-update-conflicts` 同改 `updateDeployments`] → 本变更只在其镜像列表处追加卷引用，后落地者做文本合并;冲突重试经 `checkForUpdate` 自动覆盖卷。
- [真实集群验证依赖较新的 kind 节点镜像与运行时] → tasks 中的集群检查使用 1.35+ 节点(特性门默认开);无法满足时如实记录，单元测试仍覆盖全部 spec 场景。

## Migration Plan

无数据或配置迁移，默认关闭。需要时给资源加上 `keel.sh/imageVolumes: "true"`。回滚即回退该提交;已写入的卷引用保持不变。
