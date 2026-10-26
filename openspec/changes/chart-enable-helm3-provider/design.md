## Context

动机见 proposal.md → Why。与设计相关的现状:

- `chart/keel/values.yaml:59-70`:`helmProvider.enabled: true`、`version: "v2"`、`tillerNamespace`、`tillerAddress`,以及注释掉的 `helmDriver` / `helmDriverSqlConnectionString`。`chart/keel/templates/deployment.yaml:91-105`:`enabled` 且 `version == "v3"` 才渲染 `HELM3_PROVIDER`、`HELM_DRIVER`、`HELM_DRIVER_SQL_CONNECTION_STRING`。仓库中没有任何文件读取 `tillerNamespace` / `tillerAddress`(`git grep -i tiller` 只命中 `values.yaml`、`known-issues.md` 与遗留的 `deployment/`)。
- `chart/keel/templates/clusterrole.yaml` 只是逐条渲染 `rbac.clusterRole.rules`。默认 rules(`values.yaml` → `rbac.clusterRole.rules`)对 `secrets` 授予 `get`/`watch`/`list`;对 pods、replicasets、replicationcontrollers、statefulsets、deployments、daemonsets、jobs、cronjobs 授予 `get`/`delete`/`watch`/`list`/`update`;对 `configmaps`、`pods/portforward` 授予 `get`/`create`/`update`(Tiller 时代的规则);没有 services、serviceaccounts、ingresses 等。`rbac.role` 默认 `create: false`。
- Keel 的 Helm 调用(`provider/helm3/implementer.go`):`ListReleases` 以空命名空间调用 `action.NewList`(`:54-65`),即跨所有命名空间列出存储记录;`UpdateReleaseFromChart` 使用 `action.NewUpgrade`,设置 `Force = true`(`:72`)、`ReuseValues = true`(`:74`),不设置 `MaxHistory`(`git grep -n MaxHistory -- '*.go'` 无输出),`Wait`/`Atomic`/`CleanupOnFail` 保持默认 `false`,`DisableHooks` 保持默认 `false`;失败时 `log.Fatal`(`:85-89`)。升级使用 release 自身的 chart(`provider/helm3/helm3.go:318`),只改镜像相关 values。
- 存储驱动由 `HELM_DRIVER` 选择(`implementer.go:46`、Helm `pkg/action/action.go` `Init`:v3.13.1 `:380-412`,v3.18.6 `:388-420`):空、`secret`、`secrets` → secrets 驱动;`configmap`、`configmaps` → configmaps 驱动;`memory`;`sql`。
- `docs/agents/configuration.md:74` 描述了 `version == "v3"` 的门槛;`readme.md:79-83` 仍要求 `--set helmProvider.version="v3"`;`chart/keel/README.md` 的参数表本来就没有 `version` 行。
- chart 目录目前没有 Go 测试，也没有本地 `helm` 二进制可用于 CI;上游在 `chart/keel/*_test.go` 中用 Helm 的 `engine` 包渲染 chart 做测试(`d510c534:chart/keel/auth_mode_test.go`)。

## Goals / Non-Goals

**Goals:**
- 默认安装启用 Helm 3 provider,且 chart 授予的权限足以让它完成一次升级(以 chart 的 ServiceAccount 身份实测无 `forbidden`)。
- 只授予 Helm 存储驱动在 Keel 升级路径上实际使用的 verbs,且只在 Helm provider 启用并使用 secrets 驱动时授予。

**Non-Goals:**
- 不为 release 内的资源种类(Service、ServiceAccount、Ingress、PVC、CRD 等)新增默认权限(D3)。
- 不为 configmaps / sql / memory 驱动补权限(D4)。
- 不清理 Tiller 时代的 `configmaps` / `pods/portforward` 规则：删掉它们可能让现有含 ConfigMap 的 release 升级失败，属于另一个变更。
- 不改 `UpdateReleaseFromChart` 失败时的 `log.Fatal`(`reduce-helm-release-polling` 与 `upgrade-go-and-dependencies` 均明确不改;见 Risks)。
- 不改遗留的 `deployment/` 与根 `values.yaml`;不改 `rbac.role`(命名空间级 Role 本就无法支持 Keel 的跨命名空间列举)。
- 不新增 chart value。

## Decisions

### D1:按上游 `67f087e2` 删除 Helm 2 遗留 key,`enabled` 单独作为开关

`values.yaml` 删除 `version`、`tillerNamespace`、`tillerAddress` 及其注释;`deployment.yaml` 去掉 `eq .Values.helmProvider.version "v3"` 一层，其余三段 env 渲染不变(与上游 diff 相同)。`helmProvider.enabled` 默认值保持 `true`,这正是 chart README 参数表(`chart/keel/README.md:116`)和 `readme.md:67` 一直声称的行为。

备选：保留 `version` 并把默认值改为 `"v3"`。拒绝：二进制只有一个 Helm provider,`version` 不再有任何含义，留着只会让 `version: v2` 的旧 values 继续静默关闭 provider。

旧 values 中残留的 `helmProvider.version` 等 key 在 Helm 中只是未使用的值，不会导致渲染错误，也不再影响输出(spec 场景 "Legacy version value is ignored")。

### D2:为 secrets 存储驱动授予 `list`、`create`、`update`,不授予 `delete`、`patch`

依据 Helm 源码(本地模块缓存 `~/go/pkg/mod/helm.sh/helm/v3@v3.13.1` 与 `@v3.18.6`,下列行号先 3.13.1 后 3.18.6,两版逻辑相同):

| Keel 的调用 | Helm 存储层 | secrets 驱动(`pkg/storage/driver/secrets.go`) | 所需 verb |
|---|---|---|---|
| `ListReleases` → `action.List.Run` | `Storage.ListReleases` → `Driver.List` | `List` → `impl.List`(`:86` / `:87`) | `list`(跨命名空间) |
| 升级前 `Releases.Last`、`Releases.Deployed`(`upgrade.go:193,213` / `:209,229`) | `History` / `DeployedAll` → `Driver.Query`(`storage.go:134-156`) | `Query` → `impl.List`(`:124` / `:125`) | `list` |
| 写入新修订 `Releases.Create`(`upgrade.go:355` / `:376`) | `Storage.Create`(`storage.go:60-69`) | `Create` → `impl.Create`(`:162` / `:163`) | `create` |
| 旧修订标记 superseded、失败标记 failed、新修订标记 deployed:`recordRelease`(`upgrade.go:453,470` / `:474,491`;`action.go:363` / `:371`)与 `Releases.Update`(`upgrade.go:170` / `:181`) | `Storage.Update`(`storage.go:75-77`) | `Update` → `impl.Update`(`:188` / `:189`) | `update` |
| 历史裁剪 | `Storage.Create` 仅在 `MaxHistory > 0` 时调用 `removeLeastRecent` → `Delete`(`storage.go:62-64`) | `Delete` → `impl.Delete`(`:199` / `:200`) | `delete`——Keel 不设置 `MaxHistory`,`upgrade.go:159` / `:170` 把 0 写入存储，不会触发 |

- 驱动用 `Update`(PUT)而不是 `Patch`,所以不需要 `patch`。`Get`(`impl.Get`,`:66` / `:67`)只被 `Releases.Get`(rollback、status 等)使用，不在 Keel 的列举与升级路径上;默认 rules 也已有 `get`。
- 若将来 Keel 设置 `MaxHistory`,就需要加 `delete`,届时应同步修改本要求。
- 规则写在模板里(`clusterrole.yaml` 在 `range` 之后追加),而不是改 `values.yaml` 中 `secrets` 那条 rule:这样它只在 Helm provider 启用时出现，且用户覆盖 `rbac.clusterRole.rules` 时不会丢失。规则自带 `list`,即使用户自定义 rules 去掉了 secrets 读权限，存储层仍能工作;与默认 rule 中的 `list` 重复无害(RBAC 是并集)。
- 不新增开关：条件只用已有的 `rbac.enabled`、`rbac.clusterRole.create`、`helmProvider.enabled`、`helmProvider.helmDriver`。
- 只能是 ClusterRole:release 记录存放在各 release 自己的命名空间，列举又跨所有命名空间。RBAC 无法按 Secret 的标签或类型(`helm.sh/release.v1`)限定，`create` 也不能用 `resourceNames` 限定。

追加的模板片段(实现时以此为准):

```yaml
{{- if and .Values.helmProvider.enabled (has (.Values.helmProvider.helmDriver | default "secret") (list "secret" "secrets")) }}
  # Helm 3 release storage (secrets driver): list release records, create the
  # new revision and update the previous one on every upgrade.
  - apiGroups:
      - ""
    resources:
      - secrets
    verbs:
      - list
      - create
      - update
{{- end }}
```

### D3:release 内资源的权限只说明，不扩大

事实(Helm `pkg/kube/client.go`,v3.13.1 `Update` `:389-456`、`updateResource` `:670-672`;v3.18.6 `update` `:384-451`、`updateResource` `:711-713`):对目标清单中的每个对象先 `get`;不存在则 `create`;存在则因 Keel 设置了 `Force = true` 而无条件 `Replace`(PUT,即 `update`),不论是否有差异;旧清单有、新清单没有的对象被 `delete`。Keel 只改镜像 values、沿用原 chart,通常不新增或删除对象，所以对资源集合不变的 release,需要的是其中每个资源种类的 `get` + `update`。chart hook(pre/post-upgrade,`DisableHooks` 为默认 `false`)另有要求(`pkg/action/hooks.go`,v3.13.1 `:51-83,134` / v3.18.6 `:58-90,152`):未声明删除策略的 hook 默认 `before-hook-creation`,先 `delete` 旧对象，再 `create`,然后 `WatchUntilReady`(Job / Pod 需要 `get`/`list`/`watch`),按策略再 `delete`。

默认 rules 覆盖的种类：上文列出的工作负载类资源、`configmaps`,加上 D2 之后的 `secrets`。release 含其他种类(Service、ServiceAccount、Ingress、PVC、HPA、CRD 实例等)时升级会因 `forbidden` 失败;hook 需要其种类的 `create` 与 `delete`(Job hook 缺默认 rules 没有的 `jobs` `create`;ConfigMap hook 缺 `configmaps` `delete`)。Keel 自更新(`chart/keel/values.yaml:171-187` 注释掉的 `keel:` 块)同样受此限制:Keel 自身 release 含 ClusterRole、ClusterRoleBinding、ServiceAccount 等，默认 rules 不覆盖，且更新 ClusterRole 还受 RBAC 防提权检查约束(需要 `escalate` 或已持有其中全部权限)。集群实测见下文"验证证据":`helm create` 生成的 chart 失败于 `serviceaccounts "demo-svc" is forbidden ... cannot get resource "serviceaccounts"`。

不扩大默认权限的理由：所需种类完全取决于用户的 chart,任何固定列表都既不完整又对不需要的安装多授权;通配授权(`resources: ["*"]`)等于集群级写权限。做法是写清楚这一事实：在 `chart/keel/README.md` 与 `docs/agents/configuration.md` 说明需要通过 `rbac.clusterRole.rules` 为 release 中的资源种类补充 `get`、`update`,为 hook 种类补充 `create`、`delete`(覆盖 `rules` 会替换整个默认列表，需要连同默认规则一起写;D2 的存储规则仍会自动追加),并点明 Keel 自更新需要为 chart 自身的资源种类补规则。

### D4:非 secrets 驱动不在本变更授权

`configmap(s)` 驱动对 configmaps 需要同样的 `list`/`create`/`update`;默认 rules 对 configmaps 没有 `list`,所以该驱动在当前 chart 下本就无法列举 release,本变更前后一致。`sql` 与 `memory` 驱动不访问 Kubernetes 存储。D2 的条件保证这些情况下不授予无用的 secrets 写权限;文档说明 configmaps 驱动还需要用户在 `rbac.clusterRole.rules` 中为 `configmaps` 补 `list`(默认 rules 已有 `get`/`create`/`update`)。用户的决定针对默认的 secrets 存储驱动;为 configmaps 驱动加分支会扩大本变更的范围，且无人报告使用该驱动。

### D5:用 Helm `engine` 包写 chart 渲染测试

本仓库 CI 没有 `helm` 二进制，渲染行为用 Go 测试守护(与上游做法一致，依赖已在 `go.mod`):新增 `chart/keel/render_test.go`(package `keel_test`,`renderChart(t, overrides)`:`loader.Load` + `chartutil.CoalesceValues` + `engine.Render`,Release 命名空间 `keel`)与 `chart/keel/helm_provider_test.go`(覆盖 spec 中的渲染场景)。`make test` 的 `go list ./...` 会自动包含 `chart/keel`。在 `chart/keel/.helmignore` 加入 `*_test.go`,避免测试文件进入发布的 chart 包。若 `chart-startup-probe` 已先实现并添加了同名 helper,复用它，不重复定义。

ServiceAccount 实际权限(`auth can-i`)与真实升级无法在单元测试中验证，由 tasks.md 第 4 组的集群验证覆盖。

## 验证证据(提案阶段，已完成)

在本机 colima docker 中运行一次性 k3s(`rancher/k3s:v1.33.5-k3s1`,`--privileged -p 127.0.0.1:6450:6443 server --disable traefik --disable metrics-server`),Helm CLI 为 `GOBIN=<scratch>/bin go install helm.sh/helm/v3/cmd/helm@v3.18.6`。chart 取当前 master(`1231d8cb`)的副本("base")与按 D1/D2 修改后的副本("new"),只渲染并 `kubectl apply` 其中的 `service-account.yaml`、`clusterrole.yaml`、`clusterrolebinding.yaml`(release 命名空间 `keel`,SA `keel`)。以 SA 身份操作时使用只含集群 CA 与 `kubectl create token keel -n keel` 令牌的独立 kubeconfig(不叠加 admin 证书)。测试 release 在命名空间 `demo`:`demo-deploy`(只含一个 Deployment,`registry.k8s.io/pause:3.8`,values 含 `keel.policy: semver:~3`、`trigger: poll`、`pollSchedule: "@every 30s"`、`images`)与 `demo-svc`(`helm create` 生成，含 Deployment、Service、ServiceAccount)。升级命令 `helm upgrade <rel> <chart> -n demo --reuse-values --force --history-max 0 --set image.tag=3.9` 对应 Keel 的 `ReuseValues`、`Force`、`MaxHistory=0`。

| 场景 | 结果 |
|---|---|
| base,`can-i` secrets(ns `demo`) | get/list/watch=yes;create/update/patch/delete=no |
| base,以 SA 升级 `demo-deploy` | `UPGRADE FAILED: create: failed to create: secrets is forbidden: User "system:serviceaccount:keel:keel" cannot create resource "secrets" ... in the namespace "demo"` |
| base,运行 master 构建的 Keel(`HELM3_PROVIDER=true`,`--no-incluster`,SA kubeconfig) | 进程退出码 1:`level=fatal msg="helm3: failed to update release from chart" error="create: failed to create: secrets is forbidden ..."` |
| new(默认值),`can-i` secrets | get/list/watch/create/update=yes;patch/delete=no;`list secrets --all-namespaces`=yes |
| new,以 SA 升级 `demo-deploy` | 成功;`helm history`:revision 1 `superseded`、2 `deployed`;Deployment 镜像 `pause:3.9` |
| new,运行 Keel(同上) | Keel 日志 `provider.helm3: release updated overrideValues="map[image.tag:3.10.2]" ... version=3`,无 warn/error;revision 2 `superseded`、3 `deployed`,镜像 `pause:3.10.2` |
| new,以 SA 升级 `demo-svc` | `UPGRADE FAILED: could not get information about the resource: serviceaccounts "demo-svc" is forbidden ... cannot get resource "serviceaccounts"`(D3 的事实;Helm 已写入 failed 的 revision 2,说明失败路径同样需要 `create`/`update`) |
| new,`--set helmProvider.enabled=false` | secrets create/update/patch/delete=no;`HELM3_PROVIDER` 不渲染 |
| new,`--set helmProvider.helmDriver=configmap` | 不追加存储规则;secrets create/update=no |
| new,`--set helmProvider.version=v2` | 与默认相同:存储规则存在,`HELM3_PROVIDER=true` |

`helm lint` 对修改后的 chart 通过。验证结束后容器已删除(`docker rm -fv`),k3s 镜像为本机原有，未删除。本提案没有修改仓库中的 chart;正式实现后需按 tasks.md 第 4 组用真正的 chart(含 Keel 镜像在集群内运行)重做一次。

## Risks / Trade-offs

- [Keel 的 ServiceAccount 获得任意命名空间 Secret 的 `create`/`update`。这比现有权限多出写 Secret 的能力，例如可以创建 `kubernetes.io/service-account-token` 类型的 Secret 为其他 ServiceAccount 申请令牌] → 这是 Helm 3 secrets 存储驱动本身的要求，Helm CLI 用户同样需要;Keel 已有的权限(集群级读取全部 Secret,更新任意命名空间的 Deployment/Pod 等工作负载，从而可以让工作负载以任意 SA 运行)已接近同一量级。不需要 Helm provider 的安装设 `helmProvider.enabled=false` 即不授予;chart README 写明这一点。
- [默认启用后，含 `keel:` values 但资源种类超出默认 rules 的 release 会在升级时 `forbidden`,而 `UpdateReleaseFromChart` 的 `log.Fatal` 会让 Keel 进程退出(上表 base 行已复现这一退出方式),并可能在 poll 下反复重启] → 只有在 values 中显式写了 `keel:` 配置的 release 会被升级;文档说明补充 rules 的方法(D3)。把 `Fatal` 改为错误返回不在本元素范围内，兄弟变更也明确不改;tasks 3.5 在 `docs/agents/known-issues.md` 已有条目 "Helm failures stop Keel." 中补充这一后果。
- [用旧默认值安装的用户升级 chart 后得到 Helm provider,已写 `keel:` 配置却从未生效的 release 会开始被更新] → 这是这些配置原本声明的语义;在提交说明与 `readme.md` 中说明默认启用及关闭方法。

## Migration Plan

- 用户无需迁移 values:残留的 `helmProvider.version` / `tillerNamespace` / `tillerAddress` 被忽略。想保持旧的"无 Helm provider"状态，显式设置 `helmProvider.enabled=false`。
- 自行管理 RBAC 的安装(`rbac.enabled=false` 或 `rbac.clusterRole.create=false`)拿不到 D2 的存储规则。升级 chart 后 Helm provider 默认开启，若其 ClusterRole 没有 secrets 的 `list`,每次发现扫描调用的 `ListReleases` 会失败，当前代码在此 `log.Fatal`(`provider/helm3/implementer.go:61`;`reduce-helm-release-polling` 会把它改为记错误，但 provider 仍不可用);没有 `create`/`update` 则升级失败(同样 `Fatal`,`:88`)。这类安装需要在自己的 ClusterRole 中加入 `secrets` 的 `list`、`create`、`update`,或设 `helmProvider.enabled=false`。文档(tasks 3.2、3.4)写明这一点。
- 回滚：回退该提交或回到旧 chart 版本;旧 chart 默认不启用 provider,ClusterRole 恢复为只读 secrets。Keel 在此期间创建的 release 修订是普通 Helm 修订，不需要清理。
