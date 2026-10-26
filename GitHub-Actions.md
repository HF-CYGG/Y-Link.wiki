# GitHub Actions

仓库共有 5 条工作流，位于 `.github/workflows/`，依据 `main` 分支 v1.5.70.17。

| 工作流（文件） | 状态名 / 显示名 | 触发 | 作用 |
| --- | --- | --- | --- |
| `verify-db-concurrency.yml` | `PR 必要检查`（作业 `verify`） | PR、推送 `main`、手动 | 合入前的必要检查，秒级关键契约 |
| `security-updates.yml` | `漏洞补丁更新检查` | PR 到 `main`、推送 `main`、每日北京时间 09:00、手动 | 检查 Node 运行时与生产依赖是否落后于已发布的安全补丁 |
| `sonarcloud.yml` | `SonarCloud 分析` | PR、推送 `main`、手动 | 运行覆盖率并导入 SonarCloud，非必要检查 |
| `docker-publish.yml` | `docker-publish` | 推送 `main`（忽略纯文档改动）、`v*` / `release-v*` 标签、手动 | 构建并发布多平台镜像 |
| `mobile-check.yml` | `Mobile 基础检查` | 目前仅手动触发 | Mobile workspace 依赖模型检查 |

---

## 1. PR 必要检查（`verify`）

Ruleset 要求的状态名是 `verify`，**不得改名**。该检查只运行短时项目，依次包括：

1. 安装根 Web 依赖（`npm ci --workspaces=false`）与后端依赖；
2. 文本编码检查 `verify:text-encoding`；
3. Web 构建 `npm run build`、后端构建；
4. 出站 HTTP 的 DNS 与重定向安全边界（`security:safe-http:verify`）；
5. MySQL 启动结构契约（`verify:mysql:schema-contract`）；
6. YZ 通用 SKU 编码体系与 YZ 建库 Excel 导入验收；
7. 路由权限契约（`task2:route-contract:verify`）；
8. 写事务闸门契约（`write-transaction:contract:verify`）。

数据库并发、迁移、发布前回归与 Docker 镜像构建不再占用每个 PR 的托管 Runner，改为在本地按改动范围执行：

```bash
npm run verify:db:concurrency
npm run verify:db:migration:timeout
npm run verify:db:migration
npm run verify:release
```

后端依赖里 `prebuild-install` 锁定在 `7.1.3`，不要降级，否则 sqlite3 会回退到源码编译，冷安装显著变慢。

---

## 2. 漏洞补丁更新检查

- 只读取仓库文件与 lockfile，不安装依赖，通常十几秒完成；
- 规则在 `scripts/verify-security-updates.mjs`：Node 版本固定点低于最新安全版本、主版本已 EOL，或生产依赖存在可在现有版本范围内修复的 high/critical 漏洞时失败；需大版本升级或无修复的只告警；
- 定时任务用于发现“代码没变但上游新发布了安全补丁”，失败时 GitHub 会通知维护者；
- 偶发网络失败直接重跑，不要改成忽略失败。

---

## 3. SonarCloud 分析

- `coverage` 作业执行 `npm run coverage:report` 并上传 `coverage/lcov.info`，不接触任何密钥；
- `sonarcloud` 作业持有 `SONAR_TOKEN`，运行在另一台 Runner，不执行 PR 代码，只下载覆盖率制品并由 SonarScanner 分析；
- 未配置令牌（包括来自 fork 的 PR）时只告警并跳过；
- **不是**必要检查，Sonar 服务异常或质量门未通过都不阻塞合并；
- 不要把执行代码的步骤加进 `sonarcloud` 作业。

---

## 4. 镜像发布（`docker-publish`）

流程分三段：

1. `prepare`：校验仓库配置并输出推送开关；
2. `build`：按“镜像 × 平台”矩阵并行构建，arm64 使用 GitHub 原生 ARM Runner（不经 QEMU），产物以 digest 形式推入 GHCR 暂存，构建缓存使用 registry 缓存；
3. `merge`：按镜像合并各平台 digest 生成多平台 manifest，并一次性打到各仓库的正式标签。

要点：

- 推送目标：GHCR（`ghcr.io/hf-cygg/…`）、Docker Hub 与阿里云 ACR；ACR 仅在配置了对应凭据时启用；
- 标签规则：默认分支打 `latest`，另有分支名、Git 标签与 `sha-<短哈希>`；
- 只改 `docs/**`、`spec/**`、根目录 `*.md` 的推送不会触发整条流水线（标签推送与手动触发不受影响）；
- 新增镜像时需同步扩展 `build` / `merge` 的 matrix，以及 `.github/scripts/resolve-image-repositories.sh` 中的镜像名白名单；
- 所需机密（如 `ACR_USERNAME`、`ACR_PASSWORD`）在仓库 Secrets 中配置，不写入仓库。

本地构建交付镜像：

```bash
docker build --file Dockerfile --tag ylink-frontend:local .
docker build --file backend/Dockerfile --tag ylink-backend-sqlite:local backend
docker build --file backend/Dockerfile.mysql --tag ylink-backend-mysql:local backend
docker build --file Dockerfile.onebox --tag ylink-onebox:local .
```

构建时报 Docker Hub `429 Too Many Requests`：默认 Dockerfile 已改用公开镜像源；若平台仍受限，可设置构建参数 `Y_LINK_NODE_IMAGE` 指向私有的 Node 20 bookworm-slim 镜像。

---

## 5. Mobile 基础检查

目前仅 `workflow_dispatch`，待 Mobile 工程准备就绪后再恢复 PR/push 自动触发。使用 Node.js `22.23.4`，执行 `npm ci` 与 `npm run verify:mobile:workspace` 等检查。详见 [Mobile Workspace](./Mobile-Workspace)。
