# Arcane

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [Arcane][1] 是一个美观直观的界面，用于管理你的 Docker 容器、镜像、网络和卷。 不需要终端。

[1]:https://getarcane.app/
[2]:https://github.com/getarcaneapp/arcane
[3]:https://github.com/getarcaneapp/arcane/pkgs/container/arcane
[4]:https://getarcane.app/docs/get-started/installation

---

> [!NOTE]
> 本文档已更新到 **v3**。从 v2 升级请先阅读官方迁移指南：[Migrate to 3.0](https://getarcane.app/docs/get-started/migrate-v3)。
> v3 主要变化：镜像由 `ghcr.io/getarcaneapp/arcane` 改为 `ghcr.io/getarcaneapp/manager`（agent 为 `agent`）；所有 Arcane 环境变量需加 `ARCANE_` 前缀（如 `PROJECTS_DIRECTORY` → `ARCANE_PROJECTS_DIRECTORY`），未加前缀的旧变量会阻止启动。

## [环境变量设置](https://getarcane.app/docs/reference/environment-variables)
### 项目目录
```yaml
services:
  arcane:
    volumes:
      - /opt/docker:/opt/docker
```
环境变量设置为（v3 起需加 `ARCANE_` 前缀）
```bash
ARCANE_PROJECTS_DIRECTORY=/opt/docker
```

### 运行用户与项目目录权限（PUID/PGID）

manager 镜像以 root 启动，但**初始化后 arcane 会自动降权到 `PUID`/`PGID` 指定的用户；不设置时降权到内置非 root 用户 `65532:65532`**。因此项目目录（`ARCANE_PROJECTS_DIRECTORY`）必须对运行用户可写，否则创建/更新项目会报：

```
projects directory /srv/dockers is not writable by the runtime user (uid 65532, gid 65532);
fix its ownership or set PUID/PGID to a user that can write to it
```

两种修法（二选一，运行用户与目录属主必须匹配）：

```bash
# 方式一：以普通用户运行，并把项目目录属主改为该用户
PUID=1000
PGID=1000
sudo chown -R 1000:1000 /opt/docker

# 方式二：保持 root 运行（宿主文件均为 root 属主、无普通用户时最省事）
PUID=0
PGID=0
```

> [!TIP]
> 容器已挂载 `/var/run/docker.sock`，等同 root 权限，`PUID=0` 不会额外扩大安全边界。避免用 `chmod 777` 作为长期方案。

### 数据库
```bash
# SQLite（默认，无需设置）
ARCANE_DATABASE_URL=file:data/arcane.db?_pragma=journal_mode(WAL)&_pragma=busy_timeout(10000)&_txlock=immediate

# PostgreSQL
ARCANE_DATABASE_URL=postgres://arcane:changeme@postgres:5432/arcane
```

## 使用教程
### 1. 生成密钥
```bash
docker run --rm ghcr.io/getarcaneapp/manager:latest /app/arcane generate secret
```
也可以用 OpenSSL 生成（至少 32 个字符）：
```bash
openssl rand -hex 32
```

### 2. 启动服务
```bash
docker compose up -d
```

### 3. 登录密码
v3 不再从日志输出密码。首次启动时自动生成管理员密码并写入容器内 `/app/data/initial-admin-password`，用户名为 `arcane`。复制出初始密码：
```bash
docker compose cp arcane:/app/data/initial-admin-password .
cat initial-admin-password
```
登录后按提示设置新密码。

## 常见问题
### 创建/更新项目报 "projects directory is not writable by the runtime user"
容器内运行用户（默认 `65532`）与项目目录属主不匹配所致，见上方「运行用户与项目目录权限（PUID/PGID）」一节：设置 `PUID`/`PGID` 或 `chown` 项目目录，使两者一致。

### [Nginx + Websocket 配置](https://getarcane.app/docs/networking/reverse-proxy)
反向代理时需在环境变量中把 `ARCANE_APP_URL` 设为对外访问地址，并设置 `ARCANE_TRUSTED_PROXIES` 为代理所在网段（如 `172.18.0.0/16`），否则登录限流会按代理 IP 计数。
```conf
server {
    ...
    add_header X-Frame-Options "*";
    location / {
        add_header X-Robots-Tag "noindex, nofollow";
        proxy_pass http://127.0.0.1:3552;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Rootless 模式的 Docker Socket 设置
```yaml
services:
  arcane:
    ...
    volumes:
      - /run/user/1000/docker.sock:/var/run/docker.sock
```

### 健康检查（可选）
v3 内置 `arcane health` 命令，推荐替代 curl：
```yaml
services:
  arcane:
    healthcheck:
      test: ["CMD", "./arcane", "health", "--timeout", "2s"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 15s
```
