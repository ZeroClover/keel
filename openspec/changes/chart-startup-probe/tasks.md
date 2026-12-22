## 1. 启动探针、渲染测试与文档(同一提交)

- [ ] 1.1 在 `chart/keel/templates/deployment.yaml` 中，于 Keel 容器 `ports:`(`- containerPort: 9300`)之后、`livenessProbe:` 之前，以 10 个空格缩进插入下面的块，不加任何 `{{ if }}`,也不引用任何 `.Values`:
  ```yaml
            startupProbe:
              httpGet:
                path: /healthz
                port: 9300
              periodSeconds: 5
              timeoutSeconds: 5
              failureThreshold: 30
  ```
  不修改 `livenessProbe` / `readinessProbe`,不修改 `chart/keel/values.yaml`。验证:`git diff --stat -- chart/keel/values.yaml` 为空;`git diff chart/keel/templates/deployment.yaml` 只有这 7 行新增。
- [ ] 1.2 如果 `chart/keel/render_test.go` 还不存在(`chart-enable-helm3-provider` 可能已经创建了它),就新建它:`package keel_test`,内容为取自 `d510c534:chart/keel/auth_mode_test.go:1-34` 的 `renderChart(t *testing.T, overrides map[string]interface{}) (map[string]string, error)`(`loader.Load(filepath.Dir(<本文件>))` → `chartutil.CoalesceValues` → `engine.Render`,Release 为 `Name: test`、`Namespace: keel`),import 中只保留 helper 用到的包，不带入任何 auth 测试。如果该文件已经存在，不论其中 `renderChart` 的签名或实现如何，都原样复用，不新增第二个 helper,也不修改它;1.3 的测试按它的实际签名书写(例如它只返回 `map[string]string` 并在内部 `t.Fatalf`,测试就去掉 `err` 处理)。验证:`go vet ./chart/keel/` 通过。
- [ ] 1.3 新建 `chart/keel/startup_probe_test.go`(`package keel_test`),每个 spec 渲染场景对应一个测试:
  - `TestStartupProbeGuardsKeelStartup`:截取默认渲染结果中 `keel/templates/deployment.yaml` 从 `startupProbe:` 到 `livenessProbe:` 的片段(找不到 `startupProbe:`,或者它不在 `livenessProbe:` 之前，就判失败),断言片段包含 `path: /healthz`、`port: 9300`、`periodSeconds: 5`、`timeoutSeconds: 5`、`failureThreshold: 30`;并用 `loader.Load` 加载 chart,断言 `chart.Values` 中没有 `startupProbe` key。
  - `TestUpstreamStartupProbeValuesHaveNoEffect`:分别用默认 values 和 `{"startupProbe": {"enabled": false, "failureThreshold": 3}}` 渲染，用 `reflect.DeepEqual` 断言两次结果完全相同。
  - `TestLivenessAndReadinessProbesUnchanged`:断言默认渲染的 deployment 包含与当前模板逐字相同的片段，即从 `          livenessProbe:` 到 `          resources:` 的 13 行(改动前为 `deployment.yaml:197-209`,1.1 插入 7 行后为 204-216)。

  验证:`go test -v ./chart/keel/...` 三个测试都通过;临时把 1.1 的块删掉后,`TestStartupProbeGuardsKeelStartup` 失败，还原后再次通过。
- [ ] 1.4 在 `chart/keel/.helmignore` 末尾加入 `*_test.go`(如果 `chart-enable-helm3-provider` 已经加过，就跳过)。验证：先准备 helm CLI:`SCRATCH=$(mktemp -d)`,`GOBIN=$SCRATCH/bin go install helm.sh/helm/v3/cmd/helm@v3.18.6`(第 2 组复用这个目录);然后 `$SCRATCH/bin/helm lint chart/keel` 通过;`$SCRATCH/bin/helm package chart/keel -d "$SCRATCH/pkg" && tar -tzf "$SCRATCH/pkg"/keel-*.tgz | grep -c '_test.go'` 输出 `0`。
- [ ] 1.5 更新文档:`docs/agents/configuration.md` → "Helm chart (`chart/keel`)" 一节，在 "Port 9300 is hard-coded…" 之后加一条:Keel 容器有写死的 startup probe(`/healthz`,每 5 秒一次，共 30 次，即 150 秒),liveness/readiness 要等它成功后才运行;它没有对应的 value,上游 chart 的 `startupProbe.*` 值会被忽略;`/healthz` 无条件返回 200,所以这个预算只覆盖"开始监听"这一步，不覆盖 informer 同步。`docs/agents/development.md` → Tests 一节的 "Unit tests" 条目中加一句(如果 `chart-enable-helm3-provider` 已经加过同义内容，就跳过):`chart/keel/*_test.go` 用 Helm 的 Go 包渲染 chart,由 `make test` 运行，并被 `.helmignore` 排除在 chart 包之外。`chart/keel/README.md` 的参数表不改(没有新增 value)。`docs/agents/known-issues.md` 中没有相关条目，不改。验证：逐条对照 `chart/keel/templates/deployment.yaml` 检查文档描述。
- [ ] 1.6 全量检查:`go build ./...`、`go vet ./chart/keel/` 通过;`go mod tidy` 后 `git diff --stat -- go.mod go.sum` 为空;`make test` 中 `chart/keel` 包通过(`registry/` 下访问外网的测试离线时失败属已知情况，见 `docs/agents/development.md`);`openspec validate chart-startup-probe --strict` 通过。提交信息(英文 Conventional Commits),例如 `fix(chart): add startup probe to keel container`。

## 2. 集群验证(k3s-in-docker,不进 CI)

- [ ] 2.1 准备环境(`$SCRATCH` 与 helm CLI 见 1.4):`docker run -d --name keel-probe-k3s --privileged -p 127.0.0.1:6461:6443 rancher/k3s:v1.33.5-k3s1 server --disable traefik --disable metrics-server`。等 `/etc/rancher/k3s/k3s.yaml` 出现后，执行 `docker exec keel-probe-k3s cat /etc/rancher/k3s/k3s.yaml | sed 's#127.0.0.1:6443#127.0.0.1:6461#' > $SCRATCH/kubeconfig` 和 `export KUBECONFIG=$SCRATCH/kubeconfig`。验证:`kubectl get nodes` 显示 `Ready`。
- [ ] 2.2 正常启动:`$SCRATCH/bin/helm install keel chart/keel -n keel --create-namespace --set image.tag=0.0.3`。chart 的 `appVersion` 是占位符 `0.0.1`,GHCR 上没有这个 tag;本变更不改二进制，任何已发布的 tag 都可以用。然后执行 `kubectl -n keel rollout status deploy/keel --timeout=300s`。验证:`kubectl -n keel get pod -l app=keel -o jsonpath='{.items[0].spec.containers[?(@.name=="keel")].startupProbe}'` 输出的 JSON 中 `failureThreshold` 为 30、`httpGet` 为 `/healthz` / `9300`、`periodSeconds` 为 5、`timeoutSeconds` 为 5;`restartCount` 为 0;`kubectl -n keel get events --field-selector reason=Unhealthy` 没有输出。
- [ ] 2.3 慢启动(对应 spec 场景 "Slow start is not killed by liveness"):`$SCRATCH/bin/helm upgrade keel chart/keel -n keel --set image.tag=0.0.3 --set 'extraEnv[0].name=XDG_DATA_HOME' --set 'extraEnv[0].value=/nonexistent/dir'`。这会让 Keel 停在 SQLite 重试循环里、一直不监听。等新 Pod 的 `restartCount` 变成 1。验证：新 Pod 的 `lastState.terminated` 中 `finishedAt - startedAt` 约为 150 秒(大于 60 秒);该 Pod 的 `Unhealthy` 事件是 `Startup probe failed`,没有 `Liveness probe failed`;`kubectl logs --previous` 中是 `sql store connector: can't reach DB, waiting`。对照：在实现前的 master 上用同样参数安装，约 25–30 秒就会因 `Liveness probe failed` 重启(设计阶段实测为 28 秒，见 design.md → 证据)。
- [ ] 2.4 清理:`docker rm -fv keel-probe-k3s`,`rm -rf "$SCRATCH"`。验证:`docker ps -a --filter name=keel-probe-k3s` 为空;`git status --short` 中只有本变更涉及的文件。

## Workflow follow-up

- 实现完成并通过审查后，归档本变更(`openspec-archive-change`),"Chart Startup Probe" 要求会并入 `openspec/specs/helm-chart-config/spec.md`。
- 归档时，`helm-chart-config` 的 Purpose 仍只描述 Helm 3 provider 读取的 `keel:` 块，不涵盖 `chart/keel` 模板本身;delta 无法修改 Purpose。所以归档后直接编辑 `openspec/specs/helm-chart-config/spec.md` 的 `## Purpose`,改为同时涵盖 chart 模板渲染出的 Keel 部署，例如:"Define the Keel Helm chart (`chart/keel`): what its templates render for the Keel Deployment, and the `keel:` block that the Helm 3 provider reads from release values and maps onto the same policy and tag filter as Kubernetes annotations." 如果 `chart-enable-helm3-provider` 归档时已经这样改过，就跳过。归档后运行 `openspec validate helm-chart-config --type spec` 验证通过(非 strict;该 spec 中已有的 "Legacy Helm Values Handling" 要求超过 500 字符，strict 模式下本来就会失败，不属于本变更)。
