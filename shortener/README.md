# Shortener

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [Shortener][1] 是一个使用 Rust 编写的高性能 URL 短链接服务。

[1]: https://github.com/jetsung/shortener
[2]: https://github.com/jetsung/shortener
[3]: https://hub.docker.com/r/jetsung/shortener
[4]: https://shortener.ooos.top/

---

## 架构说明

**统一镜像、单进程**（对齐上游 acmecast 形态）：`shortener-server` 一个进程直接托管
前端静态资源并对外提供 API，无内嵌 nginx。

```
浏览器 ──→ nginx(80，HTTPS 终结) ──→ shortener:8080（单进程）
                                       ├─ /                → 前端页面（未命中回退 index.html）
                                       ├─ /api/*           → 业务 API
                                       ├─ /mcp             → MCP 服务（Streamable HTTP）
                                       ├─ /ping             → 健康检查
                                       └─ /{short_code}    → 短码跳转（单段且不含 . / \）
```

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `compose.yaml` | 编排：`shortener`（统一镜像）+ `valkey`（缓存）+ `nginx`（外层反代） |
| `compose.override.yaml` | 本地覆盖：数据卷与对外端口（固定 `80:80`） |
| `data/config.toml` | 服务端配置（环境变量优先于本文件） |
| `data/nginx.conf` | 外层 nginx 配置（含专用短域名可选配置） |
| `.env` | 环境变量（`TZ`） |
| `backup.sh` | 备份 `./data` 数据目录 |

## 使用

1. **必改安全配置**（`data/config.toml`）

   ```bash
   # API 密钥（必填）
   # 生成: openssl rand -base64 32
   api_key = "apikey_for_shortener"

   # 管理员口令哈希（必填，不落明文）
   # 生成: docker run --rm jetsung/shortener:latest hash-password --password "your-secure-password"
   password_hash = ""
   ```

2. **缓存**（默认启用，连接 compose 中的 `valkey` 服务）

   `data/config.toml` 中 `cache.enabled = true`、`cache.url = "valkey://valkey:6379/1"`。
   不需要缓存时将 `enabled` 改为 `false` 并删除 `compose.yaml` 中的 `valkey` 服务与
   `shortener` 的 `depends_on`。

3. **IP 归属地**（默认启用）

   下载 [ip2region.xdb](https://github.com/lionsoul2014/ip2region/raw/master/data/ip2region_v4.xdb)
   保存至 `./data/ip2region.xdb`（挂载为容器内 `/app/data/ip2region.xdb`，配置使用相对路径
   `./data/ip2region.xdb`）。不需要时将 `geoip.enabled` 改为 `false`。

4. **启动**

   ```bash
   docker compose up -d
   ```

   启动后访问 `http://localhost`，健康探针：`curl http://localhost/ping`
   返回 `{"message":"pong"}`（8080 未映射到宿主机，直接走 nginx 即可）。

5. **外层 Nginx 反向代理**

   目录内 `data/nginx.conf` 已是完整可用配置：上游 `shortener:8080`，任意路径**原样转发，
   无需路径改写**。要点：

   - **必设透传头**（后端据此推导 OIDC 回调地址与真实客户端 IP）：

     ```nginx
     proxy_set_header Host              $http_host;
     proxy_set_header X-Real-IP         $remote_addr;
     proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
     proxy_set_header X-Forwarded-Proto $scheme;
     ```

   - **HTTPS 终结**：在 server 块加 `listen 443 ssl` 与证书，`X-Forwarded-Proto $scheme`
     会自动透传 `https`；80 端口可 `return 301 https://$host$request_uri` 全站跳转。

   - **专用短域名**（可选，链接形如 `https://s.example.com/<code>`）：
     1. `data/config.toml` 设置 `short_url = "https://s.example.com"`；
     2. 启用 `data/nginx.conf` 中注释的短域名 server 块（`server_name` 换成实际域名）——
        短码直接位于根路径 `/{short_code}`，`proxy_pass http://shortener` 原样转发即可，
        无需任何路径改写；例如 `/abc123` → 后端 `/abc123`，服务端直接返回 308。

6. **MCP 服务**（内置，无需额外配置）

   服务端内置 MCP（Model Context Protocol）端点 `/mcp`（Streamable HTTP），
   复用 `data/config.toml` 中的 `api_key` 鉴权，部署后自动启用；外层 nginx 原样
   转发，无需为 `/mcp` 做任何额外配置。

   - 端点：`http://<服务地址>/mcp`（本模板即 `http://localhost/mcp`）
   - 认证：`Authorization: Bearer <api_key>`（兼容 `X-API-KEY: <api_key>`）；
     与 REST API、`shortener-cli` 共用同一个密钥，**不接受 JWT**
   - 内置 9 个工具：`create_shorten`、`get_shorten`、`list_shortens`、
     `update_shorten`、`delete_shorten`、`delete_batch_shortens`、
     `list_histories`、`delete_histories`、`refresh_cache`

   通用 `mcpServers` 客户端配置（Claude Code、Cursor、Trae 等；其他客户端的
   字段名差异见末尾文档链接）：

   ```json
   {
     "mcpServers": {
       "shortener": {
         "type": "http",
         "url": "http://localhost/mcp",
         "headers": {
           "Authorization": "Bearer your-api-key"
         }
       }
     }
   }
   ```

   仅支持 stdio 的客户端，可用本地 `shortener-cli` 作为子进程接入
   （工具清单与 HTTP 端点完全一致）：

   ```json
   {
     "mcpServers": {
       "shortener": {
         "command": "shortener-cli",
         "args": ["mcp"],
         "env": {
           "SHORTENER_URL": "http://localhost",
           "SHORTENER_KEY": "your-api-key"
         }
       }
     }
   }
   ```

   密钥即第 1 步设置的 `api_key`；`mcp` 为固定路由保留词，不能作为短码。
   完整工具说明、各客户端配置示例与排障见
   [MCP 服务文档](https://github.com/jetsung/shortener/blob/main/docs/server/MCP.md)。

7. **备份**：`./backup.sh` 打包 `./data`（SQLite 数据库与 ip2region 文件）。
