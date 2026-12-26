# 贡献指南

本文档仓库的协作规范。

## 什么时候该改文档

- 工具参数、返回结构、错误码发生变化
- 端点、鉴权方式、限流策略调整
- 发现错别字、示例跑不通、说明歧义

## 不要硬编码内部实现

本仓库面向**外部开发者**，请避免泄露内部枚举、约束名、表结构。

| 该写 | 不要写 |
|---|---|
| 「商品管理专用 Key」 | `agent_type=4` |
| 「Key 对应一家店铺」 | `agents.seller_id` 字段 |
| 「SHA-256 存储」一句话带过 | 完整的 `api_key_hash` 方案 |
| 「sku_code 同店铺内唯一」 | `uq_skus_seller_code` 约束名 |

## 文档风格约定

- 简体中文，技术术语保留英文（如 `sku_code`、`dry_run`、`request_id`）
- **金额一律写「分（整数）」**——这是本 MCP 的硬性约定，禁止写「元」
- 示例代码里的 Key 用 `sk_xxx...` 占位，**绝不出现真实 Key**
- 错误示例必须带 `code` 字段
- 工具入参用 JSON 展示，不要硬塞 Python dict 语法

## 与代码的同步

工具的 docstring（`Args:` / `Returns:`）在后端 `a2a` 仓库维护。工具签名变更后：

1. 先在 `a2a/app/mcp/tools/seller_catalog.py` 改 docstring
2. 手动同步更新本仓库 `tools/<tool_name>.md`（目前未为卖家 MCP 建自动生成器）
3. 提交本仓库文档变更
