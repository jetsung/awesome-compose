# Stalwart

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

> [Stalwart][1] 是一款用 Rust 编写的开源邮件与协作服务器，支持 JMAP、IMAP4、POP3、SMTP、CalDAV、CardDAV 和 WebDAV。

[1]:https://stalw.art/
[2]:https://github.com/stalwartlabs/stalwart
[3]:https://hub.docker.com/r/stalwartlabs/stalwart
[4]:https://stalw.art/docs/install/platform/docker/

---

## 一、前置要求

| 项目 | 要求 |
|---|---|
| 公网 IP | 静态 IP，25 端口双向放行 |
| 域名 | 一个邮件域（如 `example.com`）+ 主机名（如 `mail.example.com`） |
| DNS 托管 | 能读写 DNS 记录（Cloudflare / 其他） |
| Docker | Docker Engine + Compose 插件 |
| PTR 反向解析 | 在 IP 服务商处将 IP 反向解析到邮件主机名（影响投递率） |

**关键认知（v1.4.0）：**

- 配置文件是 **`config.json`**，由 Web 向导生成于 `/etc/stalwart`，**不会自动落盘**，需通过 API 提交或 Web 向导完成初始化。
- 数据与配置分别挂在 `/etc/stalwart`（配置）与 `/var/lib/stalwart`（数据）两个**卷**上，官方推荐命名卷持久化。
- 首次启动无配置时进入 **bootstrap 模式**：仅提供 8080 端口的设置向导 + 临时管理员账号（密码仅打印一次）。
- 所有管理操作通过 **JMAP API**（`POST /jmap/`，能力 `urn:stalwart:jmap`）或 WebUI 完成。

---

## 二、部署目录结构

```
stalwart/
├── compose.yaml            # 基础 compose（命名卷数据挂载）
├── compose.override.yaml   # 本机覆盖：端口/数据卷/共享网络
├── .env                   # TZ 等通用环境变量
├── backup.sh             # 数据备份脚本
└── README.md
```

compose 配置核心示例（基础卷 + 覆盖端口/网络，按实际域名与 IP 调整）：

```yaml
# compose.yaml（基础：命名卷，开箱即用）
services:
  stalwart:
    container_name: stalwart
    env_file:
      - path: ./.env
        required: false
    image: stalwartlabs/stalwart:latest
    restart: unless-stopped
    volumes:
      - stalwart-etc:/etc/stalwart        # 配置卷（config.json）
      - stalwart-data:/var/lib/stalwart   # 数据卷（邮件/账户）

volumes:
  stalwart-etc:
  stalwart-data:
```

```yaml
# compose.override.yaml（覆盖：端口/网络/环境变量）
services:
  stalwart:
    environment:
      # 反向代理场景：发布给客户端的公网基 URL（OAuth/JMAP 发现文档用）
      STALWART_PUBLIC_URL: https://mail.example.com
    ports: !override
      - 8080:8080        # Web 管理 / JMAP（反代后端）
      - 25:25
      - 465:465
      - 993:993
      - 995:995
      - 4190:4190
    # 接入共享网络供 nginx 反代直连（按根 README「共享网络」教程启用）
    networks:
      sharenet:
        ipv4_address: 172.19.0.x   # 固定 IP，供 nginx 反代直连

networks:
  sharenet:
    external: true
```

> 注：容器 443 如被 nginx 占用，可映射到宿主其他端口（如 `10443:443`）；邮件协议端口直接发布在宿主同名端口。

---

## 三、初始化流程（首次部署）

### 1. 启动 bootstrap 模式，提取临时管理员密码

```bash
cd <项目目录>   # 本仓库 stalwart/ 目录
docker compose up -d
# 等待几秒，提取临时密码（仅显示一次）
docker logs stalwart 2>&1 | grep -A8 'bootstrap mode'
# 输出：username: admin / password: <16位随机密码>
```

### 2. 通过 JMAP API 提交 Bootstrap 配置

bootstrap 模式下用临时凭据（`admin:<临时密码>`）调用 JMAP API：

```bash
# 构造请求体（避免 shell 转义问题，写入文件）
cat > /tmp/bootstrap.json << 'EOF'
{
  "using": ["urn:ietf:params:jmap:core", "urn:stalwart:jmap"],
  "methodCalls": [[
    "x:Bootstrap/set",
    {"accountId": "admin", "update": {"singleton": {
      "defaultHostname": "mail.example.com",
      "defaultDomain": "example.com",
      "requestTlsCertificate": true,
      "generateDkimKeys": true
    }}, "c1"
  ]]
}
EOF

curl -s -X POST http://127.0.0.1:8080/jmap/ \
  -u "admin:<临时密码>" \
  -H 'Content-Type: application/json' \
 -d @/tmp/bootstrap.json
```

响应会返回服务器生成的**永久管理员账号**：

```json
{"updated": {"singleton": {"username": "admin@example.com", "secret": "<生成的密码>"}}}
```

> **务必保存此账号密码**——临时账号在初始化完成后失效。

### 3. 重启容器退出 bootstrap 模式

```bash
docker compose restart
sleep 15
docker ps --filter name=stalwart --format '{{.Status}}'   # 应为 healthy
```

### 4. 配置反向代理客户端 IP

Stalwart 默认 `clientIpSource=peer`，反代后所有请求显示为代理 IP（影响 auto-ban/限速/日志）。改为从 `X-Forwarded-For` 取真实 IP：

```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ \
  -u "admin@example.com:<管理员密码>" \
  -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:Http/set",{"accountId":"admin","update":{"singleton":{"clientIpSource":"xForwardedFor","forwardedHops":1}}},"c1"]]}'
```

> **注意**：`xForwardedFor` 模式下 Stalwart 会**拒绝回环地址**（127.0.0.1）的 X-Forwarded-For，返回 400。本机 curl 测试经反代会 400，属正常——真实外部客户端不受影响。用非回环源 IP 验证：`curl --interface <公网IP> ...`。

---

## 四、Nginx 反向代理配置

`/etc/nginx/conf.d/mail.example.com.conf`：

```nginx
# 80 端口：ACME 质询直达 + 其余跳转 HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name mail.example.com;

    location ^~ /.well-known/acme-challenge/ {
        proxy_pass http://stalwart;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

# 443 端口：反代到 Stalwart
server {
    server_name mail.example.com;
    # listen 443 ssl 由共享片段提供（如 include extend/ssl.conf）
    include /path/to/wildcard/example.com.conf;   # ssl_certificate + ssl_certificate_key

    access_log /var/log/nginx/mail.example.com_access.log combined;
    error_log  /var/log/nginx/mail.example.com_error.log;
    charset utf-8;

    location / {
        proxy_pass http://stalwart;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_buffering off;
        chunked_transfer_encoding off;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Host $http_host;

        client_max_body_size 50m;
        proxy_read_timeout 90s;
    }
}
```

upstream 定义（`extend/upstreams.conf` 或站点内）：

```nginx
upstream stalwart {
    server 172.19.0.x:8080;   # 容器在共享网络的固定 IP
}
```

```bash
nginx -t && nginx -s reload
```

> **坑**：若用 server 级 `if` 做 HTTP→HTTPS 跳转，`location` 优先级低于 server 级 rewrite，ACME 质询路径会被 301 拦截。用 `location / { return 301 ... }` 替代 server 级 `if`，或将质询 location 置于独立 server 块。

---

## 五、TLS 证书

### 方案 A：手动证书（推荐，可控）

1. 获取证书（ACME 客户端 / 云厂商 / 自签），放置于固定目录：
   - `fullchain.cer`（证书链：服务器证书 + 中间证书）
   - `.key`（私钥，未加密）

2. 设置私钥权限（容器内 stalwart 用户 uid=2000 需可读）：
```bash
chown 2000:2000 /path/to/certs/example.com.key
chmod 600 /path/to/certs/example.com.key
```

3. compose 只读挂载证书目录（见上文 volumes）。

4. 通过 JMAP API 创建 Certificate 对象（**File 引用，私钥不经过 API**）：
```bash
cat > /tmp/cert.json << 'EOF'
{
  "using": ["urn:ietf:params:jmap:core", "urn:stalwart:jmap"],
  "methodCalls": [[
    "x:Certificate/set",
    {"accountId": "admin", "create": {"my-cert": {
      "certificate": {"@type": "File", "filePath": "/path/to/certs/example.com.fullchain.cer"},
      "privateKey":  {"@type": "File", "filePath": "/path/to/certs/example.com.key"}
    }}, "c1"
  ]]
}
EOF
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' -d @/tmp/cert.json
```

5. 将域名证书管理切换为 Manual（避免 ACME 自动申请冲突）：
```bash
cat > /tmp/domain.json << 'EOF'
{
  "using": ["urn:ietf:params:jmap:core", "urn:stalwart:jmap"],
  "methodCalls": [[
    "x:Domain/set",
    {"accountId": "admin", "update": {"<domainId>": {"certificateManagement": {"@type": "Manual"}}}, "c1"
  ]]
}
EOF
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' -d @/tmp/domain.json
```

6. 触发证书重载：
```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:Action/set",{"accountId":"admin","create":{"reload":{"@type":"ReloadTlsCertificates"}}},"c1"]]}'
# 或 docker kill -s HUP stalwart
```

> **domainId 获取**：`x:Domain/query` 返回 ids 列表，每个 Domain 的 `name` 字段为域名。

### 方案 B：ACME 自动申请

bootstrap 时 `requestTlsCertificate: true` 会注册 ACME 账户并创建 AcmeProvider。但**默认 challengeType 为 `TlsAlpn01`**（需 443 直达），反代架构下不可用。需改为 `Http01` 并确保 80 端口质询路径代理到 Stalwart：

```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
 -H 'Content-Type: application/json' \
 -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:AcmeProvider/set",{"accountId":"admin","update":{"<providerId>":{"challengeType":"Http01"}}},"c1"]]}'
```

> ACME 有速率限制（Let's Encrypt 约 5 次失败/小时），多次失败后会长时间重试。手动证书更可控。

### 证书验证

```bash
echo | openssl s_client -connect 127.0.0.1:993 -servername mail.example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
# 应显示真实证书（非 rcgen self signed cert）
```

---

## 六、DNS 记录配置

### 获取 Stalwart 生成的 zone 文件

```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:Domain/get",{"accountId":"admin","ids":["<domainId>"],"accountId":"admin"},"c1"]]}' \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['methodResponses'][0][1]['list'][0]['dnsZoneFile'])"
```

### 必须记录的清单

| 类型 | 名称 | 内容 | 说明 |
|---|---|---|---|
| A | `mail.example.com` | `<公网IP>` | **DNS-only（灰云）**，邮件协议不走 CDN 代理 |
| MX | `example.com` | `10 mail.example.com.` | 收件路由 |
| TXT (SPF) | `example.com` | `v=spf1 mx -all` | 发件授权（只能有一条 SPF） |
| TXT (SPF) | `mail.example.com` | `v=spf1 a -all` | 主机名 SPF |
| TXT (DKIM) | `v1-*._domainkey.example.com` | 从 zone 文件取公钥 | Ed25519 + RSA 各一条 |
| TXT (DMARC) | `_dmarc.example.com` | `v=DMARC1; p=reject; rua=mailto:postmaster@example.com` | 新域可先用 `p=none` 观察 |
| SRV | `_imaps._tcp` 等 | `0 1 993 mail.example.com.` | 客户端自动发现 |
| CAA | `example.com` | `0 issue "letsencrypt.org"` | 可选 |

### Cloudflare API 写入（示例）

```bash
# 需要 Zone/Zone/Read + Zone/DNS/Edit 权限的 API token
ZONE_ID="<zone-id>"
TOKEN="<cf-api-token>"

# 创建 A 记录（DNS-only）
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"type":"A","name":"mail.example.com","content":"<公网IP>","ttl":120,"proxied":false}'

# 创建 MX（content 是主机名，priority 独立字段）
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
 -d '{"type":"MX","name":"example.com","content":"mail.example.com.","priority":10,"ttl":120}'

# 创建 SRV（data 字段需 port/priority/target/weight）
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"type":"SRV","name":"_imaps._tcp.example.com","ttl":120,"data":{"priority":0,"weight":1,"port":993,"target":"mail.example.com"}}'

# 创建 CAA（data 字段为 flags/tag/value）
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"type":"CAA","name":"example.com","ttl":120,"data":{"flags":0,"tag":"issue","value":"letsencrypt.org"}}'
```

> **Cloudflare API 格式坑**：MX 的 `content` 是主机名（非 `10 mail...`），`priority` 是独立字段；SRV 用 `data` 对象（非 `content` 字符串）；CAA 用 `data` 对象且字段名为 `flags`（非 `flag`）。

### PTR 反向解析

在 **VPS/IP 服务商**处（非 Cloudflare）将公网 IP 反向解析到 `mail.example.com`。缺失 PTR 会被主流邮箱（Gmail/Outlook/larksuite）判为 spam 或拒收。

---

## 七、Cloudflare 橙云代理接入管理后台

### 适用场景

Cloudflare 橙云代理只转发 HTTP/HTTPS（80/443），**不代理 SMTP/IMAP/POP3 等邮件协议**（25/465/993 等端口直达源站）。因此：

- **邮件主机名（`mail`）必须 DNS-only（灰云）**——MX 指向它，橙云会让其他邮件服务器连到 Cloudflare IP 导致投递失败
- **管理后台/WebUI 可以走橙云**，但**不能复用 `mail` 主机名**（同一 A 记录无法一半代理一半直连），需用**独立主机名**

### 方案：独立管理主机名 + 橙云代理

为 Web 管理界面单独分配一个主机名（如 `admin.example.com`），其 A 记录设橙云，邮件主机名保持灰云：

| 记录 | 名称 | 值 | 代理状态 | 用途 |
|---|---|---|---|---|
| A | `mail` | `<源站IP>` | **灰云（DNS-only）** | MX/SMTP/IMAP/POP3 + ACME 质询 |
| A | `admin` | `<源站IP>` | **橙云（Proxied）** | Web 管理后台 / WebUI |
| MX/TXT/SRV/CAA | — | — | 灰云（强制） | 邮件记录本身不可代理 |

**配置步骤：**

1. **DNS**：Cloudflare 添加 `admin` A 记录 → `<源站IP>`，开启橙云代理。

2. **nginx**：为 `admin.example.com` 添加反代 vhost（证书需覆盖该主机名，通配符 `*.example.com` 即可）：
```nginx
server {
    listen 443 ssl;
    server_name admin.example.com;
    include wildcard/example.com.conf;   # 通配符证书覆盖 admin.example.com

    location / {
        proxy_pass http://stalwart;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 50m;
    }
}
```

3. **Cloudflare SSL 模式**：设为 **Full (strict)**——源站 nginx 已有覆盖 `admin.example.com` 的有效证书（通配符），Full 模式即可；Strict 要求源站证书由受信 CA 签发（通配符证书满足）。

4. **Stalwart 受信主机名（关键）**：WebUI 仅在「受信主机名」下才能完成 OAuth 登录——受信主机名 = `STALWART_PUBLIC_URL` 的主机名 + `SystemSettings.services` 中 JMAP/CalDAV/CardDAV/WebDAV 条目的主机名。`admin.example.com` 默认不在其中，直接打开会登录失败（`Client metadata documents are disabled`）。需将 JMAP 服务的主机名设为 `admin.example.com`：
```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:SystemSettings/set",{"accountId":"admin","update":{"singleton":{"services":{"jmap":{"hostname":"admin.example.com"}}}}},"c1"]]}'
```
> 注意：此操作会同时影响 JMAP 客户端发现（SRV/autoconfig 中 JMAP 主机名变为 admin）。若希望 JMAP 客户端仍走 `mail`，改用「方案 B」。

5. **验证**：浏览器打开 `https://admin.example.com/admin`，应能正常登录（经 Cloudflare 代理到达源站 nginx → Stalwart）。

### 方案 B：Cloudflare Access（零信任，不改 Stalwart 配置）

若不想改动 Stalwart 的服务主机名（避免影响 JMAP 客户端发现），用 **Cloudflare Access** 保护管理路径：

- 在 Cloudflare Zero Trust 创建 Access Application，策略指向 `mail.example.com/admin`（或独立子域）
- 访问 `/admin` 时先经 Cloudflare 身份验证（如邮箱 OTP/SSO），未认证者被拦截
- 邮件协议流量不受影响（Access 只拦 HTTP 路径）
- 优点：零侵入 Stalwart 配置；缺点：需 Cloudflare Zero Trust 免费账户，每次访问多一步认证

### 方案 C：Cloudflare Spectrum（代理邮件端口，企业版）

Spectrum 可代理任意 TCP（含 SMTP 25/IMAP 993），使邮件主机名也能走 Cloudflare。需付费企业版 + 复杂配置，个人部署不推荐。

### 验证与排查

```bash
# 确认 mail 为灰云（返回源站 IP 而非 Cloudflare IP）
dig +short mail.example.com        # 应返回 <源站IP>
# 确认 admin 为橙云（返回 Cloudflare IP）
dig +short admin.example.com      # 应返回 104.x/172.64.x 等 Cloudflare IP
# 确认管理后台经 Cloudflare 可达
curl -sI https://admin.example.com/admin   # 应返回 200/302（经 Cloudflare）
```

| 现象 | 原因 | 解决 |
|---|---|---|
| `admin` 打开登录失败 `Client metadata documents are disabled` | admin 主机名非 Stalwart 受信主机 | 按步骤 4 设 JMAP 服务主机名，或用方案 B |
| 邮件投递失败/超时 | 误将 `mail` 设为橙云 | `mail` 改回灰云 |
| Cloudflare 502/521 | 源站 nginx 未监听 443 或证书不覆盖 admin | 检查 nginx vhost 与通配符证书 |
| ACME 证书申请失败 | `mail` 被橙云导致 443 质询不达源站 | `mail` 保持灰云 |

---

## 八、邮件客户端配置（Outlook / Foxmail / Apple Mail 等）

Stalwart 默认不提供 587/143 监听器（见「十二、监听器端口说明」，587 可按该章手动添加），客户端须用 **465（SMTPS）+ 993（IMAPS）**，或添加 587 监听器后使用。多数客户端支持自动发现（依赖已发布的 SRV/autoconfig DNS 记录），手动配置参数如下：

### 通用参数

| 项目 | 值 |
|---|---|
| 接收服务器（IMAP） | `mail.example.com`，端口 **993**，SSL/TLS（加密方式选「SSL」而非「STARTTLS」） |
| 发送服务器（SMTP） | `mail.example.com`，端口 **465**，SSL/TLS（同上选「SSL」） |
| 用户名 | **完整邮箱地址**（如 `user@example.com`，非仅前缀） |
| 密码 | 账户密码 |
| SMTP 认证 | 必须勾选「我的发送服务器要求身份验证」，方式选「明文/Password」 |

### Outlook（桌面版 / 网页添加账户）

1. 文件 → 添加账户 → 手动设置或其他 → **IMAP**
2. 按上表填写接收/发送服务器；加密方式均选 **SSL/TLS**
3. 若自动发现失败提示输入服务器，即按手动参数填写
4. Outlook 新版（New Outlook）对自托管 IMAP 支持有限，建议用经典 Outlook 或 Mozilla Thunderbird

### Foxmail

1. 新建账户 → 其他邮箱 → 手动设置
2. 接收服务器：IMAP `mail.example.com:993`，勾选 SSL
3. 发送服务器：SMTP `mail.example.com:465`，勾选 SSL，要求身份验证
4. 用户名填完整邮箱地址

### Apple Mail（macOS / iOS）

1. 添加账户 → 其他 → 添加邮件账户
2. 填写名称/邮箱/密码 → 账户类型选 **IMAP**
3. 收件服务器：`mail.example.com`，自动配置会尝试 SRV 记录（`_imaps._tcp`），失败则手动填 993 + SSL
4. 寄件服务器：`mail.example.com`，465 + SSL
5. iOS：设置 → 邮件 → 账户 → 添加账户 → 其他 → 同上

### Thunderbird / 手机邮件 App（自动配置）

已发布 `autoconfig.example.com` / `autodiscover.example.com` CNAME 与 SRV 记录时，仅需输入邮箱地址 + 密码即可自动完成配置（Stalwart 内置 Mozilla autoconfig 文档）。失败时按「通用参数」手动填写。

### 常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 连接超时 | 记录被橙云代理 / 防火墙未放行 | 记录改灰云；放行 465/993 入站 |
| TLS 握手失败 | 客户端选了 STARTTLS 模式 | 加密方式改「SSL/TLS」（465/993 是隐式 TLS） |
| 认证失败（535/LOGIN failed） | 用户名只填了前缀 | 用户名填完整邮箱地址 |
| 发信被拒 relay denied | 未勾选 SMTP 认证 / 非本机账户登录 | 勾选认证；确认账户已创建且有密码 |
| 587 端口连不上 | Stalwart 默认无 587 监听器 | 用 465，或按「十二、监听器端口说明」添加 587 监听器（需重启容器） |

> 若客户端强制尝试 587/143（部分企业策略），按「十二、监听器端口说明」的 JMAP API 命令添加监听器（`implicitTls: false`），**添加后必须重启容器生效**，并在 compose 放行对应端口。

---

## 九、创建用户账户

```bash
cat > /tmp/user.json << 'EOF'
{
  "using": ["urn:ietf:params:jmap:core", "urn:stalwart:jmap"],
  "methodCalls": [[
    "x:Account/set",
    {"accountId": "admin", "create": {"user1": {
      "@type": "User",
      "name": "username",
      "domainId": "<domainId>",
      "description": "Display Name",
      "credentials": {"0": {"@type": "Password", "secret": "<密码>"}},
      "roles": {"@type": "User"}
    }}, "c1"
  ]]
}
EOF
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' -d @/tmp/user.json
```

> `credentials`/`aliases` 等列表字段用 **JSON 对象编码**（`{"0": {...}}`），非数组。

---

## 十、验证

### 端到端邮件测试

```python
# 发信测试（SMTPS 465）
import smtplib, ssl
from email.message import EmailMessage
ctx = ssl.create_default_context()  # 生产环境去掉 verify_mode=CERT_NONE
msg = EmailMessage()
msg['From'] = 'user@example.com'
msg['To'] = 'user@example.com'   # 自发自收验证
msg['Subject'] = 'Test'
msg.set_content('hello')
with smtplib.SMTP_SSL('mail.example.com', 465, context=ctx) as s:
    s.login('user@example.com', '<密码>')
    s.send_message(msg)
print('SEND OK')
```

```python
# 收件验证（IMAPS 993）
import imaplib, ssl
ctx = ssl.create_default_context()
m = imaplib.IMAP4_SSL('mail.example.com', 993, ssl_context=ctx)
m.login('user@example.com', '<密码>')
st, c = m.select('INBOX')
print('INBOX:', st, c)
m.logout()
```

### 入站收件验证（25 端口 + DKIM 验签）

入站链路需外部邮件实际投递验证（自发自收只验证内部投递，不走 25 端口入站路径）：

```bash
# 方法 1：从外部邮箱（如个人邮箱）发一封测试邮件到本域账户，观察到达情况
# 方法 2：模拟外部投递（swaks 直连 25 端口，无需 TLS）
swaks --server mail.example.com:25 --to user@example.com \
  --from external-test@example.org --header "Subject: inbound test"
# 预期：250 Message queued → 稍后到达收件箱或 Junk Mail
```

**验证要点（实测结论）：**

| 检查项 | 方法 | 预期 |
|---|---|---|
| 25 端口入站接受 | swaks 直连 25 发信 | `250 Message queued with id ...` |
| DKIM 验签 | 邮件头 `Authentication-Results` | 真实签名邮件 `dkim=pass` |
| 传输加密 | `Received` 头 | `using TLSv1.3`（外部服务器支持 TLS 时） |
| 垃圾过滤行为 | 对比两类邮件归属 | 无签名测试邮件 → **Junk Mail**；合法签名邮件 → **INBOX** |

> **Junk Mail 是正常行为**：无 SPF/DKIM 签名的测试邮件会被 spam 过滤判为垃圾（安全特性，非故障）。真实邮件（带完整签名）会进 INBOX。验证时勿把 Junk 中的测试邮件误判为投递失败。
>
> 文件夹名注意：IMAP 中垃圾文件夹名为 `Junk Mail`（含空格），`select('Junk Mail')` 会报 `BAD Unexpected value`，需加引号 `select('"Junk Mail"')`。

### 端口连通性

```bash
for p in 25 465 587 993 995 4190 8080; do
  timeout 3 bash -c "echo > /dev/tcp/127.0.0.1/$p" 2>/dev/null && echo "port $p: OPEN" || echo "port $p: CLOSED"
done
# 注意：宿主 OPEN 不等于容器内有服务（docker-proxy 会监听所有映射端口）。
# 143/110/587 默认无监听器——需在容器内核对：
docker exec stalwart sh -c 'cat /proc/net/tcp /proc/net/tcp6 2>/dev/null | awk "\$4==\"0A\" {print \$2}" | cut -d: -f2 | while read h; do printf "%d\n" "0x$h"; done | sort -un'
```

### DNS 传播验证

```bash
dig +short @1.1.1.1 MX example.com
dig +short @1.1.1.1 TXT example.com        # SPF
dig +short @1.1.1.1 TXT _dmarc.example.com
dig +short @1.1.1.1 A mail.example.com
dig +short -x <公网IP>                      # PTR
```

---

## 十一、常用管理命令速查

| 操作 | JMAP 方法 | 说明 |
|---|---|---|
| 查域名列表 | `x:Domain/query` | 返回 ids，含 domainId |
| 查域名详情 | `x:Domain/get` | 含 dnsZoneFile / dkimManagement / certificateManagement |
| 查账户列表 | `x:Account/query` | |
| 创建账户 | `x:Account/set` (create) | @type: User/Group |
| 查证书 | `x:Certificate/query` | |
| 创建证书 | `x:Certificate/set` (create) | File 引用 |
| 查监听器 | `x:NetworkListener/query` | 含 bind/protocol/implicitTls |
| 添加监听器 | `x:NetworkListener/set` (create) | 587 等，implicitTls: false；**需重启生效** |
| 查 HTTP 配置 | `x:Http/get` | clientIpSource/forwardedHops |
| 重载证书 | `x:Action/set` (create) | @type: ReloadTlsCertificates |
| 查 DKIM | 域名对象 `dkimManagement` | selectorTemplate / 公钥在 dnsZoneFile |

> 所有请求：`POST http://<host>:8080/jmap/`，Basic 认证 `admin@example.com:<密码>`，Header `Content-Type: application/json`，body 含 `using: ["urn:ietf:params:jmap:core","urn:stalwart:jmap"]`。

---

## 十二、监听器端口说明

| 端口 | 协议 | TLS | 说明 |
|---|---|---|---|
| 25 | SMTP | STARTTLS | 对外收信 |
| 465 | SMTPS | implicit TLS | 提交（AUTH） |
| 587 | SMTP | STARTTLS | 提交（AUTH，需手动添加，见下） |
| 993 | IMAPS | implicit TLS | IMAP 收信 |
| 995 | POP3S | implicit TLS | POP3 收信 |
| 4190 | ManageSieve | STARTTLS | 过滤脚本 |
| 8080 | HTTP | - | Web 管理 / JMAP（反代后端） |
| 443 | HTTPS | implicit TLS | 容器内（宿主可映射其他端口） |

> Stalwart 默认创建 25/465/993/995/4190/8080/443 七个监听器。**587/143/110 默认不创建**——compose 中映射了这些端口但容器内无服务，连接会被拒绝。

### 添加 587 监听器（STARTTLS 提交）

部分客户端/企业策略强制使用 587（STARTTLS）。通过 JMAP API 添加：

```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' -d '{
  "using": ["urn:ietf:params:jmap:core", "urn:stalwart:jmap"],
  "methodCalls": [[
    "x:NetworkListener/set",
    {"accountId": "admin", "create": {
      "submission587": {
        "name": "submission587",
        "bind": {"[::]:587": true},
        "protocol": "smtp",
        "useTls": true,
        "implicitTls": false,
        "tlsClientAuth": {"@type": "Disabled"}
      }
    }, "c1"]
  }]
}'
```

> 关键字段：`implicitTls: false`（STARTTLS 模式，区别于 465 的 `true`）；`bind` 用 `[::]:587`（与现有监听器格式一致）。
>
> **监听器变更不动态生效，必须重启容器**：`docker compose restart`（约 15 秒中断）。重启后 `220 mail.example.com Stalwart ESMTP` banner 即出现。
>
> 143/110 同理：`protocol` 改为 `imap`/`pop3`、`implicitTls: false`、bind 对应端口。

### 验证 587

```bash
# banner 探测
timeout 5 bash -c 'exec 3<>/dev/tcp/127.0.0.1/587; head -1 <&3'
# 完整 STARTTLS + AUTH 发信（swaks）
swaks --to recipient@example.com --from user@example.com \
  --server mail.example.com:587 --auth LOGIN \
  --auth-user user@example.com --auth-password '<密码>' \
  --tls --header "Subject: 587 test"
# 预期：220 banner → STARTTLS → 235 Auth succeeded → 250 Message queued
```

---

## 十三、Webmail（网页邮箱）

Stalwart **不自带网页邮箱客户端**（`/account` 仅是自助门户）。如需浏览器收发邮件（类似 Gmail），需部署第三方 Webmail：

| 方案 | 协议 | 特点 |
|---|---|---|
| Bulwark | JMAP | 专为 Stalwart 设计，邮件+日历+通讯录+文件，推送实时 |
| SnappyMail | IMAP | 轻量 PHP，手机友好 |
| Roundcube | IMAP | 最成熟稳定 |
| SoGo | IMAP/CalDAV | 群件套件 |

或用邮件客户端（Thunderbird/Outlook/手机邮件 App）连 IMAPS 993 + SMTPS 465，无需额外部署。

---

## 十四、多域名/反代下管理后台登录失败（受信主机名机制）

### 现象

- 主域名（如 `mail.example.com`，即 `STALWART_PUBLIC_URL` 的主机名）下管理后台**可以正常登录**
- 用其他域名反代指向同一后端（如 `mail.other.com`）时，登录页报错：**「无法验证该应用的注册信息」**（英文界面为 `Client metadata documents are disabled` 或 `Unknown client id`）
- 浏览器地址栏 OAuth 参数中 `client_id` / `redirect_uri` 指向新域名，如：
  ```
  /login?client_id=https://mail.other.com/account/oauth-client.json&redirect_uri=https://mail.other.com/account/oauth/callback&...
  ```

### 根因

Stalwart 的 WebUI 是 OAuth 第一方客户端，其 `client_id` 为 `https://<访问主机名>/account/oauth-client.json`。OAuth 服务器**只信任特定主机名**下打开的 WebUI（受信主机名列表）：

| 受信主机名来源 | 说明 |
|---|---|
| `STALWART_PUBLIC_URL` 的主机名 | 服务器发布的公网基 URL（如 `https://mail.example.com`） |
| `SystemSettings.services` 中 JMAP/CalDAV/CardDAV/WebDAV 条目的主机名 | 客户端协议服务主机名 |

新域名不在列表中 → OAuth 服务器拒绝该 `client_id` → 报「无法验证该应用的注册信息」。这是 OAuth 安全设计，防止第三方站点冒充管理后台窃取凭据。

> 注：bootstrap/recovery 模式下 WebUI 在任意地址下均可登录，此限制仅作用于正式模式。

### 解决方案

**方案 1：将新主机名加入受信列表（推荐，多域名并存）**

将新域名设为某个服务协议（如 JMAP）的主机名：

```bash
curl -s -X POST http://127.0.0.1:8080/jmap/ \
  -u "admin@example.com:<密码>" \
 -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:SystemSettings/set",{"accountId":"admin","update":{"singleton":{"services":{"jmap":{"hostname":"mail.other.com"}}}}},"c1"]]}'
```

> ⚠️ 副作用：JMAP 客户端发现（SRV/autoconfig）中 JMAP 主机名也会变为新域名，可能影响邮件客户端自动配置。若 JMAP 客户端仍需走原主机名，改用方案 2 或 3。
> 修改后重启容器或触发配置重载生效。

**方案 2：修改 `STALWART_PUBLIC_URL` 为新域名（新域名为主要入口时）**

```bash
# .env 或 compose.override.yaml 中修改
STALWART_PUBLIC_URL=https://mail.other.com
# 然后重启容器
docker compose restart
```

> 所有发现文档（OAuth/JMAP/OIDC）的 issuer 变为新域名，邮件客户端自动配置也指向新域名。确保新域名的 DNS/证书/反代均已就绪再切换。原域名将不再受信。

**方案 3：反代改写 Host 头为受信主机名（仅临时调试）**

在新域名的 nginx 反代配置中伪装 Host：

```nginx
location / {
    proxy_pass http://stalwart;
    proxy_set_header Host mail.example.com;   # 伪装为受信主机
    # 其余 proxy_set_header 不变
}
```

> 缺点：浏览器地址栏仍是新域名，但 OAuth 回调/重定向指向原主机名，可能跨域跳转或 Cookie 丢失。仅适合临时调试，不推荐生产使用。

### 验证

```bash
# 确认受信主机名列表（查看 services 配置）
curl -s -X POST http://127.0.0.1:8080/jmap/ -u "admin@example.com:<密码>" \
  -H 'Content-Type: application/json' \
  -d '{"using":["urn:ietf:params:jmap:core","urn:stalwart:jmap"],"methodCalls":[["x:SystemSettings/get",{"accountId":"admin","ids":["singleton"],"accountId":"admin"},"c1"]]}' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); s=d['methodResponses'][0][1]['list'][0]; print('services:', json.dumps(s.get('services',{}), indent=2))"

# 确认发现文档 issuer 与访问主机名一致
curl -s https://mail.other.com/.well-known/openid-configuration | python3 -c "import json,sys; print('issuer:', json.load(sys.stdin).get('issuer'))"
```

浏览器打开新域名 `/admin`，应能正常登录（不再报「无法验证该应用的注册信息」）。

### 与第七章的关系

第七章「Cloudflare 橙云代理接入管理后台」的步骤 4 已涉及受信主机名（橙云场景下 `admin` 主机名需加入受信列表）。本章补充**非 Cloudflare 场景**（普通多域名反代、内网穿透、LAN 地址访问等）的完整机制与多方案对比。两者原理相同：WebUI 登录主机名必须在受信列表内。

---

---

## 十五、故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| 8080 返回 401 | 临时密码失效（容器重建后重新生成） | `docker logs stalwart` 取新密码 |
| 经反代 400 | `clientIpSource=xForwardedFor` 拒绝回环地址 XFF | 用非回环源 IP 测试，真实客户端不受影响 |
| ACME 失败 NXDOMAIN | DNS 未生效时申请证书 | 先配 DNS 再触发 ACME，或改用手动证书 |
| ACME 速率限制 | 多次失败耗尽配额 | 等待限频窗口（约 1h），或改用手动证书 |
| 证书仍是 rcgen self signed | 证书未重载 / 私钥不可读 | 检查私钥权限（uid 2000 可读）+ 触发 ReloadTlsCertificates |
| 外域邮件拒收 | PTR 缺失 / IP 信誉 | 配置 PTR 反向解析 |
| 容器日志 stdout 无输出 | 正式模式日志走 RocksDB 事件存储 | 用 JMAP `x:Log/query` 或 WebUI 查看 |
| Cloudflare API 10000 | token 缺 DNS 权限 | 添加 Zone/DNS/Edit 权限 |
