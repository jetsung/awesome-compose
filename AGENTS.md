# awesome-compose

自托管 Docker Compose 模板集合。

[Compose 规范](https://github.com/compose-spec/compose-spec) · [Docker Compose 语法](https://docs.docker.com/reference/compose-file/)

---

## 项目初始化

```bash
# 通过镜像名称创建
make init n=filetas

# 通过 Docker Hub 地址创建（p=1 使用前部分作为文件夹名）
make init n=https://hub.docker.com/r/gotify/server p=1

# 通过 GitHub Package 地址创建
make init n=https://github.com/warp-tech/warpgate/pkgs/container/warpgate

# 通过 ghcr.io 镜像创建
make init n=ghcr.io/warp-tech/warpgate:latest
```

`make init` 支持的输入格式：

| 格式 | 示例 |
|------|------|
| 镜像名 | `filetas` |
| 带标签镜像 | `filetas:python` |
| ghcr.io 镜像 | `ghcr.io/idevsig/filetas:latest` |
| GitHub Package URL | `https://github.com/.../pkgs/container/...` |
| Docker Hub URL | `https://hub.docker.com/r/...` |

## 目录结构规范

每个服务目录遵循统一模板结构：

```
<service>/
├── compose.override.yaml   # 覆盖配置（本地数据卷、端口映射、生产环境变量）
├── compose.yaml            # 基础 Compose 配置（数据挂载使用命名卷 data）
├── .env                    # 环境变量（TZ、端口等）
└── README.md               # 服务说明文档
```

### .env 模板

```env
# CUSTOM
TZ=Asia/Shanghai

# 列出该服务支持的所有环境变量，除 TZ 外全部注释，按需取消注释并填写
# <变量名>=<示例值>  # 说明
```

### compose.yaml 模板

```yaml
---
# <镜像仓库地址>
services:
  <项目名>:
    container_name: <项目名>
    env_file:
      - path: ./.env
        required: false
    image: <镜像>:<标签>
#     ports:
#       - 80:80
    restart: unless-stopped
    volumes:
      # 数据使用命名卷，开箱即用；本地挂载（数据 / 配置文件）由 compose.override.yaml 以 !override 覆写
      - data:/data

volumes:
  data:
```

### compose.override.yaml 模板

```yaml
---
services:
  <项目名>:
    env_file:
      - path: ./.prod.env
        required: false
#     ports: !reset []
    ports: !override
      - 8080:8080
    volumes: !override
      - ./data:/app/data
    # 默认不接入共享网络；需跨 compose 栈互通时按根 README「共享网络（sharenet）」教程启用：
    # networks:
    #   sharenet:
    #     ipv4_address: 172.19.0.x
#networks:
#  sharenet:
#    external: true
```

### README.md 模板

```markdown
# <项目名>

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [<项目名>][1] 一句话简介。

[1]: <官网地址>
[2]: <源码仓库>
[3]: <镜像地址>
[4]: <文档地址>
```

约定：

- 引用链接（`[1]:` `[2]:` `[3]:` `[4]:`）的 URL 列表紧跟在简介（`>` 引用块）下方，不要放在文档最后。

## Makefile 命令

| 命令 | 说明 |
|------|------|
| `make init n=<输入>` | 初始化项目（自动解析镜像信息） |
| `make init n=<输入> p=1` | 使用路径前部分作为文件夹名 |
| `make create proj="" git="" image="" huburl=""` | 手动创建项目 |
| `make help` | 显示帮助信息 |

## 约定

- 每个服务独立目录，互不依赖
- `compose.yaml` 放基础配置，`compose.override.yaml` 放可覆盖配置
- 端口使用环境变量 `${SERV_PORT:-80}` 格式，便于 `.env` 覆盖
- `compose.yaml` 中端口默认注释，`override` 中用 `!override` 或 `!reset` 控制
- `restart: unless-stopped` 作为默认重启策略
- `compose.override.yaml` 中通过 `env_file` 引入可选的 `./.prod.env`
- `.env` 列出该服务支持的所有环境变量，除 `TZ` 外全部注释，按需取消注释并填写
- `compose.override.yaml` 默认不接入共享网络（sharenet）；仅当需要跨 compose 栈互通（如反向代理直达后端容器）时，按根 README「共享网络（sharenet）」教程启用
- `compose.yaml` 中数据挂载使用命名卷 `data:<容器内数据目录>`（如 `data:/data`、`data:/app/data`），不使用 `./data/...` 本地路径挂载；需在文件顶层 `volumes:` 声明该命名卷，否则校验报 `undefined volume`
- `compose.override.yaml` 中使用 `volumes: !override` 以 `./data/...` 本地路径覆写数据目录（数据与配置文件等本地挂载均在此声明）：
  - 仅有数据（数据库等）时，整个目录直接挂载：`./data:/app/data`（容器内对应的数据目录）
  - 除数据外还有单独的配置文件等挂载时，按容器内路径拆分 `data/` 子目录：`./data/data:/app/data`、`./data/config:/etc/<项目名>:ro`

## 相关链接

- [Compose 规范](https://github.com/compose-spec/compose-spec)
- [Docker Compose 语法](https://docs.docker.com/reference/compose-file/)
- [Compose Override 说明](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
