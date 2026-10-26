## Why

Chart 默认安装不启用 Helm provider:`chart/keel/values.yaml:59-70` 的 `helmProvider.version` 默认 `"v2"`,而 `chart/keel/templates/deployment.yaml:91-105` 只在 `version == "v3"` 时渲染 `HELM3_PROVIDER`;二进制早已没有 Helm 2 代码，只认 `HELM3_PROVIDER`(`cmd/keel/main.go:292`)。`tillerNamespace` / `tillerAddress` 是不再被任何模板读取的 Tiller 遗留项。`docs/agents/known-issues.md` → Behavior → "Chart default installs no Helm provider" 记录了此问题，上游在 `67f087e2` 删除了这些 key 与 `version` 判断。

只照搬上游并不够:chart 的 ClusterRole 对 `secrets` 只授予 `get`/`watch`/`list`(`chart/keel/values.yaml` → `rbac.clusterRole.rules`),而 Helm 3 默认的 secrets 存储驱动在每次升级时都要 `create` 新修订记录、`update` 旧记录。在本机 k3s 上以 chart 的 ServiceAccount 身份执行与 Keel 相同参数的升级，当前 chart 的权限返回 `secrets is forbidden ... cannot create resource "secrets"`(证据见 design.md)。用户决定(research 要素 9):**补上权限并验证**。

## What Changes

- 删除 `helmProvider.version`、`helmProvider.tillerNamespace`、`helmProvider.tillerAddress`;模板不再判断 `version`。`helmProvider.enabled`(默认 `true`)单独决定是否渲染 `HELM3_PROVIDER: "true"`,以及在设置时渲染 `HELM_DRIVER` / `HELM_DRIVER_SQL_CONNECTION_STRING`;`enabled: false` 时三者都不渲染。仍在 values 中写着 `helmProvider.version: "v2"` 的安装不再因此关闭 provider。
- **行为变化(默认启用 Helm provider)**:用旧默认值安装、升级到本 chart 的用户会得到 Helm 3 provider。Keel 会列举集群内所有 Helm release,并按 release values 中的 `keel:` 配置升级它们;没有 `keel:` 配置的 release 不受影响。不想要的安装设 `helmProvider.enabled=false`。
- **RBAC**:当 `rbac.enabled`、`rbac.clusterRole.create` 与 `helmProvider.enabled` 都为真，且 Helm 存储驱动是 secrets(`helmProvider.helmDriver` 未设置、为 `secret` 或 `secrets`)时，ClusterRole 额外包含一条规则：对 core `secrets` 授予 `list`、`create`、`update`。该规则由模板追加在 `rbac.clusterRole.rules` 之后，用户覆盖 `rules` 时依然存在;Helm provider 关闭或使用其他驱动时不授予。不授予 `delete`、`patch`(Keel 的升级路径不使用，见 design.md D2)。
- 不扩大 release 内资源的权限：Keel 升级 release 时会对 release 清单中**每个**对象做 `get` + `update`(Keel 设置 `Force = true`),默认规则只覆盖工作负载类资源与 configmaps(secrets 由上一条覆盖)。含 Service、ServiceAccount、Ingress 等资源或 chart hook 的 release,以及自行管理 RBAC(`rbac.clusterRole.create=false`)的安装，需要用户自行补充规则;这一事实写入 chart README 与 `docs/agents/configuration.md`(design.md D3)。
- 删除 known-issue "Chart default installs no Helm provider",并修正 known-issues 中因本变更而失效的两处措辞;在已有 known-issue "Helm failures stop Keel." 末尾补充：升级遇到 ClusterRole 未覆盖的资源种类时，`applyPlans` 的错误日志与失败通知不会执行(默认启用后更容易遇到的现有行为，见 design.md Risks);更新 `docs/agents/configuration.md`、`readme.md`、`chart/keel/README.md`(与代码同一提交)。
- 只取上游 `67f087e2` 的 chart 与 `readme.md` 部分;遗留文件 `deployment/` 与根 `values.yaml` 不改。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `helm-chart-config`:新增两条要求——"Chart Helm Provider Switch"(`helmProvider.enabled` 单独控制 Helm 3 provider,无 `version`/Tiller key)与 "Chart RBAC for Helm Release Storage"(启用时为 secrets 存储驱动授予 `list`/`create`/`update`,关闭时不授予)。`docs/agents/configuration.md` 的 chart 一节已指向该 capability;只做 ADDED,不改 Purpose。

## Impact

- **Chart**:`chart/keel/values.yaml`(`helmProvider` 块)、`chart/keel/templates/deployment.yaml`(`HELM3_PROVIDER` 段)、`chart/keel/templates/clusterrole.yaml`(追加存储规则)、`chart/keel/.helmignore`(排除新增的 Go 测试文件)。新增 chart 渲染测试 `chart/keel/render_test.go`、`chart/keel/helm_provider_test.go`(由 `make test` 运行)。
- **Go 代码**:无生产代码改动。
- **文档**:`docs/agents/known-issues.md`、`docs/agents/configuration.md`、`readme.md`、`chart/keel/README.md`。
- **安全**:启用 Helm provider 时，Keel 的 ServiceAccount 可以在任意命名空间创建、更新 Secret(RBAC 无法按标签或类型限定);风险与取舍见 design.md Risks。
- **依赖**:无新依赖。所依据的 Helm 存储与升级代码在 v3.13.1 与 v3.18.6 中一致(design.md D2),与 `upgrade-go-and-dependencies` 没有先后顺序依赖。
- **Interacts with**:
  - `chart-startup-probe`:同样修改 `chart/keel/templates/deployment.yaml`(探针段，与本变更的 env 段不重叠)并向 `helm-chart-config` ADDED 要求(要求名不同)。两者都可能需要 chart 渲染测试 helper:先实现者新增 `chart/keel/render_test.go` 中的 `renderChart`,后实现者复用，不重复定义。
  - `upgrade-go-and-dependencies`:把 Helm 库升级到 3.18.x;本变更的权限结论对 3.13.1 与 3.18.6 都成立。该变更的集群验证以集群外 admin 身份运行，规避了本变更修复的权限缺口。
  - `reduce-helm-release-polling`:改变 release 列举方式(仍是对 secrets 的 `list`,本变更的规则覆盖)并把列举失败从 `Fatal` 改为 `Error`;`UpdateReleaseFromChart` 失败时的 `Fatal` 两者都不改。默认启用 provider 会让更多安装受其列举优化影响。两者无代码重叠。
