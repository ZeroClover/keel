任务 1.3、2.1、5.2 与第 4 组需要 `helm` 命令。若 `command -v helm` 无输出，先执行 `HELM_DIR=$(mktemp -d) && GOBIN=$HELM_DIR go install helm.sh/helm/v3/cmd/helm@v3.18.6 && export PATH="$HELM_DIR:$PATH"`(同一 shell 中继续执行后续任务，结束后 `rm -rf "$HELM_DIR"`)。

## 1. Helm provider 开关(`helm-chart-config` → Chart Helm Provider Switch)

- [ ] 1.1 `chart/keel/values.yaml`:把 `# Helm provider support` 注释与 `helmProvider` 块中的 `version: "v2"`、`tillerNamespace`、`tillerAddress` 及其注释删除，替换为下列内容(保留其后两行注释掉的 `helmDriver` / `helmDriverSqlConnectionString`):
  ```yaml
  # Helm 3 provider. With the default (secrets) storage driver the ClusterRole
  # also grants list/create/update on secrets in all namespaces.
  helmProvider:
    enabled: true
  ```
  验证:`git grep -n -i -E 'tiller|version: "v2"' -- chart/` 无输出。
- [ ] 1.2 `chart/keel/templates/deployment.yaml:91-105`:删除 `{{- if eq .Values.helmProvider.version "v3" }}` 及与之配对的 `{{- end }}`,注释改为 `# Enable Helm 3 provider`,`HELM_DRIVER` / `HELM_DRIVER_SQL_CONNECTION_STRING` 两段的 `if`/`end` 缩进相应减少一级(与上游 `67f087e2` 的该文件 diff 相同)。验证:`git grep -n 'helmProvider.version' chart/` 无输出。
- [ ] 1.3 新增 `chart/keel/render_test.go`(package `keel_test`):`renderChart(t *testing.T, overrides map[string]interface{}) map[string]string`,用 `runtime.Caller(0)` 定位 chart 目录，`loader.Load` 加载，`chartutil.ToRenderValues`(Release 名 `keel`、命名空间 `keel`、`IsInstall: true`)合并 overrides,`engine.Render` 渲染，出错时 `t.Fatalf`。若 `chart-startup-probe` 已先实现并提供了同名 helper,复用它，跳过本任务。在 `chart/keel/.helmignore` 末尾加一行 `*_test.go`。验证:`go vet ./chart/...` 通过;临时执行 `helm package chart/keel -d "$(mktemp -d)"` 并 `tar tzf` 结果，确认不含 `_test.go`(无 helm 时按本文件开头的说明安装)。
- [ ] 1.4 新增 `chart/keel/helm_provider_test.go`,覆盖 spec "Chart Helm Provider Switch" 的四个场景，对 `keel/templates/deployment.yaml` 的渲染结果断言:
  - 默认值：含 `- name: HELM3_PROVIDER` 且下一行 `value: "true"`;不含 `HELM_DRIVER`。
  - `helmProvider.enabled=false` 且 `helmProvider.helmDriver=configmap`:不含 `HELM3_PROVIDER`、`HELM_DRIVER`、`HELM_DRIVER_SQL_CONNECTION_STRING`。
  - `helmProvider.version=v2`:整个渲染结果 map 与默认值渲染结果 `reflect.DeepEqual`。
  - `helmDriver=sql`、`helmDriverSqlConnectionString=postgres://helm`:三个变量都存在且取值正确。
  验证:`go test ./chart/...` 通过;临时恢复 1.2 删除的 `version` 判断时 "默认值" 与 "version=v2" 两个用例失败(确认测试能捕获原缺陷，验证后改回)。

## 2. Helm 存储权限(`helm-chart-config` → Chart RBAC for Helm Release Storage)

- [ ] 2.1 `chart/keel/templates/clusterrole.yaml`:在 `{{- range .Values.rbac.clusterRole.rules }} ... {{- end }}` 之后、外层两个 `{{ end }}` 之前，追加 design.md D2 中的模板片段(条件为 `helmProvider.enabled` 且 `helmProvider.helmDriver | default "secret"` 属于 `secret`/`secrets`;规则为 core `secrets` 的 `list`、`create`、`update`)。不修改 `values.yaml` 中的 `rbac.clusterRole.rules`,不修改 `role.yaml`。验证:`helm lint chart/keel` 通过。
- [ ] 2.2 在 `chart/keel/helm_provider_test.go` 增加 ClusterRole 测试：把 `keel/templates/clusterrole.yaml` 的渲染结果用 `sigs.k8s.io/yaml` 解析为 `rbacv1.ClusterRole`,对 core 组 `secrets` 汇总 verbs:
  - 默认值：最后一条规则恰为 `apiGroups [""]`、`resources [secrets]`、`verbs [list create update]`;汇总 verbs 为 `get list watch create update`,不含 `patch`、`delete`。
  - `helmProvider.helmDriver` 为 `secret`、`secrets`:存储规则存在。
  - `helmProvider.enabled=false`,以及 `helmDriver` 为 `configmap`、`configmaps`、`sql`、`memory`:汇总 verbs 只有 `get list watch`。
  - 自定义 `rbac.clusterRole.rules`(仅一条 `apps`/`deployments`/`get,update`):规则依次为该自定义规则与存储规则，共两条。
  - `rbac.clusterRole.create=false`:`clusterrole.yaml` 渲染为空白。
  验证:`go test ./chart/...` 通过;临时删去 2.1 的片段时默认值用例失败(验证后恢复)。
- [ ] 2.3 `gofmt -l chart/` 无输出。

## 3. 文档与已知问题(与第 1、2 组同一提交)

- [ ] 3.1 `docs/agents/known-issues.md`:删除 Behavior 下的 "**Chart default installs no Helm provider.**" 整条;User-facing docs 下 `readme.md` 一条删去开头的 "says the Helm provider is enabled by default; "(现在属实),`chart/keel/README.md` 一条把 "no `discord.*`, `notificationLevel` or `helmProvider.version`" 改为 "no `discord.*` or `notificationLevel`"(该 key 已删除)。验证:`git grep -n -E 'Chart default installs|helmProvider.version|enabled by default' docs/agents/known-issues.md` 无输出。
- [ ] 3.2 `docs/agents/configuration.md:74`:把 "`HELM3_PROVIDER` is set only when ... no Helm provider." 一条替换为:"`helmProvider.enabled` (default `true`) alone sets `HELM3_PROVIDER=true`, plus `HELM_DRIVER` / `HELM_DRIVER_SQL_CONNECTION_STRING` when `helmProvider.helmDriver` / `helmDriverSqlConnectionString` are set. With the secrets storage driver (the default) the ClusterRole template appends `list`, `create` and `update` on `secrets` for Helm release records, even when `rbac.clusterRole.rules` is overridden; it adds nothing for other drivers (the configmaps driver additionally needs `list` on `configmaps`, which the default rules do not grant). Installs with `rbac.enabled=false` or `rbac.clusterRole.create=false` must grant `list`, `create` and `update` on `secrets` themselves or set `helmProvider.enabled=false`; otherwise release listing and upgrades fail. Keel upgrades releases with `Force`, so for an unchanged set of resources it needs `get` and `update` on every resource kind in a managed release; hooks additionally need `create` and `delete` on their kind (plus `get`/`list`/`watch` for Jobs and Pods). The default rules cover only the workload kinds, `configmaps` and `secrets`, so add others such as `services`, `serviceaccounts` or `ingresses` to `rbac.clusterRole.rules`, which replaces the whole default list. Keel self-update through the Helm provider needs rules for the chart's own kinds as well, including `clusterroles` and `clusterrolebindings`." 验证:`git grep -n 'helmProvider.version' docs/` 无输出。
- [ ] 3.3 `readme.md:79-83`:删除 "To install for Helm v3, set helmProvider.version=..." 一段及其代码块，替换为一句 "The Helm provider targets Helm v3 and is enabled by default. Helm v2 (Tiller) is no longer supported."(上游 `67f087e2` 的措辞)。验证:`git grep -n 'helmProvider.version' readme.md` 无输出。
- [ ] 3.4 `chart/keel/README.md`:参数表 `helmProvider.enabled` 一行的说明改为 "Enable/disable the Helm 3 provider (grants list/create/update on secrets for Helm release storage)";在 "Setting up Helm release to be automatically updated by Keel" 一节末尾(`### Policy, Filter, and Extract` 之前)新增一段 "Permissions",写明:Helm provider 启用时 ClusterRole 允许 Keel 在所有命名空间 list/create/update Secret(Helm 的 release 存储，不需要时设 `helmProvider.enabled=false`);`rbac.enabled=false` 或 `rbac.clusterRole.create=false` 时需在自己的 ClusterRole 中授予 secrets 的 list/create/update,或关闭 Helm provider;Keel 以 `force` 升级，资源集合不变时需要对 release 中每种资源有 `get`、`update`,hook 还需要其种类的 `create`、`delete`;默认规则只覆盖工作负载类资源、ConfigMap 与 Secret,其他种类(Service、ServiceAccount、Ingress 等)需通过 `rbac.clusterRole.rules` 补充(覆盖时需连同默认规则一起写);用 Helm provider 自更新 Keel 时，还要为 chart 自身的资源种类(含 ClusterRole、ClusterRoleBinding)补规则。验证：人工通读，段落中的 verbs 与 design.md D2/D3、Migration Plan 一致。
- [ ] 3.5 `docs/agents/known-issues.md` → Behavior 已有条目 "**Helm failures stop Keel.**"(记录 `provider/helm3/implementer.go` 中的 `log.Fatal`)。在该条目末尾补一句：升级遇到 ClusterRole 未覆盖的资源种类时的 `forbidden` 错误同样走 `UpdateReleaseFromChart` 的 `log.Fatal`,`applyPlans`(`provider/helm3/helm3.go`)的错误日志与失败通知不会执行。若届时 `UpdateReleaseFromChart` 的 `Fatal` 已被其他变更移除，跳过本任务。验证:`git grep -n 'applyPlans' docs/agents/known-issues.md` 有一行输出。

## 4. 集群内验证(k3s in docker)

在 colima docker 中进行(colima 只把 `$HOME` 共享给虚拟机：不要对临时目录做 `-v` 挂载，用 `docker cp` / `docker exec -i` 传文件)。`WORK=$(mktemp -d)`,`C=keel-chart-verify`,`SA=system:serviceaccount:keel:keel`,`k() { docker exec -i $C kubectl "$@"; }`。

- [ ] 4.1 准备:`docker run -d --name $C --privileged -p 127.0.0.1:6450:6443 rancher/k3s:v1.33.5-k3s1 server --disable traefik --disable metrics-server`(端口被占用时换一个);`k wait --for=condition=Ready node --all --timeout=180s`;`docker cp $C:/etc/rancher/k3s/k3s.yaml $WORK/admin.yaml` 并把其中的 `6443` 改为映射端口，`export KUBECONFIG=$WORK/admin.yaml`;没有 helm 时按本文件开头的说明安装。在仓库根目录 `docker build -t keel-local:dev .`,`docker save keel-local:dev | docker exec -i $C ctr images import -`。
- [ ] 4.2 测试 release:在 `$WORK/demo-deploy` 写一个只含 Deployment 的 chart(模板镜像为 `{{ .Values.image.repository }}:{{ .Values.image.tag }}`;values 为 `image.repository: registry.k8s.io/pause`、`image.tag: "3.8"`、`keel.policy: "semver:~3"`、`keel.trigger: poll`、`keel.pollSchedule: "@every 30s"`、`keel.images: [{repository: image.repository, tag: image.tag}]`),`helm install demo-deploy $WORK/demo-deploy -n demo --create-namespace`。
- [ ] 4.3 从旧 chart 升级：用 `mkdir -p $WORK/old && git archive 1231d8cb chart/keel | tar -x -C $WORK/old` 取得改动前的 chart,`helm install keel $WORK/old/chart/keel -n keel --create-namespace --set image.repository=docker.io/library/keel-local --set image.tag=dev --set image.pullPolicy=Never`;确认 `k get deploy keel -n keel -o yaml | grep HELM3_PROVIDER` 无输出、`k auth can-i create secrets --as=$SA -n demo` 为 `no`。然后 `helm upgrade keel chart/keel -n keel --reuse-values`(工作区中的新 chart)。
- [ ] 4.4 权限检查：对 `demo` 与 `kube-system` 两个命名空间，`k auth can-i <verb> secrets --as=$SA -n <ns>` 逐一检查 `get list watch create update patch delete`,期望前五个 `yes`、`patch`/`delete` 为 `no`;`k auth can-i list secrets --as=$SA --all-namespaces` 为 `yes`;`k get deploy keel -n keel -o yaml` 中有 `HELM3_PROVIDER` 值 `"true"`。
- [ ] 4.5 真实升级：等待 Keel Pod Ready 后最多 3 分钟内，`helm history demo-deploy -n demo` 出现由 Keel 产生的新 revision(`deployed`),上一 revision 为 `superseded`;`k get deploy demo-deploy -n demo -o jsonpath='{..image}'` 为仓库中最新的 3.x tag;`k logs deploy/keel -n keel | grep -i -E 'forbidden|level=fatal'` 无输出;`k get pod -n keel -l app=keel -o jsonpath='{..restartCount}'` 为 `0`。若 Keel Pod 因无法读取 ServiceAccount 令牌而起不来(k3s 上的已知现象，属于 `image-precreate-serviceaccount-dir`),改为集群外运行：用 `kubectl create token keel -n keel` 生成只含集群 CA 与该令牌的 kubeconfig(不要沿用 admin 证书),`k scale deploy keel -n keel --replicas=0`(chart 的副本数固定为 1),再以 `HELM3_PROVIDER=true KUBECONFIG=<sa-kubeconfig> XDG_DATA_HOME=$WORK go run ./cmd/keel --no-incluster --kubeconfig <sa-kubeconfig>` 运行，检查项不变(日志看进程输出)。
- [ ] 4.6 关闭开关：`helm upgrade keel chart/keel -n keel --reuse-values --set helmProvider.enabled=false`;`k auth can-i` 对 `demo` 中 secrets 的 `create update patch delete` 全为 `no`,`get list watch` 仍为 `yes`;Deployment 中不再有 `HELM3_PROVIDER`。
- [ ] 4.7 清理(中途失败也执行):`docker rm -fv $C`;`docker rmi keel-local:dev`;若 k3s 镜像是本次拉取的，`docker rmi rancher/k3s:v1.33.5-k3s1`;`rm -rf "$WORK"`。无法运行集群时，在提交说明中写明第 4 组未做，并引用 design.md "验证证据"中提案阶段的结果。

## 5. 集成检查

- [ ] 5.1 `make test` 通过(`chart/keel` 包含在内;`registry/`、`registry/docker/` 中访问 Docker Hub / Quay 的测试离线会失败，需联网运行或在提交说明中写明)。
- [ ] 5.2 `helm lint chart/keel` 通过;`helm template keel chart/keel -n keel` 与 `--set helmProvider.enabled=false` 各渲染一次无错误。
- [ ] 5.3 `git status --short` 中没有 `deployment/` 或根 `values.yaml` 的改动(遗留文件不跟随修改)。
