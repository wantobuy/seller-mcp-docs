# `seller_products_upsert`

> 批量**新增或更新**商品（SPU + SKU）。单个商品内部原子保存，**不同商品独立成败**（部分成功）。

---

## 推荐使用流程

1. **先查类目**：`seller_taxonomy_search` 拿叶子类目 ID / 品牌 ID
2. **先查重**：`seller_products_query` 看 `sku_code` 是否已存在
3. **预检**：传 `dry_run=true`（默认），只校验不写库，看 `results[].errors`
4. **写入**：校验全过后，传 `dry_run=false`；建议 `auto_publish=false` 先建成「未上架」
5. **人工确认后上架**：`seller_products_set_status(action="publish")`
6. **部分失败重试**：只挑出错的商品修正后重发，可带同一个 `request_id` 防重复提交

---

## 匹配规则

- 传了 `product_id`：**更新该商品**（必须属于本店），SKU 按 `sku_code` 匹配更新或新增。
- 未传 `product_id`：
  - 若传入的 `sku_code` 已属于本店**某一个**已有商品 → 自动更新那个商品。
  - 若 `sku_code` 在本店不存在 → 新建商品。
  - 若这批 `sku_code` **分属多个**已有商品 → 返回 `sku_codes_span_products` 错误，不要强塞。
- 若 `sku_code` 已被本店**别的商品**占用且你传了 `product_id` → 返回 `sku_belongs_to_other_product`。

---

## 参数

### 顶层参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `items` | `ProductUpsertInput[]` | 是 | — | 商品数组，单次 **1~20 个**，每个至少 1 个 SKU |
| `dry_run` | boolean | 否 | `true` | `true` = 只校验不写库；`false` = 真正写入并同步搜索索引 |
| `auto_publish` | boolean | 否 | `false` | `false` = 新建商品状态 = **未上架**；`true` = 直接在售 |
| `request_id` | string? | 否 | `null` | 批次幂等 ID，最长 64 字符，建议 UUID |

### `ProductUpsertInput` 字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `product_id` | integer? | 否 | 已有商品 SPU ID。传入则更新该商品（须属于本店）；不传则按 `sku_code` 自动匹配 |
| `title` | string | **是** | 商品标题，1~256 字 |
| `subtitle` | string? | 否 | 副标题，≤ 512 字；更新时省略 = 保持原副标题 |
| `description` | string? | 否 | 文字详情描述；省略 = 保持原描述 |
| `category_id` | integer? | 否 | 平台叶子类目 ID（`is_leaf=true`）。**新建建议必填**；更新省略 = 保持原类目 |
| `brand_id` | integer? | 否 | 平台品牌 ID；更新省略 = 保持原品牌 |
| `main_images` | string[]? | 否 | 主图 URL 列表（第一张为封面），支持 `https://` 或 `/uploads/`；更新省略 = 保留原图 |
| `detail_images` | string[]? | 否 | 详情图 URL 列表；更新省略 = 保留原图 |
| `in_global_catalog` | boolean? | 否 | 是否加入平台全局目录（供跨店搜索）；新建默认 `true` |
| `public_attributes` | object? | 否 | 公开属性键值对，如 `{"材质": "棉", "适用人群": "女"}` |
| `product_specs` | object[]? | 否 | 规格维度说明，如 `[{"name": "颜色", "values": ["黑", "白"]}]` |
| `skus` | `SkuUpsertInput[]` | **是** | SKU 列表，至少 1 个，最多 100 个；同一商品内 `sku_code` 不可重复 |
| `remove_missing_skus` | boolean | 否 | 默认 `false`：本次未传入的老 SKU 保持不变。`true`：把未传入的老 SKU 下架（不物理删除） |

### `SkuUpsertInput` 字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `sku_code` | string | **是** | SKU 商家货号，1~64 字，**同一卖家内唯一**。幂等键：更新同一规格时保持不变 |
| `price_cents` | integer | **是** | 销售价（**分**），非负整数 |
| `stock` | integer | 否 | 可售库存，默认 0 |
| `spec_values` | object | 否 | 规格键值对，如 `{"颜色": "黑色", "尺码": "L"}`；单规格商品可传 `{}` |
| `spec_summary` | string? | 否 | 规格展示摘要；不传则按 `spec_values` 自动生成（如 `黑色 / L`） |
| `original_price_cents` | integer? | 否 | 划线价 / 原价（分） |
| `negotiable` | boolean | 否 | 是否允许买家议价，默认 `false`。为 `true` 时必须给合法的 `floor_price_cents` |
| `floor_price_cents` | integer? | 否 | 议价底价（分）。仅 `negotiable=true` 时有效，且必须 > 0 且 < `price_cents` |
| `condition` | string | 否 | `new`（默认）/ `used` / `refurbished` |
| `image_url` | string? | 否 | SKU 图片 URL：`https://` 公网链接或 `/uploads/` 路径 |

---

## 返回

### `dry_run = true` 时

```json
{
  "dry_run": true,
  "total": 2,
  "ok_count": 1,
  "fail_count": 1,
  "results": [
    {
      "index": 0,
      "ok": true,
      "action": "validated",
      "planned_action": "create",
      "product_id": null,
      "sku_plan": [
        {"sku_code": "SKU-2026-001", "action": "create"}
      ],
      "warnings": ["未设置 category_id，建议用 seller_taxonomy_search 匹配叶子类目"]
    },
    {
      "index": 1,
      "ok": false,
      "errors": [
        {"field": "skus[0].price_cents", "code": "invalid_value", "message": "price_cents 必须为非负整数（分）"}
      ]
    }
  ],
  "hint": "本次 dry_run=True 仅完成校验，未写入数据库..."
}
```

### `dry_run = false` 时

```json
{
  "dry_run": false,
  "total": 1,
  "ok_count": 1,
  "fail_count": 0,
  "results": [
    {
      "index": 0,
      "ok": true,
      "action": "created",
      "product_id": 10001,
      "product_status": 2,
      "skus": [
        {"sku_code": "SKU-2026-001", "sku_id": 5001, "action": "created"}
      ],
      "warnings": []
    }
  ]
}
```

如果命中幂等（同一 `request_id`），顶层会多一个 `"idempotent_replay": true`。

---

## 使用示例

**预检一批新建商品**：

```json
{
  "items": [
    {
      "title": "纯棉圆领 T 恤 男款",
      "category_id": 1234,
      "main_images": ["https://cdn.example.com/tshirt.jpg"],
      "skus": [
        {"sku_code": "TS-M-BLK", "price_cents": 7900, "stock": 20, "spec_values": {"颜色": "黑", "尺码": "M"}},
        {"sku_code": "TS-L-BLK", "price_cents": 7900, "stock": 15, "spec_values": {"颜色": "黑", "尺码": "L"}}
      ]
    }
  ],
  "dry_run": true
}
```

**预检通过后写入（先建成未上架）**：

```json
{
  "items": [ /* 同上 */ ],
  "dry_run": false,
  "auto_publish": false,
  "request_id": "batch-2026-12-26-tshirt"
}
```

**更新已有商品（补图 / 加新 SKU）**：

```json
{
  "items": [
    {
      "product_id": 10001,
      "title": "纯棉圆领 T 恤 男款（升级版）",
      "main_images": ["https://cdn.example.com/tshirt-v2.jpg"],
      "skus": [
        {"sku_code": "TS-M-BLK", "price_cents": 6900, "stock": 30},
        {"sku_code": "TS-XL-BLK", "price_cents": 7900, "stock": 10, "spec_values": {"颜色": "黑", "尺码": "XL"}}
      ]
    }
  ],
  "dry_run": false,
  "auto_publish": false
}
```

> 未传入的老 SKU（`TS-L-BLK`）保持不变；想让它下架需显式传 `remove_missing_skus: true`。

---

## 常见错误（在 `results[].errors[]`）

| code | 含义 |
|---|---|
| `product_not_found` | `product_id` 不存在或不属于本店 |
| `product_deleted` | 该商品已被删除 |
| `invalid_category` | 类目不是有效叶子类目 |
| `invalid_brand` | 品牌 ID 不存在 |
| `sku_belongs_to_other_product` | 这个 `sku_code` 已被本店另一个商品占用（附 `existing_product_id`） |
| `sku_codes_span_products` | 你这批的多个 sku_code 分属本店多个商品 |
| `sku_code_conflict` | 并发写入冲突，重试即可 |
| `floor_price_required` | 议价开启但没给底价 |
| `floor_price_must_be_below_price` | 底价 ≥ 售价 |
| `save_failed` | 保存失败，服务端已记日志，重试或联系平台 |

---

[← 返回工具总览](./index.md)
