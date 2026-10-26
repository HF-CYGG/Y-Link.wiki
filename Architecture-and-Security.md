# 架构与安全

本页概述 Y-Link 的运行时结构与安全边界，依据 `main` 分支 v1.5.70.17。实现细节与调参说明见仓库 `docs/project-context/` 下的 40 系列文档。

---

## 1. 仓库结构

```text
Y-Link
├─ src/             前端源码（管理端与客户端共用一个 Vue 应用）
├─ backend/         后端源码（Express + TypeORM）
│  ├─ src/routes/   REST 路由
│  ├─ src/services/ 业务服务
│  ├─ src/entities/ TypeORM 实体
│  ├─ sql/          MySQL 增量迁移脚本
│  └─ scripts/      后端验证脚本
├─ apps/mobile/     Expo Mobile 工程（根 npm workspace）
├─ packages/        @ylink 跨端共享包
├─ docker/          Nginx 配置与 onebox 入口脚本
├─ docs/            使用与运维文档、项目上下文文档
├─ scripts/         构建、验证、部署辅助脚本
└─ compose*.yml / Dockerfile*   各种部署编排与镜像
```

模块与入口速查：[模块职责地图](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E6%A8%A1%E5%9D%97%E8%81%8C%E8%B4%A3%E5%9C%B0%E5%9B%BE.md)、[前端页面与共享层接入规范](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E5%89%8D%E7%AB%AF%E9%A1%B5%E9%9D%A2%E4%B8%8E%E5%85%B1%E4%BA%AB%E5%B1%82%E6%8E%A5%E5%85%A5%E8%A7%84%E8%8C%83.md)、[后端路由服务事务审计规范](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E5%90%8E%E7%AB%AF%E8%B7%AF%E7%94%B1%E6%9C%8D%E5%8A%A1%E4%BA%8B%E5%8A%A1%E5%AE%A1%E8%AE%A1%E8%A7%84%E8%8C%83.md)。

---

## 2. 后端启动与装配

启动顺序（见 [41 后端启动、路由装配与健康检查](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/41-%E5%90%8E%E7%AB%AF%E5%90%AF%E5%8A%A8%E3%80%81%E8%B7%AF%E7%94%B1%E8%A3%85%E9%85%8D%E4%B8%8E%E5%81%A5%E5%BA%B7%E6%A3%80%E6%9F%A5.md)）：

1. 准备运行时数据库上下文（环境变量，或管理端迁移写入的运行时覆盖）；
2. 初始化数据源，安装数据库策略与事务协调器（SQLite 为有界单写队列，MySQL 为连接池等待保护）；
3. 初始化数据库结构、迁移旧上传引用；
4. 确保默认管理员、默认系统配置、默认通知规则；
5. 启动 HTTP 服务并执行启动自检。

启动预检或数据库初始化失败时，不会退回“半启动”的普通应用，而是只启动独立的救援控制面：`/health` 返回 `503` 与 `status=RESCUE`，业务路径统一返回维护响应。

`/health` 是公开接口，只返回 `status`（`UP` / `RESCUE`）与脱敏的维护态，不暴露数据库模式。要确认实际数据库，请使用管理员接口 `GET /api/data-maintenance/database/performance` 与 `GET /api/data-maintenance/db-migration/runtime-override`。

**路由挂载顺序**（`backend/src/app.ts`）：公共安全头 → 上传静态资源 → `/api/database-rescue` → 维护写屏障 → `/health` → 过载削峰 → 公开入口（`/api/auth`、`/api/client-auth`、`/api/v1/mobile-auth`、`/api/client-feedback`、`/api/o2o`）→ 其余 `/api/*` 统一经过 `requireAuth` 与 `requireAdminCsrf` → 各业务路由。

---

## 3. 认证、会话与 CSRF

- **管理端**：优先读取 HttpOnly Cookie，其次兼容 Bearer；**不接受** URL query 中的 token。Cookie 会话下的非安全方法请求必须带与会话派生值一致的 CSRF 头，否则返回 403（`ADMIN_CSRF_MISSING` / `ADMIN_CSRF_MISMATCH`）。
- **客户端**：无 `Authorization` 时读取客户端 Cookie；一旦带了 `Authorization` 头就独占认证决策，不会回退 Cookie。
- **会话时效**：管理端有绝对时效 `AUTH_TOKEN_TTL_HOURS` 与空闲超时 `AUTH_SESSION_IDLE_TIMEOUT_MINUTES`（默认 720 分钟，`0` 关闭）；页面可见时每 60 秒心跳续期。
- **同源策略**：`/api/*` 按 Fetch Metadata 拒绝跨站请求；前端与接口必须同源部署。
- **缓存**：所有 `/api/*` 与 `/health` 默认 `Cache-Control: no-store`。

### 管理端两步验证与通行密钥

- 所有管理端账号可**自愿**开启密码登录第二因素：TOTP 动态码、恢复码，或 WebAuthn 安全密钥。
- 也可绑定“直接登录”的通行密钥（passwordless）。该能力需设置 `AUTH_WEBAUTHN_ENABLED=true` 并配置 `AUTH_WEBAUTHN_RP_ID`、`AUTH_WEBAUTHN_RP_NAME`、`AUTH_WEBAUTHN_ORIGINS`，且必须通过固定域名的 HTTPS 访问（`localhost` 例外）。
- TOTP 要求服务器时间与 NTP 同步。
- 应急重置：管理员可重置他人（不能重置自己）；服务器本地可执行 `admin-mfa-reset-cli`，详见 Troubleshooting 与 [51 本地联调与部署模式](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/51-%E6%9C%AC%E5%9C%B0%E8%81%94%E8%B0%83%E4%B8%8E%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F.md)。

---

## 4. 权限模型

- 角色只是兜底，多数接口以**权限点**为主，如 `products:manage`、`inventory:operate`、`stocktake:approve`、`users:deactivate`。
- 高风险接口（账号注销/永久删除、数据库迁移、JSON 全量导入等）叠加 `admin` 角色。
- 所有会写数据库的管理端事务遵循统一锁序：先锁定并复核操作账号，再按稳定顺序锁业务对象，避免账号停用后旧请求继续落库。
- 前端权限显隐仅是体验兜底，最终决定权在后端路由中间件；路由权限由 `task2:route-contract:verify` 守卫。

---

## 5. 风控、限流与过载保护

| 层级 | 机制 |
| --- | --- |
| Nginx 边缘 | 按 IP 的登录区（12 次/分）、验证码区（30 次/分）、敏感匿名区（30 次/分）、`/api/` 通用区限流；每 IP 在途请求上限；分入口请求体上限。超限返回 JSON 429 / 413 |
| 登录风控 | 按规范账号主体计数的失败锁定；全站撞库态势触发后强制图形验证码；IPv6 按 /64 聚合来源 |
| 发码频控 | 所有手机/邮箱发码入口共用每 IP、每目标、每账号的次数上限 |
| 并发闸门 | 密码派生（scrypt）、商品图处理、验证码渲染、匿名认证入口都有并发与排队上限，超出返回 503 + `Retry-After` |
| 过载削峰 | 按事件循环延迟与 SQLite 写队列占用分级，必要时拒绝匿名认证、新建 SSE、导出与读请求；已登录写请求、`/health`、救援面不削峰 |
| 会话保险丝 | 按会话令牌的令牌桶，超出返回 429 `SESSION_RATE_LIMITED` |

密码策略：新设或修改密码需 8–64 位并同时含字母和数字，另有常见弱口令黑名单；存量密码照常登录。

容量型 DDoS 必须由上游 CDN/高防承担，单机限流只能削减单一来源的洪水。

---

## 6. 审计

- 登录、越权拦截、订单与出库、入库、商品与库存、客服、通知、用户与权限、系统配置、数据维护等关键动作写入审计日志，并按业务类别与重要程度（高风险/重要/常规/一般）归类。
- 登录类原始输入不会原样落审计，未解析为真实账号的输入只记录掩码与指纹。
- 批量数据导出（审计 CSV、报表、库存流水、商品）成功后留痕，只记录筛选条件与行数，不含导出内容。
- 任何审计、日志与错误提示不得出现密码、Token、Cookie、Webhook 密钥路径等敏感值。

---

## 7. 上传与出站请求安全

- Nginx 只直出公开商品图 `/uploads/products/`；客户私有附件（`client-feedback`）与临时目录绝不由 Nginx 按磁盘路径直出，只能经鉴权接口读取。
- 上传文件做大小、类型校验与重编码；Excel 导入先做解压体积预检（条目与解压总量上限，拒绝 ZIP64 与加密包）。
- 通知外发 URL、Webhook、验证码网关等第三方地址一律视为不可信输入，必须做协议、域名与内网地址校验，并校验 DNS 与重定向。
- 永久删除类操作必须通过服务端配置的永久删除密码校验，所有入口共享口令失败额度，不允许前端本地比对。

---

## 8. 数据加密与密钥

- 验证码网关模板、飞书 Webhook 与签名密钥等可逆密钥类配置落库使用 AES-256-GCM 加密。
- 加密主密钥位于数据目录 `secrets/data-encryption.key`，首次启动自动生成。**备份数据库时必须同时备份该文件**；缺少配套密钥时服务会以 `DATA_ENCRYPTION_KEY_MISSING` 进入救援模式，而不是生成新密钥。
- 多个后端实例共用一个 MySQL 时，改用 `Y_LINK_DATA_ENCRYPTION_KEY` 注入同一密钥。

---

## 9. 代理与 HTTPS

- `Y_LINK_TRUST_PROXY` 只填 Node 的直接反向代理 IP/CIDR，不能填布尔值、跳数或 `0.0.0.0/0`。
- 公网 HTTPS 部署应由边缘真实终止 TLS，并按需设置 `Y_LINK_FORCE_SECURE_COOKIES=true` 与 `Y_LINK_HSTS_MAX_AGE_SECONDS`。
- 救援接口只接受可信 HTTPS，或没有任何转发头的真实本机连接；普通局域网 HTTP 不得开放救援凭证。

更完整的安全说明见 [42 权限、Cookie、CSRF、审计与上传安全](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/42-%E6%9D%83%E9%99%90%E3%80%81Cookie%E3%80%81CSRF%E3%80%81%E5%AE%A1%E8%AE%A1%E4%B8%8E%E4%B8%8A%E4%BC%A0%E5%AE%89%E5%85%A8.md)、[Web 安全加固与数据库救援操作](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Web%E5%AE%89%E5%85%A8%E5%8A%A0%E5%9B%BA%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%BA%93%E6%95%91%E6%8F%B4%E6%93%8D%E4%BD%9C.md) 与 [Web 安全加固验收记录](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Web%E5%AE%89%E5%85%A8%E5%8A%A0%E5%9B%BA%E9%AA%8C%E6%94%B6%E8%AE%B0%E5%BD%95.md)。
