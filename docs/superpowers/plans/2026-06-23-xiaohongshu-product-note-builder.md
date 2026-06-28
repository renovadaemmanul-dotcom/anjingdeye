# Xiaohongshu Product Note Builder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [x]`) syntax for tracking.

**Goal:** 创建独立的 `xiaohongshu-product-note-builder` Skill，让产品分析、选题、正文、封面和轮播文档持久化到可用 Obsidian 打开的本地产品库。

**Architecture:** 项目目录是唯一真源，`SKILL.md` 只负责任务路由和门禁，五个 reference 文件分别负责产品分析、选题、正文、封面和轮播。运行数据保存在 `product-library/`，通过产品 ID 和选题 ID 关联；Codex 技能目录使用 Windows 目录联接指向项目目录，避免双份漂移。

**Tech Stack:** Markdown、YAML frontmatter、Obsidian Wiki links、Codex Skill 目录规范、PowerShell、Python skill-creator 校验脚本。

---

## File Map

### Create

- `xiaohongshu-product-note-builder/SKILL.md`：唯一运行入口、任务识别、读取顺序、停顿门禁和保存规则。
- `xiaohongshu-product-note-builder/agents/openai.yaml`：Codex UI 展示名、描述和默认提示。
- `xiaohongshu-product-note-builder/references/product-analysis.md`：附件产品分析模型、事实门禁和产品档案格式。
- `xiaohongshu-product-note-builder/references/topic-generation.md`：从产品档案生成选题卡并保存。
- `xiaohongshu-product-note-builder/references/note-body.md`：选题确认后读取账号并写正文。
- `xiaohongshu-product-note-builder/references/cover-design.md`：从已确认正文生成封面方案。
- `xiaohongshu-product-note-builder/references/carousel-design.md`：生成图 2-6 轮播导演方案与 Prompt。
- `xiaohongshu-product-note-builder/accounts/INDEX.md`：账号选择索引。
- `xiaohongshu-product-note-builder/accounts/haohao-mama.md`：浩浩妈妈精简表达档案。
- `xiaohongshu-product-note-builder/accounts/liangmu.md`：良木精简表达档案。
- `xiaohongshu-product-note-builder/product-library/INDEX.md`：Obsidian 产品总索引。

### Modify

- `AGENTS.md`：登记新项目目录和实施计划目录。
- `MEMORY.md`：记录新 Skill 路径、安装方式、验证结果和后续入口。

### External State

- `C:\Users\maige\.codex\skills\xiaohongshu-product-note-builder`：指向项目 Skill 的 Windows 目录联接。

## Task 1: Scaffold the New Skill

**Files:**

- Create: `xiaohongshu-product-note-builder/SKILL.md`
- Create: `xiaohongshu-product-note-builder/agents/openai.yaml`
- Create directories: `references/`, `accounts/`, `product-library/products/`

- [x] **Step 1: Verify target paths are unused**

Run:

```powershell
Test-Path -LiteralPath '.\xiaohongshu-product-note-builder'
Test-Path -LiteralPath "$HOME\.codex\skills\xiaohongshu-product-note-builder"
```

Expected: both return `False`. If either is `True`, inspect it and do not overwrite.

- [x] **Step 2: Initialize the skill with the official scaffold script**

Run:

```powershell
python "$HOME\.codex\skills\.system\skill-creator\scripts\init_skill.py" `
  xiaohongshu-product-note-builder `
  --path 'C:\Users\maige\Documents\小红书产品导演' `
  --resources references `
  --interface 'display_name=小红书产品笔记生成器' `
  --interface 'short_description=从产品深度分析到正文、封面和轮播的本地内容流程。' `
  --interface 'default_prompt=使用 $xiaohongshu-product-note-builder 分析一个实物产品，保存产品档案和选题，并在我选择选题后继续生成正文、封面和轮播方案。'
```

Expected: creates the skill folder, `SKILL.md`, `agents/openai.yaml`, and `references/`.

- [x] **Step 3: Create runtime data directories**

Run:

```powershell
New-Item -ItemType Directory -Force -Path `
  '.\xiaohongshu-product-note-builder\accounts', `
  '.\xiaohongshu-product-note-builder\product-library\products' | Out-Null
```

Expected: both directories exist.

## Task 2: Write the Orchestrator

**Files:**

- Replace: `xiaohongshu-product-note-builder/SKILL.md`

- [x] **Step 1: Write frontmatter with only required fields**

Use:

```yaml
---
name: xiaohongshu-product-note-builder
description: 分析实物产品并把产品档案、选题、小红书正文、封面和轮播方案保存到本地 Obsidian 产品库。用于用户上传产品图或产品资料、要求产品分析、生成选题、继续已有产品、写一篇产品笔记、做封面或六图轮播时。
---
```

- [x] **Step 2: Add the single workflow**

The body must define exactly:

```text
产品输入 → 产品分析并保存 → 选题并保存 → 用户选择 → 读取账号写正文 → 用户确认 → 封面 → 轮播
```

It must route each task to one reference file and state the required saved files.

- [x] **Step 3: Add hard gates and exclusions**

Include explicit rules:

```text
产品分析和选题阶段不读取账号。
用户未选择 topic_id 时不写正文。
body.md 未标记 approved 时不做封面或轮播。
不执行搜索验证、A/B/C、打/试/过、发布复盘或平台案例沉淀。
不读取旧 xiaohongshu-product-director。
```

- [x] **Step 4: Add persistence and lookup rules**

Define product ID allocation, product lookup by ID/name, ambiguous-match handling, file write failure reporting, and the `product-library/` root relative to the Skill folder.

## Task 3: Write Product Analysis and Topic Rules

**Files:**

- Create: `xiaohongshu-product-note-builder/references/product-analysis.md`
- Create: `xiaohongshu-product-note-builder/references/topic-generation.md`

- [x] **Step 1: Write `product-analysis.md`**

Include a table of contents and the complete analysis chain:

```text
事实确认 → 功能/卖点/买点 → 用户价值 → 人群 → 场景 → 顾虑 → 比较 → 决策开关 → 结论
```

Define hard missing fields, soft missing fields, conflict handling, maximum five questions, YAML frontmatter, output headings, update log, source image storage, and save-before-respond behavior.

- [x] **Step 2: Write `topic-generation.md`**

Define each topic as:

```text
人群 + 场景 + 顾虑 + 比较对象 + 决策开关 + 产品证据
```

Require 8-12 topics, `T01` IDs, three priority values, Obsidian links, `topics.md` persistence, and a mandatory stop for user selection.

- [x] **Step 3: Verify the two files do not depend on accounts**

Run:

```powershell
rg -n 'accounts/|账号档案|账号确认' `
  '.\xiaohongshu-product-note-builder\references\product-analysis.md' `
  '.\xiaohongshu-product-note-builder\references\topic-generation.md'
```

Expected: no active instruction to read account files. A prohibition statement is acceptable.

## Task 4: Write Content Production Rules

**Files:**

- Create: `xiaohongshu-product-note-builder/references/note-body.md`
- Create: `xiaohongshu-product-note-builder/references/cover-design.md`
- Create: `xiaohongshu-product-note-builder/references/carousel-design.md`

- [x] **Step 1: Write `note-body.md`**

Require `product-analysis.md`, selected `topic_id`, and then account selection. Define the body output fields, one-buying-reason rule, `draft`/`approved` status, save path, fact checks, and prohibited advertising language.

- [x] **Step 2: Write `cover-design.md`**

Require approved `body.md`. Define cover title, body title, product image mapping, A/B cover approaches, exact Chinese text placement, product preservation, 3:4 ratio, and `cover.md` output.

- [x] **Step 3: Write `carousel-design.md`**

Require approved body and cover. Define image 1 reference plus images 2-6, exact product source image allocation, per-image text and Prompt, product protection, independent 3:4 images, and `carousel.md` output.

- [x] **Step 4: Check stage gates**

Run:

```powershell
rg -n 'approved|topic_id|product_id|assets/source|3:4' `
  '.\xiaohongshu-product-note-builder\references'
```

Expected: all five context markers appear in the appropriate files.

## Task 5: Create Minimal Account Contexts

**Files:**

- Create: `xiaohongshu-product-note-builder/accounts/INDEX.md`
- Create: `xiaohongshu-product-note-builder/accounts/haohao-mama.md`
- Create: `xiaohongshu-product-note-builder/accounts/liangmu.md`

- [x] **Step 1: Write account index**

List two account IDs, display names, aliases, and file paths. State that multiple active accounts require selection only at body-writing time.

- [x] **Step 2: Write Haohao Mama profile**

Keep only audience, narrative identity, voice, allowed expressions, forbidden expressions, trust sources, and product-entry boundaries. Do not copy weekly data or A/B/C ratios.

- [x] **Step 3: Write Liangmu profile**

Keep only audience, handcraft-shop-owner identity, voice, allowed expressions, forbidden mystical claims, trust sources, and natural-material disclosure requirements. Do not copy planning or review data.

## Task 6: Create the Obsidian Product Library

**Files:**

- Create: `xiaohongshu-product-note-builder/product-library/INDEX.md`
- Create directory: `xiaohongshu-product-note-builder/product-library/products/`

- [x] **Step 1: Write the library index**

Include usage instructions, supported commands, product table, ID rules, status vocabulary, Wiki-link convention, and the `P0001-product-slug` directory example.

- [x] **Step 2: Verify an empty library is valid**

Run:

```powershell
Test-Path '.\xiaohongshu-product-note-builder\product-library\INDEX.md'
Test-Path '.\xiaohongshu-product-note-builder\product-library\products'
```

Expected: both return `True`; no sample product is required.

## Task 7: Install and Validate

**Files:**

- External junction: `C:\Users\maige\.codex\skills\xiaohongshu-product-note-builder`
- Modify: `MEMORY.md`

- [x] **Step 1: Create the directory junction**

Resolve both paths first and confirm the destination is inside the project and the link path is exactly under `~/.codex/skills`. Then run:

```powershell
New-Item -ItemType Junction `
  -Path "$HOME\.codex\skills\xiaohongshu-product-note-builder" `
  -Target 'C:\Users\maige\Documents\小红书产品导演\xiaohongshu-product-note-builder'
```

Expected: junction creation succeeds and both paths resolve to the same files.

- [x] **Step 2: Run official Skill validation**

Run:

```powershell
python "$HOME\.codex\skills\.system\skill-creator\scripts\quick_validate.py" `
  '.\xiaohongshu-product-note-builder'
```

Expected: validation reports a valid skill.

- [x] **Step 3: Run reference and scope checks**

Check that every reference named by `SKILL.md` exists, account files exist, no placeholder markers remain, and active workflow text does not route into search validation, A/B/C, review, or the old Skill.

- [x] **Step 4: Update memory**

Record the source path, junction path, Obsidian vault path, main workflow, validation commands, and first real Demo action.

- [x] **Step 5: Commit implementation**

Run:

```powershell
git add -- AGENTS.md MEMORY.md docs/superpowers/plans/2026-06-23-xiaohongshu-product-note-builder.md xiaohongshu-product-note-builder
git commit -m "add product note builder skill"
```

Expected: commit succeeds; do not add or modify the legacy `小红书产品导演skill/`; do not push.

## Task 8: End-to-End Readiness Check

- [x] **Step 1: Verify expected empty-project structure**

Confirm all required Markdown/YAML files are present, `product-library/products/` exists, and the library contains no fabricated sample product.

- [x] **Step 2: Verify trigger metadata**

Check `agents/openai.yaml` and `SKILL.md` both describe product analysis, product reuse, topic generation, body, cover, carousel, and local persistence.

- [x] **Step 3: Verify the first user action is unambiguous**

The final handoff must tell the user to upload one real product image and known facts. The Skill then creates the first `P0001` product folder and performs the real end-to-end Demo.
