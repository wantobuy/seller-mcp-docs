# 接入参考

## 端点

```
POST https://<your-shop-slug>.wantobuy.com.cn/seller-mcp/
```

- 协议：JSON-RPC 2.0 over Streamable HTTP
- Content-Type：`application/json`
- Accept：`application/json, text/event-stream`

同一店铺的所有写操作都绑定到**你这个 Key 对应的店铺**。入参里**没有**也**不需要**传 shop_id / seller_id——服务端从 Key 反查店铺，这样就算 AI 工具被注入、也越权不到别家。

---

## 鉴权

```http
Authorization: Bearer sk_你的完整Key
```

- Key 在卖家后台 **「商家 AI 助手」** 页面开通。
- Key 只在「开通 / 重置」那一刻完整返回一次，其他地方只保留脱敏提示（如 `sk_AbC...z9wQ`）。
- Key 在服务端以 SHA-256 存储，平台也不保留明文。**丢失只能重置。**
- 「商家 AI 助手」Key 和对客「导购 Agent」Key 是**两套独立**的：
  - 商品管理 Key 可以读 + 写。
  - 对客导购 Key 即使被拿过来调写工具，也会被拒绝（这是为了防止买家话术注入让商品被改价）。

---

## 限流与配额

| 维度 | 默认 |
|---|---|
| 速率 | 20 请求 / 秒 |
| 每日调用量 | 20,000 次 / 天 |

触发限流时返回带 `retryable: true` 的错误，建议客户端做**指数退避**（如 1s / 2s / 4s）。

---

## 批量上限

| 工具 | 上限 |
|---|---|
| `seller_products_upsert` | 单次 ≤ **20 个商品**；每商品 ≤ 100 个 SKU |
| `seller_sku_batch_update` | 单次 ≤ **200 条** |
| `seller_products_set_status` | 单次 ≤ **200 个商品** |
| `seller_taxonomy_search.limit` | ≤ 50 |
| `seller_products_query.page_size` | ≤ 50 |

超过上限会返回 `batch_size_exceeded`。

---

## 金额与单位约定

- **所有价格字段一律是「分」的整数**。
  - 299.00 元 → `29900`
  - 39.9 元 → `3990`
- **不要传带小数点的元**——服务端按整数解析，`299.00` 会被当作非法输入。

字段说明：

| 字段 | 含义 |
|---|---|
| `price_cents` | 销售价（分） |
| `original_price_cents` | 划线价 / 原价（分），可选 |
| `floor_price_cents` | 议价底价（分），仅 `negotiable=true` 时有效 |

议价联动约束：

- `negotiable=true` 时，必须给 `floor_price_cents`（> 0）。
- 底价必须 **小于** 售价（`floor_price_cents < price_cents`）。
- `negotiable=false` 时，传入的 `floor_price_cents` 会被忽略并清空。

---

## 图片字段

- 支持**公网 https:// 图片链接**。
- 也支持平台已上传的 `/uploads/xxx.jpg` 路径。
- 更新商品时，`main_images` / `detail_images` **省略 = 保留原图**；传空数组 `[]` 也保留原图。想清空图片需显式传空数组并在未来版本支持——目前版本不推荐删除主图。

> 外链图片自动转存到平台 OSS 目前**尚未实现**，建议先用稳定的图床（如你自己的 CDN），或先在卖家后台手动上传后再回写 SKU。

---

## 商品状态约定

| 值 | 含义 |
|---|---|
| 1 | 在售 |
| 2 | 未上架 / 已下架 |

- 新建商品默认是 **未上架（2）**，除非显式传 `auto_publish=true`。
- 更新已有商品时，`auto_publish=true` 会**顺便把它上架**；`auto_publish=false` 保持原状态不动。
- 平台**不提供删除商品的工具**——避免误删导致订单历史、评价链断裂。下架即可。

---

## 幂等

`seller_products_upsert` 支持批次幂等：

```json
{
  "items": [ ... ],
  "dry_run": false,
  "request_id": "batch-2026-12-26-001"
}
```

- `request_id` 最长 64 字符，建议 UUID 或 `batch-<日期>-<序号>`。
- 24 小时内同一个 `request_id` 重复提交，直接返回**首次写入的结果**，响应里会带 `"idempotent_replay": true`。
- `dry_run=true` 时不做幂等缓存——预检可以反复跑。

**重试策略**：

- 部分商品失败（返回 `results[].ok = false`）时，只挑出错的那几条修正后重发一次；不要整批无脑重试，否则已成功的商品会被重复更新（虽然 sku_code 相同不会重复建品，但价格可能被覆盖成旧值）。
- 网络异常 / 5xx 时，带同一个 `request_id` 重发即可。

---

## 错误格式

工具调用出错时，响应统一为：

```json
{
  "error": {
    "code": "invalid_api_key",
    "message": "API Key 无效或已重置",
    "retryable": false,
    "fix_hint": "请在卖家后台左侧菜单「商家 AI 助手」页面开通并复制商品管理专用 Key"
  }
}
```

**鉴权 / 权限类常见 code**：

| code | 含义 | 处理 |
|---|---|---|
| `missing_bearer_token` | 没带 `Authorization` 头 | 检查 MCP 配置的 headers |
| `invalid_api_key` | Key 错 / 已重置 / 已停用 | 重置 Key |
| `api_key_disabled` | Key 被停用 | 回后台「启用」 |
| `write_key_required` | 用了对客导购 Key 调写工具 | 换「商家 AI 助手」Key |
| `permission_denied` | Key 类型不对 | 同上 |
| `seller_not_bound` | Key 没绑定店铺 | 重新开通 |

**数据校验类常见 code**（在 `results[].errors[]` 里）：

| code | 含义 |
|---|---|
| `invalid_value` | 字段值不合法（如图片 URL 不是 https） |
| `product_not_found` | 传的 `product_id` 不存在或不属于本店 |
| `product_deleted` | 该商品已被删除 |
| `invalid_category` | `category_id` 不是有效叶子类目 |
| `invalid_brand` | `brand_id` 不存在 |
| `sku_belongs_to_other_product` | 这个 `sku_code` 已被本店另一个商品占用 |
| `sku_codes_span_products` | 你这批的多个 sku_code 分属本店多个商品，无法合并 |
| `sku_code_conflict` | 并发写入冲突，重试即可 |
| `floor_price_required` | 开了议价但没给底价 |
| `floor_price_must_be_below_price` | 底价 ≥ 售价 |
| `batch_size_exceeded` | 超过批量上限 |

---

## 下一步

- 每个工具的完整参数与返回：[工具参考](../tools/index.md)
- 完整 curl 演示：[端到端教程](./e2e-tutorial.md)
