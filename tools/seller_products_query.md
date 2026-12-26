# `seller_products_query`

> 查询**当前卖家自己**的商品列表。只返回本 Key 所属店铺的商品——服务端强制按店铺过滤，跨店查不到。

典型用途：

- 上传前查重（这个 `sku_code` 是不是已经有了？）
- 更新前先拿 `product_id`
- 日常查看本店在售 / 下架商品

---

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `keyword` | string? | 否 | `null` | 按商品标题或 `sku_code` 模糊搜索 |
| `sku_codes` | string[]? | 否 | `null` | 按 SKU 货号列表精确筛选（命中货号所在商品，返回完整商品含全部 SKU） |
| `product_ids` | integer[]? | 否 | `null` | 按商品 SPU ID 列表筛选 |
| `status` | integer? | 否 | `null` | 1 = 在售，2 = 未上架 / 已下架；不传查全部未删除商品 |
| `page` | integer | 否 | `1` | 页码 |
| `page_size` | integer | 否 | `20` | 每页条数，最大 50 |

---

## 返回

```json
{
  "items": [
    {
      "product_id": 10001,
      "title": "示例商品 黑色 L 码",
      "status": 1,
      "category_id": 1234,
      "brand_id": 88,
      "in_global_catalog": true,
      "skus": [
        {
          "sku_id": 5001,
          "sku_code": "SKU-2026-001",
          "spec_summary": "黑色 / L",
          "price_cents": 29900,
          "floor_price_cents": null,
          "negotiable": false,
          "stock": 10,
          "status": 1,
          "condition": "new"
        }
      ]
    }
  ],
  "total": 1,
  "page": 1,
  "page_size": 20
}
```

字段说明：

- `status`（商品 / SKU 层级）：1 = 在售，2 = 未上架 / 已下架。
- `condition`：`new` / `used` / `refurbished`。
- `in_global_catalog`：是否加入平台全局目录（跨店搜索能搜到）。

---

## 使用示例

**查重（最常见）**

```json
{
  "sku_codes": ["SKU-2026-001", "SKU-2026-002"]
}
```

`total = 0` 表示这两个货号都还没在本店出现过，可以走新建路径。

**拿 product_id 走更新路径**

```json
{
  "sku_codes": ["SKU-2026-001"]
}
```

返回的 `product_id = 10001` 之后，你在 `seller_products_upsert` 里可以直接传 `"product_id": 10001` 更新这个商品。

**模糊搜索**

```json
{
  "keyword": "连衣裙",
  "status": 1,
  "page_size": 20
}
```

---

[← 返回工具总览](./index.md)
