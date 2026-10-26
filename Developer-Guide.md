# Developer Guide

本页用于本地开发、环境准备、验证命令与开发规范速查，依据 `main` 分支 v1.5.70.17。

---

## 1. 环境要求

| 项目 | 要求 |
| --- | --- |
| Node.js | 20+（应用最低要求）；CI 与 Docker 镜像使用 Node.js 22 |
| 覆盖率命令 | `npm run coverage:report` 需要 Node.js 22.6+ |
| 登录页主题切换浏览器回归 | 需要 Node.js 22+、全局 WebSocket，以及本机已安装的 Chrome 或 Chromium |
| Mobile | 固定使用 Node.js `22.23.4` |
| npm | 随 Node.js 安装即可 |
| PowerShell | `npm run local:dev` 依赖仓库内的 `.ps1` 脚本，Windows 推荐 |
| Docker | 可选，用于容器验证与 MySQL 并发/迁移验收 |

---

## 2. 拉取与安装

```bash
git clone https://github.com/HF-CYGG/Y-Link.git
cd Y-Link
npm install
npm --prefix backend install
```

根目录是 npm workspace（包含 `apps/mobile` 与 `packages/*`），统一使用根 `package-lock.json`。CI 中 Web 依赖使用 `npm ci --workspaces=false`，后端依赖使用 `npm --prefix ./backend ci`。

---

## 3. 本地联调

一键启动前后端，并使用隔离的本地数据库：

```bash
npm run local:dev          # 启动
npm run local:dev:status   # 查看状态
npm run local:dev:stop     # 停止
```

联调脚本会清理旧 PID 与端口占用、生成本次后端临时环境变量、等待 `/health` 与前端端口就绪，并输出当前实际使用的数据库摘要与来源。

默认端口：前端 `5173`，后端 `3001`。同一个 Vite 开发服务器同时承载管理端与客户端页面。

> 页面数据不对时，先看联调脚本输出的数据库摘要，再确认运行时覆盖，不要只凭 `.env` 判断实际数据库。

### 分开启动（可选）

```bash
# 后端
cp backend/.env.example backend/.env
npm --prefix backend run dev

# 前端
npm run dev
```

### 后端环境变量加载优先级

由低到高：

1. `backend/.env` 默认值
2. 初始进程环境变量
3. `backend/.env.<APP_PROFILE>`
4. `ENV_FILE` 指定的文件（最高）

首次启动必须配置初始管理员密码 `INIT_ADMIN_PASSWORD`（不允许使用弱默认密码），已有管理员时不会被覆盖。

---

## 4. 常用命令

| 命令 | 说明 |
| --- | --- |
| `npm run build` | 前端类型检查与生产构建 |
| `npm --prefix backend run check` | 后端 TypeScript 检查 |
| `npm --prefix backend run build` | 后端构建 |
| `npm run verify:text-encoding` | 中文文本与文件编码校验（涉及中文或批量改文件时必跑） |
| `npm run verify:unit:functional` | 单元与功能基线验证 |
| `npm run verify:performance` | 性能预算验证（大版本、核心页面或路由重构后必跑） |
| `npm run verify:all` | 全量质量验证 |
| `npm run verify:release` | 发布前功能回归 |
| `npm --prefix backend run permission:regression:verify` | 后端权限回归 |
| `npm --prefix backend run task2:route-contract:verify` | 路由权限契约 |
| `npm --prefix backend run security:hardening:verify` | 安全加固验证 |
| `npm --prefix backend run release:verify` | 后端发布回归 |
| `npm run verify:onebox:smoke` | onebox 冒烟验证 |
| `npm run verify:db:concurrency` | SQLite 副本 + MySQL 临时库并发验收（默认用 Docker 拉起 MySQL 8.4） |
| `npm run verify:db:migration` | SQLite → MySQL 隔离环境端到端验收 |
| `npm run verify:mobile:workspace` | Mobile workspace 依赖模型校验 |

验证脚本很多，按改动范围选择。完整清单与高风险操作见 [52 验证脚本与高风险操作](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/52-%E9%AA%8C%E8%AF%81%E8%84%9A%E6%9C%AC%E4%B8%8E%E9%AB%98%E9%A3%8E%E9%99%A9%E6%93%8D%E4%BD%9C.md)。

> 部分验证脚本在已有本地开发 SQLite 库上可能被启动回填阻断；跑脚本时优先使用独立的临时数据库。

### Pull Request 必要检查

PR 自动运行的 `verify` 只包含短时检查：文本编码、Web 构建、后端构建、出站 HTTP 安全边界、MySQL 结构契约、YZ 编码验收、路由权限契约与写事务闸门。数据库并发、迁移、发布回归与 Docker 镜像构建改为按改动范围在本地执行。详见 [GitHub Actions](./GitHub-Actions)。

---

## 5. 目录结构（核心）

- `src/`：前端代码（`api/`、`components/`、`router/`、`store/`、`views/`）
- `backend/src/`：后端代码（`config/`、`entities/`、`routes/`、`services/`）
- `backend/sql/`：MySQL 增量迁移脚本（编号递增）
- `apps/mobile/`、`packages/`：Mobile 与跨端共享包
- `docker/`：Nginx 配置与 onebox 入口脚本
- `compose.yml`、`compose.cloud.yml`、`compose.mysql.yml`、`compose.onebox.yml`、`compose.onebox.mysql.yml`：各类部署编排
- `.github/workflows/`：CI/CD 工作流

---

## 6. 开发规范要点

完整规范见仓库根目录 `AGENTS.md` 与 `docs/` 下的规范文档，这里只列最常用的几条：

- **先读上下文再改代码**：从 [00 项目总览与阅读索引](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/00-%E9%A1%B9%E7%9B%AE%E6%80%BB%E8%A7%88%E4%B8%8E%E9%98%85%E8%AF%BB%E7%B4%A2%E5%BC%95.md) 进入，按任务关键词选总览页与子文档；文档与代码冲突时以代码为准，并回写文档。
- **Vue 页面/组件头部注释**：新增或重构核心页面、弹窗、抽屉时补充中文头部说明（模块说明、文件职责、实现逻辑、维护说明）。
- **Element Plus 优先**：交互控件优先使用 Element Plus 原生组件，遵守当前 API；高频刷新区域只用轻量动画并考虑 `prefers-reduced-motion`。
- **不绕过既有分层**：不要绕过服务层、权限层、路由层、审计层；后端写事务必须遵循统一锁序，不得通过 `DataSource.query` 直接发送 `BEGIN/COMMIT`。
- **库存变动统一记账**：新增库存场景走库存记账服务，不在业务代码中手写增减。
- **安全**：不在 URL query 传 token；不泄露密钥、Cookie、Webhook 完整地址；第三方地址一律校验协议、域名与内网地址；永久删除按服务端密码校验。
- **数据库变更**：MySQL 新增增量脚本前先确认 `main` 上最新编号，避免撞号。
- **版本号**：应用版本真值是 `src/constants/app-meta.ts` 的 `APP_META.version`，格式 `主.次.功能号.修复号`；升版本同时更新 [更新日志](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E7%89%88%E6%9C%AC%E5%8F%91%E5%B8%83%E5%8E%86%E5%8F%B2%E4%B8%8E%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97.md)。

---

## 7. 相关文档

- [企业级维护与二开白皮书](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E4%BC%81%E4%B8%9A%E7%BA%A7%E7%BB%B4%E6%8A%A4%E4%B8%8E%E4%BA%8C%E5%BC%80%E7%99%BD%E7%9A%AE%E4%B9%A6.md)
- [模块职责地图](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E6%A8%A1%E5%9D%97%E8%81%8C%E8%B4%A3%E5%9C%B0%E5%9B%BE.md)
- [前端页面与共享层接入规范](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E5%89%8D%E7%AB%AF%E9%A1%B5%E9%9D%A2%E4%B8%8E%E5%85%B1%E4%BA%AB%E5%B1%82%E6%8E%A5%E5%85%A5%E8%A7%84%E8%8C%83.md)
- [后端路由服务事务审计规范](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E5%90%8E%E7%AB%AF%E8%B7%AF%E7%94%B1%E6%9C%8D%E5%8A%A1%E4%BA%8B%E5%8A%A1%E5%AE%A1%E8%AE%A1%E8%A7%84%E8%8C%83.md)
- [51 本地联调与部署模式](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/51-%E6%9C%AC%E5%9C%B0%E8%81%94%E8%B0%83%E4%B8%8E%E9%83%A8%E7%BD%B2%E6%A8%A1%E5%BC%8F.md)
