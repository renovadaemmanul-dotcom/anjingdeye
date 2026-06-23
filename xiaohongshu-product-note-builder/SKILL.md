---
name: xiaohongshu-product-note-builder
description: Use when 用户提供或引用实物产品，希望做产品深度分析、保存本地产品档案、生成小红书选题、继续已有产品、创作产品笔记正文、设计封面或六图轮播。
---

# 小红书产品笔记生成器

## 核心目标

把一个实物产品稳定转化为可复用的本地产品档案和一篇完整小红书图文笔记。

唯一主流程：

```text
产品输入
→ 产品全分析并保存
→ 生成选题池并保存
→ 用户选择一个选题
→ 读取账号并写正文
→ 用户确认正文
→ 设计封面
→ 设计图 2-6 轮播
```

所有产品事实和派生内容写入本 Skill 内的 `product-library/`。后续优先读取既有档案，不重复分析。

## 任务路由

| 用户任务 | 必须读取 | 动作 |
|---|---|---|
| 上传新产品、分析产品 | `references/product-analysis.md` | 查重、分配产品 ID、分析并保存 `product-analysis.md` |
| 给产品出选题 | `references/topic-generation.md` | 先读取已保存分析，再生成并保存 `topics.md` |
| 选择选题写正文 | `references/note-body.md`、`accounts/INDEX.md` | 确认 `topic_id`，此时才读取账号，保存 `body.md` |
| 做封面 | `references/cover-design.md` | 检查正文已确认，保存 `cover.md` |
| 做轮播 | `references/carousel-design.md` | 检查正文已确认且封面存在，保存 `carousel.md` |
| 继续已有产品 | `product-library/INDEX.md` | 按产品 ID 或名称查找，再进入对应任务 |

只读取当前任务需要的 reference，不一次加载全部文件。

## 产品库位置

以本文件所在目录为 Skill 根目录：

```text
<skill-root>/product-library/
```

产品目录：

```text
product-library/products/P0001-product-slug/
├── product-analysis.md
├── topics.md
├── notes/T01/
│   ├── body.md
│   ├── cover.md
│   └── carousel.md
└── assets/
    ├── source/
    └── generated/
```

`product-library/` 可直接作为 Obsidian 仓库打开。

## 查找产品

1. 读取 `product-library/INDEX.md`。
2. 优先匹配精确 `product_id`，如 `P0001`。
3. 再匹配精确产品名称。
4. 最后用名称、品类和标签做模糊匹配。
5. 多个匹配时列出候选并等待用户选择，不静默猜测。
6. 没有匹配时询问是否新建产品档案。

找到既有档案后直接读取。只有用户提供新事实、当前任务依赖的事实缺失或资料冲突时，才补充分析。

## 新建产品

1. 先查索引和现有目录，避免重复。
2. 扫描已有 `P0001` 格式 ID，使用下一个未占用编号。
3. 创建 `Pxxxx-product-slug/`。
4. 创建需要的 `assets/source/`、`assets/generated/` 和 `notes/`。
5. 有本地产品图时复制到 `assets/source/`；无法复制时在档案中标记“原图未入库”。
6. 完成分析并写入 `product-analysis.md`。
7. 更新产品库 `INDEX.md`。

禁止覆盖另一个产品目录。发现疑似重复时先让用户选择更新旧档案或新建 SKU 产品。

## 强制停顿点

### 停顿 1：产品事实不足

无法确认产品是什么或如何使用时，最多一次询问 5 个具体问题。价格、尺寸、包装等软缺失不阻塞分析，但不得生成依赖该事实的结论。

### 停顿 2：选题生成后

保存 `topics.md` 后停止，让用户选择 `T01`、`T02` 等选题。没有 `topic_id` 不写正文。

### 停顿 3：正文生成后

正文初次状态为 `draft`。保存后停止，让用户修改或确认。只有用户明确确认后才能把状态改为 `approved`。

### 停顿 4：视觉生产前

`body.md` 不是 `approved` 时，不做封面和轮播。缺少产品原图时，可以给文字方案，但必须说明不能完成可靠的产品图分配。

## 上下文关系

```text
product-analysis.md
  ↓
topics.md
  ↓ 选择 Txx
notes/Txx/body.md
  ↓ approved
notes/Txx/cover.md
  ↓
notes/Txx/carousel.md
```

后续文件必须引用前序文件的产品事实、选题和内容承诺，不重新发明产品信息。

## 保存规则

- 每个阶段先写入本地文件，再向用户报告保存路径。
- 写入失败时不得声称已经保存；返回目标路径、错误原因和可重试内容。
- 新生成文件使用 YAML frontmatter 和 Obsidian Wiki 链接。
- 小修改更新原文件的 `updated` 和“更新记录”，不创建 `final-v2-copy`。
- 已确认正文不得被封面或轮播阶段偷偷改写。
- 不保存密钥、token、cookie、密码或隐私凭据。

## 产品保真

- 真实外观、颜色、结构、材质、比例和手作细节不变。
- 多张产品图必须按编号明确用途，禁止模糊写“参考产品图”。
- 普通图生图无法保证像素级不变时，明确建议抠图合成路径。
- 默认 3:4 竖图，每张图独立生成，不制作九宫格或多面板合集。

## 明确排除

本 Demo 禁止：

- 读取或调用旧 `xiaohongshu-product-director`。
- 要求小红书搜索验证、搜索截图或关键词快筛。
- 输出 A/B/C 测试、打/试/过、排期或测试预算。
- 在产品分析或选题阶段读取账号。
- 在用户选择选题前写正文。
- 在正文确认前做封面和轮播。
- 增加发布运营、数据复盘、平台案例库或飞书入库。

用户以后明确要求扩展功能时，先更新设计和规则，再增加新流程。

## 输出语言

默认中文。文件名、ID、YAML 字段和目录名使用英文。结论先行，缺失信息一次列清，不用广告腔和详情页腔。
