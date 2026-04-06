# Troubleshooting

---

## 1. Docker 构建报错：找不到 `run-frontend-build.mjs`

现象：

- `Cannot find module '/app/scripts/run-frontend-build.mjs'`

原因：

- 前端 Docker 构建阶段未复制 `scripts/` 目录

处理：

- 确认 `Dockerfile` 中包含：
  - `COPY scripts ./scripts`

---

## 2. Git MCP 报错：`Got unexpected extra argument (...)`

原因：

- `mcp-server-git` 只接受一个 `--repository`，配置中传了多个路径

处理：

- Trae 的 `mcp.json` 中 `Git.args` 只保留一个仓库路径

---

## 3. 云端启动后前端正常但接口 502

排查顺序：

1. `docker compose ... ps`
2. `docker compose ... logs --tail=200 backend`
3. 检查 `DB_*` 环境变量
4. 检查后端健康接口 `/health`

---

## 4. MySQL 模式无法连库

排查：

- `DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME` 是否正确
- 云数据库安全组是否放行
- 库表是否已执行 `001_init_schema.sql`