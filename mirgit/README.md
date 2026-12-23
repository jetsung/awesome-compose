# mirgit

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [mirgit][1] 是一个多平台 Git 仓库纯 API 管理器（Rust axum + Astro），在同一个界面中管理 Gitea / Forgejo / GitLab / GitHub / AtomGit / CNB / 云效 Codeup 等平台的仓库：列表缓存、描述 / 主页 / 可见性编辑与镜像目标配置，绝不执行本地 git 命令，所有操作仅走远程平台 REST API。

[1]:https://github.com/jetsung/mirgit
[2]:https://github.com/jetsung/mirgit
[3]:https://ghcr.io/jetsung/mirgit
[4]:https://mirgit.gcli.cn

**功能概述**：
 - 多平台接入：Gitea / Forgejo / GitLab / GitHub / AtomGit / CNB / 云效 Codeup，官方站点或自建实例均可
 - 仓库列表：自动分页拉取令牌可访问的仓库（仅管理员权限），缓存至数据库，进程内热缓存重启秒开
 - 元数据编辑：仓库描述、主页与可见性（Private / Public）
 - 镜像目标管理：为仓库配置镜像目标平台，目标仓库不存在时自动建仓
 - 浏览器直达：平台站点与仓库页面一键新标签页打开
 - PWA 安装；REST API + SSE 事件推送；argon2 口令哈希 + 会话认证

## 首次使用

```bash
mkdir -p data && chown -R 65532:65532 ./data   # 容器以 uid 65532 运行
docker compose up -d
```

打开 `http://localhost:18686`，首次访问进入「设置管理员口令」页，之后在左侧平台栏添加各 Git 平台（名称、类型、站点地址、API 基址、用户名与访问令牌）。

## 配置

容器内使用默认端口 `18686` 与数据目录 `/app/data`（默认 SQLite 数据库），其余配置通过 `MIRGIT_*` 环境变量注入（优先级最高）：

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MIRGIT_LISTEN` | `0.0.0.0:18686` | 监听地址 |
| `MIRGIT_DATA_DIR` | `./data` | 数据目录 |
| `MIRGIT_DATABASE_URL` | （空） | 数据库连接串，留空使用 SQLite；`postgres://` / `mysql://` 前缀自动选择后端，启动时自动建表 |
| `MIRGIT_CACHE_URL` | （空） | 可选 Redis / Valkey 缓存同步（兼容别名 `REDIS_URL`），支持 `redis://` / `rediss://` / `valkey://` / `valkeys://`；未配置时仅用数据库 `repo_cache` 表 |
| `MIRGIT_ADMIN_PASSWORD` | （空） | 预置管理员口令（仅首次设置生效） |

配置文件 `config.toml`（路径经 `MIRGIT_CONFIG` 指定，默认当前目录）亦可写入 `listen` / `data_dir` / `database_url` / `cache_url` / `admin_password`，环境变量优先。

### 切换数据库（可选）

默认 SQLite 无需任何额外组件；切换 PostgreSQL / MySQL 时自建对应服务并设置 `MIRGIT_DATABASE_URL`（凭据示例）：

```yaml
services:
  mirgit:
    # environment 或 .prod.env 中设置：
    # MIRGIT_DATABASE_URL='postgres://mirgit:mirgit@postgres:5432/mirgit'
    depends_on:
      - postgres
  postgres:
    image: postgres:18
    volumes:
      - ./data/postgres:/var/lib/postgresql
```

### 可选 Redis / Valkey 缓存同步

仓库列表缓存以数据库 `repo_cache` 表为主数据（进程内另有全量内存快照），未配置 `MIRGIT_CACHE_URL` 时无需任何额外组件。启用后刷新仓库列表会先入库、再同步 Redis / Valkey（Hash 键 `mirgit:repo_cache`），启动时从数据库回填：

```yaml
services:
  valkey:
    image: valkey/valkey:latest
```

```ini
# .prod.env
MIRGIT_CACHE_URL='valkey://valkey:6379/0'
```

## 忘记管理员口令

先停止服务，再执行 `mirgit reset-password`（容器内：`docker exec -it mirgit mirgit reset-password`）交互输入新口令，完成后重启即可登录。
