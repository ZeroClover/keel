## 1. 修复 POLL 开关判断

- [ ] 1.1 在 `cmd/keel/main.go` 新增 design.md D2 中的纯函数 `pollTriggerEnabled(value string) bool`(`return value != "0" && value != "false"`),并把 `setupTriggers` 中的条件 `if os.Getenv(EnvTriggerPoll) != "0" || os.Getenv(EnvTriggerPoll) != "false" {` 改为 `if pollTriggerEnabled(os.Getenv(EnvTriggerPoll)) {`。`if` 块内的 `registry.New()`、`poll.NewRepositoryWatcher`、`poll.NewPollManager` 与两个 `go ...Start(ctx)` 保持原样，不移出块外。验证:`CGO_ENABLED=0 go build ./cmd/keel/...` 通过;`grep -n 'EnvTriggerPoll) !=' cmd/keel/main.go` 无输出。
- [ ] 1.2 把 `cmd/keel/main.go` 中 `EnvTriggerPoll` 常量的行尾注释 `// set to 0 to disable poll trigger` 改为 `// set to 0 or false to disable poll trigger`。验证:`grep -n 'EnvTriggerPoll *= "POLL"' cmd/keel/main.go` 显示新注释。
- [ ] 1.3 新增 `cmd/keel/main_test.go`(package `main`),表驱动测试 `pollTriggerEnabled`:`""` → true、`"true"` → true、`"1"` → true、`"0"` → false、`"false"` → false、`"FALSE"` → true、`"False"` → true、`"no"` → true、`"off"` → true、`" false"`(前导空格)→ true。验证:`go test ./cmd/keel/...` 通过;临时把 1.1 的 `&&` 改回 `||` 时该测试失败(确认测试能捕获原缺陷，验证后改回)。
- [ ] 1.4 `gofmt -l cmd/keel` 无输出。

## 2. 文档与已知问题(与代码同一提交)

- [ ] 2.1 `docs/agents/known-issues.md` → Behavior:删除 "**`POLL` cannot disable polling.**" 整条。验证:`grep -n 'POLL' docs/agents/known-issues.md` 无输出。
- [ ] 2.2 `docs/agents/configuration.md` → Triggers and providers 表的 `POLL` 行：默认仍为 `on`;Effect 改为 "`0` or `false` (exact, case-sensitive) disables the poll trigger: no repository watcher, no poll manager, no registry requests, no poll events. Any other value, including unset, `FALSE` or `no`, keeps it on. The chart sets it from `polling.enabled`",删去指向 known-issues 的 "currently has no effect"。验证:`grep -n 'POLL' docs/agents/configuration.md` 中 `POLL` 行不再提到 known-issues。
- [ ] 2.3 `docs/agents/architecture.md` → Startup 第 8 条 `setupTriggers`:把 "the poll manager (always on, see `docs/agents/known-issues.md`)" 改为 "the poll watcher and manager unless `POLL` is `0` or `false`"。验证:`grep -n 'always on' docs/agents/architecture.md` 只剩 provider 图中的 "kubernetes (always on)"。

## 3. 集成验证

- [ ] 3.1 `make test` 通过(`registry/`、`registry/docker/` 中访问 Docker Hub / Quay 的测试离线会失败，需联网运行或在提交说明中写明)。
- [ ] 3.2 chart 渲染:`helm template keel chart/keel --set polling.enabled=false | grep -A1 'name: POLL$'` 输出 `value: "false"`;不加 `--set` 时输出 `value: "true"`。
- [ ] 3.3 集群内验证"关闭后确实不轮询"(kind,例如 `scripts/start-local-cluster.sh` 创建的 `keel-dev`;当前 kubeconfig 指向该集群)。先建临时目录 `WORK=$(mktemp -d)`,Keel 的数据目录(`XDG_DATA_HOME=$WORK`,Keel 不会自动创建子目录)与日志都放在其中:
  - 创建 Deployment `poll-dep`,镜像 `registry.k8s.io/pause:3.8`,annotations `keel.sh/policy: "semver:~3"`、`keel.sh/trigger: poll`、`keel.sh/pollSchedule: "@every 30s"`。
  - 运行 `POLL=false DEBUG=true XDG_DATA_HOME=$WORK CGO_ENABLED=0 go run ./cmd/keel --no-incluster 2>&1 | tee $WORK/poll-off.log`,等待至少 90 秒(超过两个轮询周期)。
  - 期望:`grep -c 'trigger.poll' $WORK/poll-off.log` 为 0(没有 `trigger.poll.manager: polling trigger configured`、没有 `new watch repository tags job added`、没有 `WatchRepositoryTagsJob: checking tags`,即没有向 registry 列 tag);`kubectl get deploy poll-dep -o jsonpath='{..image}'` 仍为 `registry.k8s.io/pause:3.8`。
  - 在 Keel 仍以 `POLL=false` 运行时执行 `curl -X POST http://localhost:9300/v1/webhooks/native -d '{"name":"registry.k8s.io/pause","tag":"3.9"}'`,期望 `poll-dep` 被更新为 `registry.k8s.io/pause:3.9`(其他 trigger 不受影响)。之后把 `poll-dep` 镜像改回 `3.8`。
  - 停止 Keel,用 `POLL=0`(同一 `XDG_DATA_HOME=$WORK`,日志 `$WORK/poll-zero.log`)重复启动并等待 90 秒，期望 `grep -c 'trigger.poll' $WORK/poll-zero.log` 为 0、`poll-dep` 保持 `3.8`。
- [ ] 3.4 集群内验证"默认开启":停止 Keel,不设置 `POLL` 重新运行 `DEBUG=true XDG_DATA_HOME=$WORK CGO_ENABLED=0 go run ./cmd/keel --no-incluster 2>&1 | tee $WORK/poll-on.log`。期望日志出现 `trigger.poll.manager: polling trigger configured` 与 `new watch repository tags job added`,并在两个轮询周期内 `poll-dep` 被更新为仓库中最新的 3.x tag。随后停止 Keel,删除 `poll-dep`,并 `rm -rf "$WORK"`(验证中途失败时也要执行这两步清理)。若无法访问集群，在提交说明中写明 3.3 / 3.4 未做。
