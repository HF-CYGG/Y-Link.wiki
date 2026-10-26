# API Reference

本页按模块列出后端接口入口，依据 `main` 分支 v1.5.70.17 的 `backend/src/app.ts` 挂载点与 `backend/src/routes/*.routes.ts`。**权威清单以源码路由为准**；新增或调整接口时请同步 `task2:route-contract:verify` 路由权限契约。

---

## 1. 通用约定

- **基础地址**：本地开发后端 `http://127.0.0.1:3001`；onebox 与双容器部署下，前端 Nginx 把 `/api` 代理到后端，统一从站点地址访问。
- **健康检查**：`GET /health`，公开，只返回 `status`（`UP` / `RESCUE`）与脱敏的维护态，不返回数据库信息。
- **鉴权**：
  - 管理端：HttpOnly Cookie（兼容 Bearer）；Cookie 会话下的 `POST/PUT/PATCH/DELETE` 必须带 CSRF 头，否则 403。
  - 客户端：Web 使用 Cookie 会话并带 CSRF 头；`Authorization` 头一旦存在即独占认证决策。
  - 不接受 URL query 中的 token。
- **响应缓存**：`/api/*` 默认 `Cache-Control: no-store`。
- **限流与过载**：触发限流返回 `429`（含 `Retry-After`），过载削峰与并发闸门返回 `503`；边缘层超限返回 JSON `429` / `413`。
- **维护期**：数据库迁移冻结写入期间，写请求返回 HTTP `503`、业务码 `50301`。
- **权限**：管理端接口按权限点授权（如 `orders:view`、`products:manage`、`inventory:operate`），高风险接口再叠加 `admin` 角色。

调试建议：先调通 `/health`，再按“登录 → `GET /api/auth/me` → 业务接口”顺序联调；写接口记得带 CSRF 头。

---

## 2. 公开与认证入口（挂载在鉴权中间件之前）

### 管理端认证 `/api/auth`

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/captcha` | 图形验证码 |
| POST | `/login` | 密码登录；已开启第二因素时返回 `mfaRequired` 与 `mfaTicket` |
| POST | `/login/mfa` | 提交 TOTP 或恢复码完成第二步 |
| POST | `/login/mfa/webauthn/options`、`/login/mfa/webauthn/verify` | 安全密钥第二步 |
| POST | `/logout` | 退出 |
| GET | `/me` | 当前用户与权限 |
| POST | `/presence/heartbeat` | 会话心跳 |
| POST | `/change-password` | 本人改密（复核旧密码） |
| GET | `/mfa/status` | 两步验证状态 |
| POST | `/mfa/enroll`、`/mfa/enroll/confirm` | 绑定 TOTP |
| POST | `/mfa/disable`、`/mfa/disable-all`、`/mfa/totp/disable` | 停用两步验证 |
| POST | `/mfa/recovery-codes` | 重新生成恢复码 |
| POST | `/mfa/webauthn/enable` | 把安全密钥作为第二因素启用 |
| GET | `/webauthn/capabilities` | 通行密钥能力与配置 |
| GET/POST/PATCH/DELETE | `/webauthn/credentials`、`/webauthn/register/*`、`/webauthn/login/*`、`/webauthn/step-up/*` | 通行密钥的注册、登录、身份复核与凭据管理 |

### 客户端认证 `/api/client-auth`

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/captcha`、`/capabilities` | 验证码与注册/验证码能力 |
| POST | `/verification-code/send` | 发送短信或邮件验证码 |
| POST | `/register`、`/login`、`/logout` | 注册、登录、退出 |
| POST | `/forgot-password/verify`、`/forgot-password/reset` | 找回密码 |
| GET | `/me` | 当前客户端用户 |
| POST | `/change-password` | 改密 |
| PATCH | `/profile` | 修改资料 |
| POST | `/profile/verification-code/send`、`/profile/contact-verification/send`、`/profile/contact-verification/confirm` | 资料改绑与联系方式核验 |

### Mobile 认证 `/api/v1/mobile-auth`

`GET /captcha`、`GET /capabilities`、`POST /verification-code`、`POST /register`、`POST /login`、`POST /refresh`、`POST /forgot-password/verify|reset`、`POST /logout`、`POST /logout-all`、`GET /me`、`GET /sessions`、`DELETE /sessions/:id`、`PATCH /profile`、`POST /change-password`。契约见 [Mobile Auth Contract](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/62-Mobile-Auth-Contract.md)。

### 客户端反馈 `/api/client-feedback`

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/portal-config` | 反馈入口配置 |
| GET/POST | `/conversations` | 会话列表、新建反馈 |
| GET | `/conversations/:id` | 会话详情 |
| POST | `/conversations/:id/messages` | 追加消息 |
| PATCH | `/conversations/:id/confirm-resolved`、`/conversations/:id/withdraw` | 确认已解决、撤回 |
| POST | `/conversations/:id/satisfaction` | 满意度评价 |
| POST/GET | `/attachments`、`/attachments/:id` | 上传与鉴权读取附件 |
| GET | `/stream` | SSE 实时推送 |

### O2O `/api/o2o`

同一前缀下既有客户端接口，也有管理端接口，各自在路由内鉴权。

| 分组 | 方法与路径 | 说明 |
| --- | --- | --- |
| 商城（客户端） | `GET /mall/products`、`GET /mall/storefront` | 商品目录与橱窗（公开读，带缓存） |
| 预订单（客户端） | `POST /mall/preorders` | 提交预订单，支持幂等 |
| | `GET /mall/preorders`、`GET /mall/preorders/:id`、`GET /mall/preorders/:id/summary` | 列表、详情、摘要 |
| | `PATCH /mall/preorders/:id`、`POST /mall/preorders/:id/cancel` | 改单、撤回 |
| | `POST /mall/preorders/:id/returns`、`POST /mall/preorders/:id/customer-order-print` | 退货申请、凭证打印 |
| 订单治理（管理端） | `GET /orders`、`GET /orders/pool`、`GET /orders/:id` | 查询、订单池分栏分页、详情 |
| | `PATCH /orders/:id/business-status`、`/onsite-adjust`、`/merchant-message`、`/compliance-flags` | 商家状态、现场改单、商家留言、合规标记 |
| | `POST /orders/:id/cancel`、`POST /orders/batch-purge-cancelled`、`DELETE /orders/:id` | 取消、批量清理已取消、永久删除（需永久删除口令） |
| 核销（管理端） | `GET /verify/:verifyCode`、`GET /verify/preorder-no/:preorderNo`、`POST /verify` | 核销码与单号查询、确认核销 |
| | `POST /return-requests/:id/reject` | 拒绝退货申请 |
| 库存 | `POST /inbound`、`GET /inventory/logs` | O2O 手工入库、库存日志 |

---

## 3. 管理端业务接口（统一经 `requireAuth` 与 CSRF）

### 商品与标签

| 前缀 | 主要接口 |
| --- | --- |
| `/api/products` | `GET /`、`GET /paged`、`GET /:id`、`POST /`、`PUT /:id`、`DELETE /:id`；`POST /batch`（批量改分类/库位/状态）、`POST /batch-create`；`PATCH /online-display/batch`、`PATCH /:id/online-display`；`GET /lookup`（扫码识别）、`POST /labels`（条码标签数据）；Excel：`GET /export`、`GET /import/template`、`POST /import/preview`、`POST /import`；YZ 建库导入：`/import-yz/*`；YZ 编码：`/yz-code-upgrade/batch/*`、`/:id/yz-code-upgrade/*`、`/:id/series-switch/*`；`POST /:id/spec-value-rename`、`POST /:id/zero-spec-evolve` |
| `/api/tags` | `GET /`、`POST /`、`PUT /:id`、`DELETE /:id` |
| `/api/upload` | `POST /` 商品图上传（经 sharp 校验与重编码） |

### 出库单与报表

| 前缀 | 主要接口 |
| --- | --- |
| `/api/orders` | `GET /`、`GET /:id`、`POST /submit`、`DELETE /:id`、`POST /:id/restore`、`DELETE /:id/purge`；`GET /system-no/:systemNo`、`GET /show-no/:showNo`；`GET /department-options`；改单与修订：`POST /amendments/preview`、`POST /amendments`、`PATCH /:id/content`、`GET /:id/revisions`；合并：`POST /merges/preview`、`POST /merges`；`PATCH /:id/compliance-flags` |
| `/api/dashboard` | `GET /stats`、`/analytics`、`/drilldown/products`、`/drilldown/customers`、`/tags/aggregate`、`/pie` |
| `/api/reports` | `GET /inventory`、`/tag-sales`、`/kingdee`、`/walkin`、`/outbound-flow` |

### 入库

| 前缀 | 主要接口 |
| --- | --- |
| `/api/inbound` | 供货方：`POST /supplier/submit`、`GET /supplier/list`、`PATCH /supplier/:id`、`POST /supplier/:id/cancel`、`DELETE /supplier/:id`、`DELETE /supplier/:id/verified`、`POST /supplier/:id/restore`、`DELETE /supplier/:id/permanent`；详情：`GET /detail/show-no/:showNo`、`GET /detail/:verifyCode`；管理端：`POST /admin/verify`、`PATCH /admin/:id`、`GET /admin/pool`、`GET /admin/list` |

### 库存、条码与盘点 `/api/inventory`

| 分组 | 接口 |
| --- | --- |
| 分类与库位 | `GET/POST/PUT /categories`、`/locations`；`GET/PUT /locations/:id/skus`（批量移入/移出）、`PUT /locations/:id/skus/:skuId`、`POST /locations/:id/skus/:skuId/transfer`、`GET /skus/:skuId/locations` |
| 库存与流水 | `GET /stocks`、`GET /logs`、`GET /logs/export`（上限 20000 条） |
| 库存单据 | `GET /docs`、`GET /docs/:id`、`POST /docs`（支持 `clientRequestId` 幂等）、`POST /docs/:id/void` |
| 盘点 | `GET/POST /stocktakes`、`GET /stocktakes/:id`、`GET /stocktakes/:id/items`、`POST .../count`、`POST .../submit`、`POST .../reopen`、`PUT .../items/:itemId/resolution`、`POST .../complete`、`POST .../cancel` |

### 用户、客户端用户与客服

| 前缀 | 主要接口 |
| --- | --- |
| `/api/users` | 管理端与供货方用户：`GET /`、`POST /`、`PUT /:id`、`PATCH /:id/status`、`POST /:id/reset-password`；账号生命周期：`GET /:id/deactivation-preview`、`POST /:id/deactivate`、`POST /:id/restore`、`DELETE /:id/permanent`；`POST /:id/mfa/reset`、`POST /:id/webauthn/reset` |
| `/api/client-users` | 客户端用户：`GET /`、`POST /`、`PATCH /:id`、`PATCH /:id/status`、`POST /:id/reset-password`、停用/恢复/永久删除；部门账号批量创建：`POST /department-accounts/batch/preview`、`POST /department-accounts/batch` |
| `/api/customer-service` | `GET /conversations`、`GET /conversations/:id`、`POST /conversations/:id/messages`、`PATCH .../assignee`、`PATCH .../status`、`PATCH .../fields`、`PUT .../internal-remark`、`GET /assignees`、`GET /presence`、`GET /attachments/:id`、`GET /stream`（SSE） |

### 系统配置、通知、审计与数据维护

| 前缀 | 主要接口 |
| --- | --- |
| `/api/system-configs` | 订单流水号 `/order-serial`、订单标识 `/order-identifiers`、O2O 规则 `/o2o-rules`、客服 `/customer-service`、验证码平台 `/verification-providers`（含测试发送与短信回执）、客户端部门 `/client-departments`、教职工目录与统一邀请码 `/client-staff-directory`、`/client-staff-invite-code`（含导入预览与导入） |
| `/api/notifications` | `GET/PUT /rules`、`POST /rules/test-send`、`GET /inbox`、`GET /unread-count`、`POST /inbox/:id/read`、`GET /presence-snapshot` |
| `/api/audit-logs` | `GET /`、`GET /filter-options`、`GET /export`、`GET /notification-events`、`GET /notification-events/:id` |
| `/api/data-maintenance` | `GET /database/performance`、`POST /backup/sqlite`、`POST /export/json`、`POST /import/json`（默认关闭）；数据库迁移：`POST /db-migration/precheck`、`/tasks`、`/tasks/:taskId/run`、`/automatic-tasks`、`/switch`、`/rollback`，`GET /db-migration/tasks`、`/runtime-override`，`DELETE /db-migration/runtime-override` |

### 救援控制面 `/api/database-rescue`

`GET /status`、`POST /prepare-rollback`、`POST /rollback-to-source-sqlite`。独立于普通会话，使用救援凭证，详见 [Database and Migration](./Database-and-Migration)。

---

## 4. 联调示例

```bash
# 健康检查
curl http://127.0.0.1:3001/health
```

在 Postman / Apifox 中建立环境变量 `baseUrl=http://127.0.0.1:3001`，登录后保存会话 Cookie 与 CSRF Cookie，写请求时把 CSRF 值放入对应请求头。具体头名称与派生规则见 [42 权限、Cookie、CSRF、审计与上传安全](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/42-%E6%9D%83%E9%99%90%E3%80%81Cookie%E3%80%81CSRF%E3%80%81%E5%AE%A1%E8%AE%A1%E4%B8%8E%E4%B8%8A%E4%BC%A0%E5%AE%89%E5%85%A8.md)。
