# API Reference

以下为常用接口入口（详见源码 routes）：

- 健康检查：`GET /health`
- 产品列表：`GET /api/products`
- 标签列表：`GET /api/tags`
- 出库单列表：`GET /api/orders`
- 工作台统计：`GET /api/dashboard`

---

## 鉴权相关（示意）

- 登录：`POST /api/auth/login`
- 当前用户：`GET /api/auth/me`

---

## 建议

- 在 Postman / Apifox 中建立环境：
  - `baseUrl=http://127.0.0.1:3001`
- 先调通 `/health` 再进行业务接口联调