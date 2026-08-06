# Docker 部署

> 只想把机器人跑起来、大部分配置在网页里完成？直接看 [Docker 部署 · 人话版](./Docker人话版)。本文保留完整细节（安全加固、多实例、自动部署与回滚）供维护者参考。


Docker 构建和 Compose 配置集中在仓库的 `docker/` 目录：

- `docker/Dockerfile`
- `docker/compose.yaml`
- `docker/compose.console.yaml`
- `docker/compose.onebot.yaml`
- `docker/compose.wechat.yaml`
- `docker/compose.env.example`

`.dockerignore` 保留在仓库根目录，因为 Docker 构建上下文是仓库根目录；即使 Dockerfile 位于 `docker/`，也必须使用根目录的忽略规则。

Docker/Compose 文件已从仓库根目录迁移到 `docker/`；从源码仓库执行 Compose 命令时需要显式使用
`-f docker/compose.yaml`。远程部署 bundle 仍保留根级 `compose.yaml`，现有远程部署脚本兼容性不变。

从仓库根目录准备并校验 Compose 配置：

```bash
cp docker/compose.env.example compose.env
docker compose --project-directory . --env-file compose.env -f docker/compose.yaml config --quiet
```

按需加载入口覆盖：

```bash
docker compose --project-directory . --env-file compose.env \
  -f docker/compose.yaml -f docker/compose.console.yaml up -d
```

容器长期 `unhealthy` 时，从仓库根目录查看日志：

```bash
docker compose --project-directory . --env-file compose.env -f docker/compose.yaml logs bot
```

完整部署、安全要求、备份和回滚说明见[仓库 Docker 部署文档](https://github.com/kuliantnt/qq-maid-bot/blob/master/docs/deployment/docker.md)。
