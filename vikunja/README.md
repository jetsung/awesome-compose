# Vikunja

[Office Web][1] · [Source][2] · [Docker Image][3] · [Documentation][4]

---

> [Vikunja][1] 是一款开源的待办事项（To-do）管理应用，支持任务列表、甘特图、看板、表格等多种视图，可自托管，提供 Web、桌面与移动端客户端。

[1]:https://vikunja.io/
[2]:https://code.vikunja.io/vikunja
[3]:https://hub.docker.com/r/vikunja/vikunja
[4]:https://vikunja.io/docs/

---

## 部署教程

Vikunja 默认使用 SQLite，单容器即可运行，无需额外的数据库服务。

### 1. 配置 `.env`

```bash
# CUSTOM
TZ=Asia/Shanghai
SERV_PORT=3456

# Vikunja
# 公开访问地址（含端口，用于邮件链接、OAuth 回调等）
VIKUNJA_SERVICE_PUBLICURL=http://localhost:3456
# JWT 认证密钥，必须修改，使用 `openssl rand -hex 32` 生成
VIKUNJA_SERVICE_JWT_SECRET=<VIKUNJA_SERVICE_JWT_SECRET>
# SQLite 数据库文件路径（存入挂载目录随 ./data/data 持久化）
VIKUNJA_DATABASE_PATH=/app/vikunja/files/vikunja.db
```

> 若通过 `http://<ip>:3456` 等非标准端口访问，`VIKUNJA_SERVICE_PUBLICURL` 必须带上端口，否则注册账号时会报 "unauthorized" 错误。

### 2. 启动

```bash
docker compose up -d
```

访问 `http://<host>:3456` 即可打开页面，首次使用需注册账号。

### 3. 权限说明

Vikunja 容器以用户 `1000` 运行，若上传附件或修改项目背景报 `permission denied`，需先修正数据目录属主：

```bash
mkdir -p ./data
chown -R 1000 ./data
```

> 注意：镜像基于 `scratch`，容器内**没有 shell**（`docker exec -it vikunja sh` 不可用），也不支持 `PUID`/`PGID` 环境变量；如需以其他用户运行，请使用 compose 的 `user:` 指令。

## 使用 SQLite（默认）

默认方式，单容器即可运行，无需额外的数据库服务。上方「部署教程」即基于 SQLite，完整配置如下：

`.env` 配置：

```bash
# CUSTOM
TZ=Asia/Shanghai
SERV_PORT=3456

# Vikunja
# 公开访问地址（含端口，用于邮件链接、OAuth 回调等）
VIKUNJA_SERVICE_PUBLICURL=http://localhost:3456
# JWT 认证密钥，必须修改，使用 `openssl rand -hex 32` 生成
VIKUNJA_SERVICE_JWT_SECRET=<VIKUNJA_SERVICE_JWT_SECRET>
# SQLite 数据库文件路径（存入挂载目录随 ./data/data 持久化）
VIKUNJA_DATABASE_PATH=/app/vikunja/files/vikunja.db
```

`compose.yaml` 配置：

```yaml
---
# https://hub.docker.com/r/vikunja/vikunja
services:
  vikunja:
    container_name: vikunja
    env_file:
      - path: ./.env
        required: false
    image: vikunja/vikunja:latest
    ports:
      - ${SERV_PORT:-3456}:3456
    volumes:
      - ./data/data:/app/vikunja/files
    restart: unless-stopped
```

> 注意：不可将宿主目录挂载到 `/app/vikunja` —— 可执行文件位于 `/app/vikunja/vikunja`，覆盖该目录会导致容器报 `exec: "/app/vikunja/vikunja": no such file or directory` 无法启动。
>
> 官方镜像预置了 `VIKUNJA_DATABASE_PATH=/db/vikunja.db`（数据库默认存放在 `/db`），`.env` 中的 `VIKUNJA_DATABASE_PATH=/app/vikunja/files/vikunja.db` 是对该预置值的显式覆盖，使数据库文件与上传附件统一存放在 `./data/data` 挂载目录中。若保持官方默认，也可将挂载改为 `./data/data:/db`。

SQLite 数据库文件（`vikunja.db`）与上传附件均存放在 `./data/data` 目录中，备份方式见[数据备份](#数据备份)。

## 使用 PostgreSQL

如需使用 PostgreSQL，在 `.env` 中追加数据库配置：

```bash
# Database (PostgreSQL)
VIKUNJA_DATABASE_TYPE=postgres
VIKUNJA_DATABASE_HOST=db
VIKUNJA_DATABASE_USER=vikunja
VIKUNJA_DATABASE_PASSWORD=<VIKUNJA_DATABASE_PASSWORD>
VIKUNJA_DATABASE_DATABASE=vikunja
```

并在 `compose.yaml` 中增加 `db` 服务：

```yaml
---
# https://hub.docker.com/r/vikunja/vikunja
services:
  vikunja:
    container_name: vikunja
    env_file:
      - path: ./.env
        required: false
    image: vikunja/vikunja:latest
#     ports:
#       - ${SERV_PORT:-3456}:3456
    volumes:
      - ./data/files:/app/vikunja/files
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
  db:
    image: postgres:18
    environment:
      POSTGRES_USER: ${VIKUNJA_DATABASE_USER}
      POSTGRES_PASSWORD: ${VIKUNJA_DATABASE_PASSWORD}
      POSTGRES_DB: ${VIKUNJA_DATABASE_DATABASE}
    volumes:
      - ./data/db:/var/lib/postgresql
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h localhost -U $$POSTGRES_USER"]
      interval: 2s
      start_period: 30s
```

> 首次启动时数据库容器就绪较慢，Vikunja 可能连接失败退出，`restart: unless-stopped` 会自动重启并恢复。

## 使用 MySQL / MariaDB

如需使用 MySQL，在 `.env` 中追加数据库配置：

```bash
# Database (MySQL)
VIKUNJA_DATABASE_TYPE=mysql
VIKUNJA_DATABASE_HOST=db
VIKUNJA_DATABASE_USER=vikunja
VIKUNJA_DATABASE_PASSWORD=<VIKUNJA_DATABASE_PASSWORD>
VIKUNJA_DATABASE_DATABASE=vikunja
```

并在 `compose.yaml` 中增加 `db` 服务：

```yaml
---
# https://hub.docker.com/r/vikunja/vikunja
services:
  vikunja:
    container_name: vikunja
    env_file:
      - path: ./.env
        required: false
    image: vikunja/vikunja:latest
#     ports:
#       - ${SERV_PORT:-3456}:3456
    volumes:
      - ./data/files:/app/vikunja/files
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
  db:
    image: mariadb:11
    environment:
      MYSQL_ROOT_PASSWORD: ${VIKUNJA_DATABASE_PASSWORD}
      MYSQL_USER: ${VIKUNJA_DATABASE_USER}
      MYSQL_PASSWORD: ${VIKUNJA_DATABASE_PASSWORD}
      MYSQL_DATABASE: ${VIKUNJA_DATABASE_DATABASE}
    volumes:
      - ./data/db:/var/lib/mysql
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 2s
      start_period: 30s
```

> 使用 MySQL 时若报 `Migration failed: commands out of sync`，需停止容器后删除 `./data/db` 目录再重新启动。

## OpenID Connect 登录

Vikunja 支持通过 OpenID Connect 使用外部身份源（Authentik、Keycloak 等）登录，采用标准授权码流程（Authorization Code Flow）。

### 1. 在身份源（IdP）创建客户端

1. 创建一个机密（confidential）客户端，获得 Client ID 与 Client Secret；
2. 将重定向 URL 加入白名单：`<VIKUNJA_SERVICE_PUBLICURL>/auth/openid/<provider-id>`（如 `https://vikunja.example.com/auth/openid/authentik`）；
3. 确保身份源支持 Vikunja 的默认 scope：`openid profile email`。

### 2. 配置 `.env`

以 Authentik 为例（`AUTHURL` 填 Issuer URL，即 `https://auth.example.com/application/o/vikunja/`）：

```bash
# OpenID Connect
VIKUNJA_AUTH_OPENID_ENABLED=true
# PROVIDER_ID 自定义（大写），对应 YAML 中 auth.openid.providers.<provider-id> 的键名
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHENTIK_NAME="Login using Authentik"
# authurl 填身份源的 Issuer URL，Vikunja 通过 OIDC Discovery 自动获取各端点地址
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHENTIK_AUTHURL=https://auth.example.com/application/o/vikunja/
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHENTIK_CLIENTID=<CLIENT_ID>
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHENTIK_CLIENTSECRET=<CLIENT_SECRET>
# 含空格的值需用引号包裹
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHENTIK_SCOPE="openid profile email"
```

> - 多个身份源：换一个 `PROVIDER_ID`，重复上面的 `PROVIDERS_<PROVIDER_ID>_*` 变量块即可；
> - 端点地址以 Discovery 文档（`<authurl>/.well-known/openid-configuration`）返回为准，手动配置的端点 URL 会被忽略，身份源在非标准端口或反代后需确保 Discovery 文档返回正确地址；
> - `FORCEUSERINFO=true` 可强制从 UserInfo 端点获取用户信息，不依赖 ID Token claims（默认 `false`），适用于两者数据不一致的身份源（如 Casdoor）；
> - 登录页可通过 `?redirectToProvider=<provider-id>` 直接跳转指定身份源，仅一个身份源时可省略参数值。

### 3. 重启生效

```bash
docker compose up -d
```

### 补充配置

禁用本地密码登录，强制所有用户通过 OIDC 登录：

```bash
VIKUNJA_AUTH_LOCAL_ENABLED=false
```

自动分配团队：在 ID Token 中包含 `vikunja_groups` claim（0.24.0+），或在 scope 中加入 `groups` 使用标准 groups claim（2.8.0+），由身份源下发团队信息，详见[官方 OpenID 文档](https://vikunja.io/docs/openid/)。

### 完整示例：对接 Authelia

以 Authelia 为身份源的完整流程如下：

**第 1 步：在 Authelia 中创建客户端**（`configuration.yml`）：

```yaml
identity_providers:
  oidc:
    clients:
      - client_id: '<CLIENT_ID>'
        client_name: 'Vikunja'
        # 填 pbkdf2 哈希值（Digest），不是明文
        client_secret: '<DIGEST>'
        redirect_uris:
          - 'https://vikunja.example.com/auth/openid/authelia'
        # Vikunja 使用 HTTP Basic 方式提交凭证，必须与之一致
        token_endpoint_auth_method: client_secret_basic
```

生成密钥（Random Password 为**明文 secret**，填入 Vikunja；Digest 为哈希，填入 Authelia）：

```bash
# 生成 client_id
docker run --rm authelia/authelia:latest authelia crypto rand --length 72 --charset rfc3986
# 生成 client_secret 明文 + pbkdf2 哈希
docker run --rm authelia/authelia:latest authelia crypto hash generate pbkdf2 --variant sha512 --random --random.length 72 --random.charset rfc3986
```

**第 2 步：在 Vikunja 的 `.env` 中配置**（`PROVIDER_ID` 自定义，此处为 `AUTHELIA`；`AUTHURL` 填 Issuer 根地址）：

```bash
VIKUNJA_AUTH_OPENID_ENABLED=true
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHELIA_NAME="Authelia"
# 填 Issuer URL（根地址），不要填完整的 discovery 地址
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHELIA_AUTHURL='https://auth.example.com'
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHELIA_CLIENTID='<CLIENT_ID>'
# 填明文 secret（Random Password），不是 pbkdf2 哈希
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHELIA_CLIENTSECRET='<CLIENT_SECRET>'
VIKUNJA_AUTH_OPENID_PROVIDERS_AUTHELIA_SCOPE="openid profile email"
```

**第 3 步：重启并验证**：

```bash
docker compose up -d --force-recreate   # 修改 .env 后需重建容器，docker restart 不会重新读取 env_file
docker logs vikunja 2>&1 | grep -i openid   # 无 "not available" 报错即初始化成功
```

**第 4 步：登录与账号关联**：

- 登录页会出现身份源按钮，首次 OIDC 登录会**创建一个全新的账号**，而不是进入已有本地账号；
- 已有本地账号的用户（2.8.0+）：先用本地密码登录，在 **设置 > Linked accounts** 中关联 OIDC 账号，之后 OIDC 登录即进入原账号；
- 误创建的 OIDC 账号可按[删除账号](#删除账号)用 CLI 删除。

### 常见报错排查

**登录页不显示身份源按钮 / 日志报 `provider not available: 404 Not Found`**

`AUTHURL` 填成了完整的 discovery 地址。Vikunja 会自动拼接 `/.well-known/openid-configuration`，`AUTHURL` 只需填 Issuer 根地址（如 `https://auth.example.com`）。注意修改 `.env` 后必须 `docker compose up -d --force-recreate` 重建容器，`docker restart` 不会重新加载 `env_file`。

**登录授权后报 `Could not authenticate against third party`，日志报 `invalid_client`**

两种可能，结合 Authelia 日志（`docker logs authelia`）确认：

1. `CLIENTSECRET` 填了 pbkdf2 哈希串 —— Vikunja 侧必须填**明文** secret，哈希（Digest）只存在于身份源配置中；
2. 认证方式不匹配 —— Authelia 日志会提示 `configured to only support 'token_endpoint_auth_method' method 'client_secret_post'`。Vikunja 使用 `client_secret_basic`（HTTP Basic）提交凭证，身份源客户端需注册为 `client_secret_basic`。


已有本地账户的用户（2.8.0+）可在 设置 > Linked accounts 中自行关联 OIDC 账户，关联后即可通过 OIDC 登录原有账户；`emailfallback` / `usernamefallback` 已弃用，不建议开启。

## 数据备份

> Vikunja 中删除项目是**永久且不可恢复的**，没有回收站，请确保有可靠的备份策略。

需备份两部分：数据库与附件文件。

**SQLite**：直接复制数据库文件（`./data/vikunja.db`）即可。

**PostgreSQL**：

```bash
# 备份
docker compose exec db pg_dump -U vikunja vikunja > vikunja-backup.sql
# 恢复
docker compose exec -T db psql -U vikunja vikunja < vikunja-backup.sql
```

**MySQL / MariaDB**：

```bash
# 备份
docker compose exec db sh -c 'exec mariadb-dump -uvikunja -p"$MYSQL_PASSWORD" vikunja' > vikunja-backup.sql
# 恢复
docker compose exec -T db sh -c 'exec mariadb -uvikunja -p"$MYSQL_PASSWORD" vikunja' < vikunja-backup.sql
```

**附件文件**：直接复制 `./data/files/` 目录（`files.basepath` 相对于 `service.rootpath`，即容器内 `/app/vikunja/files`）。

也可配合项目根目录的 `backup.sh` 模板，将 `./data` 打包为 `.tar.xz` 归档。

## 命令行管理（CLI）

镜像基于 `scratch`，容器内没有 shell，但可以直接调用二进制 `/app/vikunja/vikunja` 使用 CLI：

```bash
docker exec vikunja /app/vikunja/vikunja <command>
```

### 用户管理

```bash
# 列出所有用户（可查看 ID、ISSUER、SUBJECT，用于区分本地账号与 OIDC 账号）
docker exec vikunja /app/vikunja/vikunja user list

# 创建用户
docker exec vikunja /app/vikunja/vikunja user create --username <用户名> --email <邮箱> --password <密码>

# 重置密码
docker exec vikunja /app/vikunja/vikunja user reset-password -u <用户名> -p <新密码>

# 设为/取消管理员
docker exec vikunja /app/vikunja/vikunja user set-admin --user <用户名> --enable
```

### 删除账号

网页上删除账号需要**邮件确认**；若实例未配置邮件（Mailer disabled），确认邮件发不出去，删除流程会卡住。此时可直接用 CLI 立即删除：

```bash
# 先用 user list 查到要删除的用户 ID
docker exec vikunja /app/vikunja/vikunja user delete <用户ID> --now --confirm
```

> - `--now` 表示立即删除；不加则只发送确认邮件（邮件功能未配置时等于没有效果）；
> - 删除 OIDC 误创建的新账号前，先把该账号名下的项目内容移走，删除后数据不可恢复；
> - 删除后若重新用 OIDC 登录，会再次创建一个全新的 OIDC 账号。

## 反向代理（NGINX）

假设 Vikunja 运行在本机 `3456` 端口，`server_name` 按实际域名调整：

```conf
# WebSocket 升级所需，映射 $connection_upgrade
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen       80;
    server_name  vikunja.example.com;

    location / {
        proxy_pass http://127.0.0.1:3456;
        # 与 Vikunja 最大上传大小保持一致，调大上传限制时需同步修改
        client_max_body_size 20M;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket 支持（/api/v2/ws），缺少会导致实时更新连接失败
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 3600s;
    }
}
```

反向代理后 Vikunja 默认记录到的是代理的地址，若需要让日志与限流识别真实客户端 IP，在 `.env` 中追加：

```bash
# 从 X-Forwarded-For 头提取客户端 IP
VIKUNJA_SERVICE_IPEXTRACTIONMETHOD=xff
# 仅信任代理来源地址，范围越小越安全，不要写成 10.0.0.0/8 这类宽网段
VIKUNJA_SERVICE_TRUSTEDPROXIES=127.0.0.1/32
```

## 相关链接

- [官方 Docker 部署教程](https://vikunja.io/docs/docker-start-to-finish)
- [配置选项](https://vikunja.io/docs/config-options)
- [反向代理示例](https://vikunja.io/docs/reverse-proxy)
- [OpenID Connect 文档](https://vikunja.io/docs/openid)
