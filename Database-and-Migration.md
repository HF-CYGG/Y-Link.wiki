# Database and Migration

本页说明 SQLite 与 MySQL 的取舍、SQLite → MySQL 迁移向导、MySQL 增量脚本规则与救援模式，依据 `main` 分支 v1.5.70.17。操作细节与演练步骤见 [数据库迁移向导演练与验收手册](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BF%81%E7%A7%BB%E5%90%91%E5%AF%BC%E6%BC%94%E7%BB%83%E4%B8%8E%E9%AA%8C%E6%94%B6%E6%89%8B%E5%86%8C.md) 与 [生产大表迁移方案](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Y-Link%E7%94%9F%E4%BA%A7%E5%A4%A7%E8%A1%A8%E8%BF%81%E7%A7%BB%E6%96%B9%E6%A1%88.md)。

---

## 1. SQLite 还是 MySQL

| 维度 | SQLite（默认） | MySQL 8.4 |
| --- | --- | --- |
| 适用 | 个人、小团队、轻量部署、快速上线 | 多人高频下单/核销/入库、数据量持续增长、需要标准备份与运维体系 |
| 并发写 | 单应用进程，写入经有界单写队列串行 | 连接池并发 |
| 副本 | 只能单 onebox、单进程 | 可多副本（按 实例数 × 连接池 计算总连接数） |
| 数据位置 | `/app/data/y-link.sqlite`，必须在本地持久化磁盘 | 外置或叠加的 MySQL 容器 |

当 `GET /api/data-maintenance/database/performance` 的 `writeCoordinator.pendingWrites` 或等待超时持续升高，或需要第二个应用副本时，应迁移到 MySQL。

实际生效的数据库可能来自环境变量，也可能来自**运行时覆盖**；以管理员接口 `GET /api/data-maintenance/db-migration/runtime-override` 为准，不要凭 `.env` 或公开 `/health` 推断。

---

## 2. SQLite → MySQL 自动迁移（onebox）

在管理端“系统管理 → 数据库迁移”完成，不建议手工拼接导入。

1. 先让 MySQL 就绪。同一个 onebox 可用叠加文件启动内置 MySQL 8.4：

   ```bash
   cp .env.onebox.example .env      # 至少填写 INIT_ADMIN_PASSWORD
   docker compose -f compose.onebox.yml up -d ylink                      # 阶段一：SQLite
   # 填写 MYSQL_PASSWORD 与 MYSQL_ROOT_PASSWORD 后
   docker compose -f compose.onebox.yml -f compose.onebox.mysql.yml up -d mysql   # 阶段二：叠加 MySQL
   ```

2. 在向导中填写 `host=mysql`、`port=3306`、`database=y_link`、`user=ylink` 与 `.env` 中的 `MYSQL_PASSWORD`。连接 Linux 宿主机 MySQL 用 `host.docker.internal`；远程 MySQL 用容器可达的 DNS 或 IP，不要把数据库端口开放给所有来源。
3. 预检通过后创建自动任务。系统会：冻结写入 → 生成一致性 SQLite 快照（同时有 JSON 快照备份）→ 复制并校验数据 → 写入运行时覆盖 → 让 onebox 计划重启到 MySQL。
4. 任务状态：`queued / running / restart_pending / verifying / succeeded / failed / rolled_back`。“已写入覆盖、等待重启”不等于迁移成功。
5. 迁移期间 `/health` 的维护横幅为只读，普通写请求返回 HTTP `503`（业务码 `50301`），查询继续可用。

要点：

- 自动迁移只在 `Y_LINK_AUTOMATIC_DB_MIGRATION_ENABLED=true` 时允许。onebox 入口默认开启（具备退出码 `75` 重启守护与持久化恢复链路）；普通分体后端默认关闭。
- 迁移前先在 `.env` 确认连接池参数：`DB_POOL_SIZE`（默认 20）、`DB_CONNECT_TIMEOUT_MS`、`DB_ACQUIRE_TIMEOUT_MS`、`DB_IDLE_TIMEOUT_MS`、`DB_QUEUE_LIMIT`、`DB_MAX_QUERY_MS`。运行时覆盖只保存目标库连接信息，迁移后连接池仍读容器环境变量。
- 目标账号需要 `TRIGGER` 权限。MySQL 开启二进制日志且 `log_bin_trust_function_creators=0` 时预检会拒绝；内置 `compose.onebox.mysql.yml` 已开启该参数，外置或云 MySQL 需由 DBA 设置。
- 非同一可信内网的外置 MySQL 应设置 `DB_SSL_MODE=verify-full`（私有 CA 用 `DB_SSL_CA`）；该设置同样作用于运行时覆盖与迁移目标库。
- 切到 MySQL 并产生第一笔新业务写入后，旧 SQLite 即为历史快照，系统会禁用“直接清除覆盖/回到旧 SQLite”。回退必须恢复 MySQL 备份或执行受控反向迁移，避免静默丢单。
- 目标库必须是独立空库，字符集 `utf8mb4`。

---

## 3. 新库直接使用 MySQL

使用 `compose.mysql.yml` 与 `.env.docker.mysql.example`：

1. 先创建 MySQL 8.4 空库与专用账号；
2. 复制并填写环境变量模板；
3. **仅在确认目标库为空时**临时设置 `DB_SYNC=true` 创建完整实体结构；
4. 后端 `/health` 正常后，立即改回 `DB_SYNC=false` 并重建容器。

`backend/sql/001_init_schema.sql` 只代表历史基础结构，**不能单独作为当前版本的完整初始化脚本**。

---

## 4. 存量 MySQL 升级

存量 MySQL **禁止**开启 `DB_SYNC=true`。

1. 备份数据库及配套数据加密密钥；
2. 停止所有应用进程与业务写入（含通知 Worker）；
3. 在预发演练后，按编号顺序执行“当前线上版本之后、目标版本之前”的 `backend/sql/*.sql` 增量脚本，不能只挑最后一个；
4. 以 `DB_SYNC=false` 启动应用，通过 `/health`、登录、商品查询、下单、通知重试链路验收。

增量脚本目前编号到 `060`（`060_sku_location_stock.sql`），部分脚本的注意点：

| 脚本 | 注意 |
| --- | --- |
| `034`、`035`、`036` | 高并发索引、O2O 幂等键与业务序列、通知 Outbox；`036` 会合并历史重复收件箱并删除重复行，须停止所有旧/新应用进程与通知 Worker，并预留 DDL 窗口 |
| `043`、`044` | 出库单库存模式与账号生命周期治理（含触发器），须在隔离库连续执行两次验证幂等 |
| `056` | 前向停用订单号永久占用模型；清退前有硬性自动备份门禁，备份卷必须支持同目录硬链接 |
| `057`、`058`、`059` | 管理端两步验证与 WebAuthn；未开启 `DB_AUTO_MIGRATE` 时须手工执行，否则启动自检会阻断 |
| `060` | 多库位件数（`inv_sku_location_stock`） |

- 启动时 MySQL 会校验关键表、增量字段与索引形状；存量库漏执行脚本时，启动自检会指出需要补跑的脚本并阻止启动。
- 新增增量脚本前先确认 `main` 上最新编号，避免撞号。

---

## 5. 备份与数据维护

- 管理端“数据维护”提供 SQLite 物理备份。备份结果会回显配套数据加密密钥的 ID，但**不会**把密钥写进备份目录，需单独备份 `secrets/data-encryption.key`。
- JSON 全量导入导出默认关闭，仅在迁移或运维窗口设置 `Y_LINK_JSON_DATA_TRANSFER_ENABLED=true` 临时开启；导出包含全部客户个人信息与密码哈希，导入会清空多张业务表，均要求复核密码，导入还要求永久删除口令。
- 敏感配置（验证码网关、飞书 Webhook 等）加密落库；只恢复数据库而缺少配套密钥文件时，服务会以 `DATA_ENCRYPTION_KEY_MISSING` 进入救援模式。

---

## 6. 救援模式

启动预检、数据库初始化或迁移切换失败时，应用只启动独立的救援控制面：

- `/health` 返回 HTTP `503` 与 `status=RESCUE`，业务路径统一返回维护响应；
- 救援页面 `/database-rescue`（`rescue.html`）只调用独立的 `/api/database-rescue` 控制面（`status`、`prepare-rollback`、`rollback-to-source-sqlite`），不加载普通应用；
- 救援凭证有效期 24 小时，明文只在一次签发/轮换响应或 CLI 输出中交付。容器内轮换：

  ```bash
  node /app/backend/dist/runtime/database-rescue-cli.js rotate-credential <taskId>
  ```

- 救援接口只接受可信 HTTPS 或真实本机连接，普通局域网 HTTP 不得当作本机救援；
- 受控回退阶段固定为 `PREPARED → RESTART_READY → VERIFYING → FINALIZING → COMPLETED`，SQLite 恢复启动失败最多自动重试一次，之后稳定停在救援态；
- **不要**手工删除 runtime override、maintenance、cutover 或恢复意图文件，也不要为绕开协议部署旧程序或降级镜像。

详见 [Web 安全加固与数据库救援操作](https://github.com/HF-CYGG/Y-Link/blob/main/docs/Web%E5%AE%89%E5%85%A8%E5%8A%A0%E5%9B%BA%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%BA%93%E6%95%91%E6%8F%B4%E6%93%8D%E4%BD%9C.md)。

---

## 7. 迁移相关验证

改动自动迁移、运行时覆盖、维护屏障或 onebox 重启链路后：

```bash
npm run verify:db:migration:timeout
npm run verify:db:migration
```

`verify:db:migration` 在隔离的 Docker 环境中端到端验证 SQLite → MySQL，并支持负向场景（如 `wrong-connection`、`old-version`、`wrong-charset`、`insufficient-permissions`、`non-empty-target`、`duplicate-task`），通过环境变量 `Y_LINK_DB_MIGRATION_SCENARIO` 选择。没有 Docker CLI、Compose v2 或 daemon 未启动属于真实阻断，不能当作通过。

MySQL 并发验收：`npm run verify:db:concurrency`。
