---
vault_name: 小红书产品笔记生成器产品库
created: 2026-06-23
updated: 2026-06-28
---

# 产品库

这是 `xiaohongshu-product-note-builder` 的本地产品真源，可直接作为 Obsidian 仓库打开。

## 使用方式

可以对 Skill 说：

```text
分析这个新产品并保存。
读取 P0001，重新生成选题。
读取星座果壳铃，做生日礼物方向。
用 P0001 的 T03 写良木账号正文。
继续完成 P0001-T03 的封面。
```

## ID 规则

- 产品 ID：`P0001`、`P0002`，四位递增，不复用。
- 产品目录：`products/P0001-product-slug/`。
- 选题 ID：基础选题从 `T01` 开始；周选题、节点选题或复用基础编号时，使用 `WYYYYMMDD-Txx` 作为唯一 `topic_id`。
- 状态：`active`、`paused`、`archived`。

## 产品索引

| 产品 ID | 产品名称 | 状态 | 品类 | 最近更新 | 产品档案 | 当前选题数 |
|---|---|---|---|---|---|---:|
| P0001 | 趣味早教平衡感小动物积木叠叠乐 | active | 儿童平衡堆叠积木 | 2026-06-28 | [[products/P0001-animal-balance-blocks/product-analysis\|查看档案]] | 10 |

## 单个产品结构

```text
P0001-product-slug/
├── product-analysis.md
├── material.md
├── opportunity-scan.md
├── topics.md
├── notes/<topic_id>/
│   ├── note-plan.md
│   ├── planting-card.md
│   ├── body.md
│   ├── cover.md
│   └── carousel.md
└── assets/
    ├── source/
    └── generated/
```

## 维护规则

- 新建产品前先查本索引和 `products/`，避免重复。
- 新建或更新产品后同步修改本索引的日期和选题数。
- 产品分析是后续内容的事实底座，新增事实先更新 `product-analysis.md`。
- 新品种草参考素材先保存到 `material.md`，只做最小 4 区块整理，不做复杂可信度分级。
- 近期时效、应季和节日机会保存到 `opportunity-scan.md`，默认扫描未来 30 天；节点只做选题机会参考，不是硬蹭理由。
- 文档使用 Obsidian Wiki 链接关联，不依赖聊天上下文。
- 不在产品库保存密钥、token、cookie、密码或隐私凭据。

