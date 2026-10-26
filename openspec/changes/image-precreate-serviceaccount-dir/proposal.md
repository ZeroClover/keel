## Why

Keel 镜像以非 root 用户运行(`Dockerfile:41` `USER $USER_ID`,uid 666),chart 默认不覆盖(`chart/keel/values.yaml:326` `podSecurityContext: {}`、`:329` `containerSecurityContext: {}`)。最终 stage 基于 `alpine:3.20.3`,镜像里没有 `/run/secrets`(`/var/run` 是指向 `/run` 的符号链接),于是挂载 SA token(`/var/run/secrets/kubernetes.io/serviceaccount`)时，缺失的父目录 `/run/secrets`、`/run/secrets/kubernetes.io` 由容器运行时按**自身进程的 umask** 创建、属主 root。运行时 umask 为 077 时这两个目录是 `0700`,uid 666 无法进入，`rest.InClusterConfig()` 读 token 失败(`provider/kubernetes/implementer.go:60`),Keel 在 `cmd/keel/main.go:181` 以 `Fatal` 退出并反复重启。

上游 `72839124` 用预建这两个目录(`0755`)修复了它。上游是在自己的 e2e 脚本里遇到的：脚本在启动 k3s 前执行 `umask 077`(`d510c534:.test/e2e-k3s.sh:116`),并使用 `snapshotter: native`(`59e8d557`)。本地用 k3s-in-docker(`rancher/k3s:v1.33.5-k3s1`)复现了这一机理(见 design.md):运行时 umask 为 022 时，不修复也能读到 token;运行时 umask 为 077 且使用 native snapshotter 时，不修复读取失败，修复后读取成功。

**是否触发取决于节点的容器运行时，而不是 chart 配置。** 在常规运行时(复现中 umask 022)上，默认 chart 和镜像不会出现这个问题;但默认 chart 不覆盖运行用户，因此在运行时 umask 收紧、且镜像自身文件权限不受影响(如 native snapshotter)的节点上，默认部署同样会触发。这种节点配置并不常见。仍然建议采纳，理由是：改动只有一条 `RUN` 里的几行，不改变任何行为;它让镜像不再依赖运行时创建挂载点父目录时使用的权限;并且与上游 Dockerfile 保持一致，减少分叉。本变更不声称修复常规运行时上的故障。

## What Changes

- 主 `Dockerfile` 最终 stage 的用户创建 `RUN`(`Dockerfile:34-36`)额外创建 `/run/secrets/kubernetes.io`,并把 `/run/secrets` 与 `/run/secrets/kubernetes.io` 设为 `0755`(属主仍为 root),与上游 `72839124` 一致。
- `docs/agents/development.md:51` 的生产镜像描述补充这一点。
- 不改 chart、不改 Go 代码、不改遗留的 `Dockerfile.*`。

## Capabilities

### New Capabilities

### Modified Capabilities
- `docker-image-workflow`:新增一条关于运行镜像内容的要求：镜像预建 root 属主、`0755` 的 SA token 挂载点父目录，使非 root 用户不受运行时为缺失父目录所设权限的影响，能够读取投射的 SA token。该 capability 是目前唯一描述 Keel 镜像的 spec(`cgo-free-builds` 只管 cgo),所以放在这里。

## Impact

- 代码：仅 `Dockerfile` 最终 stage。镜像多两个空的 root 属主目录;kubelet 挂载的 `serviceaccount` 卷照常覆盖在其上。
- 文档:`docs/agents/development.md`。`docs/agents/known-issues.md` 中没有相关条目，不需要改。
- 与兄弟 change 的关系:`upgrade-go-and-dependencies`(已定稿)改的是 `Dockerfile:1`(Go 构建 stage),本变更只改 `Dockerfile:34-36`,两处不重叠，任意顺序都能独立落地;它也改 `docs/agents/development.md:7`、`:37`,本变更只改 `:51`。与 `chart-*` 系列无依赖(本变更不动 chart 的 securityContext)。
