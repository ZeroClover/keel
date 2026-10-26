## Context

动机见 proposal.md。这里记录机理、复现证据和取舍。

- 最终 stage:`Dockerfile:27` `FROM alpine:3.20.3`,`Dockerfile:34-36` 创建用户 `keel`(uid/gid 666)和 `/data`,`Dockerfile:41` `USER $USER_ID`。镜像中 `/var/run -> /run`,没有 `/run/secrets`。
- client-go `rest.InClusterConfig()` 读 `/var/run/secrets/kubernetes.io/serviceaccount/token`(`k8s.io/client-go@v0.31.3/rest/config.go`,`os.ReadFile(tokenFile)`),读失败直接返回错误;Keel 在 `provider/kubernetes/implementer.go:60` 把错误交回 `cmd/keel/main.go:181`,后者 `Fatal`。
- 挂载点 `serviceaccount` 本身是 kubelet 提供的 tmpfs(复现中为 `drwxrwxrwt`),问题只在于它上面两层父目录：容器运行时在 rootfs 里创建缺失的挂载点父目录时，权限受运行时进程 umask 影响。

### 复现(k3s-in-docker,`rancher/k3s:v1.33.5-k3s1`,colima aarch64)

两个测试镜像:A = 与 fork 最终 stage 相同的 `alpine:3.20.3` + `adduser` uid 666 + `USER 666`;B = A 加上上游 `72839124` 的 `mkdir -p /run/secrets/kubernetes.io && chmod 0755 /run/secrets /run/secrets/kubernetes.io`。容器命令为 `ls -ld` 这几层目录后 `head -c 20 /var/run/secrets/kubernetes.io/serviceaccount/token`。k3s 用 `docker run --privileged --entrypoint /bin/sh rancher/k3s:v1.33.5-k3s1 -c "umask <m>; exec /bin/k3s server [--snapshotter=native] --disable=traefik --disable=servicelb --disable=metrics-server --disable=local-storage"` 启动，镜像经 `ctr -n k8s.io images import` 导入，`kubectl run --image-pull-policy=Never` 运行。

| containerd umask | snapshotter | 镜像 A | 镜像 B |
|---|---|---|---|
| 0022 | overlayfs(默认) | `/run/secrets` 0755,读取成功 | 读取成功 |
| 0077 | native | `/run/secrets` 为 `drwx------ root root`,`Permission denied` | 0755,读取成功 |
| 0077 | overlayfs(默认) | busybox 自身就 `Permission denied`(`id`、`ls` 都无法执行) | 同左 |

结论：机理成立，修复有效;但它只在"运行时 umask 收紧 + 镜像文件权限不受该 umask 影响的 snapshotter"这一组合下有意义。默认 umask 022 不复现;umask 077 加默认 overlayfs 时整个集群对非 root 镜像都不可用，跟本变更无关。上游正是 umask 077 + `snapshotter: native` 的组合(`d510c534:.test/e2e-k3s.sh:116`、`59e8d557`)。

## Goals / Non-Goals

**Goals:** 镜像的非 root 用户能读取 SA token,不依赖运行时创建挂载点父目录时使用的权限。

**Non-Goals:** 不改 chart 的 securityContext 默认值;不改遗留 `Dockerfile.*`(AGENTS.md 遗留文件规则，上游 `72839124` 也没改它们);不在 CI 里加集群级验证。

## Decisions

- **照搬上游 `72839124` 的改法。** 在已有的 `RUN` 中 `mkdir -p /data /run/secrets/kubernetes.io`,并 `chmod 0755 /run/secrets /run/secrets/kubernetes.io`。目录保持 root 属主。显式 `chmod` 而不是依赖构建时的 umask,保证 `0755` 与构建环境无关。
- **不预建 `serviceaccount` 目录。** 它是挂载点，挂载后的权限由 kubelet 的 tmpfs 决定(复现中 `drwxrwxrwt`),预建没有作用。
- **不用 chart 侧方案代替。** `fsGroup`、`runAsUser` 等 securityContext 无法改变 root 属主、`0700` 的父目录;关闭 `automountServiceAccountToken` 改为自定义挂载路径则需要改 Go 代码和 chart,远超问题规模。
- **spec 放在 `docker-image-workflow`。** 它是唯一描述 Keel 镜像的 capability;`cgo-free-builds` 只约束 cgo。

## Risks / Trade-offs

- [镜像多出两个空目录] → 无运行影响;挂载照常覆盖，`readOnlyRootFilesystem` 下也不需要写这两个目录。
- [常规运行时上默认部署观察不到收益(收益只在运行时 umask 收紧、镜像自身文件权限不受影响的节点上出现)] → proposal 已如实说明;验证靠镜像内目录权限检查，以及可选的 umask 077 + native snapshotter 复现。
