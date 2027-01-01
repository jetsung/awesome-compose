# Agentgateway

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [Agentgateway][1] 是一款基于原生人工智能协议（[MCP](https://modelcontextprotocol.io/introduction) 与 [A2A](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)）构建的开源代理，可为跨任何框架和环境的代理与大语言模型（LLM）之间、代理与工具之间以及代理与代理之间的通信，提供即插即用的安全性、可观测性和治理功能。

## 主要特性

- **大语言模型网关**
  通过统一的兼容 OpenAI 的 API，将流量路由到主要的大语言模型供应商（OpenAI、Anthropic、Gemini、Bedrock 等），并具备预算与支出控制、提示词增强、负载均衡和故障转移功能。

- **MCP 网关**
  通过 MCP 将大语言模型连接到工具和外部数据源，具备工具联合、标准输入输出/HTTP/SSE/可流化 HTTP 传输、OpenAPI 集成以及 OAuth 身份验证功能。

- **A2A 网关**
  使用 A2A 实现安全的代理与代理之间的通信，具备能力发现、模态协商和任务协作功能。

- **推理路由**
  利用 Kubernetes 推理网关扩展，基于 GPU 利用率、键值缓存（KV cache）、低秩自适应（LoRA）适配器和队列深度等因素做出决策，智能地将请求路由到自托管模型。

- **防护措施**
  提供多层内容过滤，包括正则表达式、OpenAI 内容审核、AWS Bedrock 防护措施、Google 模型防护以及自定义 webhook。

- **安全性与可观测性**
  支持身份验证（JWT、API 密钥、OAuth），借助 CEL 策略引擎实现细粒度的基于角色的访问控制（RBAC）、速率限制、传输层安全（TLS）以及 OpenTelemetry 指标/日志/追踪。

[1]:https://agentgateway.dev/
[2]:https://github.com/agentgateway/agentgateway
[3]:https://ghcr.io/agentgateway/agentgateway
[4]:https://agentgateway.dev/docs/standalone/latest/deployment/docker/

---

## 配置文件说明

### 配置文件结构 `config.yaml`

Agentgateway 支持通过 YAML 或 JSON 格式的配置文件对网关策略、数据库、管理 UI、LLM 模型提供者及路由规则进行定义。配置文件示例如下：

```yaml
# yaml-language-server: $schema=https://agentgateway.dev/schema/config
config:
  database:
    url: sqlite:///config/data.db
gateways:
  default:
    port: 4000
ui:
  gateways: default
  policies:
    oidc:
      issuer: https://auth.your-domain.com
      clientId: <YOUR_OIDC_CLIENT_ID>
      clientSecret: <YOUR_OIDC_CLIENT_SECRET>
      redirectURI: https://your-domain.com/oauth/callback
    apiKey:
      keys:
      - key: <YOUR_UI_API_KEY_1>
      - key: <YOUR_UI_API_KEY_2>
llm:
  gateways: default
  policies:
    apiKey:
      keys:
      - key: <YOUR_LLM_API_KEY>
        metadata:
          name: ApiKey
      mode: strict
  models:
  - name: agnes/agnes-2.5-flash
    provider:
      reference: Agnes
    params:
      model: agnes-2.5-flash
  providers:
  - name: Agnes
    provider:
      custom:
        formats:
        - type: completions
    params:
      apiKey: <YOUR_PROVIDER_API_KEY>
      baseUrl: https://api.your-provider.com
  virtualModels: []
frontendPolicies:
  http:
    maxBufferSize: 33554432
```

#### 配置参数详解

1. **`config` (全局配置)**
   - `database.url`: 持久化 SQLite 数据库路径（如 `sqlite:///config/data.db`），用于保存控制台配置、密钥及持久化状态。

2. **`gateways` (网关监听入口)**
   - 定义服务流量的监听入口及端口。示例中定义了 `default` 网关监听 `4000` 端口。

3. **`ui` (管理控制台配置)**
   - `gateways`: 指定 UI 绑定的网关名称（`default`）。
   - `policies`: 控制台访问安全策略：
     - `oidc`: 配置 OIDC 单点登录认证（包含发行方 `issuer`、客户端 `clientId`/`clientSecret` 及回调 `redirectURI`）。
     - `apiKey`: 配置访问 UI 所需的 API 密钥列表。

4. **`llm` (大语言模型网关配置)**
   - `gateways`: 指定绑定的网关入口名称。
   - `policies.apiKey`: 客户端访问 LLM 服务时的身份验证策略，设置为 `mode: strict` 时开启严格密钥校验。
   - `models`: 声明客户端调用的模型名称映射规则（如将 `agnes/agnes-2.5-flash` 映射至 `Agnes` 提供商）。
   - `providers`: 配置后端 LLM 提供商（自定义提供商类型 `custom`，包含格式 `completions`、API 密钥与上游 `baseUrl`）。

5. **`frontendPolicies` (前端传输策略)**
   - `http.maxBufferSize`: 限制 HTTP 请求的前端最大缓冲区大小（如 `33554432` 字节，即 32MB）。

---

## MCP 配置

> 官方文档：[MCP Servers](https://agentgateway.dev/docs/standalone/latest/integrations/mcp/servers/)（[Stdio](https://agentgateway.dev/docs/standalone/latest/integrations/mcp/servers/stdio/) / [Streamable HTTP](https://agentgateway.dev/docs/standalone/latest/integrations/mcp/servers/http/) / [Virtual MCP](https://agentgateway.dev/docs/standalone/latest/integrations/mcp/servers/virtual/)）

Agentgateway 通过顶层 `mcp` 配置块将多个 MCP 服务器聚合到一个监听端口（默认示例为 `3000`，与本目录 `.env` 中的 `MCP_PORT` 对应），客户端只需连接网关即可访问所有后端工具。

### 配置结构 `mcp`

```yaml
# yaml-language-server: $schema=https://agentgateway.dev/schema/config
config:
  # 可选：会话密钥，用于加密 MCP 会话 ID（openssl rand -hex 32 生成，等价于环境变量 SESSION_KEY）
  # session:
  #   key: <YOUR_SESSION_KEY>
mcp:
  port: 3000
  # 可选：无状态模式，不返回 Mcp-Session-Id（默认为有状态 stateful）
  # statefulMode: stateless
  # 可选：DNS 重绑定防护（仅本机浏览器访问场景开启，远程客户端会被 403 拒绝）
  # dnsRebindingProtection: true
  policies:
    cors:
      allowOrigins:
      - "*"
      allowHeaders:
      - "*"
      exposeHeaders:
      - "Mcp-Session-Id"
    timeout:
      # stdio 目标单次请求超时，默认 10s，超时返回 504
      backendRequestTimeout: 30s
  targets:
  # ① 本地 stdio 服务器：以子进程方式运行
  - name: everything
    stdio:
      cmd: npx
      args: ["@modelcontextprotocol/server-everything"]
  # ② 远程 Streamable HTTP 服务器
  - name: mcp
    mcp:
      host: http://localhost:3005/mcp/
```

#### 配置参数详解

1. **`mcp.port`**: MCP 监听端口（如 `3000`），客户端统一连接该端口访问所有后端 MCP 服务器。
2. **`targets`**: 后端 MCP 服务器列表，每个目标需唯一 `name`：
   - `stdio`: 本地命令行 MCP 服务器，`cmd` 为启动命令，`args` 为参数列表，另支持 `env`（环境变量映射）与 `clear_env`（是否清除父进程环境变量，默认 `false`）；
   - `mcp`: 远程 MCP 服务器，`host` 为其 Streamable HTTP 端点地址。
3. **`policies.cors`**: 跨域策略。务必暴露 `Mcp-Session-Id` 响应头，否则客户端会话无法保持；供 UI Tool Playground 调用时还需放开 `mcp-protocol-version`、`mcp-session-id` 等请求头。
4. **`policies.timeout.backendRequestTimeout`**: 后端请求超时（stdio 默认 10s），超时后客户端收到 `504`。
5. **`statefulMode`**: 默认有状态模式，会话 ID 经 AES-256-GCM 加密并固定到后端；设置 `stateless` 后每个请求独立处理，不返回 `Mcp-Session-Id`。
6. **`config.session.key` / `SESSION_KEY`**: 会话加密密钥（`openssl rand -hex 32` 生成，两者任选其一）。未配置时若配置文件或数据库可写，agentgateway 会自动生成并保存密钥；配置文件只读时会话 ID 仅 base64 编码（不加密），建议自行配置，或设为 `disabled` 明示关闭。

### 运行与验证

1. 启动一个示例后端（可选，验证远程目标用）：

   ```bash
   PORT=3005 npx -y @modelcontextprotocol/server-everything streamableHttp
   ```

2. 启动网关：

   ```bash
   agentgateway -f config.yaml
   ```

3. 打开管理 UI [http://localhost:15000/ui/](http://localhost:15000/ui/)，在 **MCP > Tool Playground** 中点击 **Initialize** 建立 MCP 会话（若提示浏览器访问受限，点击 **Apply CORS**），选择工具（如 `echo`）并调用，结果卡返回 `HTTP 200` 即配置成功。

### 客户端接入

MCP 客户端（Claude Desktop、Claude Code、Cursor、VS Code 等）将 MCP 服务器地址指向网关端点 `http://<host>:3000/mcp`（Streamable HTTP 传输）即可，详见官方文档 [MCP Clients](https://agentgateway.dev/docs/standalone/latest/integrations/mcp/clients/)。

### 添加带认证头的远程 MCP 服务器（推荐：端点式配置）

对于需要 `Authorization` 等请求头的远程 MCP 服务器，推荐使用 **顶层简化 `mcp:` 块 + `endpoints`** 方式配置（v1.9+ 特性）。这种方式：
- ✅ 每个上游 MCP 服务器拥有独立路径（如 `/api-tools`、`/db-tools`）
- ✅ 端点级 `policies.requestHeaderModifier` 支持注入认证头（每端点仅一个 target，令牌互不串用）
- ✅ 后台 UI 的 **MCP > Servers** 页面直接管理，修改自动保存（file 模式）
- ✅ 支持 docker 容器别名（同网络内免 TLS，如 `http://my-mcp-service:8080/mcp`）

```yaml
# yaml-language-server: $schema=https://agentgateway.dev/schema/config
gateways:
  default:
    port: 4000
  mcp:                # MCP 流量网关
    port: 3000
    # 入站认证：要求客户端携带 Authorization: Bearer <MCP_API_KEY>
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_MCP_API_KEY>  # 明文或 ${MCP_API_KEY} 环境变量引用
mcp:
  gateways: mcp               # 必须设置（endpoints 验证规则要求）
  endpoints:
  # 每个上游 MCP 服务器一个端点，独立路径
  - path: /api-tools           # 客户端连接 http://<host>:3000/api-tools
    targets:
    - name: api-tools
      mcp:
        host: https://api.example.com/mcp   # 必须完整 URL（含路径）
    policies:
      requestHeaderModifier:
        set:
          Authorization: Bearer <YOUR_API_TOKEN>  # 转发前覆盖认证头
  - path: /db-tools
    targets:
    - name: db-tools
      mcp:
        host: https://database.example.com/mcp
    policies:
      requestHeaderModifier:
        set:
          Authorization: Bearer <YOUR_DB_TOKEN>
  - path: /local-tools              # 本机 docker 容器示例
    targets:
    - name: local-tools
      mcp:
        host: http://my-mcp-service:8080/mcp  # 同网络容器别名，免 TLS
    policies:
      requestHeaderModifier:
        set:
          Authorization: Bearer <YOUR_LOCAL_TOKEN>
```

#### endpoints 配置要点

1. **`mcp.gateways` 必须设置**：`endpoints` 验证规则要求明确指定挂载的网关（否则启动报错 `mcp.endpoints requires mcp.gateways`）。
2. **path 验证规则**：
   - 必须以 `/` 开头，不能是 `/`
   - 路径不能重复、不能重叠、不能与内置路径（`/mcp`、`/sse`）冲突
   - 每个 path 对应一个独立的 MCP 端点
3. **`mcp.host` 必须是完整 URL**（含路径，如 `https://api.example.com/mcp`）。拆成 `host` + `path` 两字段会报错 `if port or path is set, both must be set; otherwise, use only host`。
4. **认证头注入**：端点级 `policies.requestHeaderModifier.set` 在转发前覆盖 `Authorization` 头，将上游令牌发往对应后端；每端点仅一个 target 时令牌不会串用。
5. **docker 容器别名**：同一 Docker 网络内的容器可直接用容器名作为 host（如 `http://my-mcp-service:8080/mcp`），无需 TLS 且延迟更低。
6. **令牌管理**：
   - 推荐明文写入配置文件（便于 UI 直接编辑）
   - 或使用 `${VAR}` 环境变量引用（需在 `.env` 中定义，缺失会启动失败：`error looking key 'VAR' up`）
7. **入站认证**：`gateways.mcp.apiKey` 配置后，客户端必须携带 `Authorization: Bearer <MCP_API_KEY>`（入站密钥），与上游令牌互不干扰。

#### MCP endpoint URL 配置（反向代理场景）

**问题**：若部署在反向代理（Nginx/Traefik/Caddy）后，且使用 CDN（如 Cloudflare），MCP endpoint URL 可能与实际可达地址不符：

- ❌ `https://your-domain.com:3000/xxx` — CDN 不代理非标准端口
- ❌ `http://your-domain.com:3000/xxx` — 公网无法访问内网 3000 端口
- ✅ `https://your-domain.com/mcp/xxx` — 反向代理 443 端口并配置 MCP 路由

**解决方案**：

**方案 A：反向代理配置 MCP 路由（推荐）**

在反向代理（Nginx 示例）中添加 MCP 路由：

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # 现有 LLM/UI 路由
    location / {
        proxy_pass http://<GATEWAY_INTERNAL_IP>:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 新增 MCP 路由（注意路径前缀）
    location /mcp/ {
        proxy_pass http://<GATEWAY_INTERNAL_IP>:3000/;  # 注意尾部斜杠：去除 /mcp 前缀
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE/streaming 关键配置
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }
}
```

配置后 MCP endpoint URL：`https://your-domain.com/mcp/api-tools`

然后在 UI Client Setup 中设置默认值：

```yaml
ui:
  clientSetup:
    mcp:
      baseUrl: https://your-domain.com/mcp  # UI 生成 snippet 时使用此前缀
```

**方案 B：Cloudflare Tunnel（无需开放端口）**

使用 Cloudflare Tunnel 安全暴露内网服务：

```bash
# 安装 cloudflared
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 \
  -o /usr/local/bin/cloudflared && chmod +x /usr/local/bin/cloudflared

# 创建 Tunnel（需 Cloudflare Zero Trust 账号）
cloudflared tunnel login
cloudflared tunnel create agentgateway-mcp

# 配置路由
cloudflared tunnel route dns agentgateway-mcp mcp.your-domain.com

# 运行配置
cat > ~/.cloudflared/config.yml <<EOF
tunnel: agentgateway-mcp
credentials-file: /root/.cloudflared/<TUNNEL-ID>.json
ingress:
  - hostname: mcp.your-domain.com
    service: http://localhost:3000
  - service: http_status:404
EOF

cloudflared tunnel run agentgateway-mcp
```

MCP endpoint URL：`https://mcp.your-domain.com/api-tools`

**方案 C：内网直接访问（临时方案）**

仅内网可达时使用：

```yaml
ui:
  clientSetup:
    mcp:
      baseUrl: http://<GATEWAY_INTERNAL_IP>:3000
```

MCP endpoint URL：`http://<GATEWAY_INTERNAL_IP>:3000/api-tools`（仅内网）

#### 验证方法

配置完成后，向端点发送 MCP initialize 请求验证：

```bash
curl -sS -w '\nHTTP %{http_code}\n' -X POST https://your-domain.com/mcp/api-tools \
  -H "Authorization: Bearer <YOUR_MCP_API_KEY>" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"0"}}}'
```

**注意**：
- `Accept` 头必须同时包含 `application/json` 和 `text/event-stream`（否则返回 406）
- 返回 `HTTP 200` 及上游 `serverInfo` 即配置成功
- `401 invalid_token` = 路由与认证头注入已生效但上游令牌无效
- `404 route not found` = 路由未被加载（检查配置文件挂载与 `mcp.gateways` 设置）

#### 客户端接入

MCP 客户端（Claude Desktop、Claude Code、Cursor 等）配置示例：

```json
{
  "mcpServers": {
    "api-tools": {
      "url": "https://your-domain.com/mcp/api-tools",
      "headers": {
        "Authorization": "Bearer <YOUR_MCP_API_KEY>"
      }
    },
    "db-tools": {
      "url": "https://your-domain.com/mcp/db-tools",
      "headers": {
        "Authorization": "Bearer <YOUR_MCP_API_KEY>"
      }
    }
  }
}
```

客户端只需配置入站密钥 `<YOUR_MCP_API_KEY>`，上游令牌由网关统一持有，无需在客户端暴露。

---

## API Key 管理（LLM 与 MCP 认证）

Agentgateway 支持为不同服务配置独立的 API Key，实现细粒度的访问控制。理解 Key 的作用域对安全管理和客户端配置至关重要。

### API Key 作用域概览

| 配置位置 | 作用范围 | 典型场景 |
|---|---|---|
| `llm.policies.apiKey` | 仅 LLM 流量（4000 端口） | LLM 客户端独立密钥 |
| `mcp.policies.apiKey` | 仅 MCP 流量（3000 端口） | MCP 客户端独立密钥 |
| `gateways.<name>.apiKey` | 该网关的所有流量 | 网关级统一认证 |
| `ui.policies.apiKey` | 仅管理 UI | UI 登录密钥 |

**关键原则**：配置在哪个块，就只影响该块的流量。LLM 密钥默认不能用于 MCP，反之亦然。

### 方案 A：服务隔离（推荐，安全最佳实践）

为 LLM 和 MCP 配置**独立密钥**，泄露时影响范围有限，便于独立轮换：

```yaml
# yaml-language-server: $schema=https://agentgateway.dev/schema/config
gateways:
  default:
    port: 4000      # LLM/UI 网关
  mcp:
    port: 3000
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_MCP_INBOUND_KEY>      # MCP 入站密钥
        metadata:
          name: mcp-client
      - key: <YOUR_MCP_CI_KEY>            # MCP CI/CD 密钥
        metadata:
          name: mcp-ci
          env: production

llm:
  gateways: default
  policies:
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_LLM_CLIENT_KEY>        # LLM 客户端密钥
        metadata:
          name: llm-client
          role: user
      - key: <YOUR_LLM_ADMIN_KEY>         # LLM 管理员密钥
        metadata:
          name: llm-admin
          role: admin
  models:
  - name: "*"
    provider: openAI
    params:
      apiKey: ${OPENAI_API_KEY}
```

**客户端配置示例**：

```json
// LLM 客户端（如 ChatGPT UI、LangChain）
{
  "api_key": "<YOUR_LLM_CLIENT_KEY>",
  "base_url": "https://your-domain.com/v1"
}

// MCP 客户端（如 Claude Desktop、Cursor）
{
  "mcpServers": {
    "api-tools": {
      "url": "https://your-domain.com/mcp/api-tools",
      "headers": {
        "Authorization": "Bearer <YOUR_MCP_INBOUND_KEY>"
      }
    }
  }
}
```

**优点**：
- ✅ 安全隔离：一个密钥泄露不影响其他服务
- ✅ 独立轮换：可单独更换 LLM 或 MCP 密钥
- ✅ 权限细分：通过 metadata 区分用户/管理员/CI 角色
- ✅ 审计友好：访问日志可区分来源服务

### 方案 B：共享密钥（简化配置）

若希望**同一密钥同时用于 LLM 和 MCP**，在网关级别统一配置：

```yaml
gateways:
  default:
    port: 4000
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_SHARED_KEY>    # 网关级密钥，LLM 和 UI 共享
        metadata:
          name: shared-client
  mcp:
    port: 3000
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_SHARED_KEY>    # 同一密钥，MCP 也接受
        metadata:
          name: shared-client

llm:
  gateways: default
  # 不在 llm.policies 重复配置，继承网关级别
  models: [...]

mcp:
  gateways: mcp
  # 不在 mcp.policies 重复配置，继承网关级别
  endpoints: [...]
```

**客户端配置**（同一密钥用于所有服务）：

```bash
# LLM 请求
curl -X POST https://your-domain.com/v1/chat/completions \
  -H "Authorization: Bearer <YOUR_SHARED_KEY>" \
  -d '{"model": "gpt-4", "messages": [...]}'

# MCP 请求
curl -X POST https://your-domain.com/mcp/api-tools \
  -H "Authorization: Bearer <YOUR_SHARED_KEY>" \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc": "2.0", ...}'
```

**优点**：
- ✅ 配置简单：只需管理一个密钥
- ✅ 客户端友好：无需区分服务类型

**缺点**：
- ❌ 安全风险：密钥泄露影响所有服务
- ❌ 轮换困难：更换密钥需同时更新所有客户端
- ❌ 审计模糊：无法区分请求来自 LLM 还是 MCP

**适用场景**：个人使用、内部工具、快速原型验证。

### 方案 C：混合模式（灵活平衡）

核心服务共享密钥，敏感服务独立密钥：

```yaml
gateways:
  default:
    port: 4000
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_CORE_KEY>      # 核心服务（LLM + 基础 MCP）共享
        metadata:
          name: core-service
  mcp:
    port: 3000
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_CORE_KEY>                # 基础 MCP 工具
      - key: <YOUR_SENSITIVE_MCP_KEY>        # 敏感 MCP（如数据库、支付）独立密钥
        metadata:
          name: sensitive-tools
          requireMfa: true

llm:
  gateways: default
  policies:
    apiKey:
      mode: strict
      keys:
      - key: <YOUR_CORE_KEY>  # LLM 也使用核心密钥
```

**使用场景**：
- `<YOUR_CORE_KEY>`：日常开发工具、文档查询、通用 API
- `<YOUR_SENSITIVE_MCP_KEY>`：数据库操作、支付接口、生产环境配置（需额外认证如 MFA）

### UI 中的 API Key 管理

启动服务后，在管理 UI 中可视化管理密钥：

1. **访问 UI**：`http://<GATEWAY_INTERNAL_IP>:4000/ui`（需 OIDC 登录或 apiKey）
2. **导航至**：**Access** > **API Keys**（或 **LLM** > **Virtual API Keys**）
3. **操作**：
   - **Add key**：创建新密钥，填写名称、metadata（可选）
   - **Edit key**：修改 metadata 或绑定模型权限（LLM 专属）
   - **Delete key**：删除密钥（立即生效，已建立会话可能延迟失效）
   - **View usage**：查看密钥调用统计（需启用 Analytics）

**UI 保存行为**（file 存储模式）：
- 修改自动写入 `config.yaml`（保留注释）
- 重启容器后生效：`docker compose up -d --force-recreate`
- 建议定期导出配置备份：`cp /path/to/config.yaml config.yaml.bak.$(date +%Y%m%d)`

### 密钥轮换最佳实践

**定期轮换**（建议 90 天）：

```bash
# 1. 生成新密钥
NEW_KEY=$(openssl rand -hex 32)
echo "New key: $NEW_KEY"

# 2. 临时双密钥并存（config.yaml）
llm:
  policies:
    apiKey:
      keys:
      - key: <OLD_KEY>        # 旧密钥（保留 7 天过渡期）
      - key: $NEW_KEY          # 新密钥

# 3. 通知客户端更新配置，监控旧密钥使用情况
docker logs agentgateway 2>&1 | grep "OLD_KEY" | tail -20

# 4. 过渡期后删除旧密钥
# 编辑 config.yaml 移除 <OLD_KEY>，重启服务
docker compose up -d --force-recreate
```

**紧急轮换**（密钥泄露）：

```bash
# 立即生成新密钥并替换配置，无需过渡期
NEW_KEY=$(openssl rand -hex 32)
# 编辑 config.yaml 直接替换旧密钥
# 重启服务
docker compose up -d --force-recreate

# 通知所有客户端更新，检查访问日志确认无异常调用
docker logs --since 1h agentgateway | grep "401" | head -20
```

### 常见问题排查

**Q1: MCP 客户端报 401，但密钥正确？**

检查密钥配置位置：
```bash
# 查看 MCP 网关密钥
yq '.gateways.mcp.apiKey.keys[].key' /path/to/config.yaml

# 查看 LLM 密钥（确认未误用于 MCP）
yq '.llm.policies.apiKey.keys[].key' /path/to/config.yaml
```

若 MCP 客户端误用 LLM 密钥，会返回 `401 invalid_token`。需使用 `gateways.mcp.apiKey` 中的密钥。

**Q2: 同一密钥在 LLM 可用，在 MCP 不可用？**

原因：密钥仅配置在 `llm.policies.apiKey`，未配置在 MCP 侧。

解决方案（三选一）：
1. 在 `gateways.mcp.apiKey` 添加同一密钥（方案 B）
2. 为 MCP 客户端生成专用密钥（方案 A，推荐）
3. 使用 UI 的 **Access** > **Authentication** 页面统一配置（自动写入正确位置）

**Q3: 如何限制密钥只能访问特定 MCP 端点？**

当前版本（v1.9）不支持端点级密钥过滤。变通方案：
- 为不同端点配置不同 MCP 网关（如 `mcp-public`、`mcp-private`）
- 每个网关独立 apiKey
- 客户端按密钥连接对应网关

```yaml
gateways:
  mcp-public:
    port: 3000
    apiKey:
      keys:
      - key: <PUBLIC_KEY>    # 仅访问公开工具
  mcp-private:
    port: 3001
    apiKey:
      keys:
      - key: <PRIVATE_KEY>   # 仅访问敏感工具

mcp:
  gateways: mcp-public
  endpoints:
  - path: /public-tools
    targets: [...]

# 另起一个 mcp 块配置私有端点（需多网关支持，v2.0+ 特性）
```

**Q4: 密钥 metadata 有什么用？**

metadata 可用于：
- **访问日志标注**：`docker logs agentgateway | grep "user:admin"` 快速定位管理员操作
- **后续策略匹配**：结合 CEL 策略引擎实现基于角色的访问控制（RBAC）
- **审计追踪**：`metadata.requester: "team-a"` 标识请求来源团队

```yaml
# 示例：基于 metadata 的访问控制（需配置 CEL 策略）
llm:
  policies:
    apiKey:
      keys:
      - key: <ADMIN_KEY>
        metadata:
          role: admin
    transformations:
      request:
        set:
          x-user-role: apiKey.metadata.role  # 注入到请求头供后端使用
```

### 安全建议

1. **最小权限原则**：每个客户端/服务使用独立密钥，避免共享
2. **定期轮换**：生产环境建议 30-90 天轮换一次
3. **强随机生成**：使用 `openssl rand -hex 32` 而非弱随机字符串
4. **环境变量注入**：敏感密钥通过 `${VAR}` 引用，避免明文写入版本控制
5. **访问日志监控**：定期审查 `401` 错误和异常调用模式
6. **UI 访问保护**：管理 UI 务必启用 OIDC 或强 apiKey，勿暴露到公网
7. **备份加密**：配置文件备份时使用 `gpg -c config.yaml` 加密

---

### 旧版路由级配置（不推荐，仅兼容）

<details>
<summary>点击展开旧版 routes 配置方式（v1.8 及更早版本）</summary>

对于历史配置或特殊场景，可使用路由级配置（`gateways` + `routes`）：

```yaml
gateways:
  default:
    port: 4000
  mcp:
    port: 3000
    apiKey:
      mode: strict
      keys:
      - key: ${MCP_API_KEY}
routes:
- name: api-tools-mcp
  gateways:
  - mcp
  matches:
  - path:
      pathPrefix: /api-tools
  backends:
  - mcp:
      targets:
      - name: api-tools
        mcp:
          host: https://api.example.com/mcp/
  policies:
    requestHeaderModifier:
      set:
        Authorization: "Bearer ${API_TOKEN}"
```

**注意**：
- 顶层简化 `mcp:` 块的 `targets` 不支持注入认证头，需改用路由级 `policies.requestHeaderModifier`
- 路由级配置与顶层简化 `mcp:` 块二选一，不能混用
- 后台 UI 的 MCP Servers 页面仅管理简化块，路由级配置需手动编辑文件
- 官方已推荐使用 `endpoints` 方式（v1.9+），路由级配置将逐步弃用

</details>

---

## 部署教程

### 环境变量 `.env`

项目包含 `.env` 文件用于设置系统时区及暴露端口：

```dotenv
# 时区设置
TZ=Asia/Shanghai

# 端口配置
MCP_PORT=3000
LLM_PORT=4000

# 可选：OIDC Cookie 密钥生成 (如：openssl rand -hex 32)
# 注意：ui.policies.oidc 配置了 OIDC 单点登录时此项必填，否则服务启动报
#       "OIDC_COOKIE_SECRET is required when oidc is configured"
# OIDC_COOKIE_SECRET=
```

### Docker Compose 部署

1. **基础服务配置 (`compose.yaml`)**

```yaml
---
# https://ghcr.io/agentgateway/agentgateway
services:
  agentgateway:
    container_name: agentgateway
    env_file:
      - path: ./.env
        required: false
    image: ghcr.io/agentgateway/agentgateway:latest
    ports:
      - "3000:3000"
      - "4000:4000"
    restart: unless-stopped
```

2. **本地覆盖配置 (`compose.override.yaml`)**

```yaml
---
services:
  agentgateway:
    user: 0:0
    ports: !override
      - "${MCP_PORT:-3000}:3000"
      - "${LLM_PORT:-4000}:4000"
    volumes: !override
      - ./data/data:/config
```

3. **启动服务**

```bash
docker compose up -d
```

---

## 使用与测试

### 1. 访问管理控制台 (Web UI)
服务启动后，可以通过浏览器访问管理 UI：
- 控制台地址：`http://localhost:15000/ui` （或访问网关端口 `http://localhost:4000/ui`）

### 2. 调用 LLM Chat Completions 接口
Agentgateway 提供了与 OpenAI 兼容的 `/v1/chat/completions` 接口，可以通过 `curl` 进行测试：

```bash
curl -X POST http://localhost:4000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_LLM_API_KEY>" \
  -d '{
    "model": "agnes/agnes-2.5-flash",
    "messages": [
      {"role": "user", "content": "你好，请介绍一下你自己。"}
    ]
  }'
```
