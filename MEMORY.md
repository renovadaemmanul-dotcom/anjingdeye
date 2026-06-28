# MEMORY.md — 小红书产品导演

> 项目持久记忆。每次进入项目必读；保持精简，不记录凭据值。
> 最近更新：2026-06-28 by Codex

## 当前状态（Snapshot）

- 进行中任务：P0001 / W20260629-T02 正文和方案 A 封面已确认为 `approved`，并已生成图 2-6 轮播导演方案 `carousel.md`。
- 最近一次会话结论：旧版 `notes/T01`、`notes/T02`、`notes/T04`、`notes/T05` 和旧生成图已归档到 `product-library/archive/P0001-animal-balance-blocks-2026-06-28-cleanup/`，当前产品目录只保留周选题链路和当前生成资产，减少串味。
- 下次上手第一件事：等待用户选择是否按 `carousel.md` 逐张生成图 2-6；实际生图前必须重新加载产品图。
- 阻塞项：无。

## 项目速览

- 做什么：实物产品的小红书内容测试与复盘飞轮。
- 谁在用 / 给谁用：COOL；以实物电商、内容运营和产品操盘视角使用，不要求编程背景。
- 成功标准：每个产品都能形成“产品拆解 → 搜索验证 → A/B/C 测试 → 单篇执行 → 数据复盘 → 资产回流”的可执行闭环。

## 架构决策（Decision Log）

- [2026-06-23] Skill 采用“总路由 + 分阶段 references + 账号库 + 平台案例库”结构 — 将流程规则、账号表达上下文和跨账号平台证据分层，减少上下文混用 — 备选：单一大 Prompt 难维护、难按阶段加载。
- [2026-06-23] 产品和平台证据决定内容方向，账号只负责风险提示与表达校准 — 避免账号历史过早过滤产品机会 — 备选：先按账号人设筛方向会损失可测试空间。
- [2026-06-23] A/B/C 分别测试推荐、搜索、转化 — 用最少 3 篇定位漏斗问题 — 备选：一次混测多个目标时无法判断失败原因。
- [2026-06-23] 当前工作区 Skill `3.0.0` 使用“打/试/过”选品门禁；`~/.codex/skills/xiaohongshu-product-director` 已安装版为 `4.0.0`，改成“内容机会提炼” — 两套规则会导致同一请求得到不同分流，必须先确定单一真源。
- [2026-06-23] 当前流程缺少“产品任务档案/单篇执行记录/发布记录”的持久化层 — 阶段 A 到阶段 6 的关键上下文主要依赖当前对话，跨会话容易丢失 — 后续应补最小任务状态载体，而不是继续增加规则篇幅。
- [2026-06-23] 第一版 Demo 不验证搜索现场、不做 A/B/C 测试、不做发布复盘 — 先验证单个产品能否稳定完成深度分析并产出一篇完整图文 — 原复杂流程保留但退出活动路由，不立即删除。
- [2026-06-23] Demo 的产品分析模型以用户附件《小红书实物电商产品分析 Agent 系统提示词》为基准 — 核心链路是产品事实、功能/卖点/买点、用户价值、人群、场景、顾虑、比较、决策开关、内容方向。
- [2026-06-23] 账号不参与产品分析和选题生成，只作为语气、禁用表达和可信度校准层；此规则已在 2026-06-28 更新为“正文阶段账号可选，未指定账号时使用通用商品笔记口吻”。
- [2026-06-23] Demo 使用独立新 Skill `xiaohongshu-product-note-builder`，不改造现有 `xiaohongshu-product-director` — 避免旧搜索、A/B/C、复盘和平台案例规则渗入最小流程。
- [2026-06-23] 新 Skill 内建立本地 `product-library/`，保存产品分析及其派生选题、正文、封面、轮播文档，供 Obsidian 直接打开和后续任务按产品 ID 复用 — 产品不重复分析，新增事实先更新产品档案。
- [2026-06-23] 新 Skill 的项目真源为 `C:\Users\maige\Documents\小红书产品导演\xiaohongshu-product-note-builder`，Codex 发现入口 `~/.codex/skills/xiaohongshu-product-note-builder` 是指向项目真源的 Windows Junction — 修改项目文件即可同步生效，禁止再复制出第二份。
- [2026-06-24] 正文阶段固定输出 5 个同选题、不同方向的笔记标题并标记 1 个主推，同时输出正好 10 个产品/人群/场景标签 — 减少正文完成后的二次补充；笔记标题不等于封面文案，正文确认门禁不变。
- [2026-06-24] 小红书商品视觉不再默认“每张带字 + 完全统一广告风格” — 产品视觉强时允许无字封面或无字轮播；有字时仍写进生图 Prompt；整组采用 Realism Continuity，保持产品和账号一致，同时允许手机拍摄的曝光、白平衡、光线与取景差异。
- [2026-06-24] 商品轮播可根据选题选择叙事阶梯或证据阶梯；产品造型、质感和动作有吸引力时优先“产品氛围 → 全套/变化 → 手部操作 → 机制反馈 → 另一组合 → 真人使用” — 每张只承担一个证明任务。
- [2026-06-24] 评论区的具体产品问题要回填 FAQ 或下一条评论答疑选题；没有真实评论时不得预设反馈。
- [2026-06-24] 封面与轮播默认使用 `native_phone_snapshot` — 真实感来自“生活先发生、家长随后记录”的拍摄关系，不来自单独写“手机感”或堆叠设备、画质词；只有用户明确要求时才切换广告创意、棚拍、详情页或海报模式。
- [2026-06-24] 每张视觉 Prompt 必须写明拍摄者、机位、距离、正在发生的动作、按快门理由和至少一处真实不完美；产品图只锁外观，爆款参考图只参考拍摄距离、人物状态、自然光和构图松弛感。
- [2026-06-24] 用户优化版 P0001 封面 Prompt 已生成出更符合偏好的手机直拍样图，作为 `native-phone-prompt-example.md` 仿写案例 — 后续保留九模块结构，逐产品替换变量；它是视觉偏好验证，不是点击或转化数据验证。
- [2026-06-25] Demo 正文初稿后新增“笔记分步优化”关卡 — 固定顺序为 `dbs-xhs-title` 标题优化、`dbs-hook` 开头优化、`dbs-content` 正文诊断；保存 `optimization-report.md`，再把优化后的标题、正文和标签写回 `body.md`，优化后仍需用户确认才进入视觉阶段。
- [2026-06-25] `dbs-content` 在 Demo 中只作为诊断器使用，不直接代写最终正文 — 最终笔记由 `xiaohongshu-product-note-builder` 按诊断报告写回，避免外部 Skill 职责与 Demo 交付目标冲突。
- [2026-06-26] Demo 正文生成前新增 `note-plan.md` 必经规划层 — 先判断 8 类笔记类型和用户点击理由，再统一封面标题/小字、正文标题、开头和 6 图轮播结构 — 避免正文、封面、标题和轮播各自成立但不服务同一个点击理由。
- [2026-06-26] 选题卡的旧“内容方向”升级为 8 类笔记类型：观点反常识型、痛点解决型、方法经验型、避坑种草型、场景种草型、情绪共鸣型、评论答疑型、转化说明型 — 选题分类必须直接服务后续创作，而不只是粗略归档。
- [2026-06-26] 笔记规划判断拆成两层：一级笔记类型仍限定为 8 类，用来判断“用户为什么点开”；二级内容驱动限定为过程价值型、场景替代型、选择标准型、顾虑答疑型、情绪陪伴型、细节证明型、轻转化型，用来判断“正文和轮播主要证明什么”；产品承接点必须说明产品在本篇承担的具体作用。
- [2026-06-26] Demo 正文和优化规则不再使用“禁止编造产品事实、数据、真实反馈”的一刀切表述 — 改成来源分层：已确认产品信息、一手素材、创作性表达、假设语气分别处理 — 目标是保留用户真实口吻和现场感，同时避免把未确认内容伪装成已发生事实。
- [2026-06-26] 选题生成阶段取消“风险和禁止表达”强制字段 — 选题池只负责方向、证据和素材要求，具体表达风险延后到规划、正文、封面和轮播阶段结合实际文案判断，避免过早限制创作。
- [2026-06-28] 新品阶段的种草素材先按最小 Demo 处理 — 只保存一个简化素材池供后续 `planting-card.md` 抽取，不先做 S/A/B/C 可信度分级、刷评判断或复杂来源治理；等完整流程跑完并发现具体问题后再优化素材规则。
- [2026-06-28] Demo 正文阶段不再强制读取账号 — 多产品阶段先围绕产品建立内容资产，默认使用 `account_id: none` 和通用商品笔记口吻；只有用户明确指定账号时才读取账号档案做语气校准，账号不得框住产品选题和体验路径。
- [2026-06-28] 选题前新增方案 B 内容机会扫描 — 每个产品可保存 `opportunity-scan.md`，默认联网检索未来 30 天的时效、应季、节日、平台话题和消费场景；节日只做机会加权，必须同时满足产品相关、用户相关、场景自然、去节点仍成立，不能硬蹭。
- [2026-06-28] 周选题文件的 T01/T02 编号可能与基础 `topics.md` 的 T01/T02 发生冲突 — 单篇执行时使用 `WYYYYMMDD-Txx` 目录和 `topic_id`，保留原 `notes/Txx/` 资产不覆盖。
- [2026-06-28] 为防止旧选题串味，P0001 旧 `notes/T01`、`notes/T02`、`notes/T04`、`notes/T05` 和旧封面生成图已移出当前产品目录，归档到 `product-library/archive/P0001-animal-balance-blocks-2026-06-28-cleanup/`；后续当前链路优先读取 `notes/W20260629-T02/`。
- [2026-06-28] 安装前检查确认 `~/.codex/skills/xiaohongshu-product-note-builder` 是指向项目真源的 Junction；`quick_validate.py` 校验通过。最小 Skill 的活动保存路径已统一为 `notes/<topic_id>/`，基础选题可用 `T01`，周选题或复用编号时用 `WYYYYMMDD-Txx`，避免覆盖旧资产。
- [2026-06-28] GitHub 远程仓库已绑定为 `https://github.com/renovadaemmanul-dotcom/anjingdeye.git`，当前工作分支 `codex/product-note-builder` 已推送到 origin。全局 Git 代理 `127.0.0.1:33210` 当前不可用时，可用 `git -c http.proxy= -c https.proxy=` 临时绕开；Git HTTPS 凭据异常时，可用 `gh auth token` 生成一次性 `x-access-token` 请求头推送，不把 token 写入配置或文档。

## 踩过的坑 / 纠正（Feedback）

- [2026-06-23] 根目录模板实际文件名是 `AGENTS.md.template` 和 `MEMORY.md.template`，不是无后缀文件 → 创建项目文件时读取带 `.template` 后缀的模板。
- [2026-06-24] Superpowers 视觉陪伴服务不会从根路径直接提供素材文件；`content/` 内图片必须用 `/files/<filename>` 引用 → 普通相对路径会返回 404，页面只剩背景和破图占位。
- [2026-06-24] 用户纠正封面生图方式：文字要直接写进 Prompt 并与图片一起生成；“产品保真”不能被执行成“锁死商品原图构图”，创意封面应把产品图作为产品参考，结合正文重新生成更有点击力的新场景。
- [2026-06-25] 用户纠正内置生图流程：涉及实物产品保真时，不能只把产品图路径写进 Prompt 或只按文字描述生成；必须先用 `view_image` 把本地产品图加载进对话上下文，再在生图 Prompt 里明确每张图的参考角色，否则会生成“像这个品类”但不是“这个产品”的图。
- [2026-06-24] “文字随图生成”只约束有字图片，不等于每张图必须有字；强制每张带字会把小红书原生商品笔记做成模板海报。
- [2026-06-24] 用户要求后续图片默认减少广告设计感，优先家长手机直拍：人物不看镜头、不展示产品，产品是生活事件的一部分；出现摆拍、无理由大产品、影棚光、商业调色或海报排版时直接重生。
- [2026-06-24] 有效的手机直拍 Prompt 不只写负面词，还要提供足够的生活环境信息：微场景、半完成动作、普通环境物件、自动曝光/白平衡、随机构图和表面磨损共同降低广告感。
- [2026-06-26] 用户纠正 P0001/T01 规划错误：选题“它最让娃上头的，不是搭高，是倒了还想再来”核心是“不是搭高而是倒了再来”的反常识机制，不能因为选题卡里有人群痛点就改写成“孩子要手机时怎么办”的痛点解决型；后续规划必须先校验选题标题、选题类型和封面入口是否一致。
- [2026-06-28] 用户纠正 W20260629-T01 正文：标题默认控制在 20 字以内；内部事实边界不能直接写成对外种草正文的免责声明，尤其是材质、认证、适龄等提醒，除非选题本身是评论答疑、避坑或购买前检查；评论引导要匹配未购买种草场景，不能默认用户已经拥有产品。
- [2026-06-28] 用户纠正标题策略：正文标题和封面文案的终极目标是提高点击率，不是“为了标题而标题”；后续标题默认按 `dbs-xhs-title` 做公式匹配，标注公式编号或触发类型，优先场景/条件、身份代入、好奇缺口、数字锚定等点击触发器。
- [2026-06-28] 用户纠正封面文案和正文标题分工：封面文案给用户看，负责第一眼停留；正文标题给平台和用户看，必须补关键词、人群、场景、产品词或购买判断。二者不能复用同一主公式、主触发词或同一套表达。
- [2026-06-28] 用户要求将 `dbs-hook` 用到正文开头流程 — 后续正文前三行必须独立成立，不依赖封面或标题，并包含话题、Hook、可信度/具体场景；开头不是标题续写，也不能直接给完答案。
- [2026-06-28] 用户纠正 W20260629-T02 正文：对外种草正文里不能出现“这个不能乱承诺”这类内部审稿/自检口吻；风险边界要转成自然表达，例如“不指望它一下子替代手机，只当作先接上的实物动作”。

## 外部资源

- Skill 入口：`小红书产品导演skill/SKILL.md`。
- 新 Demo Skill：`xiaohongshu-product-note-builder/SKILL.md`。
- GitHub 仓库：`https://github.com/renovadaemmanul-dotcom/anjingdeye`。
- Obsidian 产品库：`xiaohongshu-product-note-builder/product-library/`。
- P0001 产品档案：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/product-analysis.md`。
- P0001 选题池：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/topics.md`。
- 新 Skill 校验命令：设置 `PYTHONUTF8=1` 后运行 `~/.codex/skills/.system/skill-creator/scripts/quick_validate.py`。
- 笔记优化规则：`xiaohongshu-product-note-builder/references/note-optimization.md`。
- 笔记创作规划规则：`xiaohongshu-product-note-builder/references/note-planning.md`。
- P0001 / W20260629-T01 正文草稿：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/notes/W20260629-T01/body.md`。
- P0001 / W20260629-T02 正文草稿：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/notes/W20260629-T02/body.md`。
- P0001 / W20260629-T02 封面设计：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/notes/W20260629-T02/cover.md`。
- P0001 / W20260629-T02 方案 A 封面预览图：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/assets/generated/W20260629-T02-cover-scheme-a-preview-01.png`。
- P0001 / W20260629-T02 轮播导演方案：`xiaohongshu-product-note-builder/product-library/products/P0001-animal-balance-blocks/notes/W20260629-T02/carousel.md`。
- P0001 旧选题归档：`xiaohongshu-product-note-builder/product-library/archive/P0001-animal-balance-blocks-2026-06-28-cleanup/`。
- 账号资料：`小红书产品导演skill/accounts/`。
- 平台案例库：`小红书产品导演skill/platform-research/`。
- 全局模板：`~/.codex/templates/AGENTS.md.template`、`~/.codex/templates/MEMORY.md.template`。
- 凭据存放位置：当前项目未发现或未读取凭据文件。

## 已知问题（Known Issues）

- 工作区 `3.0.0` 与已安装 `4.0.0` 存在核心流程漂移，命名、门禁和平台案例模板不一致。
- `platform-research/products/` 和规律表目前为空，但 `accounts/002-liangmu/viral-notes.md` 已有外部截图案例，说明平台证据被写进账号库后没有同步进入平台案例库。
- 两个账号档案最近更新时间分别为 2026-05-29 和 2026-06-02；部分“已验证/周复盘”使用近似值或计划数据，缺少统一的数值阈值和证据强度标记。
- 当前 Git 仓库没有提交，所有项目文件均未跟踪，无法依赖版本历史定位规则变更。
- 旧 `xiaohongshu-product-director` 已于 2026-06-28 从 `~/.codex/skills/xiaohongshu-product-director` 删除；当前最小产品笔记流程使用 `$xiaohongshu-product-note-builder`，产品飞轮流程仍保留 `$xiaohongshu-product-flywheel`。

## 用户偏好速查

- 默认中文；代码、命令、变量名和文件名使用英文。
- 结论先行，说明决策对内容效率、转化和维护的实际影响。
- 不谄媚、不空泛铺垫；发现需求会增加复杂度或不可验证时直接指出并给替代方案。
- 重复三遍的工作应 SOP 化、AI 化或自动化。
- Git commit message 使用简洁英文；未经明确要求不执行 `git push`。

## 维护规则

- 做出长期决策、解决踩坑、收到用户纠正或验证新做法后立即更新。
- 不复制代码中可查内容，不写临时闲聊，不记录任何凭据值。
- 超过 200 行时整理并将细节拆到项目文档。
