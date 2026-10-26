# Deployment

本页汇总 Y-Link 的部署方式，依据 `main` 分支 v1.5.70.17。完整步骤（含 1Panel 截图对照、阿里云 PNVS 短信配置、WebAuthn 配置）见仓库 [README](https://github.com/HF-CYGG/Y-Link/blob/main/README.md)。

---

## 1. 选择部署方式

| 方式 | 适用场景 | 入口 |
| --- | --- | --- |
| **onebox 单镜像（推荐）** | 新手、1Panel、单机部署；前端、后端、Nginx 同一容器 | `ghcr.io/hf-cygg/y-link-onebox:latest` |
| 渐进式 onebox | 先用 SQLite 试运行，之后再叠加 MySQL | `compose.onebox.yml` + `compose.onebox.mysql.yml` |
| 双容器 | 前后端需要分开管理 | `compose.cloud.yml` |
| 外置 MySQL | 新库直接使用 MySQL | `compose.mysql.yml` |
| 本地 Docker | 本地体验 | `compose.yml`（前端 `8080`、后端 `3001`） |

镜像发布到 GHCR（`ghcr.io/hf-cygg/…`）、Docker Hub（备用 `docker.io/yemiao351/y-link-onebox:latest`）与阿里云 ACR，发布规则见 [GitHub Actions](./GitHub-Actions)。

---

## 2. onebox 单镜像

### 准备

- 一个服务器端口，例如 `9050`（映射到容器 `80`）；
- 一个初始管理员强密码；
- 两个宿主机目录用于持久化，并纳入备份：

| 宿主机目录（示例） | 容器目录 | 保存内容 |
| --- | --- | --- |
| `/opt/1panel/apps/y-link/data` | `/app/data` | SQLite 数据库、数据加密密钥、迁移任务与维护状态 |
| `/opt/1panel/apps/y-link/uploads` | `/app/uploads` | 商品图片、反馈附件 |

不要把这两个目录挂载到 `/tmp` 之类的临时目录。

### 启动

```bash
docker run -d --name y-link \
  -p 9050:80 \
  -e INIT_ADMIN_PASSWORD='请改成你自己的强密码' \
  -e PERMANENT_DELETE_PASSWORD='请改成仅管理员知晓的删除密码' \
  -e TZ=Asia/Shanghai \
  -v /opt/1panel/apps/y-link/data:/app/data \
  -v /opt/1panel/apps/y-link/uploads:/app/uploads \
  --restart unless-stopped \
  ghcr.io/hf-cygg/y-link-onebox:latest
```

在 1Panel 中创建容器时：Entrypoint 填 `/entrypoint.sh`，Command 留空，网络 `bridge`，不开启特权模式，不要勾选“强制拉取镜像”。

### 环境变量

| 变量 | 说明 |
| --- | --- |
| `INIT_ADMIN_PASSWORD` | **必填**。缺失容器拒绝启动，不能使用 `Admin@123456`；建议至少 8 位含字母与数字 |
| `PERMANENT_DELETE_PASSWORD` | 建议配置。永久删除订单、订单池记录、送货单的服务端口令；未配置时拒绝所有永久删除，修改后需重启 |
| `INVITE_CODE_PEPPER` | 启用教师统一邀请码时必填，至少 32 个随机字节 |
| `TZ` | 默认 `Asia/Shanghai`，只影响时区显示；时钟校准需在宿主机用 `timedatectl` 完成 |
| `INIT_ADMIN_USERNAME` / `INIT_ADMIN_DISPLAY_NAME` | 初始管理员账号与显示名，默认 `admin` / `系统管理员` |
| `DB_TYPE` | 默认 `sqlite`；`mysql` 时需配置 `DB_HOST/PORT/USER/PASSWORD/NAME` |
| `SQLITE_DB_PATH` | 默认 `/app/data/y-link.sqlite` |
| `VERIFICATION_CODE_REQUEST_TIMEOUT_MS` | 验证码平台请求超时，默认 `8000` |
| `ALIBABA_CLOUD_ACCESS_KEY_ID` / `ALIBABA_CLOUD_ACCESS_KEY_SECRET` / `VERIFICATION_TICKET_HMAC_SECRET` | 启用阿里云 PNVS 短信验证码时填写，**只放在容器环境变量中**，不要写进管理端页面、前端 `.env` 或仓库 |
| `AUTH_WEBAUTHN_ENABLED` / `AUTH_WEBAUTHN_RP_ID` / `AUTH_WEBAUTHN_RP_NAME` / `AUTH_WEBAUTHN_ORIGINS` | 启用管理端通行密钥与安全密钥；Origin 为 JSON 字符串数组，需与浏览器访问地址完全一致 |
| `Y_LINK_TRUST_PROXY`、`Y_LINK_FORCE_SECURE_COOKIES` | 反向代理与 HTTPS 相关，见 [架构与安全](./Architecture-and-Security) |

不建议新手改动 `DB_SYNC`、`PORT`；`DB_SYNC` 生产环境不建议长期启用。

> 仓库中的 `.env.onebox.example`、`.env.docker.cloud.example`、`.env.docker.mysql.example` 与 `backend/.env.example` 只是模板，**不能写入真实密钥**。环境变量修改后需要**重新创建容器**才会生效，普通 restart 不会更新环境。

### 验证

1. `http://服务器IP:9050/health` 返回健康信息；
2. `http://服务器IP:9050/login` 能看到管理端登录页，并用 `admin` 与你配置的密码登录；
3. `http://服务器IP:9050/client/login` 能看到客户端登录页；
4. 日志出现 `[y-link-backend] 服务启动完成`。若日志显示 `initialized=false`，表示库里已有管理员，属正常行为。

### 升级、备份与回退

升级前先备份 `data` 与 `uploads` 两个目录（**务必包含 `data` 下的数据加密密钥**）：

1. 停止容器；
2. 拉取最新镜像；
3. 用原来的端口、挂载与环境变量重建容器；
4. 检查 `/health`、管理端登录页与客户端商品大厅。

回退：停止新容器，换回旧镜像标签，继续挂载原目录；必要时恢复备份目录后再启动。

---

## 3. 双容器与外置 MySQL

```bash
# 双容器（默认 SQLite，前端 8080、后端 3001）
INIT_ADMIN_PASSWORD='…' PERMANENT_DELETE_PASSWORD='…' TZ=Asia/Shanghai \
  docker compose -f compose.cloud.yml up -d
```

- 不要只启动 `y-link-frontend`，单独前端镜像没有业务 API；
- 后端 `/app/data` 与 `/app/uploads` 必须持久化；
- 外置 MySQL 复制 `.env.docker.mysql.example` 填写连接信息后，用 `compose.mysql.yml` 启动。

全新空 MySQL 首次启动可**临时**设置 `DB_SYNC=true` 创建当前完整实体结构，健康后必须立即改回 `false` 并重建容器；存量 MySQL 禁止开启同步。详见 [Database and Migration](./Database-and-Migration)。

---

## 4. 反向代理、HTTPS 与端口

- onebox 容器内固定使用 `80`，不需要暴露后端 `3001`；
- 域名与 HTTPS 在 1Panel 反向代理中把域名代理到 `http://127.0.0.1:9050`，并传递 `X-Forwarded-For`；
- 公网 HTTPS 应设置 `Y_LINK_FORCE_SECURE_COOKIES=true`；纯局域网 HTTP 保持 `false`；
- 校园网等大量用户共用出口 IP 时，需按实际并发调大 Nginx 的 `ylink_api_general` 限流与 `limit_conn`。

---

## 5. 运行边界

- SQLite 模式固定为**单 onebox、单应用进程、本地持久化磁盘**；100 个突发下单会进入有界写队列串行完成；
- 需要持续百人并发写、第二个应用副本，或管理员接口 `GET /api/data-maintenance/database/performance` 中 `writeCoordinator.pendingWrites` 与等待超时持续升高时，应迁移到 MySQL；
- 万人浏览应由 Nginx/CDN 缓存吸收，不能把所有目录请求直接压到数据库；
- 多副本部署时，MySQL 总连接数 = 实例数 × 每实例连接池，需给运维连接留余量。

更多说明：[51 本地联调与部署模式](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/51-%E6%9C%AC%E5%9C%B0%E8%81%94%E8%B0%83%E4%B8%8E%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F.md)、[50 部署、验证与高风险事项](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/50-%E9%83%A8%E7%BD%B2%E3%80%81%E9%AA%8C%E8%AF%81%E4%B8%8E%E9%AB%98%E9%A3%8E%E9%99%A9%E4%BA%8B%E9%A1%B9.md)。
