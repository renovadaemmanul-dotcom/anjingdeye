---
name: xiaohongshu-product-note-builder
description: Use when 用户提供或引用实物产品，希望做产品深度分析、保存本地产品档案、生成小红书选题、继续已有产品、创作或优化产品笔记正文、设计封面或六图轮播。
---

# 小红书产品笔记生成器

## 核心目标

把一个实物产品稳定转化为可复用的本地产品档案和一篇经过分步优化的小红书图文笔记。

唯一主流程：

```text
产品输入
→ 产品全分析并保存
→ 保存简化素材池（可选但推荐）
→ 内容机会扫描（默认未来 30 天）
→ 生成选题池并保存
→ 用户选择一个选题
→ 生成笔记创作规划卡（一级类型 + 二级内容驱动 + 产品承接点）
→ 生成种草体验路径卡
→ 写正文（账号可选）
→ 对标题、开头、正文做分步优化
→ 输出优化报告和最终笔记
→ 用户确认最终正文
→ 设计封面
→ 设计图 2-6 轮播
```

所有产品事实和派生内容写入本 Skill 内的 `product-library/`。后续优先读取既有档案，不重复分析。

## 任务路由

| 用户任务 | 必须读取 | 动作 |
|---|---|---|
| 上传新产品、分析产品 | `references/product-analysis.md` | 查重、分配产品 ID、分析并保存 `product-analysis.md` |
| 保存种草素材、补充素材 | `references/material-collection.md`、`product-analysis.md` | 将同行评价、买家秀观察、评论区问题和自己试用观察原样保存到 `material.md` |
| 做内容机会扫描、查近期时效/应季/节日机会 | `references/opportunity-scan.md`、`product-analysis.md`；有素材时读 `material.md` | 联网检索未来 30 天内容机会，保存 `opportunity-scan.md`；节日不是硬性选题指标 |
| 给产品出选题 | `references/topic-generation.md`、`product-analysis.md`；有 `opportunity-scan.md` 时必须读取 | 先读取产品分析和内容机会扫描，再生成并保存 `topics.md` |
| 选择选题写正文 | `references/note-planning.md`、`references/planting-card.md`、`references/note-body.md`；用户明确指定账号时再读 `accounts/INDEX.md` | 确认 `topic_id`，先保存 `note-plan.md`，再保存 `planting-card.md`，再保存 `body.md`；未指定账号时使用通用商品笔记口吻 |
| 优化标题、开头和正文 | `references/note-optimization.md`、`body.md`、`product-analysis.md`、`topics.md`；同时使用 `dbs-xhs-title`、`dbs-hook`、`dbs-content` | 先出分步优化报告，再更新 `body.md` 的标题、正文和标签，保存 `optimization-report.md` |
| 做封面 | `references/cover-design.md`、`references/native-phone-visual.md`、`references/native-phone-prompt-example.md` | 检查正文已确认，按已验证案例结构仿写并保存 `cover.md` |
| 做轮播 | `references/carousel-design.md`、`references/native-phone-visual.md`、`references/native-phone-prompt-example.md` | 检查正文已确认且封面存在，按已验证案例结构仿写并保存 `carousel.md` |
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
7. 用户提供素材时，按 `references/material-collection.md` 保存或更新 `material.md`；没有素材不阻塞。
8. 用户要求时效、应季、节日或近期内容机会时，按 `references/opportunity-scan.md` 联网扫描并保存 `opportunity-scan.md`。
9. 更新产品库 `INDEX.md`。

禁止覆盖另一个产品目录。发现疑似重复时先让用户选择更新旧档案或新建 SKU 产品。

## 强制停顿点

### 停顿 1：产品事实不足

无法确认产品是什么或如何使用时，最多一次询问 5 个具体问题。价格、尺寸、包装等软缺失不阻塞分析，但不得生成依赖该事实的结论。

### 停顿 2：选题生成后

保存 `topics.md` 后停止，让用户选择 `T01`、`T02` 等选题。没有 `topic_id` 不写正文。

基础选题直接使用 `T01`、`T02` 作为 `topic_id`。周选题、节点选题或同一基础编号被复用时，使用 `WYYYYMMDD-Txx` 这类唯一 `topic_id`，并保存到 `notes/<topic_id>/`，避免覆盖旧笔记。

### 机会扫描规则

`opportunity-scan.md` 默认扫描未来 30 天。它是选题前的推荐输入，不是硬门槛；但只要产品目录里已经存在 `opportunity-scan.md`，生成或重整 `topics.md` 时必须读取。

节日、应季和时效只能作为机会加权，不得因为“有节日”就强行生成节日选题。

### 停顿 3：正文规划前

每次正文生成前必须先保存 `notes/<topic_id>/note-plan.md`。规划卡只锁定一级笔记类型、二级内容驱动、产品承接点、点击理由、封面/正文标题/开头和轮播结构，不写成完整正文。用户明确要求写正文时，保存规划卡后可继续写正文。

### 停顿 4：正文体验路径前

每次正文生成前必须先保存 `notes/<topic_id>/planting-card.md`。体验路径卡只负责把当前选题落成真实场景、购买前顾虑、使用过程、具体感受、注意点和结尾引导，不写成完整正文。

`material.md` 是推荐输入但不是硬门槛；没有素材池时生成保守版，不得把推测写成真实反馈。

### 停顿 5：正文生成后

正文初次状态为 `draft`。保存后停止，让用户修改或确认。只有用户明确确认后才能把状态改为 `approved`。

### 停顿 6：视觉生产前

`body.md` 不是 `approved` 时，不做封面和轮播。缺少产品原图时，可以给文字方案，但必须说明不能完成可靠的产品图分配。

## 上下文关系

```text
product-analysis.md
  ↓
material.md
  ↓
opportunity-scan.md
  ↓
topics.md
  ↓ 选择 topic_id
notes/<topic_id>/note-plan.md
  ↓
notes/<topic_id>/planting-card.md
  ↓
notes/<topic_id>/body.md
  ↓ optimize
notes/<topic_id>/optimization-report.md
  ↓ body.md updated + approved
notes/<topic_id>/cover.md
  ↓
notes/<topic_id>/carousel.md
```

后续文件必须引用前序文件的产品事实、选题和内容承诺，不重新发明产品信息。

## 保存规则

- 每个阶段先写入本地文件，再向用户报告保存路径。
- 写入失败时不得声称已经保存；返回目标路径、错误原因和可重试内容。
- 新生成文件使用 YAML frontmatter 和 Obsidian Wiki 链接。
- 小修改更新原文件的 `updated` 和“更新记录”，不创建 `final-v2-copy`。
- `note-plan.md` 是正文、封面和轮播的点击理由真源；后续如果改变一级笔记类型、二级内容驱动、产品承接点或点击理由，先更新 `note-plan.md`，再改正文或视觉方案。
- `planting-card.md` 是正文的体验路径真源；后续如果改变真实场景、购买前顾虑、使用过程、注意点或结尾引导，先更新 `planting-card.md`，再改正文。
- 已确认正文不得被封面或轮播阶段偷偷改写。
- 笔记优化阶段可以更新 `body.md`，但必须保留 `optimization-report.md` 记录优化依据；优化后仍需用户确认才可进入视觉阶段。
- 不保存密钥、token、cookie、密码或隐私凭据。

## 产品保真

- 真实外观、颜色、结构、材质、比例和手作细节不变。
- 多张产品图必须按编号明确用途，禁止模糊写“参考产品图”。
- 实际调用生图工具前，必须先用 `view_image` 加载需要保真的本地产品图，让图片进入当前对话上下文；只写图片路径或只靠文字描述生成，不满足产品保真要求。
- 普通图生图无法保证像素级不变时，明确建议抠图合成路径。
- 默认 3:4 竖图，每张图独立生成，不制作九宫格或多面板合集。

## 默认视觉模式

- 封面和轮播默认使用 `visual_mode: native_phone_snapshot`。
- 详细拍摄事实、反广告约束和成图硬门槛见 `references/native-phone-visual.md`。
- Prompt 仿写结构和已验证样例见 `references/native-phone-prompt-example.md`；仿写模块，不复制具体人物、服装和场景。
- 用户未明确要求广告创意、棚拍、详情页或海报时，不得主动切换为商业设计图。

## 明确排除

本 Demo 禁止：

- 读取或调用旧 `xiaohongshu-product-director`。
- 要求小红书搜索验证、搜索截图或关键词快筛。
- 输出 A/B/C 测试、打/试/过、排期或测试预算。
- 对种草素材做 S/A/B/C 可信度分级、刷评识别或复杂来源治理。
- 把节日、热点或应季当成硬性选题指标。
- 在产品分析、素材保存、选题、规划和种草体验路径阶段读取账号。
- 用户未明确指定账号时，强制要求选择账号。
- 在用户选择选题前写正文。
- 在正文确认前做封面和轮播。
- 增加发布运营、数据复盘、平台案例库或飞书入库。

用户以后明确要求扩展功能时，先更新设计和规则，再增加新流程。

## 输出语言

默认中文。文件名、ID、YAML 字段和目录名使用英文。结论先行，缺失信息一次列清，不用广告腔和详情页腔。

