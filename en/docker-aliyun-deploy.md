# Install 1flowbase on Windows, macOS or Linux, or Deploy with Docker

For a workstation, unpack the native distribution. It includes the Rust service, web console and PostgreSQL 18. It runs without a separate database installation, Docker or Node.js. Teams already using containers can use Docker Compose.

| Distribution | Default console | Start command |
| --- | --- | --- |
| Native package | `http://127.0.0.1:7800` | Open `1flowbase.exe` on Windows or run `./start.sh` on macOS and Linux |
| Docker Compose | `http://localhost:3100` | Run `docker compose up -d` in the configuration directory |

## Choose the native package

Select an archive from the [latest release](https://github.com/taichuy/1flowbase/releases/latest). Check About This Mac on macOS or run `uname -m` on Linux to identify the processor.

| System and processor | Download |
| --- | --- |
| Windows x64 | [`1flowbase-windows-x64.zip`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-windows-x64.zip) |
| macOS Apple Silicon (arm64) | [`1flowbase-macos-arm64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-macos-arm64.tar.gz) |
| macOS Intel (x64) | [`1flowbase-macos-x64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-macos-x64.tar.gz) |
| Linux x86_64 | [`1flowbase-linux-x64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-linux-x64.tar.gz) |
| Linux arm64 | [`1flowbase-linux-arm64.tar.gz`](https://github.com/taichuy/1flowbase/releases/latest/download/1flowbase-linux-arm64.tar.gz) |

### First launch

1. Extract the entire archive into a writable directory. Keep the executable alongside `api/`, `web/`, `postgres/` and the hidden `.env` file.
2. Edit `.env` beside the executable and set a strong, unique `BOOTSTRAP_ROOT_PASSWORD` before the first run. The initial account is `root`. Changing bootstrap variables later does not reset an existing account.
3. Double-click `1flowbase.exe` on Windows or run `./start.sh` as a regular user in the extracted directory on Linux or macOS. Leave the terminal open. The console opens at `http://127.0.0.1:7800`.
4. Sign in and [archive existing Claude Code and Codex sessions](https://1flowbase.taichuy.com/docs/agent-logs-local/) or [publish your first gateway model](https://1flowbase.taichuy.com/templates/ai-gateway-form-router/).

New to 1flowbase? [Create an order table](https://1flowbase.taichuy.com/docs/first-order-table/) using the sample data on the page. No model or key is required.

If startup fails, check the terminal output, directory permissions and port conflicts. The console uses `7800` and the bundled PostgreSQL service listens locally on `35432`. Update `API_ALLOWED_ORIGINS` if you change `API_SERVER_ADDR`. See the [native distribution reference](https://github.com/taichuy/1flowbase/blob/main/docker/native/README.md).

### Stop, back up and upgrade

Press Ctrl+C and wait for PostgreSQL to stop. Back up the original `.env`, `data/` and any external storage together. The first run writes database credentials and generated encryption keys to `.env`. Keep this file private.

Run `upgrade.cmd` on Windows or `./upgrade.sh` on macOS and Linux in the existing installation directory. The updater preserves configuration and data but has no automatic backup or rollback. A PostgreSQL major version change requires a separate migration.

## Deploy with Docker Compose and Aliyun mirrors

Save the configuration below as `compose.yaml`, set the administrator password as shown below, then run `docker compose up -d` to start Web, API and PostgreSQL. All three image repositories are hosted in Aliyun's Guangzhou region; the server does not need a source checkout or a local build.

This recipe is for a fresh installation using Linux `amd64` or `arm64` containers. Install Docker and Docker Compose v2, or use Docker Desktop. Before adapting an existing deployment, back up its data and verify its PostgreSQL major version. Data from another PostgreSQL major version cannot be reused directly.

## Images and versions

| Service | Default image |
| --- | --- |
| API and initialization | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/1flowbase-api-server:latest` |
| Web | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/1flowbase-web:latest` |
| PostgreSQL | `crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com/taichuy/postgres:18-alpine` |

API and Web also publish their own version tags, such as `v0.5.6`. PostgreSQL mirrors the official PostgreSQL 18 Alpine image and has specific minor-version tags, such as `18.6-alpine`. Its default `18-alpine` tag follows PostgreSQL 18 updates; it never uses a cross-major `latest` tag.

Startup checks remote image tags. The first launch generates a database password and encryption master key and creates an administrator account. Subsequent launches preserve existing configuration and data.

## Save the configuration

Create an empty directory and save the complete block below as `compose.yaml`. It publishes the web console on the host loopback address for a local test. The [upstream file](https://raw.githubusercontent.com/taichuy/1flowbase/main/docker/deployment/compose.aliyun.yaml) uses a different port binding. If you use that file, apply the loopback mapping below and set a private password before starting the services.

> Create a private `.env` next to `compose.yaml` and set `BOOTSTRAP_ROOT_PASSWORD` to a unique, strong password. This example takes the [upstream configuration](https://github.com/taichuy/1flowbase/blob/main/docker/deployment/compose.aliyun.yaml) and requires an explicit password. Keep secrets out of source control.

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

## Start and sign in

Run from the directory containing `compose.yaml`:

```bash
docker compose up -d
```

If your machine provides the standalone Compose v2 binary, use `docker-compose up -d`.

Open `http://localhost:3100` and sign in as `root` with the password you configured before first launch. Configure HTTPS and access controls before exposing the console remotely.

Once the workspace opens, [build an order table and form](https://1flowbase.taichuy.com/docs/first-order-table/) and refresh the page to check that the records persist.

Check service state and API health:

```bash
docker compose ps -a
curl http://localhost:3100/health
```

An `init` exit code of `0` means initialization completed successfully. The database should be healthy, and API and Web should stay running. The first launch downloads images and initializes the database.

Public repositories do not require a registry login. If you switch to a private repository, run `docker login REGISTRY_HOST` with an authorized account before deployment. Do not put registry passwords in Compose or public documentation.

## Optional ports and version pins

A `.env` next to `compose.yaml` controls Compose interpolation. It is separate from the automatically generated `config/.env`.

For example, change an occupied port and pin the validated release:

```dotenv
WEB_PORT=33100
FLOWBASE_API_SERVER_VERSION=v0.5.6
FLOWBASE_WEB_VERSION=v0.5.6
FLOWBASE_POSTGRES_VERSION=18.6-alpine
BOOTSTRAP_ROOT_PASSWORD=replace-with-your-own-long-password
```

Remove the three version settings to use the default API/Web `latest` and PostgreSQL `18-alpine` tags. Bootstrap settings apply only when configuration is first created; changing them later does not reset an existing administrator.

Repository locations are configurable too:

```dotenv
FLOWBASE_REGISTRY=crpi-hwltzgye5cs5bk40.cn-guangzhou.personal.cr.aliyuncs.com
FLOWBASE_API_REPOSITORY=taichuy/1flowbase-api-server
FLOWBASE_WEB_REPOSITORY=taichuy/1flowbase-web
FLOWBASE_POSTGRES_REPOSITORY=taichuy/postgres
```

After a port change, include the actual origin, such as `http://127.0.0.1:33100`, in `API_ALLOWED_ORIGINS`. For remote access, configure an HTTPS reverse proxy on the host with access controls. Set `API_COOKIE_SECURE=true` and configure the exact public origin, such as `https://flow.example.com`.

## Upgrade and preserve data

Read the [release notes](https://github.com/taichuy/1flowbase/releases) and back up the database, `config`, and `api/storage`. Then run from the original deployment directory:

```bash
docker compose up -d
```

The configuration declares `pull_policy: always`, so startup checks the default tags or your pinned versions. Generated configuration, database files and uploads persist in host directories. Stopping with `docker compose down` does not remove those directories.

Keep `config/.env` and `config/postgres-password`. Do not delete them to reset an administrator account. They contain database credentials and the encryption key and must be backed up with the database, without committing them to Git.

Database files live under `postgres/data/pgdata`, mounted at `/var/lib/postgresql`. A PostgreSQL major-version upgrade requires a separate migration; changing the image tag alone is insufficient.

## Mirror maintenance

API and Web use separate repositories with independent version tags and `latest`; PostgreSQL uses `taichuy/postgres`. Copying preserves the two runtime architectures without recompiling the application or database. Personal ACR rejects some OCI build attestations, so those are omitted from the domestic index; runtime image digests are checked per architecture.

Container images download from domestic registries. Model providers, plugin installation and other external services still use the endpoints you configure later.
