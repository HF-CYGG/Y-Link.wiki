# Troubleshooting

常见问题按“现象 → 原因 → 处理”整理，依据 `main` 分支 v1.5.70.17。排查时先看 `/health`，再看容器日志。

---

## 一、启动与部署

### 1. 容器拒绝启动：`INIT_ADMIN_PASSWORD is required` / `refusing insecure INIT_ADMIN_PASSWORD=...`

- 原因：未配置初始管理员密码，或使用了被禁用的弱默认密码。
- 处理：在容器环境变量中添加私有强密码（建议至少 8 位，含字母与数字）。日志显示 `initialized=false` 表示库里已有管理员，属正常。

### 2. 打开页面显示 `Welcome to nginx!`

- 原因：旧容器或旧镜像残留。
- 处理：删除旧容器，重新拉取 onebox 镜像并重建。

### 3. 前端正常但接口 502

排查顺序：

1. `docker compose ... ps`
2. `docker compose ... logs --tail=200 backend`
3. 检查 `DB_*` 环境变量
4. 检查后端 `/health`

### 4. 商品图片 404

- 原因：未挂载或未保留 `/app/uploads`。
- 处理：增加 `/app/uploads` 的读写持久化挂载。

### 5. 日志时间显示 `+0000` 或 `Z`

- 原因：容器未配置时区，或仍在使用旧镜像。
- 处理：添加 `TZ=Asia/Shanghai`，拉取新镜像并重建。时钟校准要在宿主机执行 `timedatectl set-timezone Asia/Shanghai` 与 `timedatectl set-ntp true`。

### 6. 日志里的 IP 总是 `10.255.0.1` 之类的网关地址

- 原因：容器只看到 Docker/1Panel 的上一跳地址。
- 处理：确认反向代理传递 `X-Forwarded-For`，并使用新版镜像。访问日志同一行保留 `proxy / xff / real`，`xff="-"` 说明上游没有传真实 IP。

### 7. 修改环境变量后不生效

- 原因：普通 `docker restart` / `docker compose restart` 不会更新容器环境。
- 处理：按原项目名、`--env-file` 与所有 `-f` 文件重新创建应用容器，例如 `docker compose --env-file .env -f compose.onebox.yml up -d --no-deps --force-recreate ylink`；不要使用 `down -v`。

### 8. Docker 构建报错：找不到 `run-frontend-build.mjs`

- 现象：`Cannot find module '/app/scripts/run-frontend-build.mjs'`。
- 原因：前端 Docker 构建阶段未复制 `scripts/` 目录。
- 处理：确认 `Dockerfile` 中包含 `COPY scripts ./scripts`。

### 9. 构建时报 Docker Hub `429 Too Many Requests`

- 原因：构建平台匿名拉取基础镜像被限流。
- 处理：默认 Dockerfile 已使用公开镜像源；仍受限时设置构建参数 `Y_LINK_NODE_IMAGE` 指向私有 Node 20 bookworm-slim 镜像。

---

## 二、数据库与救援模式

### 10. `/health` 返回 503 且 `status=RESCUE`

- 原因：启动预检、数据库初始化或迁移切换失败，应用进入救援控制面。
- 处理：保留运行时目录、任务、marker 与 override 文件；在可信 HTTPS 或容器本地按 [救援操作说明](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Web%E5%AE%89%E5%85%A8%E5%8A%A0%E5%9B%BA%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%BA%93%E6%95%91%E6%8F%B4%E6%93%8D%E4%BD%9C.md) 使用任务凭证。**不要**手工删除 override、maintenance、cutover 或恢复意图文件，也不要部署旧程序碰运气。
- 注意：启动日志中的 `DATABASE_STARTUP_FAILED` 是通用错误码，多数配置或运行时异常都会归到它，不能据此认定数据库损坏，先核对环境变量与容器是否已重建。

### 11. 启动报 `DATA_ENCRYPTION_KEY_MISSING`

- 原因：只恢复了数据库，缺少配套的 `secrets/data-encryption.key`。
- 处理：恢复该密钥文件后重启，**不会**自动生成替代密钥。以后备份数据库时同时备份数据目录下的密钥。分体 MySQL 部署也要持久化后端 `/app/data`，否则重建容器会生成新密钥，已保存的验证码网关与飞书配置需重新录入。

### 12. MySQL 模式无法连库

排查：

- `DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME` 是否正确；
- 云数据库安全组是否放行；
- 库字符集是否 `utf8mb4`；
- 非可信内网是否需要 `DB_SSL_MODE=verify-full`。

### 13. 外置 MySQL 首启提示缺表，或启动自检提示缺少 `business_sequence`、幂等列、Outbox 索引

- 原因：启动契约主动阻断。
- 处理：空库可在隔离首次启动阶段**临时**启用 `DB_SYNC=true`（成功后改回 `false`）；存量库只能备份、停止所有应用与通知 Worker 后，按编号补跑缺失的增量脚本（如 `035`、`036`），不要开启实体同步绕过。

### 14. 切到 MySQL 后行为还像 SQLite

- 处理：用管理员接口确认实际生效的数据库与运行时覆盖，不要用 `.env` 或公开 `/health` 推断。

### 15. 自动迁移接口提示未启用 / 迁移后容器没有重启

- 未启用：检查 `Y_LINK_AUTOMATIC_DB_MIGRATION_ENABLED=true` 是否注入 onebox，不要随意开放给普通分体后端。
- 没重启：检查 onebox 是否保留退出码 `75`，并确认部署平台的重启策略没有设为 `no`。

### 16. 迁移预检报错 1419 / 提示缺少 `TRIGGER` 权限

- 原因：MySQL 开启二进制日志且 `log_bin_trust_function_creators=0`，普通账号无法创建触发器。
- 处理：内置 `compose.onebox.mysql.yml` 已开启该参数（拉取新 compose 后重建 mysql 容器，数据卷保留）；外置或云 MySQL 由 DBA 执行 `SET PERSIST log_bin_trust_function_creators = 1`，并给迁移账号授予目标库 `TRIGGER` 权限。

### 17. SQLite 偶发锁、写入变慢

- 排查：看 `GET /api/data-maintenance/database/performance` 中 `writeCoordinator` 的队深、拒绝与超时，再看业务事务是否过大、是否绕开受支持的事务 API、数据库是否位于本地持久化磁盘。持续升高应迁移 MySQL。

---

## 三、认证、访问与限流

### 18. 接口返回 `429`（`EDGE_RATE_LIMITED` / `SESSION_RATE_LIMITED`）或 `503`（`SERVER_OVERLOADED`）

- 原因：边缘限流、会话保险丝或过载削峰生效。
- 处理：校园网等大量用户共用出口 IP 时，按实际并发调大 Nginx 的通用限流 rate/burst 与 `limit_conn`；`503 + Retry-After` 表示系统自保，稍后重试。容量型 DDoS 需上游 CDN/高防承担。

### 19. 上传大于 1MB 的图片或导入文件被拒（`413`）

- 原因：Nginx 请求体上限。商品图上传、反馈附件、商品导入、教职工名录导入已放宽到 11m（略高于后端 10MB 文件上限），默认入口为 1m，认证入口为 64k。
- 处理：确认使用新版 Nginx 配置；修改配置后运行 `node scripts/verify-web-edge-security.mjs`。

### 20. 启用 WebAuthn 后应用进入 503 救援态，或日志提示 `AUTH_WEBAUTHN_ORIGINS 必须是 JSON 字符串数组`

- 原因：在 1Panel 表单中给 `AUTH_WEBAUTHN_ORIGINS` 的值多写了外层单引号，或给 JSON 双引号加了转义反斜杠。
- 处理：1Panel 表单里直接填 `["https://erp.example.com"]`（替换为实际域名）；只有写入 Compose 使用的 `.env` 文件时才加外层单引号。Origin 的主机必须与 `AUTH_WEBAUTHN_RP_ID` 完全一致，公网使用 HTTPS（仅 `localhost` 可用 HTTP）。修改后需重新创建容器，再检查 `/api/auth/webauthn/capabilities` 中 `data.enabled` 为 `true`。

### 21. 管理端 TOTP 动态码总是错误

- 原因：服务器时间未与 NTP 同步（动态码只允许 ±1 个 30 秒时间步漂移）。
- 处理：先校准宿主机时间。

### 22. 唯一管理员丢失认证器且恢复码用尽

- 在后端运行目录（容器内 `/app/backend`）执行：

  ```bash
  node dist/runtime/admin-mfa-reset-cli.js <用户名>
  ```

  本地开发使用 `npm --prefix backend run admin-mfa:reset -- <用户名>`。该命令只清除该账号的第二因素策略与凭据并吊销会话，保留 `passwordless` 直接登录凭据，并写审计。

### 23. 短信验证码收不到

| 现象 | 处理 |
| --- | --- |
| 管理端“访问凭据”或“核验 HMAC”显示未配置 | 检查变量名与值是否完整，确认填在后端容器而非前端，并重启容器 |
| `403` 或无权调用 API | 确认运行中的 AccessKey 属于已授权的 RAM 用户 |
| 发送成功但手机未收到 | 检查签名与模板是否来自同一 PNVS 配置、测试手机号是否已绑定、账户余额与发送记录 |
| MNS 回执显示配置异常 | 初次使用保持 `ALIYUN_DYPNS_MNS_ENABLED=false` |

---

## 四、本地开发与验证

### 24. 本地启动成功但页面数据不对

- 先看 `npm run local:dev` 输出的数据库摘要与来源，再确认运行时覆盖。

### 25. 验证命令在本机直接失败

- 先看输出属于 Docker CLI 缺失、Compose v2 缺失还是 daemon 未启动；这三类都是真实阻断，不能当作通过。
- 部分后端验证脚本在已有本地开发 SQLite 库上会被启动回填阻断，跑脚本前改用独立临时数据库。
- `verify:db:concurrency` 默认用 Docker 拉起 MySQL 8.4，无 Docker 时可提供 `VERIFY_DB_CONCURRENCY_MYSQL_*` 连接到自备 MySQL。

---

## 仍未解决？

先查阅 [项目上下文文档索引](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/00-%E9%A1%B9%E7%9B%AE%E6%80%BB%E8%A7%88%E4%B8%8E%E9%98%85%E8%AF%BB%E7%B4%A2%E5%BC%95.md) 中对应主题的“常见异常与排查顺序”，或在仓库提交 Issue，并附上：界面中显示的版本号、部署方式、`/health` 结果与脱敏后的日志。**不要在 Issue 中贴出密码、Token、Cookie、Webhook 地址等敏感信息。**
