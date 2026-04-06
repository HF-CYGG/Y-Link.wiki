# Y-Link Wiki

欢迎来到 **Y-Link 文创出库管理系统** 的官方 Wiki。  
这里提供完整的架构说明、开发指南、部署方案与 CI/CD 操作手册。

- GitHub 仓库：https://github.com/HF-CYGG/Y-Link
- 项目主页 README：回到仓库首页查看功能概览与截图

---

## 项目定位

Y-Link 是一套面向文创与非遗行业的现代化出库管理系统，聚焦：

- 高效率开单（键盘流录入、实时计算）
- 现代化后台体验（亮暗主题、极简交互）
- 低门槛部署（SQLite 一体化）
- 可扩展生产部署（MySQL + Docker + CI/CD）

---

## 核心能力

- 基础资料管理：产品、标签
- 出库开单：客户、商品、数量、单价、备注
- 出库单查询：单据与明细检索
- 工作台看板：关键统计信息
- 权限与审计：用户管理、审计日志

---

## 系统架构（逻辑）

- 前端：Vue 3 + Vite，静态资源由 Nginx 提供
- 网关层：Nginx 处理 SPA 路由回退，并将 `/api` 反向代理到后端容器
- 后端：Express + TypeORM，提供 REST API
- 数据层：`DB_TYPE=sqlite`（默认）或 `DB_TYPE=mysql`（生产推荐）

```text
Browser
  -> Nginx (Frontend container)
      -> / (static assets)
      -> /api/* -> Backend container (Express)
          -> SQLite / MySQL
```

---

## 文档导航

- [Developer Guide](./Developer-Guide)
- [Deployment](./Deployment)
- [GitHub Actions](./GitHub-Actions)
- [API Reference](./API-Reference)
- [Troubleshooting](./Troubleshooting)

---

## 快速开始（最短路径）

```bash
docker compose up -d --build
```

访问：

- 前端：`http://127.0.0.1:8080`
- 健康检查：`http://127.0.0.1:3001/health`