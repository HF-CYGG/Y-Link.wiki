# Deployment

本页提供三种部署方式：

- 方案 A：Docker 一体化（SQLite）
- 方案 B：Docker + 外置 MySQL
- 方案 C：云端镜像一键部署（推荐生产）

---

## 方案 A：Docker 一体化（SQLite）

### 启动

```bash
docker compose up -d --build
```

### 验证

- 前端：`http://127.0.0.1:8080`
- 健康检查：`http://127.0.0.1:3001/health`

### 停止

```bash
docker compose down
```

清理数据卷（会删除 SQLite 数据）：

```bash
docker compose down -v
```

---

## 方案 B：Docker + 外置 MySQL

### 1) 初始化数据库

先创建数据库 `y_link`，再执行：

- `backend/sql/001_init_schema.sql`

### 2) 准备环境文件

```bash
Copy-Item .env.docker.mysql.example .env.docker.mysql
```

按实际环境填写：

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`

### 3) 启动

```bash
docker compose --env-file .env.docker.mysql -f compose.mysql.yml up -d --build
```

### 4) 停止

```bash
docker compose --env-file .env.docker.mysql -f compose.mysql.yml down
```

---

## 方案 C：云端镜像一键部署（推荐）

### 1) 准备环境文件

```bash
Copy-Item .env.docker.cloud.example .env.docker.cloud
```

至少配置：

- `FRONTEND_IMAGE`
- `BACKEND_IMAGE`
- `DB_TYPE`

如果 `DB_TYPE=mysql`，还需配置：

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`

如果需要初始化管理员密码，仅在服务器私有文件写：

- `INIT_ADMIN_PASSWORD=...`

### 2) 启动

```bash
docker compose --env-file .env.docker.cloud -f compose.cloud.yml up -d
```

### 3) 升级

```bash
docker compose --env-file .env.docker.cloud -f compose.cloud.yml pull
docker compose --env-file .env.docker.cloud -f compose.cloud.yml up -d
```

### 4) 停止

```bash
docker compose --env-file .env.docker.cloud -f compose.cloud.yml down
```

---

## 持久化说明

- SQLite 模式：`y_link_cloud_sqlite_data` volume 持久化
- MySQL 模式：数据由外置 MySQL 负责持久化
- 建议生产环境为 MySQL，SQLite 更适合单机轻量场景