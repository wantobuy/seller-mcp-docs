# `seller_products_set_status`

> **批量上架或下架**商品（SPU 维度）。平台不提供「删除商品」工具——下架即可，避免误删导致订单 / 评价历史断裂。

---

## 参数

| 名称 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `action` | `"publish"` \| `"unpublish"` | **是** | `publish` = 上架在售（并同步到搜索索引）；`unpublish` = 下架（并从搜索索引移除） |
| `product_ids` | integer[]? | 否 | 商品 SPU ID 列表 |
| `sku_codes` | string[]? | 否 | 传入 SKU 货号时，自动操作这些 SKU **所属的整个商品**（商品下所有 SKU 一起上下架） |

> `product_ids` 与 `sku_codes` **至少传一个**。单次最多 200 个商品。

---

## 返回

```json
{
  "total": 2,
  "ok_count": 2,
  "fail_count": 0,
  "results": [
    {"product_id": 10001, "ok": true, "status": 1},
    {"product_id": 10002, "ok": true, "status": 1}
  ]
}
```

失败的项带 `error` 字段，例如该商品已删除或不属于本店。

---

## 使用示例

**按 product_id 上架**：

```json
{
  "action": "publish",
  "product_ids": [10001, 10002]
}
```

**按 sku_code 下架**（你只知道几个货号，不知道它们属于哪个 SPU）：

```json
{
  "action": "unpublish",
  "sku_codes": ["TS-M-BLK", "TS-L-BLK"]
}
```

---

## 与 `seller_sku_batch_update.status` 的区别

| 工具 | 操作粒度 | 影响搜索索引 |
|---|---|---|
| `seller_products_set_status` | **商品（SPU）**：整个商品上下架 | ✅ 全量加 / 减 |
| `seller_sku_batch_update.status` | **SKU**：只停售某几个规格 | ✅ 单 SKU 同步 |

**典型场景**：

- 新品录入完成，整个商品要让买家看到 → `set_status(publish)`
- 某个颜色 / 尺码暂时没货，先停售但其他颜色还能卖 → `sku_batch_update(status=2)`

---

[← 返回工具总览](./index.md)
