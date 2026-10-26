# Mobile Workspace

本页说明 `apps/mobile` 与 `packages/*` 的现状与边界，依据 `main` 分支 v1.5.70.17。权威说明见 [60 移动端工程与共享基础](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/60-%E7%A7%BB%E5%8A%A8%E7%AB%AF%E5%B7%A5%E7%A8%8B%E4%B8%8E%E5%85%B1%E4%BA%AB%E5%9F%BA%E7%A1%80.md)、[61 Mobile API Contract](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/61-Mobile-API-Contract.md) 与 [62 Mobile Auth Contract](https://github.com/HF-CYGG/Y-Link/blob/main/docs/project-context/62-Mobile-Auth-Contract.md)。

---

## 1. 现状

- 仓库包含 `apps/mobile`（Expo 工程）与 `packages/*`（跨端共享基础），均纳入根 npm workspace，统一使用根 `package-lock.json`，不改变现有 Vue Web、Express 后端、数据库或部署方式。
- 已交付：Expo 路由占位、providers、SecureStore/SQLite 基础、平台能力接口、共享包骨架与跨端 Contract、Mobile CI 检查。
- **尚未接入真实 API**：没有实现正式登录会话、服务端购物车、订单、库存、退货、相机、相册、通知或 Deep Link；EAS 发布、正式包名与签名均未配置。
- 未运行模拟器或真机验证时，只能依据 SQLite migration 专项测试、typecheck 与 Android JS bundle export 判断工程基础；这不代表设备交互、签名 APK 或发布链路可用。

后端已提供 `/api/v1/mobile-auth/*` 认证接口（见 [API Reference](./API-Reference)），其契约独立于 Web 客户端认证。

---

## 2. 目录

| 路径 | 说明 |
| --- | --- |
| `apps/mobile` | 根 workspace 中的 Expo package，自身保留 manifest，依赖统一锁定在根 lockfile |
| `packages/api-client` | `@ylink/api-client`：传输无关的 HTTP 契约与 Native/Web adapter |
| `packages/shared-types` | `@ylink/shared-types`：已核对的跨端客户端 Contract 真源 |
| `packages/domain`、`packages/validation`、`packages/design-tokens` | 已纳入 workspace 的最小共享边界，尚未由 Mobile 消费 |

Mobile 已正式依赖 `@ylink/shared-types` 与 `@ylink/api-client`。**只能通过 `@ylink/*` 包名消费共享包，禁止用相对路径跨目录导入 `packages/*`。**

---

## 3. 常用命令

Mobile 固定使用 Node.js `22.23.4`。

```bash
npm ci
npm run verify:mobile:workspace
npm --workspace y-link-mobile run dependencies:check
npm --workspace y-link-mobile run test:db
npm --workspace y-link-mobile run typecheck
npm --workspace y-link-mobile run export:android
node ./node_modules/typescript/bin/tsc -p packages/tsconfig.json --noEmit
node --experimental-strip-types --test packages/api-client/test/*.test.ts
```

开发者、GitHub Actions 与 Expo/EAS 构建统一使用根 workspace 与根 lockfile。

---

## 4. CI

`Mobile 基础检查` 工作流目前仅手动触发（`workflow_dispatch`），触发路径范围规划为 `apps/mobile/**`、`packages/**`、`.npmrc` 与专用检查脚本；仅修改 Web、后端或根锁文件不会启动 Mobile 构建。详见 [GitHub Actions](./GitHub-Actions)。
