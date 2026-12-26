# awesome-compose

我的 `Docker Compose` 自托管服务

[**Compose 规范**](https://github.com/compose-spec/compose-spec) ● [**Docker Compose 语法**](https://docs.docker.com/reference/compose-file/)

## 创建项目
```bash
# 创建项目，-p 则使用前面的部分，即 gotify 作为文件夹
make init n=https://hub.docker.com/r/gotify/server p=1
```

## 规范

- 每个服务都可以有一个 `.env` 文件
- 每个服务都有一个单独的 `compose.yaml` 文件和 `compose.override.yaml` 文件
- 每个服务都有一个单独的 `README.md` 文件
- `compose.yaml` 的数据挂载使用命名卷 `data:<容器内数据目录>`（如 `data:/data`、`data:/app/data`），不使用 `./data/...` 本地路径；需在顶层 `volumes:` 声明，否则报 `undefined volume`；
- 本地目录挂载统一放在 `compose.override.yaml`，使用 `volumes: !override` 指向服务目录下的 `./data/...`

### 模板
- **README.md**
```markdown
# 服务名

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [服务名][1]

[1]:
[2]:
[3]:
[4]:
```

- **`compose.override.yaml`**
```yaml
---
services:
  SERVER_NAME:
    env_file:
      - path: ./.prod.env
        required: false
    # ports: !reset []
    ports: !override
      - 8080:8080
    volumes: !override
      - ./data:/data
```

- **`.env`**
```dotenv
TZ=Asia/Shanghai
```

## 共享网络（sharenet）

默认情况下，每个服务的 compose 栈使用各自独立的项目网络，不同栈之间的容器互相不可见。需要让多个服务栈直接互通（例如反向代理容器直达后端服务容器）时，可将服务接入外部共享网络 `sharenet`。

### 1. 创建共享网络

```bash
docker network create --subnet=172.19.0.0/24 sharenet
```

### 2. 服务接入共享网络

在服务的 `compose.override.yaml` 中声明外部网络并分配固定 IP（以 [mirgit](./mirgit/) 为例）：

```yaml
---
services:
  mirgit:
    env_file:
      - path: ./.prod.env
        required: false
    networks:
      sharenet:
        ipv4_address: 172.19.0.201

networks:
  sharenet:
    external: true
```

- 同网络内的其他容器可直接通过固定 IP（如 `172.19.0.201:18686`）或容器名（如 `mirgit`）访问该服务；
- 若只需共享网络内访问、不对外发布端口，可同时添加 `ports: !reset []` 取消 `compose.yaml` 中的端口映射。

### 3. 注意事项

- `sharenet` 为外部网络，需在每台宿主机上先行创建，否则 `docker compose` 会报 `network sharenet declared as external, but could not be found`；
- 固定 IP 须在子网内手动分配、避免冲突（如 flarum 使用 `172.19.0.243`）；
- 未接入共享网络的服务无法访问网络内地址（如 flarum 的数据库栈单独部署时，经 `extra_hosts: host.docker.internal` 走宿主机端口访问）。

## 列表

| 状态 | 项目名称 | 描述 |
| --- | --- | --- |
| 在用 | [apprise](./apprise/) | 集合通知服务推送的平台 |
| 在用 | [acme](./acme/) | 自动化证书管理环境，用于自动获取和续期 SSL/TLS 证书 |
| 在用 | [acme-dns](./acme-dns/) | 简化版 DNS 服务器，附带 RESTful HTTP API，用于自动化 ACME DNS 质询 |
| 在用 | [acmecast](./acmecast/) | SSL 证书自动签发与部署系统，按流水线自动完成 DNS 挑战、证书部署与自动续期 |
| | [agentgateway](./agentgateway/) | 一款基于原生人工智能协议（MCP 与 A2A）构建的开源代理，可为跨任何框架和环境的代理与大语言模型（LLM）之间、代理与工具之间以及代理与代理之间的通信，提供即插即用的安全性、可观测性和治理功能。 |
| | [aether](./aether/) | 加密隧道客户端，自动扫描 Cloudflare WARP 边缘节点建立加密隧道，并在本地暴露 SOCKS5 代理，纯客户端无需自建服务端。 |
| 在用 | [arcane](./arcane/) | 用于管理你的 Docker 容器、镜像、网络和卷的管理平台 |
| 在用 | [aria2](./aria2/) | 行业标准的免费开源多协议下载工具，支持 HTTP、FTP 和 BitTorrent 协议的并行传输 |
| 在用 | [adminer](./adminer/) | 开源数据库管理工具，允许用户通过 Web 界面管理数据库，如 MySQL、SQLite 等 |
| | [autopush](./autopush/) | Autopush 是 Mozilla 推送服务的 Rust 实现。 |
| | [aliyundrive](./aliyundrive/) | 阿里云盘 WebDAV 服务，将阿里云盘挂载为标准 WebDAV 文件系统 |
| 在用 | [asciinema](./asciinema/) | 用于录制和分享终端会话的工具，将终端操作录制成可播放的动画 |
| 在用 | [atuin](./atuin/) | 使用 SQLite 数据库取代 Shell 历史，并通过 Atuin 服务器提供机器间完全加密的历史记录同步功能。 |
| 在用 | [authelia](./authelia/) | 一款双因素认证（2FA）与单点登录（SSO）认证服务器，专注于保障应用程序和用户的安全。 |
| | [baidupcs](./baidupcs/) | 基于 Rust + Vue 3 的高性能百度网盘客户端 |
| | [bark](./bark/) | 注重隐私、安全可控的自定义通知推送工具 |
| 在用 | [bore](./bore/) | 简单易用的内网穿透工具，用于将本地服务暴露到公网 |
| | [blinko](./blinko/) | 下一代开源 AI 驱动的卡片笔记，旨在帮助你快速捕捉和整理灵感，确保创意永不枯竭 |
| | [chanify](./chanify/) | 安全的消息推送服务，支持多平台通知推送 |
| | [cloudflared](./cloudflared/) | cloudflared 是 Cloudflare 隧道客户端。将 Cloudflare 网络的流量代理到你的起源节点。 |
| 在用 | [croc](./croc/) | 跨平台文件传输工具，可在两台计算机之间安全地传输文件 |
| 在用 | [derper](./derper/) | Derper （指定数据包加密中继）服务器负责管理设备连接和网络地址转换（NAT）穿越。 |
| | [drone](./drone/) | 基于容器技术的持续集成和持续部署(CI/CD)平台 |
| 在用 | [dufs](./dufs/) | 基于 HTTP 的文件服务器，支持文件上传、下载和目录浏览 |
| 在用 | [emqx](./emqx/) | 大规模分布式物联网接入平台，高性能、可扩展的 MQTT 消息服务器 |
| | [etcd](./etcd/) | 高可用的分布式键值存储系统，常用于配置共享和服务发现 |
| 在用 | [ferron](./ferron/) | 基于 Zola 的静态网站生成器 |
| 在用 | [file-downloader](./file-downloader/) | 文件下载工具 |
| 在用 | [filetas](./filetas/) | 文件传输加速服务 |
| | [flarum](./flarum/) | Flarum 是一个设计简洁、优雅的开源论坛软件，让在线社区讨论变得简单愉悦。 |
| | [frp](./frp/) | 专注内网穿透的高性能反向代理应用 |
| 在用 | [gitea](./gitea/) | 轻量级的 DevOps 平台软件，提供 Git 托管、代码审查、团队协作等功能 |
| 在用 | [gitlab](./gitlab/) | 完整的企业级 DevOps 平台，提供代码托管、CI/CD、项目管理等完整开发流程 |
| 在用 | [gitlab-runner](./gitlab-runner/) | GitLab CI/CD 的执行器，用于运行 CI/CD 任务 |
| | [gotify](./gotify/) | 简单的发送和接收消息的服务器，用于实时消息推送 |
| | [haproxy](./haproxy/) | 一款免费、非常快速且可靠的反向代理，为基于 TCP 和 HTTP 的应用提供高可用性、负载均衡和代理服务 |
| | [headscale](./headscale/) | Tailscale 控制服务器的开源自托管实现。 |
| | [hedgedoc](./hedgedoc/) | 开源的协作文档编辑器，支持 Markdown 编辑 |
| 在用 | [hoppscotch](./hoppscotch/) | 轻量级的 API 开发生态系统，用于测试和调试 API |
| 在用 | [it-tools](./it-tools/) | It-tools 是为开发者准备的一系列实用在线工具 |
| | [joplin](./joplin/) | 开源的笔记和待办事项应用程序，支持端到端加密 |
| 在用 | [komodo](./komodo/) | 提供管理服务器、构建、部署和自动化流程的结构 |
| 在用 | [linkding](./linkding/) | 简单、快速的自托管书签服务 |
| 在用 | [linklist](./linklist/) | 自托管书签管理服务（Rust 重写的 linkding 替代品），支持 SQLite / PostgreSQL / MySQL |
| | [litellm](./litellm/) | 非常实用的开源 Python 库，使用 OpenAI 的输入/输出格式，调用 100+ 个大型语言模型 |
| | [listmonk](./listmonk/) | 高性能、可自托管的邮件通讯和营销自动化工具 |
| 在用 | [logto](./logto/) | 现代开源的 SaaS 和 AI 应用认证基础设施 |
| | [mamoto](./mamoto/) | 提供网站分析服务的开源平台 |
| | [mariadb](./mariadb/) | 社区开发的 MySQL 关系型数据库管理系统分支 |
| 在用 | [meilisearch](./meilisearch/) | 快速、易于使用的搜索引擎 |
| 在用 | [memos](./memos/) | 隐私优先、自托管的知识库 |
| 在用 | [mindoc](./mindoc/) | 基于 Go 的简约文档管理系统 |
| 在用 | [minio](./minio/) | 高性能的对象存储服务，兼容 Amazon S3 API |
| 在用 | [mirgit](./mirgit/) | 多平台 Git 仓库纯 API 管理器，集中管理 Gitea / GitLab / GitHub 等平台的仓库与镜像目标，内置 MCP 服务 |
| 在用 | [mysql](./mysql/) | 世界最流行的开源关系型数据库管理系统之一 |
| 在用 | [new-api](./new-api/) | 新一代 AI 基座平台，为您的 AI 应用提供统一的基础设施。承载所有 AI 应用，管理您的数字资产，连接未来的统一接口平台。 |
| | [nginx-php](./nginx-php/) | 集成 Nginx 和 PHP-FPM 的 Web 服务器环境 |
| 在线 | [ntfy](./ntfy/) | 简单易用的自托管通知服务，用于推送消息到手机或桌面 |
| 在用 | [ollama](./ollama/) | 轻量级、可扩展的大语言模型运行时，支持本地运行和 GPU 加速 |
| | [open-webui](./open-webui/) | 现代化的 Web UI 界面 |
| 在用 | [opengist](./opengist/) | 自托管的代码片段管理服务 |
| 在用 | [openlist](./openlist/) | 网盘列表管理工具 |
| | [openssh-server](./openssh-server/) | SSH 服务器，用于远程安全连接 |
| 在用 | [pgadmin](./pgadmin/) | PostgreSQL 数据库的开源管理和开发平台 |
| | [pgadmin-db](./pgadmin-db/) | 为 pgAdmin 提供数据库支持的服务 |
| | [phpmyadmin](./phpmyadmin/) | 以 Web 为基础的 MySQL 数据库管理工具 |
| | [phpmyadmin-db](./phpmyadmin-db/) | 为 phpMyAdmin 提供数据库支持的服务 |
| 在用 | [postgres](./postgres/) | 强大的开源对象关系数据库系统 |
| 在用 | [qbittorrent](./qbittorrent/) | 跨平台的 BitTorrent 客户端 |
| | [qinglong](./qinglong/) | 定时任务管理平台 |
| | [rclone](./rclone/) | 命令行程序，用于管理云存储上的文件 |
| 在用 | [rclone-backup](./rclone-backup/) | 基于 rclone 的备份解决方案 |
| 在用 | [relaydrop](./relaydrop/) | 文件中继工具，支持通过 WebSocket over TLS（wss://）中转，让发送方与接收方经任意 TLS 终结的反向代理或隧道访问中继 |
| | [redis](./redis/) | 开源的内存数据结构存储，用作数据库、缓存和消息中间件 |
| | [remark42](./remark42/) | 自托管的评论引擎，用于博客和其他出版物 |
| | [rsshub](./rsshub/) | 轻量级、易于扩展的 RSS 生成器 |
| 在用 | [rustpad](./rustpad/) | 受 Google Docs 启发的协作文本编辑器 |
| 在用 | [shortener](./shortener/) | URL 缩短服务 |
| | [simple-http-server](./simple-http-server/) | 简单的 HTTP 服务器 |
| | [simple-torrent](./simple-torrent/) | 简单的 Torrent 客户端 |
| | [sonic](./sonic/) | 快速、轻量级的搜索引擎 |
| | [stalwart](./stalwart/) | 一套完整的邮件套件 |
| 在用 | [static-web-server](./static-web-server/) | 高性能的静态 Web 服务器 |
| 在用 | [swagger](./swagger/) | 用于设计、构建和文档化 RESTful API 的工具 |
| | [syncthing](./syncthing/) | 连续的文件同步程序，用于在不同设备间同步文件 |
| | [tailscale](./tailscale/) | 一个零信任基于身份的连接平台，取代了您的遗留 VPN、SASE 和 PAM，连接远程团队、多云环境、CI/CD 流水线、边缘与物联网设备以及 AI 工作负载 |
| 在用 | [tuwunel](./tuwunel/) | 功能强大的 Matrix 自建服务器 |
| | [transfer](./transfer/) | 文件传输服务 |
| 在用 | [unidns](./unidns/) | 多平台 DNS 记录统一管理系统，聚合阿里云、DNSPod（国内/国际）、EdgeOne（国内/国际）、CloudFlare、火山引擎的域名与解析记录，支持手动/定时同步、REST API 与内置 MCP 服务 |
| 在用 | [valkey](./valkey/) | 开源的、内存中的数据存储，用于高速数据处理 |
| 在用 | [vaultwarden](./vaultwarden/) | Bitwarden 密码管理器的非官方服务器实现 |
| 在用 | [vaultwarden-backup](./vaultwarden-backup/) | 为 Vaultwarden 提供备份功能的服务 |
| 在用 | [warpgate](./warpgate/) | 一个完全透明的代理/堡垒机，用于管理内部基础设施的访问。支持 SSH、HTTPS、RDP、VNC、Kubernetes、PostgreSQL 和 MySQL 目标，提供 SSO、RBAC 和会话录制功能——无需安装专用客户端软件。 |
| 在用 | [waline](./waline/) | 原 Waline 评论系统的 Rust 语言高性能实现版本。它旨在为资源受限的服务器提供一个轻量级、高效率的替代方案，在保持与原版功能同步的同时，极大地降低了系统资源消耗 |
| | [wingetty](./wingetty/) | 自托管的 winget 包源 |
| | [woodpecker](./woodpecker/) | 简单、强大、轻量级的 CI/CD 引擎 |
| 在用 | [wordpress](./wordpress/) | 功能强大的开源内容管理系统 |
| | [xunsearch](./xunsearch/) | 免费开源的中文全文检索解决方案 |

## Arcane 容器管理工具

- [**Arcane Registry**](/registry.json)

### 模板
- [schema.json](https://github.com/getarcaneapp/templates/blob/main/schema.json)
```bash
curl -LO https://raw.githubusercontent.com/getarcaneapp/templates/refs/heads/main/schema.json
```

- [registry.json](https://github.com/getarcaneapp/templates/blob/main/registry.json)
```bash
# 初始化
curl -LO https://raw.githubusercontent.com/getarcaneapp/templates/refs/heads/main/registry.json &&
jq '.templates=[] | .name="Jetsung Arcane Templates" | .description="Jetsung Docker Compose Templates for Arcane" | .author="jetsung" | .url="https://github.com/jetsung/awesome-compose" | .version="1.0.0"' registry.json > tmp.json && mv tmp.json registry.json
```

## 提交与格式化

- 预提交工具 `prek`  
  https://github.com/j178/prek  
  https://prek.j178.dev/  

  ```bash
  uv tool install prek

  # ever commit
  prek install

  # format all files
  prek run --all-files

  # format hook id
  prek run <HOOK_ID>
  ```

- 格式化 `yml` 文件  
  https://github.com/jumanjihouse/pre-commit-hook-yamlfmt

## 审阅完 `e`


## 仓库镜像

[MyCode](https://git.jetsung.com/jetsung/awesome-compose) ● [AtomGit](https://atomgit.com/jetsung/awesome-compose) ● [GitHub](https://github.com/jetsung/awesome-compose)
