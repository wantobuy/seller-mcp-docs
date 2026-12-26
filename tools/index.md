# 工具参考

> 商家端商品管理 MCP 提供 5 个工具。工具名与参数以你线上 `tools/list` 实时返回为准。

| 工具 | 作用 | 写/读 |
|---|---|---|
| [`seller_taxonomy_search`](./seller_taxonomy_search.md) | 查询平台类目 / 品牌，拿到合法 `category_id` / `brand_id` | 只读 |
| [`seller_products_query`](./seller_products_query.md) | 查询本店已有商品（查重、改前取 product_id） | 只读 |
| [`seller_products_upsert`](./seller_products_upsert.md) | 批量新增 / 更新 SPU + SKU（含 dry_run 预检） | 写 |
| [`seller_sku_batch_update`](./seller_sku_batch_update.md) | 轻量批量改价 / 改库存 / 改议价 / 改 SKU 上下架 | 写 |
| [`seller_products_set_status`](./seller_products_set_status.md) | 批量上架 / 下架商品 | 写 |

---

## 推荐组合

**首次录商品**：

```
seller_taxonomy_search → seller_products_query → seller_products_upsert(dry_run=True)
→ seller_products_upsert(dry_run=False, auto_publish=False)
→ seller_products_set_status(action="publish")
```

**日常改价改库存**：

```
seller_sku_batch_update
```

**下架**：

```
seller_products_set_status(action="unpublish")
```
