# 部署稻芯智析服务端

本指南适用于水稻胚乳智能体的 `codex/yuxi-v08-compat` 分支，兼容目标为 Yuxi `v0.8.0.beta5`。[浏览代码](https://github.com/yanmengli123/rice-endosperm-agent/tree/codex/yuxi-v08-compat)

## 安装前准备

- Windows 使用 [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) 的 Linux 容器模式。Linux 使用 [Docker Engine 和 Compose v2](https://docs.docker.com/compose/install/)。
- 运行 `docker info` 确认 Docker 引擎已启动，运行 `docker compose version` 确认 Compose 可用。完整服务栈建议分配 16 GB 内存，首次构建需要联网下载基础镜像和依赖，并预留镜像、构建缓存和数据的磁盘空间。
- 准备所用模型供应商的 API Key，服务启动后在网页中配置。

## Windows 一键部署

1. [下载兼容分支 ZIP](https://github.com/yanmengli123/rice-endosperm-agent/archive/refs/heads/codex/yuxi-v08-compat.zip)，解压到可写的目录。
2. 启动 Docker Desktop 后，在解压目录双击 `deploy.cmd`。脚本会生成首次启动所需的密钥、构建镜像、启动容器并检查服务就绪状态。
3. 打开 [Web 管理界面](http://127.0.0.1:5180)，创建首个管理员并配置模型供应商。APISIX 网关默认监听 `127.0.0.1:9089`。

用 Git 拉取也可以。以下是 PowerShell 命令。

```powershell
git clone --branch codex/yuxi-v08-compat --single-branch https://github.com/yanmengli123/rice-endosperm-agent.git
Set-Location rice-endosperm-agent
.\deploy.cmd
```

默认数据目录是 `%LOCALAPPDATA%\Yuxi\yuxi-beta5`，其中 `config` 保存配置与密钥，`volumes` 保存数据库与上传等运行数据。指定其他磁盘时，先确认盘符存在，再从源码目录运行以下命令。

```powershell
.\deploy.cmd -DataDir 'D:\YuxiData\rice-endosperm'
```

同一主机上的第二套实例需要独立的数据目录、项目名和端口，可以通过以下命令指定。

```powershell
.\deploy.cmd -Project 'rice-dev' -WebPort 5181 -GatewayPort 9090 -DataDir 'D:\YuxiData\rice-dev'
```

## Linux 部署

按 [Linux 生产部署指南](docs/advanced/deployment.md) 克隆兼容分支、配置独立数据目录与密钥，再用 Docker Compose 构建与启动。远程访问使用站点域名和 HTTPS 反向代理。

## 验证与排障

- Windows 检查就绪状态用 `(Invoke-RestMethod http://127.0.0.1:5180/api/system/ready).status`。返回 `ready` 后，在网页发起一次对话，并按需用小文件验证知识库上传与检索。使用自定义端口时同步替换检查地址。
- 查看 Windows 默认项目的容器状态用 `docker ps -a --filter label=com.docker.compose.project=yuxi-beta5`，查看后端日志用 `docker logs --tail 100 yuxi-beta5-api-prod`。Linux 的查看命令见生产部署指南。
- 可先运行 `.\deploy.cmd -Validate` 准备数据目录与配置并检查 Compose 文件。
- Docker Hub 连接失败时，可以向部署命令传入 `-DockerHubRegistry <可访问的镜像站域名>`。此参数应用于构建阶段的 Docker Hub 基础镜像。运行镜像仍从 Compose 中声明的仓库拉取。

## 更新与备份

更新前记录当前提交。停止该实例或使用各存储服务的一致性备份工具，备份数据目录、配置与原有加密主密钥。只停止 Windows 默认项目的运行容器可以使用：

```powershell
$containers = docker ps -q --filter label=com.docker.compose.project=yuxi-beta5
if ($containers) { docker stop $containers }
```

确认停止后再复制数据目录。使用了 `-Project` 时，替换筛选条件中的项目名。Git 安装可执行 `git pull --ff-only`，ZIP 安装可解压新版本到另一目录。重新运行原部署命令，沿用数据目录、项目名和端口。数据库已经迁移时，回滚须恢复升级前匹配的代码、配置与数据备份。

GitHub 下载包提供代码和构建文件。知识库文档、用户数据、模型密钥和加密主密钥来自本机配置或已有备份。迁移旧实例时，先在独立环境验证备份可恢复。

## 本地开发

需要热重载时，使用独立的开发环境。克隆分支后用 Bash 执行 `bash scripts/init.sh`，根据提示生成开发配置，再运行 `docker compose up -d --build`。开发网页默认监听 `http://127.0.0.1:5173`。Windows 开发者可以使用能访问 Docker CLI 的 Git Bash 或 WSL。更多检查与测试命令见 [贡献指南](docs/develop-guides/contributing.md)。
