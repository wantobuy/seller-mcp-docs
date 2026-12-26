# 快速开始

三步跑通「AI 帮你批量录商品」。

---

## 第 1 步：在卖家后台开通 Key

1. 用卖家账号登录 Wantobuy 卖家后台。
2. 左侧菜单进入 **「商家 AI 助手」**（注意：不是「导购 Agent」，那是面向买家的）。
3. 点击 **「开通」**。系统会生成一个 **商品管理专用 Key**，格式形如：

   ```
   sk_AbC123Xy...（随机 32+ 字符）
   ```

   ⚠️ **这个 Key 只在开通 / 重置那一刻完整显示一次**。页面只会保留脱敏后的提示（如 `sk_AbC...z9wQ`）。请立即复制保存。

4. 同一页面会显示你的 **MCP Endpoint**：

   ```
   https://<your-shop-slug>.wantobuy.com.cn/seller-mcp/
   ```

> 「商家 AI 助手」和「导购 Agent」是**完全独立的两套 Key**：开通、停用、重置任意一边，都不会影响另一边。

---

## 第 2 步：把 MCP 配进你的 AI 工具

### Claude Desktop / Cursor / Trae 等通用 MCP 客户端

把下面这段写进你的 MCP 配置文件（如 `~/.config/claude/claude_desktop_config.json` 或项目 `.mcp.json`）：

```json
{
  "mcpServers": {
    "wantobuy-seller": {
      "url": "https://<your-shop-slug>.wantobuy.com.cn/seller-mcp/",
      "transport": "http",
      "headers": {
        "Authorization": "Bearer sk_你的完整Key"
      }
    }
  }
}
```

> 如果你在本地联调、子域名解析不通，临时把 URL 换成 `http://localhost:8000/seller-mcp/` 也可以。

### 完全不用 AI 工具？裸 curl 也能调

```bash
curl -X POST "https://<your-shop-slug>.wantobuy.com.cn/seller-mcp/" \
  -H "Authorization: Bearer sk_你的完整Key" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```

应该看到 5 个工具被列出。如果返回 `invalid_api_key`，说明 Key 错了或已停用。

---

## 第 3 步：跑通第一次「预检 + 写入」

### 3.1 先找类目

不要凭空编 `category_id`。先查一下：

```json
// tools/call: seller_taxonomy_search
{
  "keyword": "连衣裙",
  "kind": "category",
  "limit": 5
}
```

返回示例：

```json
{
  "kind": "category",
  "items": [
    {"id": 1234, "name": "连衣裙", "parent_id": 567, "level": 3, "is_leaf": true, "path": "女装/女士精品/连衣裙"}
  ],
  "hint": "商品的 category_id 必须传 is_leaf=true 的叶子类目"
}
```

### 3.2 查重

```json
// tools/call: seller_products_query
{
  "sku_codes": ["SKU-2026-001"]
}
```

如果返回 `"total": 0`，说明这个货号还没在本店出现过，可以新建。

### 3.3 预检（**永远先用 dry_run=True**）

```json
// tools/call: seller_products_upsert
{
  "items": [
    {
      "title": "示例商品 黑色 L 码",
      "category_id": 1234,
      "main_images": ["https://example.com/cover.jpg"],
      "skus": [
        {
          "sku_code": "SKU-2026-001",
          "price_cents": 29900,
          "stock": 10,
          "spec_values": {"颜色": "黑色", "尺码": "L"}
        }
      ]
    }
  ],
  "dry_run": true
}
```

返回里应该看到 `"ok": true` 和 `"planned_action": "create"`。**只有看到所有项都通过，才进入下一步。**

### 3.4 正式写入（建议先建成「未上架」）

把上一步的 `dry_run` 改成 `false`，`auto_publish` 保持 `false`：

```json
{
  "items": [ /* 同上 */ ],
  "dry_run": false,
  "auto_publish": false,
  "request_id": "batch-2026-12-26-001"
}
```

- `auto_publish=false`（默认）：商品状态 = **未上架**，不会被买家看到。你可以在卖家后台人工确认。
- `request_id`：可选批次幂等 ID，24 小时内重复提交会直接返回首次结果，避免重复扣库存 / 重复建品。

### 3.5 人工确认后上架

```json
// tools/call: seller_products_set_status
{
  "action": "publish",
  "product_ids": [10001]
}
```

---

## 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| `missing_bearer_token` | 没带 `Authorization` 头 | 检查 MCP 配置里的 `headers.Authorization` |
| `invalid_api_key` | Key 错 / 已被重置 | 回后台「商家 AI 助手」点「重置 Key」换一个 |
| `write_key_required` | 用了对客导购 Agent 的 Key | 必须用「商家 AI 助手」页面的 Key，两个 Key 不通用 |
| `invalid_category` / 不是叶子类目 | 类目 ID 是父类或根本不存在 | 用 `seller_taxonomy_search` 重查，挑 `is_leaf=true` 的 |
| `sku_belongs_to_other_product` | 同一 sku_code 已被本店别的商品占用 | 用 `seller_products_query` 查到现有 `product_id`，改走更新路径 |
| `sku_code_conflict` | 并发写入冲突（IntegrityError 兜底） | 稍等 1~2s，带同一个 `request_id` 重发 |
| `floor_price_required` | 开了议价但没给底价 | 要么补 `floor_price_cents`，要么 `negotiable=false` |

---

下一步：[接入参考](./reference.md) 看限流、错误码与批量上限。
