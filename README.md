# 小红书产品笔记生成器

这个仓库保存“小红书实物电商 AI 内容飞轮系统”的最小可用 Skill。它的目标不是做一个大而全的平台，而是把一个实物产品稳定沉淀成可复用的产品档案、选题、正文、封面和轮播方案。

当前主流程使用 `$xiaohongshu-product-note-builder`。旧的 `$xiaohongshu-product-director` 已从本机 Skill 安装目录删除，避免旧搜索、A/B/C 和复盘流程干扰最小版本。

## 能做什么

- 分析实物产品并保存本地产品档案。
- 保存同行评价、买家秀观察、评论问题和一手试用观察。
- 扫描未来 30 天的时效、应季、节日和消费场景机会。
- 生成小红书选题池。
- 在写正文前生成 `note-plan.md` 和 `planting-card.md`。
- 写正文，并分步优化标题、开头和正文。
- 设计封面和图 2-6 轮播方案。
- 把产品资产沉淀到 `product-library/`，方便后续继续复用。

## 核心流程

```text
产品输入
→ product-analysis.md
→ material.md
→ opportunity-scan.md
→ topics.md
→ note-plan.md
→ planting-card.md
→ body.md
→ optimization-report.md
→ cover.md
→ carousel.md
```

关键门禁：

- 没有选题 ID 不写正文。
- 正文未确认 `approved` 不做封面和轮播。
- 涉及产品图生成前，必须先加载产品图，不能只靠文字描述。
- 周选题使用 `WYYYYMMDD-Txx`，避免覆盖基础 `T01`、`T02` 资产。

## 目录说明

```text
.
├── AGENTS.md
├── MEMORY.md
├── docs/
│   └── superpowers/
├── xiaohongshu-product-note-builder/
│   ├── SKILL.md
│   ├── CHANGELOG.md
│   ├── agents/
│   ├── accounts/
│   ├── references/
│   └── product-library/
└── README.md
```

- `AGENTS.md`：项目执行规则，任何 agent 进入项目先读。
- `MEMORY.md`：长期记忆，记录架构决策、踩坑和当前状态。
- `xiaohongshu-product-note-builder/SKILL.md`：Codex Skill 主入口。
- `xiaohongshu-product-note-builder/references/`：各阶段的执行规则。
- `xiaohongshu-product-note-builder/accounts/`：账号口吻资料，正文阶段才按需读取。
- `xiaohongshu-product-note-builder/product-library/`：产品库，可直接作为 Obsidian 仓库打开。
- `docs/superpowers/`：功能设计和实施计划。

## 安装到 Codex

在 Windows 上推荐用 Junction，让 Codex Skill 入口指向仓库真源目录。这样以后改仓库文件，Skill 会自动同步。

```powershell
New-Item -ItemType Junction `
  -Path "$env:USERPROFILE\.codex\skills\xiaohongshu-product-note-builder" `
  -Target "你的仓库路径\xiaohongshu-product-note-builder"
```

然后重启 Codex。

如果目标路径已经存在，先确认它是不是旧复制版。不要在没确认的情况下删除重要目录。

## 使用方式

分析新产品：

```text
使用 $xiaohongshu-product-note-builder 分析这个产品并保存档案
```

继续已有产品：

```text
使用 $xiaohongshu-product-note-builder 继续 P0001，生成本周选题
```

写某个选题：

```text
使用 $xiaohongshu-product-note-builder 读取 P0001，按 W20260629-T02 写正文
```

做视觉方案：

```text
使用 $xiaohongshu-product-note-builder 继续 P0001 / W20260629-T02，设计封面和图 2-6 轮播
```

## 验证

修改 Skill 后运行：

```powershell
$env:PYTHONUTF8='1'
python "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" ".\xiaohongshu-product-note-builder"
```

看到下面结果说明 Skill 基础格式通过：

```text
Skill is valid!
```

## GitHub 同步

当前远程仓库：

```text
https://github.com/renovadaemmanul-dotcom/anjingdeye
```

常用命令：

```powershell
git status
git add .
git commit -m "update product note builder skill"
git push
```

如果 Git 因本机代理 `127.0.0.1:33210` 无法连接，可以只对本次命令临时绕开：

```powershell
git -c http.proxy= -c https.proxy= push
```

不要把 token、cookie、密码或任何凭据写进仓库、日志、README、`AGENTS.md` 或 `MEMORY.md`。

## 不进仓库的内容

`.gitignore` 默认排除：

- `.obsidian/`
- `.superpowers/`
- `.env`
- `.env.*`
- 日志、临时文件和系统缓存文件

产品图、生成图和产品库文档当前会进入仓库，因为它们是跨设备恢复这个 Skill 项目的必要资产。
