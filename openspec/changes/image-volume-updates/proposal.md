## Why

Kubernetes 的 OCI 镜像卷(`spec.volumes[].image.reference`,`ImageVolume` 特性)让 Pod 把一个镜像或 OCI artifact 只读挂载为卷，常用于分发配置、模型、静态资源。它的引用和容器镜像一样带 tag,但 Keel 目前只认 `containers[].image`(以及 opt-in 的 `initContainers[].image`):`internal/k8s/resource.go` 没有任何读写 `Volumes` 的方法，`provider/kubernetes/kubernetes.go:258-263` 的 `TrackedImages` 与 `provider/kubernetes/updates.go:31-168` 的 `checkForUpdate` 都只遍历容器。镜像卷的 tag 因此既不会被轮询，也不会被 webhook 更新，用户只能手工改。

上游 keel-hq/keel 在 `02203f53`(#849)、`385678b2`(文档)、`a0998551`(label opt-in 修正)中加入了 opt-in 的 `keel.sh/imageVolumes: "true"`。但它不能直接 cherry-pick 到本 fork:

- 上游的卷更新循环调用 `plc.ShouldUpdate(current, new)`(`git show 02203f53 -- provider/kubernetes/updates.go`)。fork 的 `Policy` 接口按 spec(`image-policy` → "Policy Interfaces")**不得**有 `ShouldUpdate`,直接移植无法编译。
- 若为了编译而绕过 policy(例如只比较仓库和 tag),webhook / Pub/Sub 事件就能不经资源的 policy 与 tag filter 改写镜像卷，违反 AGENTS.md 的信任模型("poll 免检，其他触发器必须通过 policy 与 filter")。上游循环也没有 fork 容器路径上的同 tag 跳过(`updates.go:66-68,134-136`)。
- 上游 `385678b2` 的 readme 示例用的 `keel.sh/policy: minor` 在 fork 中是被拒绝的旧 policy 值;文档写在 fork 已删除的 `ARCHITECTURE.md` 中。

## What Changes

- 新增 opt-in 键 `keel.sh/imageVolumes`:label 或 annotation 均可，键名大小写不敏感，值为 `"true"` 时开启(与 `keel.sh/initContainers` 的读取方式相同:先看 label,再看 annotation)。未开启时行为与现在完全一致。
- 开启后，Kubernetes provider 对 Deployment、StatefulSet、DaemonSet、CronJob 的 pod template 中引用非空的镜像卷:
  - 把引用列入 tracked images(进而被 poll watcher 轮询、被 GCR Pub/Sub 订阅、出现在 `GET /v1/tracked`),与同一资源的容器镜像共享 policy、filter、trigger、poll schedule 和 pull secrets;
  - 在事件到达时用与容器**完全相同**的决策更新引用：仓库须一致;tag 相同直接跳过;`TriggerName == "poll"` 免检;其他所有触发器(webhook、Pub/Sub、空或未知名称)必须由资源的 policy 与 tag filter 以**该卷自己的当前 tag** 接纳事件 tag(即 fork 现有的 `shouldUpdateFromEvent` → `policy.AllowsTag`)。不新增任何 policy 调用或绕过;
  - 更新时保持引用写法(Docker Hub 镜像写短名，其他写完整仓库名)、与容器更新在同一位置写 `keel.sh/update-time`(pod template;CronJob 为 job template metadata,现有行为),"preparing to update" 与成功通知中的镜像列表包含这些引用。
- 卷名用现有 `keel.sh/monitorContainers` 正则过滤(与上游一致，一个键管住一个资源上所有镜像引用);未设置时匹配所有卷。
- Helm 3 provider 不改：它按 `keel.images[].repository` / `tag` 指向的 values 路径改值(`repository` 也可指向完整引用),chart 若用 values 渲染 `volumes[].image.reference`,已可用现有 `keel:` 配置跟踪;不新增 `keel:` 键。
- 集群要求(经 Kubernetes 官方 feature-gate 表核实):`ImageVolume` 自 1.31 起可用;1.31–1.34 默认关闭(1.31–1.32 Alpha、1.33–1.34 Beta),须显式开启特性门;1.35 Beta 默认开启;1.36 起 GA。另需容器运行时支持镜像卷。Keel 不做版本探测：特性关闭时 API server 在创建时剥离 `volumes[].image`,Keel 读到的对象里没有镜像卷，开关无效果;Keel 只改 API server 返回的对象里已有的引用。
- 文档(随代码同一提交):`docs/agents/policies.md` 注解表、`docs/agents/architecture.md` Providers 段、`readme.md` 新增使用说明(示例改用 fork 支持的 `semver:` policy)。

不在本变更内:

- **`keel.sh/initContainers` 的 label opt-in 半支持**(known-issue "Init containers: label opt-in is half-supported",`updates.go:33` 只看 annotation)。它与新代码同在 `checkForUpdate` 中，修复也只有一行，但它是对 init 容器既有行为的独立修改，有自己的 known-issue 条目;按 AGENTS.md "不顺带修改" 留给单独的变更。本变更的镜像卷开关从一开始就同时接受 label 与 annotation,不继承该问题;该条目保持不变。
- `GET /v1/resources`(dashboard 资源列表)的 `Images` 字段:当前也不含 init 容器镜像，本变更不改它与 UI。
- 现有调用点 `GetMonitorContainersFromMeta` 的 label / annotation 参数顺序不一致(`kubernetes.go:258` 与 `updates.go:31` 传 `(annotations, labels)`,`kubernetes.go:339` 与 `pkg/http/resources_endpoint.go:40` 传 `(labels, annotations)`)是既有问题，不在此修改;卷过滤器在每个调用点与相邻的容器过滤器用相同顺序，保证同一资源上容器与卷的选择一致。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `provider-update-decision`:新增"镜像卷引用按 opt-in 参与更新，且与容器使用同一套准入决策"的要求(poll 免检、其他触发器走 policy 与 filter、同 tag 不更新、卷名过滤)。
- `image-update-pipeline`:新增"opt-in 的镜像卷引用被列为 tracked images"的要求(供轮询等发现路径使用)。

两者都只用 ADDED 新要求，不修改现有要求，便于与兄弟变更独立归档。

## Impact

- **代码**:`types/types.go`(新常量 `KeelImageVolumeAnnotation`)、`internal/k8s/resource.go` 与 `internal/k8s/converter.go`(`VolumeFilter`、`Volumes()`、`GetImageVolumeReferences`、`UpdateImageVolume`)、`provider/kubernetes/kubernetes.go`(opt-in 读取、卷过滤器、`TrackedImages`、`updateDeployments` 通知镜像列表)、`provider/kubernetes/updates.go`(`checkForUpdate` 新增卷循环，复用 `shouldUpdateFromEvent`)。`shouldUpdateFromEvent`、`policy.AllowsTag`、`checkForUpdate` 签名不变;不改 `types.Event`;不改 Helm 3 provider、poll watcher、HTTP 路由、UI、chart。
- **依赖**:无新增。`k8s.io/api` v0.31.3(当前)与 0.33.x 都有 `ImageVolumeSource.Reference`。CGO-free 不受影响。
- **用户可见行为**:只有设置 `keel.sh/imageVolumes: "true"` 的资源会变化;默认关闭，非 breaking。
- **Interacts with**(均无硬依赖，可按任意顺序落地与归档):
  - `retry-workload-update-conflicts`(已定稿):冲突重试在最新对象上重跑单资源决策 `planResourceUpdate` → `checkForUpdate`,镜像卷改动随之在最新对象上重新判定与应用，无需额外处理;两者都改 `updateDeployments`,后落地者把通知镜像列表的追加并入对方结构即可(纯文本合并)。
  - `poll-events-respect-trigger`(已定稿):trigger 判断在资源级别，镜像卷同样只接收投递给该资源的 poll 事件。
  - `force-policy-never-downgrade`(已定稿):修改 `policy.AllowsTag`;卷路径调用同一函数，自动获得"永不降级"语义。
  - `upgrade-go-and-dependencies`(已定稿):k8s.io 升到 0.33.x 不影响本变更使用的字段。
  - `event-pipeline-backpressure`、`poll-tags-after-current`:改动点不重叠。
