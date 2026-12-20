# 在 Windows、macOS 和 Linux 上安装 1flowbase，或用 Docker 部署

个人电脑可以直接解压原生包。它包含 Rust 服务、管理后台和 PostgreSQL 18，无需预装数据库、Docker 或 Node.js。已有容器环境的团队可以选 Docker Compose。

| 部署方式 | 默认管理后台 | 启动方式 |
| --- | --- | --- |
| 原生便携包 | `http://127.0.0.1:7800` | Windows 双击 `1flowbase.exe`，macOS 或 Linux 运行 `./start.sh` |
| Docker Compose | `http://localhost:3100` | 在配置目录运行 `docker compose up -d` |

## 选择原生安装包

从[最新发行版](https://github.com/taichuy/1flowbase/releases/latest)下载与你的系统和处理器匹配的包。macOS 可在「关于本机」查看芯片，Linux 使用 `uname -m` 检查架构。

| 系统与处理器 | 下载文件 |
| --- | --- |
| Windows x64 | [`1flowbase-windows-x64.zip`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-windows-x64.zip) |
| macOS Apple Silicon (arm64) | [`1flowbase-macos-arm64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-macos-arm64.tar.gz) |
| macOS Intel (x64) | [`1flowbase-macos-x64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-macos-x64.tar.gz) |
| Linux x86_64 | [`1flowbase-linux-x64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-linux-x64.tar.gz) |
| Linux arm64 | [`1flowbase-linux-arm64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-linux-arm64.tar.gz) |

### 首次启动

1. 解压整个归档到本地可写目录。保留 `api/`、`web/`、`postgres/` 和隐藏的 `.env` 文件。不要只移动可执行文件。
2. 用文本编辑器打开程序旁的 `.env`。首次启动前把 `BOOTSTRAP_ROOT_PASSWORD` 改为自己的强密码，默认账号为 `root`。账号已创建后，修改引导变量不会重置密码。
3. 在 Windows 双击 `1flowbase.exe`，或在 macOS 和 Linux 安装目录以普通用户执行 `./start.sh`。保留终端窗口，浏览器会自动打开 `http://127.0.0.1:7800`。
4. 登录后可以[归档已有的 Claude Code 和 Codex 会话](https://1flowbase.taichuy.com/zh/docs/agent-logs-local/)，或[发布第一个网关模型](https://1flowbase.taichuy.com/zh/templates/ai-gateway-form-router/)。

第一次接触 1flowbase，也可以[建一张订单表](https://1flowbase.taichuy.com/zh/docs/first-order-table/)。练习数据在网页上，不需要模型或密钥。

原生包打不开时，先检查终端报错和目录写权限。默认的 `7800` 是服务端口，`35432` 是随包 PostgreSQL 的本机端口。端口冲突时先核对占用情况。若调整 `API_SERVER_ADDR`，也要更新 `API_ALLOWED_ORIGINS`。查看[原生便携版配置说明](https://github.com/taichuy/1flowbase/blob/main/docker/native/README_CN.md)。

### 停止、备份和升级

在终端按 Ctrl+C，并等待数据库正常停止。将原始 `.env`、`data/` 及自定义存储目录一起备份到安全位置。首次启动生成的数据库密码和加密密钥会写回 `.env`，丢失后可能无法访问旧数据。

在当前安装目录运行 `upgrade.cmd`（Windows）或 `./upgrade.sh`（macOS 和 Linux）。升级器保留用户配置和数据，但不自动备份或回滚。跨 PostgreSQL 大版本需单独迁移。

## 使用 Docker Compose 和阿里云镜像部署

将本页的配置保存为 `compose.yaml`，设置下文的管理员密码后运行 `docker compose up -d`，即可启动前端、后端和 PostgreSQL。三个服务的镜像均从阿里云广州仓库拉取，不需要克隆源码或在服务器上编译。

适用于全新部署，支持 Linux `amd64`、`arm64` 容器。需要 Docker 和 Docker Compose v2；Docker Desktop 也可以使用。已有部署应先备份并核对 PostgreSQL 主版本，不能把其他主版本的数据目录直接用于本配置。

## 镜像与版本

| 服务 | 默认镜像 |
| --- | --- |
| API 和初始化服务 | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/1flowbase-api-server:latest` |
| Web | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/1flowbase-web:latest` |
| PostgreSQL | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/postgres:18-alpine` |

前后端也提供各自的版本标签，例如 `v0.5.6`。数据库镜像来自 Docker 官方 PostgreSQL 18 Alpine，提供具体小版本标签，例如 `18.6-alpine`。数据库使用 `18-alpine` 跟随 18 系列更新，不使用会跨主版本的 `latest`。

本配置每次启动都会检查远端镜像。首次部署会生成独立的数据库密码与加密主密钥，并初始化管理员账号；再次启动不会重置已有配置或数据库。

## 保存单文件配置

创建一个空目录，把下面的完整配置保存为 `compose.yaml`。这个本机测试示例将管理后台端口绑定到宿主机的回环地址。[主仓原始配置](https://raw.githubusercontent.com/taichuy/1flowbase/main/docker/deployment/compose.aliyun.yaml)的端口绑定方式不同。如使用原文件，请在启动服务前改成下方的回环地址映射，并设置独立密码。

> 在 `compose.yaml` 旁创建 `.env`，将 `BOOTSTRAP_ROOT_PASSWORD` 设为自己的强密码。下方示例在[主仓配置](https://github.com/taichuy/1flowbase/blob/main/docker/deployment/compose.aliyun.yaml)基础上要求显式设置密码。请勿把配置或密钥提交到代码仓库。

```yaml
name: 1flowbase
services:
  api:
    depends_on:
      db:
        condition: service_healthy
        required: true
      init:
        condition: service_completed_successfully
    entrypoint:
    - /usr/local/bin/1flowbase-api-start
    environment:
      API_ALLOWED_ORIGINS: ${API_ALLOWED_ORIGINS:-http://localhost:3100,http://127.0.0.1:3100}
      API_APPLICATION_TEMPLATE_AUTO_UPDATE: 'true'
      API_COOKIE_NAME: flowbase_console_session
      API_COOKIE_SECURE: ${API_COOKIE_SECURE:-false}
      API_DATABASE_POOL_MAX_CONNECTIONS: '5'
      API_ENV: production
      API_LOCAL_TERMINAL_DISABLED: ${API_LOCAL_TERMINAL_DISABLED:-true}
      API_HOST_EXTENSION_DROPIN_ROOT: /app/api/plugins/host-extension/dropins
      API_OFFICIAL_EXTENSION_ARTIFACT_DOWNLOAD_TIMEOUT_SECONDS: '300'
      API_OFFICIAL_EXTENSION_CATALOG_REQUEST_TIMEOUT_SECONDS: '8'
      API_OFFICIAL_EXTENSION_SOURCE_CONNECT_TIMEOUT_SECONDS: '2'
      API_OFFICIAL_PLUGIN_GITHUB_PROXY_URL: ''
      API_OFFICIAL_PLUGIN_REGISTRY_URL: https://raw.githubusercontent.com/taichuy/1flowbase-official-plugins/main/official-registry.json
      API_OFFICIAL_PLUGIN_REPOSITORY: taichuy/1flowbase-official-plugins
      API_OFFICIAL_PLUGIN_SIGNATURE_REQUIRED: 'true'
      API_OFFICIAL_PLUGIN_TRUSTED_PUBLIC_KEYS_JSON: '[{"key_id":"1flowbase-signing-20261010-e7a2c47a","algorithm":"ed25519","public_key_pem":"-----BEGIN
        PUBLIC KEY-----\nMCowBQYDK2VwAyEAOMjRrNChRtu4aR+yVpFUwvOVxonoNizhWuQ4+DwJjrg=\n-----END
        PUBLIC KEY-----"}]'
      API_PLUGIN_ALLOW_UNVERIFIED_FILESYSTEM_DROPINS: 'false'
      API_PLUGIN_ALLOW_UPLOADED_HOST_EXTENSIONS: 'false'
      API_PLUGIN_SET: default
      API_PROVIDER_INSTALL_ROOT: /app/api/plugins
      API_SECRET_RESOLVER: env
      API_SERVER_ADDR: 0.0.0.0:7800
      API_SESSION_TTL_DAYS: '7'
      API_SYSTEM_BACKUP_PASSWORD: ''
      BOOTSTRAP_ROOT_ACCOUNT: ${BOOTSTRAP_ROOT_ACCOUNT:-root}
      BOOTSTRAP_ROOT_EMAIL: root@example.com
      BOOTSTRAP_ROOT_NAME: Root
      BOOTSTRAP_ROOT_NICKNAME: Root
      BOOTSTRAP_WORKSPACE_NAME: 1flowbase
      RUST_LOG: info
    expose:
    - '7800'
    image: ${FLOWBASE_REGISTRY:-crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com}/${FLOWBASE_API_REPOSITORY:-taichuy/1flowbase-api-server}:${FLOWBASE_API_SERVER_VERSION:-latest}
    pull_policy: always
    restart: unless-stopped
    volumes:
    - ./config:/config:ro
    - ./api/storage:/app/api/storage
    - ./api/plugins/packages:/app/api/plugins/packages
    - ./api/plugins/installed:/app/api/plugins/installed
    - ./api/plugins/host-extension/dropins:/app/api/plugins/host-extension/dropins
  db:
    command:
    - postgres
    - -c
    - max_connections=300
    environment:
      POSTGRES_DB: 1flowbase
      POSTGRES_INITDB_ARGS: --encoding=UTF8 --locale=C
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD_FILE: /config/postgres-password
    healthcheck:
      test:
      - CMD-SHELL
      - pg_isready -U $${POSTGRES_USER:-postgres} -d $${POSTGRES_DB:-1flowbase}
      timeout: 3s
      interval: 5s
      retries: 20
    image: ${FLOWBASE_REGISTRY:-crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com}/${FLOWBASE_POSTGRES_REPOSITORY:-taichuy/postgres}:${FLOWBASE_POSTGRES_VERSION:-18-alpine}
    pull_policy: always
    restart: unless-stopped
    shm_size: '536870912'
    volumes:
    - ./postgres/data/pgdata:/var/lib/postgresql
    - ./config:/config:ro
    depends_on:
      init:
        condition: service_completed_successfully
  web:
    depends_on:
      api:
        condition: service_started
        required: true
    image: ${FLOWBASE_REGISTRY:-crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com}/${FLOWBASE_WEB_REPOSITORY:-taichuy/1flowbase-web}:${FLOWBASE_WEB_VERSION:-latest}
    pull_policy: always
    ports:
    - "127.0.0.1:${WEB_PORT:-3100}:80"
    restart: unless-stopped
    volumes:
    - ./web/nginx:/config/nginx
    - ./web/external-npm:/usr/share/nginx/html/external-npm:ro
  init:
    image: ${FLOWBASE_REGISTRY:-crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com}/${FLOWBASE_API_REPOSITORY:-taichuy/1flowbase-api-server}:${FLOWBASE_API_SERVER_VERSION:-latest}
    pull_policy: always
    user: 0:0
    entrypoint:
    - /usr/local/bin/1flowbase-initialize
    volumes:
    - ./config:/config
    - ./api/storage:/app/api/storage
    - ./api/plugins/packages:/app/api/plugins/packages
    - ./api/plugins/installed:/app/api/plugins/installed
    - ./api/plugins/host-extension/dropins:/app/api/plugins/host-extension/dropins
    - ./postgres/data/pgdata:/pgdata:ro
    restart: 'no'
    environment:
      BOOTSTRAP_ROOT_ACCOUNT: ${BOOTSTRAP_ROOT_ACCOUNT:-root}
      BOOTSTRAP_ROOT_PASSWORD: ${BOOTSTRAP_ROOT_PASSWORD:?Set BOOTSTRAP_ROOT_PASSWORD in .env}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-}
      API_PROVIDER_SECRET_MASTER_KEY: ${API_PROVIDER_SECRET_MASTER_KEY:-}
```

## 启动与登录

在 `compose.yaml` 所在目录运行：

```bash
docker compose up -d
```

如果机器使用独立的 Compose v2 命令，使用 `docker-compose up -d`。

在本机打开 `http://localhost:3100`，使用 `root` 和首次启动前设置的密码登录。开放远程访问前先配置 HTTPS 和访问控制。

能进入工作台后，试着[创建订单表和录入页面](https://1flowbase.taichuy.com/zh/docs/first-order-table/)，刷新后检查记录是否保留。

检查状态和健康接口：

```bash
docker compose ps -a
curl http://localhost:3100/health
```

`init` 退出码为 `0` 是正常完成；`db` 应显示 healthy，`api` 和 `web` 应持续运行。首次启动需要下载镜像并初始化数据库。

镜像仓库为公开拉取时无需登录。如果你改用私有仓库，请先使用该仓库授权给你的账号运行 `docker login 实例域名`，不要在 Compose 或公开教程中填写 Registry 密码。

## 可选的端口与版本设置

与 `compose.yaml` 同目录的 `.env` 用于 Compose 插值，不是首次启动自动生成的 `config/.env`。

例如端口被占用，或需要固定本次验证的版本：

```dotenv
WEB_PORT=33100
FLOWBASE_API_SERVER_VERSION=v0.5.6
FLOWBASE_WEB_VERSION=v0.5.6
FLOWBASE_POSTGRES_VERSION=18.6-alpine
BOOTSTRAP_ROOT_PASSWORD=replace-with-your-own-long-password
```

删去三个版本设置即可继续使用默认的前后端 `latest` 和数据库 `18-alpine`。管理员初始化参数仅在第一次创建配置时生效，后续修改不会重置已有账号。

仓库地址也可以通过 `.env` 修改：

```dotenv
FLOWBASE_REGISTRY=crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com
FLOWBASE_API_REPOSITORY=taichuy/1flowbase-api-server
FLOWBASE_WEB_REPOSITORY=taichuy/1flowbase-web
FLOWBASE_POSTGRES_REPOSITORY=taichuy/postgres
```

修改端口后，请让 `API_ALLOWED_ORIGINS` 包含实际访问来源，例如 `http://127.0.0.1:33100`。需要远程访问时，在宿主机上配置带访问控制的 HTTPS 反向代理，设置 `API_COOKIE_SECURE=true`，并填写实际使用的 HTTPS 来源，例如 `https://flow.example.com`。

## 升级与数据保留

先查看 [Release 说明](https://github.com/taichuy/1flowbase/releases)，并备份数据库、`config` 和 `api/storage`。然后在原目录运行：

```bash
docker compose up -d
```

配置声明了 `pull_policy: always`，启动会拉取默认标签或你固定的版本。首次生成的配置、数据库和上传文件通过宿主目录持久化；`docker compose down` 后重新启动仍使用这些文件。

保留 `config/.env` 和 `config/postgres-password`，不要通过删除配置来重置管理员账号。它们包含数据库密码和加密主密钥，应与数据库一起备份，不提交到 Git。

PostgreSQL 数据位于 `postgres/data/pgdata`，挂载到容器的 `/var/lib/postgresql`。PostgreSQL 跨主版本升级需要单独迁移，不能只把镜像标签从 18 改成其他主版本。

## 镜像维护

前后端分别同步到独立仓库，使用各自版本标签和 `latest`；PostgreSQL 也单独同步到 `taichuy/postgres`。复制保留两个运行架构的镜像内容，不重新编译应用或数据库。阿里云个人版不支持部分 OCI 构建证明，国内镜像列表不包含这些证明；运行镜像摘要按架构逐一校验。

仓库镜像下载走国内地址。模型供应商、插件安装和其他外部服务仍取决于你后续配置的服务地址。
