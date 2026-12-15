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

### 添加带认证头的远程 MCP 服务器

对于需要 `Authorization` 等请求头的远程 MCP 服务器（如 Claude/Cursor 客户端配置中的 `mcpServers` + `headers` 写法），agentgateway 的 MCP 目标本身不支持 `headers` 字段，需改用路由级配置（`gateways` + `routes`），通过 `requestHeaderModifier` 策略向后端注入认证头，并为每个服务器分配独立的路由路径。配置支持 `${VAR}` 环境变量替换（也支持 `${VAR:-fallback}` 默认值语法）：

```yaml
# yaml-language-server: $schema=https://agentgateway.dev/schema/config
gateways:
  default:
    port: 4000
  mcp:                # 为 MCP 流量单独定义一个网关入口
    port: 3000
    # 可选：入站认证，要求客户端携带 Authorization: Bearer ${MCP_API_KEY}
    # mode: strict 时缺失或错误即返回 401
    apiKey:
      mode: strict
      keys:
      - key: ${MCP_API_KEY}
routes:
# 每个服务器一条路由，通过 matches.path.pathPrefix 暴露独立路径
- name: simular-mcp
  gateways:
  - mcp
  matches:
  - path:
      pathPrefix: /simular
  backends:
  - mcp:
      targets:
      - name: simular
        mcp:
          host: https://mcp.box.simular.ai/mcp/   # host 必须写完整 URL（含路径）
  policies:
    requestHeaderModifier:
      set:
        Authorization: "Bearer ${SIMULAR_TOKEN}"
- name: flarum-mcp
  gateways:
  - mcp
  matches:
  - path:
      pathPrefix: /flarum
  backends:
  - mcp:
      targets:
      - name: flarum
        mcp:
          host: https://forum.idev.top/mcp/
  policies:
    requestHeaderModifier:
      set:
        Authorization: "Bearer ${FLARUM_TOKEN}"
```

要点：

- **不要用顶层简化 `mcp:` 块**：其 `targets` 不支持注入认证头；路由级配置与顶层简化 `mcp:` 块二选一，不能混用。
- **不要用已弃用的 `binds`**：schema 中 `binds` 已标记为 Deprecated，且与 `gateways:` 块共存时会被静默忽略，推荐使用官方推荐的 `gateways` + `routes` 组合。
- **`mcp.host` 必须是完整 URL**（如 `https://forum.idev.top/mcp/`）。若把路径拆成 `host` + `path` 两个字段，会报 `if port or path is set, both must be set; otherwise, use only host` 启动错误。
- **路由必须挂到网关**：`routes[].gateways` 指定网关名；若不指定则默认挂到名为 `default` 的网关（示例中为 4000 端口）。为 MCP 流量单独开 3000 端口时，需在 `gateways` 下新增网关（如 `mcp`）并把路由挂到它，否则该端口不会有监听。
- **认证头注入**：`policies.requestHeaderModifier.set` 会替换同名请求头，将令牌发往对应后端；令牌通过环境变量注入，避免明文写入配置。
- **环境变量缺失会启动失败**：`${VAR}` 引用的环境变量不存在时，agentgateway 直接报 `error looking key 'VAR' up: environment variable not found` 并反复重启。Docker Compose 部署时需在 `.env` 中添加 `MCP_API_KEY=`、`SIMULAR_TOKEN=`、`FLARUM_TOKEN=`，经由 `env_file` 传入容器。
- **UI 配置了 OIDC 时必须提供密钥**：`ui.policies.oidc` 存在时要求环境变量 `OIDC_COOKIE_SECRET`（`openssl rand -hex 32` 生成），否则启动报 `OIDC_COOKIE_SECRET is required when oidc is configured`。
- **入站认证（保护 MCP 端点）**：默认情况下知道地址即可调用 MCP 路由。在网关上加 `apiKey` 策略（`mode: strict`）后，客户端必须在 `headers` 中携带 `Authorization: Bearer <MCP_API_KEY>`，缺失或错误返回 `401`。入站密钥与转发上游的认证头互不干扰：`requestHeaderModifier.set` 会先用上游令牌覆盖 `Authorization` 头再转发。如需多个客户端独立密钥，在 `keys` 列表下追加多行 `key` 即可。
- **客户端连接**：MCP 客户端分别连接 `http://<host>:3000/simular` 与 `http://<host>:3000/flarum`，并在 `headers` 中携带入站密钥 `Authorization: Bearer ${MCP_API_KEY}`；上游令牌由网关统一持有，客户端无需再配置上游的 `headers`。

验证方法：重启服务后，向路由发送一次 MCP initialize 请求，返回 `HTTP 200` 及上游 `serverInfo` 即配置成功；若返回 `401 invalid_token` 说明路由与认证头注入已生效但令牌本身无效，需检查上游令牌；`404 route not found` 则说明路由未被加载（多为配置文件未被容器读取或 `binds` 被忽略）：

```bash
curl -sS -w '\nHTTP %{http_code}\n' -X POST http://localhost:3000/flarum \
  -H "Authorization: Bearer ${MCP_API_KEY}" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"0"}}}'
```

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
