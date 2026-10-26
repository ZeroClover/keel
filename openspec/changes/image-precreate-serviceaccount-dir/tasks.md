## 1. Dockerfile 与文档

- [ ] 1.1 把 `Dockerfile:34-36` 改为上游 `72839124` 的形式(只改最终 stage,不动 `Dockerfile:1` 和遗留 `Dockerfile.*`):

  ```dockerfile
  RUN addgroup --gid $GROUP_ID $USERNAME \
      && adduser --home /data --ingroup $USERNAME --disabled-password --uid $USER_ID $USERNAME \
      && mkdir -p /data /run/secrets/kubernetes.io \
      && chown $USERNAME:0 /data \
      && chmod g=u /data \
      && chmod 0755 /run/secrets /run/secrets/kubernetes.io
  ```

  验证:`git diff --stat` 只列出 `Dockerfile`(以及 1.2 的文档);`docker build -t keel-sa-check .` 成功;`docker run --rm --entrypoint sh keel-sa-check -c 'stat -c "%a %U %n" /run/secrets /run/secrets/kubernetes.io; id -u'` 输出两行 `755 root …` 和 `666`;之后 `docker rmi keel-sa-check`。
- [ ] 1.2 在 `docs/agents/development.md:51` 的生产镜像描述中，在 "user `keel` (uid 666)" 之后补充 ``, `/run/secrets/kubernetes.io` pre-created with mode 0755 so the non-root user can reach the projected service account token``。验证:`grep -n 'run/secrets' docs/agents/development.md` 命中第 51 行。

## 2. 验证

- [ ] 2.1 在 PR 上确认 CI `docker` job 的 `linux/amd64` 与 `linux/arm64` 镜像构建均通过。本变更不涉及 Go 和 UI 代码，`make test` 与 UI lint 不覆盖它，不作为本变更的验证项。
- [ ] 2.2 (可选，集群级)按 design.md 的复现方法，用 `rancher/k3s` 以 `umask 077` 和 `--snapshotter=native` 启动 k3s,导入 1.1 构建的镜像，以 `kubectl run --image-pull-policy=Never --command -- sh -c 'head -c 20 /var/run/secrets/kubernetes.io/serviceaccount/token && echo OK'` 运行，确认输出 `OK`;结束后删除容器、匿名卷和导入的镜像。
- [ ] 2.3 `openspec validate image-precreate-serviceaccount-dir --strict` 通过。
