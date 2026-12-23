# acmecast

[Office Web][1] - [Source][2] - [Docker Image][3] - [Document][4]

---

> [acmecast][1] 是一个 SSL 证书自动签发与部署系统：以 ACME 协议向 Let's Encrypt（或自建 CA）申请证书，按流水线自动完成 DNS 挑战、证书入库与部署到本地/远程目标，并通过 cron 或到期扫描自动续期，提供带鉴权的 REST API 与前端控制台。

[1]:https://github.com/jetsung/acmecast
[2]:https://github.com/jetsung/acmecast
[3]:https://ghcr.io/jetsung/acmecast
[4]:https://acmecast.gcli.cn

**功能概述**：
 - 证书自动签发：ACME DNS-01 挑战，支持 Let's Encrypt 与自建 CA
 - 流水线编排：证书申请、入库、部署（SSH / S3 / WebDAV / 云 API 等目标）按步骤自动执行
 - 自动续期：cron 定时触发或到期扫描（剩余有效期低于阈值自动触发），重复触发自动去重
 - 凭据管理：DNS 提供商 / ACME 账号 / 部署目标 / 通知渠道凭据 AES-256-GCM 静态加密存储
 - Web 控制台：仪表盘、证书管理、流水线、运行历史、凭据、调度（React SPA，与 API 同源）
 - REST API + OpenAPI 文档（`/swagger-ui`）；JWT 鉴权，登录失败锁定

## 首次使用

```bash
mkdir -p data && chmod 0777 data   # 容器以 uid 65532 运行，data 目录需可写
docker compose up -d
```

`.prod.env` 中须配置两把必需密钥与管理员口令哈希（生成方式）：

```bash
# 密钥（务必妥善保存：更换加密密钥会使已存凭据无法解密）
openssl rand -base64 48   # ACMECAST_JWT_SECRET
openssl rand -base64 32   # ACMECAST_CREDENTIAL_KEY

# 管理员口令哈希（取输出第一行）
docker run --rm ghcr.io/jetsung/acmecast:latest hash-password --password '你的口令'
```

打开 `http://localhost:8080` 登录控制台；API 交互文档在 `http://localhost:8080/swagger-ui`，健康检查 `curl http://localhost:8080/healthz`。

## 配置

全部通过 `ACMECAST_*` 环境变量配置（合并优先级：内置默认 < `config.toml` < 环境变量），完整清单见 [.env](./.env)（除 `TZ` 外全部注释，按需取消注释）。部署前必须核对的三项：

| 环境变量 | 说明 |
| --- | --- |
| `ACMECAST_JWT_SECRET` | 必填，访问令牌 HS256 签名密钥，缺失启动失败 |
| `ACMECAST_CREDENTIAL_KEY` | 必填，凭据 AES-256-GCM 静态加密密钥；**更换后已存凭据无法解密** |
| `ACMECAST_ADMIN_PASSWORD_HASH` | 管理员口令 Argon2 哈希；未配置则服务可启动但无人能登录 |

数据目录 `/data` 是全部持久化状态（`acmecast.db`、自动生成的 `config.toml`、`certs/` 证书与私钥），备份该目录即可完整迁移；凭据密文在数据库中、加密密钥只在环境变量——**密钥与数据目录须分开保管**。

### 数据库（可选）

默认使用数据目录下 SQLite，零配置；切换 PostgreSQL / MySQL 时自建对应服务并设置 `ACMECAST_DATABASE_URL`（启动时自动执行版本化迁移）：

```ini
# .prod.env
ACMECAST_DATABASE_URL='postgres://user:pass@postgres:5432/acmecast'
```

### 可选 Redis / Valkey 缓存

设置 `ACMECAST_REDIS_URL` 后加速执行历史与实时日志查询；未配置时直写数据库，无需额外组件。

## 已知限制

- SSH 部署目标未接入 known_hosts，主机指纹暂不校验；
- HTTP-01 挑战仅有材料计算能力，无投放通道，申请步骤请使用 DNS-01；
- 登录失败限流为进程内计数，多副本部署需在反向代理层另行防护。
