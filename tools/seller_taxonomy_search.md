# `seller_taxonomy_search`

> 查询平台类目或品牌，用于把清洗后的商品数据映射到平台 `category_id` / `brand_id`。**禁止凭空编造 ID**。

---

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `keyword` | string | 否 | `""` | 类目 / 品牌名称关键词，如 `"连衣裙"`、`"Nike"`。按父级下钻时可留空 |
| `kind` | `"category"` \| `"brand"` | 否 | `"category"` | 查询类型 |
| `parent_id` | integer? | 否 | `null` | 仅 `kind=category` 有效：查某个父类目下的直接子类目 |
| `limit` | integer | 否 | `20` | 最多返回条数，最大 50 |

---

## 返回

### `kind = "category"`

```json
{
  "kind": "category",
  "items": [
    {
      "id": 1234,
      "name": "连衣裙",
      "parent_id": 567,
      "level": 3,
      "is_leaf": true,
      "path": "女装/女士精品/连衣裙"
    }
  ],
  "hint": "商品的 category_id 必须传 is_leaf=true 的叶子类目；需要下钻时用 parent_id 再查子类目"
}
```

**重要**：商品的 `category_id` **必须取 `is_leaf=true`** 的项。父类目会被 `invalid_category` 拒绝。

### `kind = "brand"`

```json
{
  "kind": "brand",
  "items": [
    {"id": 88, "name": "Nike", "name_en": "Nike"}
  ]
}
```

---

## 使用示例

**示例 1：按关键词搜叶子类目**

```json
{
  "keyword": "手机壳",
  "kind": "category",
  "limit": 5
}
```

**示例 2：下钻类目树**

不知道「连衣裙」在第几层，可以先搜女装大类：

```json
{
  "keyword": "女装",
  "kind": "category",
  "limit": 10
}
```

拿到父类目 `id` 后再下钻：

```json
{
  "kind": "category",
  "parent_id": 567,
  "limit": 20
}
```

**示例 3：查品牌**

```json
{
  "keyword": "nike",
  "kind": "brand"
}
```

---

## 常见错误

- `invalid_value`：`kind` 不在枚举内。
- 无结果：换更通用的关键词，或改用 `parent_id` 下钻。

---

[← 返回工具总览](./index.md)
