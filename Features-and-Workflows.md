# 功能与业务流程

本页按“端 → 模块”列出 Y-Link 的功能地图和关键业务口径。依据 `main` 分支 v1.5.70.17；更细的实现说明见仓库 `docs/project-context/` 下对应编号的文档。

---

## 1. 管理端

管理端入口为 `/login`，登录后进入同一个壳层；菜单与按钮按权限点显隐，最终授权以后端为准。

| 模块 | 主要页面入口 | 说明 | 详细文档 |
| --- | --- | --- | --- |
| 工作台与报表 | `/dashboard`、`/reports` | 业务看板、排行榜、订单钻取；报表中心支持库存、标签销量、散客、出库流水等报表与导出 | [21 工作台、报表与出库链路](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/21-%E5%B7%A5%E4%BD%9C%E5%8F%B0%E3%80%81%E6%8A%A5%E8%A1%A8%E4%B8%8E%E5%87%BA%E5%BA%93%E9%93%BE%E8%B7%AF.md) |
| 出库开单 | `/order-entry` | 键盘流录入客户、商品、数量、单价、备注，实时计算金额并生成单据 | 同上 |
| 出库列表 | `/order-list` | 单据与明细检索、导出、作废、恢复、永久删除；支持订单合并与改单修订 | 同上 |
| 产品中心 | `/base-data/products` | 商品、SKU 规格组、线上展示、图片、Excel 导入导出；批量改分类、改库位、批量升级 YZ 编码 | [22 产品、SKU、标签与 O2O 商品管理](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/22-%E4%BA%A7%E5%93%81%E3%80%81SKU%E3%80%81%E6%A0%87%E7%AD%BE%E4%B8%8E%20O2O%20%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.md) |
| 标签与库位 | `/base-data/tags`、`/base-data/master-data` | 商品标签；分类与库位（库位管理支持规格组合筛选与批量移入/移出） | 同上、[25 库存管理、条码与盘点](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/25-%E5%BA%93%E5%AD%98%E7%AE%A1%E7%90%86%E3%80%81%E6%9D%A1%E7%A0%81%E4%B8%8E%E7%9B%98%E7%82%B9.md) |
| 库存管理 | `/inventory/scan`、`/inventory/stocks`、`/inventory/stocktakes`、`/inventory/docs`、`/inventory/logs` | 扫码出入库、当前库存、库存盘点（盲盘）、库存单据、库存流水  | [25 库存管理、条码与盘点](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/25-%E5%BA%93%E5%AD%98%E7%AE%A1%E7%90%86%E3%80%81%E6%9D%A1%E7%A0%81%E4%B8%8E%E7%9B%98%E7%82%B9.md) |
| 入库管理 | `/inbound-scan`、`/inbound-manage` | 供货方送货单的扫码核验、入库、冲销与现场改单 | [23 入库、供应方与库存核验](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/23-%E5%85%A5%E5%BA%93%E3%80%81%E4%BE%9B%E5%BA%94%E6%96%B9%E4%B8%8E%E5%BA%93%E5%AD%98%E6%A0%B8%E9%AA%8C.md) |
| O2O 控制台 | `/o2o-console/products` 等 | 线上商品展示、预订单查询、核销、退货处理、订单池分栏 | [32 O2O 预订单、核销、退货与正式出库联动](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/32-O2O%20%E9%A2%84%E8%AE%A2%E5%8D%95%E3%80%81%E6%A0%B8%E9%94%80%E3%80%81%E9%80%80%E8%B4%A7%E4%B8%8E%E6%AD%A3%E5%BC%8F%E5%87%BA%E5%BA%93%E8%81%94%E5%8A%A8.md) |
| 系统管理 | `/system/*` | 用户中心（管理端用户、供货方、客户端用户）、系统配置、通知中心、审计日志、数据库迁移与数据维护 | [24 系统管理、用户中心与客服工作台](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/24-%E7%B3%BB%E7%BB%9F%E7%AE%A1%E7%90%86%E3%80%81%E7%94%A8%E6%88%B7%E4%B8%AD%E5%BF%83%E4%B8%8E%E5%AE%A2%E6%9C%8D%E5%B7%A5%E4%BD%9C%E5%8F%B0.md) |
| 客服工作台 | `/system/customer-service` | 受理客户反馈，支持指派、状态流转、内部备注，SSE 实时推送 | [33 反馈会话与实时客服闭环](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/33-%E5%8F%8D%E9%A6%88%E4%BC%9A%E8%AF%9D%E4%B8%8E%E5%AE%9E%E6%97%B6%E5%AE%A2%E6%9C%8D%E9%97%AD%E7%8E%AF.md) |

内置角色：管理员（`admin`）拥有全部权限；运营人员（`operator`）默认拥有库存与盘点的查看/操作权限和商品管理权限；供货方账号只能使用送货单相关页面。

---

## 2. 客户端

入口 `/client/login`，页面包括 `/client/mall`（商品大厅）、`/client/cart`（购物车）、`/client/checkout`（结算）、`/client/profile`（个人中心）。

- **注册登录**：用户名、手机号、邮箱、工号等账号能力；支持短信/邮件验证码（阿里云 PNVS 等通道由管理端配置）。
- **账号类型**：个人账号（含教师邀请码注册的个人账号）下单一律按“散客”口径；“部门订”只能由管理员创建并绑定部门节点的部门共享账号提交。
- **商品大厅与购物车**：浏览、搜索、分类、加购；购物车缓存按账号隔离，换号会清理。
- **预订下单**：下单时占用库存、生成预订单，支持幂等重试。
- **我的订单**：查看进度；待取货阶段可“修改订单”（单笔最多成功修改 3 次）与“撤回订单”；已核销后可申请退货。
- **反馈与客服**：提交反馈、追加消息、确认已解决、撤回、满意度评价，通过 SSE 接收客服回复。

详见 [31 客户端鉴权、商城、购物车与结算](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/31-%E5%AE%A2%E6%88%B7%E7%AB%AF%E9%89%B4%E6%9D%83%E3%80%81%E5%95%86%E5%9F%8E%E3%80%81%E8%B4%AD%E7%89%A9%E8%BD%A6%E4%B8%8E%E7%BB%93%E7%AE%97.md)。

---

## 3. 供货方

- 独立账号登录，入口为 `/supplier-delivery`（录入送货单）、`/supplier-history`（历史送货单）。
- 可改单、撤销、删除未入库单据；已入库单据的删除需要服务端永久删除密码校验。
- 管理端在 `/inbound-scan` 扫码核验后入库，库存随之回写并写入库存流水。

---

## 4. O2O 订单状态口径

统一以后端枚举为准（完整口径见 [订单状态说明](https://github.com/HF-CYGG/Y-Link/blob/main/docs/%E8%AE%A2%E5%8D%95%E7%8A%B6%E6%80%81%E8%AF%B4%E6%98%8E.md)）。

**预订单主状态**

| 状态 | 含义 |
| --- | --- |
| `pending` | 待核销：用户已下单，等待到店核销 |
| `verified` | 已核销：门店核销完成，生成后台出库单 |
| `cancelled` | 已取消：包含超时自动取消、客户撤回、管理端取消 |

**退货申请状态**：`pending`（待退货核销）、`verified`（已回库）、`rejected`（已拒绝）。

**商家特殊状态** `businessStatus`：在不改变主状态的前提下向用户同步进度，管理端常规可选“待发货、备货中、请取货、已完结、其他（售后）”。

**单号与核销码**：预订单号前缀 `PO`，退货单号前缀 `RO`；核销台可直接输入单号或核销码。

**取消来源**：`statusReport.cancellationSource` 区分 `client`、`admin`、`system`；历史记录可能为空，页面只降级展示“历史记录”，不臆测来源。

---

## 5. 库存口径速查

- **库存真值**是 SKU 的 `current_stock`；商品库存 = 当前版本且启用的 SKU 合计。
- 所有物理库存变动统一经过库存记账服务，并为每个 SKU 写一条带前后值的库存流水；新增库存场景禁止在业务代码里手写增减。
- **预订占用**不改变物理库存；可用库存 = 物理库存 − 预订占用。
- **多库位**：同一规格可分放多个库位，`locationId` 是主库位，其余库位的件数单独记录；扣减先扣主库位，再按库位编码升序扣其他库位。
- **编码规则**：新规格按 `WC + 两位分类编码 + 三位流水号` 生成 SKU 编码；已打印标签的编码一律保留。条码为空时以 SKU 编码作为扫码条码（Code128）。
- **盘点**：盲盘，账面数与差异只下发给有审批权限的账号；处理方式包括调整库存（盘盈/盘亏）、报损、重新盘点、暂不处理。
- **成本价**只对拥有 `products:manage` 的账号可见。

详见 [25 库存管理、条码与盘点](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/25-%E5%BA%93%E5%AD%98%E7%AE%A1%E7%90%86%E3%80%81%E6%9D%A1%E7%A0%81%E4%B8%8E%E7%9B%98%E7%82%B9.md) 与 [44 核心实体与关键数据关系](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/44-%E6%A0%B8%E5%BF%83%E5%AE%9E%E4%BD%93%E4%B8%8E%E5%85%B3%E9%94%AE%E6%95%B0%E6%8D%AE%E5%85%B3%E7%B3%BB.md)。

---

## 6. 通知与客服

- 通知中心支持站内收件箱、邮件、飞书三类渠道，按规则匹配事件后投递；外部渠道为“至少一次”交付，第三方侧需要严格防重时应配置其幂等能力。
- 验证码网关、飞书 Webhook 与签名密钥落库时使用 AES-256-GCM 加密，密钥文件位于数据目录，备份数据库时必须同时备份。
- 客服消息与通知联动见 [33 反馈会话与实时客服闭环](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/33-%E5%8F%8D%E9%A6%88%E4%BC%9A%E8%AF%9D%E4%B8%8E%E5%AE%9E%E6%97%B6%E5%AE%A2%E6%9C%8D%E9%97%AD%E7%8E%AF.md) 和 [43 系统配置、通知中心与数据库迁移](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/43-%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE%E3%80%81%E9%80%9A%E7%9F%A5%E4%B8%AD%E5%BF%83%E4%B8%8E%E6%95%B0%E6%8D%AE%E5%BA%93%E8%BF%81%E7%A7%BB.md)。
