# Y-Link Wiki

欢迎来到 **Y-Link 文创出入库与 O2O 预订系统** 的 Wiki。
Y-Link 覆盖“线上预订、线下核销、出库开单、供货入库、库存追踪、客户反馈”的完整流程，面向文创、非遗、门店与活动场景。

> 本 Wiki 依据 `main` 分支 **v1.5.70.17**（2026-10-26）整理。Wiki 只做导航与速查；详细口径、字段与排障以仓库 `docs/` 下的文档和真实代码为准，两者冲突时以代码为准。

- GitHub 仓库：https://github.com/HF-CYGG/Y-Link
- 更新日志：[版本发布历史与更新日志](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E7%89%88%E6%9C%AC%E5%8F%91%E5%B8%83%E5%8E%86%E5%8F%B2%E4%B8%8E%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%97.md)
- 许可证：GPL-3.0

---

## 三类使用者

| 端 | 使用者 | 主要能力 |
| --- | --- | --- |
| 管理端 | 管理员、运营人员 | 工作台、出库开单、出库列表、商品与 SKU、标签、库存与盘点、O2O 核销、用户中心、系统配置、审计日志、客服工作台 |
| 客户端 | 学生、教师等个人用户，部门共享账号 | 注册登录、商品大厅、购物车、预订下单、我的订单（改单、撤回、退货）、个人资料、反馈与客服 |
| 供货方 | 独立的供货方账号 | 录入送货单、查看历史送货单，配合管理端入库核销 |

具体功能见 [功能与业务流程](./Features-and-Workflows)。

---

## 技术栈与架构

- 前端：Vue 3 + TypeScript + Vite + Pinia + Vue Router + Element Plus。
- 后端：Express + TypeORM，REST API，Node.js 20+。
- 数据库：默认 SQLite（轻量部署），支持迁移到 MySQL 8.4；管理端提供“数据库迁移”向导。
- 移动端：`apps/mobile`（Expo）与 `packages/*` 共享包，已纳入根 npm workspace，目前仅为工程基础。
- 部署：推荐 onebox 单镜像（前端 + 后端 + Nginx 同一容器），也支持双容器与外置 MySQL。

```text
Browser
  -> Nginx
      -> /            静态资源（管理端、客户端同一套前端）
      -> /api/*       Express 后端
      -> /uploads/products/  公开商品图（Nginx 直出）
      -> /health      存活与维护状态
          -> SQLite / MySQL
```

详见 [架构与安全](./Architecture-and-Security)。

---

## 文档导航

| 页面 | 内容 |
| --- | --- |
| [功能与业务流程](./Features-and-Workflows) | 管理端、客户端、供货方的功能地图；O2O 订单状态；库存与盘点口径 |
| [架构与安全](./Architecture-and-Security) | 请求链路、鉴权与 CSRF、两步验证、风控与限流、审计、上传安全 |
| [Developer Guide](./Developer-Guide) | 环境准备、本地联调、构建与验证命令、目录结构、开发规范 |
| [Deployment](./Deployment) | onebox、双容器、外置 MySQL、环境变量、升级与备份 |
| [Database and Migration](./Database-and-Migration) | SQLite 与 MySQL 的取舍、迁移向导、增量脚本、救援模式 |
| [GitHub Actions](./GitHub-Actions) | 五条工作流的触发条件与作用，镜像发布规则 |
| [API Reference](./API-Reference) | 按模块整理的接口清单与鉴权方式 |
| [Mobile Workspace](./Mobile-Workspace) | Expo 工程与共享包的现状与边界 |
| [Troubleshooting](./Troubleshooting) | 启动、部署、迁移、认证相关的常见问题 |

---

## 快速开始

**部署（推荐）**：使用 onebox 单镜像，必须配置 `INIT_ADMIN_PASSWORD`，并持久化 `/app/data` 与 `/app/uploads`。

```bash
docker run -d --name y-link \
  -p 9050:80 \
  -e INIT_ADMIN_PASSWORD='请改成你自己的强密码' \
  -e TZ=Asia/Shanghai \
  -v /opt/1panel/apps/y-link/data:/app/data \
  -v /opt/1panel/apps/y-link/uploads:/app/uploads \
  --restart unless-stopped \
  ghcr.io/hf-cygg/y-link-onebox:latest
```

启动后访问：

- 管理端：`http://服务器IP:9050/login`
- 客户端：`http://服务器IP:9050/client/login`
- 健康检查：`http://服务器IP:9050/health`

完整步骤与可选变量见 [Deployment](./Deployment)。

**本地开发**：

```bash
npm install
npm --prefix backend install
npm run local:dev
```

详见 [Developer Guide](./Developer-Guide)。

---

## 使用说明书

- 管理端、客户端的图文版说明书（Word）位于仓库 `docs/使用说明书/`，入口见仓库 README。
- 在线阅读版：[管理端快速上手手册](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E7%AE%A1%E7%90%86%E7%AB%AF%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E6%89%8B%E5%86%8C.md)、[客户端快速上手手册](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E6%89%8B%E5%86%8C.md)、[Y-Link 使用指南](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)。
