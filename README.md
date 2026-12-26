# Wantobuy 商家端商品管理 MCP 文档

面向**卖家自己**的 AI 工具批量录入与更新商品。通过一个 Streamable HTTP 端点，让你的 Trae / Cursor / Claude / Dify 完成「查类目 → 查重 → 预检 → 写入 → 改价改库存 → 上下架」的完整商家运营闭环。

> 本仓库**只包含文档**，不含服务端代码。服务由 Wantobuy 托管，无需本地部署。

---

## 这是什么 / 不是什么

| 是 | 不是 |
|---|---|
| 帮**卖家自己**把 Excel / 淘系 / 1688 表格批量洗成平台商品 | 面向消费者的导购 / 下单工具 |
| 同一个店铺的商品、SKU 价格库存维护 | 跨店铺的全局目录 |
| 由「商家 AI 助手」专用 Key 鉴权（`sk_...`） | 对客导购 Agent 的 Key |

> ⚠️ 如果你想做的是「让买家在你店里搜商品、加购、下单」——那是 [买家购物 MCP（mcp-docs）](https://github.com/your-org/mcp-docs) 的领域，不是本仓库。

---

## 快速入口

| 文档 | 说明 |
|---|---|
| [快速开始](./docs/quickstart.md) | 在卖家后台开通 Key、配置 MCP、跑通第一次调用 |
| [接入参考](./docs/reference.md) | 端点、鉴权、限流、错误码、批量上限、幂等约定 |
| [端到端教程](./docs/e2e-tutorial.md) | 从一份淘系表格到上架的完整 curl 示例 |
| [工具参考](./tools/index.md) | 5 个工具的完整参数与返回 |

---

## 端点

| 场景 | Endpoint |
|---|---|
| 商家端商品管理 | `https://<seller-slug>.wantobuy.com.cn/seller-mcp/` |

- `<seller-slug>` 是你店铺的英文短名（如 `my-shop`）。
- 端点地址以你后台「商家 AI 助手」页面显示的 **MCP Endpoint** 为准。

所有请求都需要在 Header 里带 `Authorization: Bearer <商品管理 Key>`。

---

## 5 个工具一览

| 工具 | 作用 | 写/读 |
|---|---|---|
| [`seller_taxonomy_search`](./tools/seller_taxonomy_search.md) | 查平台类目 / 品牌，拿到合法的 `category_id` / `brand_id` | 只读 |
| [`seller_products_query`](./tools/seller_products_query.md) | 查本店已有商品（上传前查重、改前取 product_id） | 只读 |
| [`seller_products_upsert`](./tools/seller_products_upsert.md) | 批量新增 / 更新 SPU + SKU（支持 dry_run 预检） | **写** |
| [`seller_sku_batch_update`](./tools/seller_sku_batch_update.md) | 轻量批量改价 / 改库存 / 改议价 / 改 SKU 上下架 | **写** |
| [`seller_products_set_status`](./tools/seller_products_set_status.md) | 批量上架 / 下架商品 | **写** |

---

## 推荐接入姿势

```
1. seller_taxonomy_search   把「连衣裙」「Nike」映射成叶子类目 ID / 品牌 ID
2. seller_products_query    查 sku_code 是否已存在（避免重复建品）
3. seller_products_upsert(dry_run=True)   只校验不写库，看 errors / warnings
4. seller_products_upsert(dry_run=False, auto_publish=False)   写成「未上架」
5. seller_products_set_status(action="publish")   人工确认后批量上架
6. 日常：seller_sku_batch_update   改价 / 改库存
```

---

## 仓库结构

```
seller-mcp-docs/
├── README.md               本文件
├── LICENSE                 CC-BY-4.0
├── CONTRIBUTING.md         贡献指南
├── docs/
│   ├── quickstart.md       快速开始
│   ├── reference.md        端点 / 鉴权 / 限流 / 错误码
│   └── e2e-tutorial.md     端到端 curl 示例
└── tools/
    ├── index.md            工具总览
    └── <tool_name>.md      每个工具一页
```

---

## 协议与许可

本文档以 [CC-BY-4.0](./LICENSE) 发布。可自由转载、修改，但需保留署名。
