# 端到端教程

以一份淘系导出的商品表为例，**从零到上架**完整跑一遍。下面用裸 `curl` 演示，等价于在任意 MCP 客户端里调工具。

---

## 初始数据（你手头的 Excel / CSV）

| sku_code | 标题 | 类目（自由文本） | 品牌 | 售价（元） | 库存 | 颜色 | 尺码 | 主图 |
|---|---|---|---|---|---|---|---|---|
| TS-M-BLK | 纯棉圆领 T 恤 男款 | 男装 > T 恤 | Uniqlo | 79.00 | 20 | 黑 | M | https://cdn.example.com/tshirt-black-m.jpg |
| TS-L-BLK | 纯棉圆领 T 恤 男款 | 男装 > T 恤 | Uniqlo | 79.00 | 15 | 黑 | L | https://cdn.example.com/tshirt-black-l.jpg |
| TS-M-WHT | 纯棉圆领 T 恤 男款 | 男装 > T 恤 | Uniqlo | 79.00 | 18 | 白 | M | https://cdn.example.com/tshirt-white-m.jpg |

**注意**：`79.00` 元 → **分** = `7900`。

---

## Step 0：环境变量

```bash
export SELLER_MCP="https://<your-shop-slug>.wantobuy.com.cn/seller-mcp/"
export SELLER_KEY="sk_你的完整Key"
```

下面所有 curl 都通过同一个辅助函数发请求：

```bash
call() {
  curl -sS -X POST "$SELLER_MCP" \
    -H "Authorization: Bearer $SELLER_KEY" \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d "$1"
}
```

---

## Step 1：把自由类目「男装 T 恤」映射成叶子类目 ID

```bash
call '{
  "jsonrpc": "2.0", "id": 1, "method": "tools/call",
  "params": {
    "name": "seller_taxonomy_search",
    "arguments": {"keyword": "T恤", "kind": "category", "limit": 10}
  }
}'
```

从返回里挑一个 `is_leaf: true` 的项，记下来：

```
category_id = 2201  # 假设
```

同样查品牌：

```bash
call '{
  "jsonrpc": "2.0", "id": 2, "method": "tools/call",
  "params": {
    "name": "seller_taxonomy_search",
    "arguments": {"keyword": "uniqlo", "kind": "brand"}
  }
}'
```

```
brand_id = 1008  # 假设
```

> 这一步**禁止 AI 凭空编 ID**。如果你不确定，就用 `parent_id` 一层层下钻。

---

## Step 2：查重

```bash
call '{
  "jsonrpc": "2.0", "id": 3, "method": "tools/call",
  "params": {
    "name": "seller_products_query",
    "arguments": {"sku_codes": ["TS-M-BLK", "TS-L-BLK", "TS-M-WHT"]}
  }
}'
```

如果返回 `total = 0`：这批货号都没在本店出现过，可以走新建路径。

如果返回 `total > 0`：说明某些货号已经在本店了。可以：

- 在 Upsert 里不传 `product_id`——服务端会自动把 SKU 合并到那个已有商品；
- 或显式传 `product_id` 更新那个商品。

---

## Step 3：预检（`dry_run=true`）

```bash
call '{
  "jsonrpc": "2.0", "id": 4, "method": "tools/call",
  "params": {
    "name": "seller_products_upsert",
    "arguments": {
      "dry_run": true,
      "items": [
        {
          "title": "纯棉圆领 T 恤 男款",
          "category_id": 2201,
          "brand_id": 1008,
          "main_images": ["https://cdn.example.com/tshirt-black-m.jpg"],
          "skus": [
            {"sku_code": "TS-M-BLK", "price_cents": 7900, "stock": 20,
             "spec_values": {"颜色": "黑", "尺码": "M"},
             "image_url": "https://cdn.example.com/tshirt-black-m.jpg"},
            {"sku_code": "TS-L-BLK", "price_cents": 7900, "stock": 15,
             "spec_values": {"颜色": "黑", "尺码": "L"},
             "image_url": "https://cdn.example.com/tshirt-black-l.jpg"},
            {"sku_code": "TS-M-WHT", "price_cents": 7900, "stock": 18,
             "spec_values": {"颜色": "白", "尺码": "M"},
             "image_url": "https://cdn.example.com/tshirt-white-m.jpg"}
          ]
        }
      ]
    }
  }'
```

**必须**看到 `"ok": true, "planned_action": "create"` 才算过。如果有 `errors[]`，修完数据再跑一次预检，直到全部通过。

---

## Step 4：正式写入（先建成「未上架」）

```bash
call '{
  "jsonrpc": "2.0", "id": 5, "method": "tools/call",
  "params": {
    "name": "seller_products_upsert",
    "arguments": {
      "dry_run": false,
      "auto_publish": false,
      "request_id": "batch-2026-12-26-tshirt-001",
      "items": [ /* 同上 */ ]
    }
  }
}'
```

返回里记下来：

```
product_id = 10001
product_status = 2   # 未上架
```

**为什么不直接 `auto_publish=true`？**

- 让你在卖家后台人工确认一遍图片、价格、规格展示没错，再上架。
- 一旦直接上架就被买家 / 搜索引擎索引了，发现错价损失很大。

---

## Step 5：人工确认后上架

```bash
call '{
  "jsonrpc": "2.0", "id": 6, "method": "tools/call",
  "params": {
    "name": "seller_products_set_status",
    "arguments": {
      "action": "publish",
      "product_ids": [10001]
    }
  }
}'
```

```
results[0].status = 1   # 在售
```

到这一步买家就能在店里搜到了。

---

## Step 6：日常改价 / 改库存

比如过了两周，白 M 卖得好，加库存 + 涨价 5 元：

```bash
call '{
  "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": {
    "name": "seller_sku_batch_update",
    "arguments": {
      "items": [
        {"sku_code": "TS-M-WHT", "price_cents": 8400, "stock": 50}
      ]
    }
  }
}'
```

黑 L 卖不动，先停售（不删除商品，其他 SKU 继续卖）：

```bash
call '{
  "jsonrpc": "2.0", "id": 8, "method": "tools/call",
  "params": {
    "name": "seller_sku_batch_update",
    "arguments": {
      "items": [
        {"sku_code": "TS-L-BLK", "status": 2}
      ]
    }
  }
}'
```

---

## 故障排查清单

| 现象 | 排查 |
|---|---|
| 预检报 `invalid_category` | 类目 ID 不是叶子，重新 `taxonomy_search` |
| 预检报 `sku_belongs_to_other_product` | 这个货号已被别的商品占用；要么改走那个商品的 `product_id` 更新路径，要么换 sku_code |
| 写入报 `sku_code_conflict` | 并发写入冲突，稍等 1~2s 带同一个 `request_id` 重发 |
| 写入返回 `"idempotent_replay": true` | 说明 24h 内这个 `request_id` 已经提交过，返回的是首次结果——这是预期，不是错误 |
| 上架后买家搜不到 | 检查 `in_global_catalog` 是否为 `true`（加入跨店搜索）；只在本店能搜到的话，可能是 ES 索引延迟，等几秒再试 |

---

[← 返回文档首页](../README.md)
