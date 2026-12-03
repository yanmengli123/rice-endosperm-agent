# 生产部署指南

本文档介绍如何在 Linux 上部署水稻胚乳智能体的 `codex/yuxi-v08-compat` 分支。Windows 请参阅 [GitHub 安装部署指南](https://github.com/yanmengli123/rice-endosperm-agent/blob/codex/yuxi-v08-compat/QUICK-DEPLOY.md)。

## 前置要求

- [Docker Engine](https://docs.docker.com/engine/install/)（v24.0+）
- [Docker Compose 插件](https://docs.docker.com/compose/install/linux/)（v2.20+）
- Git、OpenSSL 和可用的模型供应商 API Key
- NVIDIA Container Toolkit（如需使用 GPU 服务）

::: warning 注意事项
1. 生产环境和开发环境建议使用不同的机器，避免端口和资源冲突
2. 虽然名为「生产环境」，但这只是基本配置，真正上线需要根据实际情况调整
3. 前端有调试面板（长按侧边栏触发），生产环境建议关闭
:::

## 部署步骤

### 1. 获取源码并准备配置

在兼容分支的源码根目录准备独立的生产配置和数据目录。已经有配置时保留原文件。

```bash
git clone --branch codex/yuxi-v08-compat --single-branch https://github.com/yanmengli123/rice-endosperm-agent.git
cd rice-endosperm-agent
if [ ! -e .env.prod ]; then
  (umask 077; cp .env.template .env.prod)
fi
chmod 600 .env.prod
mkdir -p "$HOME/.local/share/rice-endosperm/volumes"
```

编辑 `.env.prod`。为下列凭据分别运行一次 `openssl rand -hex 32`，将输出填入对应变量。MinIO 的访问标识 `MINIO_ACCESS_KEY` 可用 `openssl rand -hex 8` 生成。

```sh
POSTGRES_PASSWORD=
NEO4J_PASSWORD=
MINIO_ACCESS_KEY=
MINIO_SECRET_KEY=
JWT_SECRET_KEY=
YUXI_SECRET_MASTER_KEY=
SANDBOX_PROVISIONER_TOKEN=
```

设置以下部署参数。模板已含有部分变量，请修改原有值。每套部署使用稳定且唯一的 `YUXI_INSTANCE_ID`，并为数据和配置保留备份。模型密钥可以在启动后通过网页配置。

```dotenv
YUXI_INSTANCE_ID=rice-endosperm
YUXI_CONTAINER_PREFIX=rice-endosperm-
YUXI_DATA_DIR=${HOME}/.local/share/rice-endosperm/volumes
YUXI_WEB_BIND=127.0.0.1
YUXI_WEB_PORT=5180
YUXI_PUBLIC_WEB_URL=http://127.0.0.1:5180
APISIX_HTTP_BIND=127.0.0.1
APISIX_HTTP_PORT=9089
YUXI_MILVUS_IMAGE=milvusdb/milvus:v2.5.17
SANDBOX_DOCKER_NETWORK_PREFIX=rice-endosperm-net
SANDBOX_DOCKER_SANDBOX_PREFIX=rice-endosperm-sandbox
```

首次在远程服务器配置时，可从本机执行 `ssh -L 5180:127.0.0.1:5180 user@server`，再通过本机浏览器完成安装。对外服务使用 HTTPS 反向代理，将站点请求转发至 `127.0.0.1:5180`，并将 `YUXI_PUBLIC_WEB_URL` 设为实际 HTTPS 地址。代理应保留转发头，并关闭流式响应的代理缓冲。数据库和对象存储继续留在容器网络内。

### 2. 启动服务

在源码根目录运行。首次构建需要下载基础镜像和依赖。

```bash
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml config --quiet
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml build api web sandbox-provisioner
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml up -d --no-build --wait --wait-timeout 600
```

上述命令启动默认服务栈。使用 GPU 解析服务时，先按 Compose 文件的要求准备 GPU、运行环境和对应的解析服务镜像，再按需启用 `all` profile。

### 3. 验证部署

- 打开 [Web 管理界面](http://127.0.0.1:5180)，创建首个管理员并配置模型供应商。
- 运行 `curl -fsS http://127.0.0.1:5180/api/system/ready`。返回的 JSON 中 `status` 应为 `ready`。
- 发起一次智能体对话，并用测试文件验证知识库上传与检索。

公开头像和 Agent 图片通过前端同源路径 `/minio/public/...` 读取，由 Nginx 只读代理到 MinIO 的 `public` bucket。无需也不应向公网开放 MinIO 的 `9000` 对象 API 或 `9001` 管理控制台；知识库等私有 bucket 不经过这个代理。需要使用独立静态资源域名时，可在 `.env.prod` 中设置 `MINIO_PUBLIC_URL=https://assets.example.com`，并在该域名侧保持同等的只读 bucket 限制。

历史 PDF 解析 Markdown 中已经写入的 `http://localhost:9000/public/...` 或其他 `<host>:9000/public/...` 图片地址，会在前端渲染时自动转换为同源路径，不需要重新解析 PDF。

## 跨域（CORS）配置

`docker-compose.prod.yml` 默认把 `YUXI_ENV` 设为 `production`，后端在该环境下会按 `YUXI_CORS_ORIGINS` 显式声明允许的来源。**未配置时返回空列表，浏览器跨域请求会被拒绝**。生产部署前请根据前端与 API 的相对位置选择策略：

| 部署形态 | 推荐配置 |
|----------|----------|
| 前端与 API 同源（Nginx 同端口反代） | 不需要设置，留空即可 |
| 前端与 API 跨域部署 | `YUXI_CORS_ORIGINS=https://your-frontend.example.com` |
| 多个前端域名 | 逗号分隔，如 `https://a.example.com,https://b.example.com` |
| 完全放开（不推荐） | `YUXI_CORS_ORIGINS=*`，会自动关闭 credentials，登录态/JWT 无法跨域携带 |

开发环境（`YUXI_ENV=development` 且未设置该变量）默认允许 `http://localhost:5173` 与 `http://127.0.0.1:5173`，方便本地前后端独立启动调试。从 0.7.0 升级到 0.7.1 时，如果此前是跨域部署但未显式声明来源，必须补上 `YUXI_CORS_ORIGINS`，否则前端跨域请求会被拒绝。

## 维护与更新

### 从使用默认凭据的版本升级

如果部署曾使用仓库历史默认的 PostgreSQL、Neo4j 或 MinIO 凭据，升级 Compose 文件本身不会保证已有数据卷中的服务凭据已经改变。升级前应分别通过对应服务的管理命令真实修改凭据，再把新值写入 `.env.prod`；完成后重建相关服务，并使用旧凭据验证登录已被拒绝。

PostgreSQL 可以在数据库容器内使用交互式命令修改，避免新密码出现在 shell 历史和进程参数中：

```bash
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml exec postgres psql -U postgres -d yuxi -c '\password postgres'
```

Neo4j 应使用 `cypher-shell` 的当前用户密码修改流程；MinIO 应使用 `mc admin` 或部署所采用的密钥管理流程。不要把真实密码写入文档、测试脚本或命令历史。完成凭据轮换并配置 `SANDBOX_PROVISIONER_TOKEN` 后，再执行下面的重建命令。

### 更新代码

记录当前提交。停写后备份 `.env.prod` 和 `YUXI_DATA_DIR`，或按各存储服务的备份流程取得一致的备份。其中的 `YUXI_SECRET_MASTER_KEY` 用于解密已有模型等凭据，更新时保留原值。数据库已迁移后，应同时恢复升级前的数据和对应代码才能回滚。

```bash
git pull --ff-only
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml build api web sandbox-provisioner
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml up -d --no-build --wait --wait-timeout 600
```

更新后再次执行就绪检查，验证对话与知识库。

生产 Compose 不再向宿主机发布 PostgreSQL 和文档解析服务端口。确需从宿主机维护时，优先使用 `docker compose exec`；不要为了临时调试把这些端口重新暴露到公网。

### 查看日志

```bash
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml ps
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml logs --tail 100 api web
```

需要停机备份时，只停止本实例并保留数据：

```bash
docker compose --env-file .env.prod -p rice-endosperm -f docker-compose.prod.yml stop
```
