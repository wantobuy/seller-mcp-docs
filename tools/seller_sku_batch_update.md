# `seller_sku_batch_update`

> **轻量批量更新 SKU** 的价格、库存、议价设置、SKU 上下架状态。**不需要**重传标题、图片、类目等商品详情。

适用场景：

- 每天 / 每周批量改价
- 库存同步（ERP / 1688 / 淘系拉过来的库存表）
- 关闭某几个 SKU（停售）
- 打开 / 关闭议价

按本店 `sku_code` 定位，自动做议价底价联动校验，并同步搜索索引。

---

## 参数

| 名称 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `items` | `SkuBatchUpdateInput[]` | **是** | 更新项数组，单次最多 **200 条** |

### `SkuBatchUpdateInput` 字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `sku_code` | string | **是** | 本店已存在的 SKU 货号 |
| `price_cents` | integer? | 否 | 新销售价（分），不传 = 不改 |
| `original_price_cents` | integer? | 否 | 新划线价（分），不传 = 不改 |
| `stock` | integer? | 否 | 新库存，不传 = 不改 |
| `negotiable` | boolean? | 否 | 是否允许议价，不传 = 不改 |
| `floor_price_cents` | integer? | 否 | 议价底价（分），与 `negotiable` / `price_cents` 联动校验 |
| `status` | integer? | 否 | SKU 状态：1 = 在售，2 = 停售；不传 = 不改 |

> **至少传一个修改字段**（除 `sku_code` 外）。否则该条返回「未提供任何需要修改的字段」。

---

## 返回

```json
{
  "total": 3,
  "ok_count": 2,
  "fail_count": 1,
  "results": [
    {
      "index": 0,
      "sku_code": "TS-M-BLK",
      "ok": true,
      "sku_id": 5001,
      "price_cents": 6900,
      "stock": 30,
      "status": 1,
      "negotiable": false,
      "floor_price_cents": null
    },
    {
      "index": 1,
      "sku_code": "TS-L-BLK",
      "ok": true,
      "sku_id": 5002,
      "price_cents": 6900,
      "stock": 0,
      "status": 2,
      "negotiable": false,
      "floor_price_cents": null
    },
    {
      "index": 2,
      "sku_code": "TS-XL-RED",
      "ok": false,
      "error": "sku_code 'TS-XL-RED' 不存在，请先用 seller_products_upsert 创建商品"
    }
  ]
}
```

---

## 使用示例

**批量改价**：

```json
{
  "items": [
    {"sku_code": "TS-M-BLK", "price_cents": 6900},
    {"sku_code": "TS-L-BLK", "price_cents": 6900},
    {"sku_code": "TS-XL-BLK", "price_cents": 7900}
  ]
}
```

**批量同步库存**：

```json
{
  "items": [
    {"sku_code": "TS-M-BLK", "stock": 25},
    {"sku_code": "TS-L-BLK", "stock": 0},
    {"sku_code": "TS-XL-BLK", "stock": 12}
  ]
}
```

**对某几个 SKU 开启议价（底价 5 折）**：

```json
{
  "items": [
    {"sku_code": "TS-M-BLK", "negotiable": true, "floor_price_cents": 3500, "price_cents": 6900}
  ]
}
```

> 注意：开启议价时，`floor_price_cents` 必须 < 当前 / 新的 `price_cents`。

**停售某 SKU**：

```json
{
  "items": [
    {"sku_code": "TS-L-BLK", "status": 2}
  ]
}
```

---

## 常见错误

| 错误 | 含义 |
|---|---|
| `sku_code 'xxx' 不存在` | 货号错了，或这个货号不属于本店 |
| `status 只能为 1 或 2` | 传了非法状态值 |
| `未提供任何需要修改的字段` | 除了 `sku_code` 什么都没传 |
| 议价联动校验失败 | `floor_price_cents` 缺失 / ≥ `price_cents` |

---

[← 返回工具总览](./index.md)
