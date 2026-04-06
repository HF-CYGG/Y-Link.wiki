# GitHub Actions

本项目已提供自动构建并推送 Docker Hub 镜像的工作流。

工作流文件：

- `.github/workflows/docker-publish.yml`

触发条件：

- push 到 `main`
- push tag（`v*`）
- 手动触发（workflow_dispatch）

---

## 1. 仓库配置

### Secrets（必须）

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

### Variables（可选）

- `DOCKERHUB_NAMESPACE`
  - 不配置则默认使用 GitHub 仓库 owner（小写）

---

## 2. 镜像命名

默认推送：

- `docker.io/<namespace>/y-link-frontend`
- `docker.io/<namespace>/y-link-backend`

标签策略：

- `latest`（默认分支）
- `main`（分支标签）
- `v*`（版本标签）
- `sha-<commit>`（提交追踪）

---

## 3. 云端联动

工作流推送镜像后，云端 `.env.docker.cloud` 设置：

- `FRONTEND_IMAGE=docker.io/<namespace>/y-link-frontend:<tag>`
- `BACKEND_IMAGE=docker.io/<namespace>/y-link-backend:<tag>`

然后执行：

```bash
docker compose --env-file .env.docker.cloud -f compose.cloud.yml pull
docker compose --env-file .env.docker.cloud -f compose.cloud.yml up -d
```

---

## 4. 回滚策略

使用历史可用 tag（如 `sha-xxxx`）替换环境文件镜像标签，再执行 `up -d` 即可回滚。