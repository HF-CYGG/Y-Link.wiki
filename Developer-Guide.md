# Developer Guide

本页用于开发者本地调试、环境准备和常见研发流程说明。

---

## 1. 环境要求

- Node.js 20+
- npm 10+
- PowerShell 5（Windows 推荐）
- Docker Desktop（可选，用于容器调试）

---

## 2. 拉取与安装

```bash
git clone https://github.com/HF-CYGG/Y-Link.git
cd Y-Link
npm install
cd backend
npm install
```

---

## 3. 一键本地联调（推荐）

项目提供本地专属调试链路脚本，可同时启动前后端并隔离本地数据库。

```powershell
npm run local:dev
```

或：

```powershell
.\start-local-dev.ps1
```

默认访问：

- 前端：`http://127.0.0.1:5173`
- 后端：`http://127.0.0.1:3001`

停止：

```powershell
npm run local:dev:stop
# 或
.\stop-local-dev.ps1
```

---

## 4. 分开启动（可选）

### 后端

```powershell
Copy-Item backend/.env.example backend/.env
cd backend
npm run dev
```

### 前端

```powershell
cd ..
npm run dev
```

---

## 5. 后端环境变量加载优先级

后端环境配置从低到高优先级：

1. `backend/.env`
2. 外部继承环境变量
3. `backend/.env.<APP_PROFILE>`
4. `ENV_FILE` 指定文件（最高）

---

## 6. 常用命令

### 前端构建

```bash
npm run build
```

### 后端构建

```bash
cd backend
npm run build
```

### 后端检查

```bash
cd backend
npm run check
```

---

## 7. 目录结构（核心）

- `src/`：前端代码
- `backend/src/`：后端代码
- `backend/sql/001_init_schema.sql`：MySQL 初始化脚本
- `compose.yml`：SQLite 一体化
- `compose.mysql.yml`：外置 MySQL
- `compose.cloud.yml`：云端镜像拉取式部署
- `.github/workflows/docker-publish.yml`：自动构建推送流程