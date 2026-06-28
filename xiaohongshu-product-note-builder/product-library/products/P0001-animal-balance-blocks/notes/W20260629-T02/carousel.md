---
product_id: P0001
topic_id: W20260629-T02
status: draft
created: 2026-06-28
updated: 2026-06-28
visual_mode: native_phone_snapshot
source_body: "[[body]]"
source_cover: "[[cover]]"
source_note_plan: "[[note-plan]]"
---

# W20260629-T02 六图轮播

正文：[[body]]
封面：[[cover]]
规划：[[note-plan]]

## 全组判断

- 一级笔记类型：痛点解决型
- 二级内容驱动：场景替代型
- 产品承接点：用实物操作和倒塌反馈，替代“只靠劝说别看手机”的拉扯。
- 主链：痛点 -> 场景 -> 问题升级 -> 解决方式 -> 产品证明 -> 行动建议
- 视觉连续性：同一个家庭桌面世界，允许光线、距离和构图有手机抓拍差异；连续的是“手机从主角退后，动物积木接上动作”。
- 产品图分工：第 2 张 `product-02-stacked-animals.png` 做产品主体外观参考；第 1 张 `product-01-child-play.png` 做儿童手部和桌面比例参考；第 3 张 `product-03-size-chart.png` 做尺寸和组件结构参考。
- 生图门禁：以下 Prompt 是可执行方案；实际生成图 2-6 前，必须重新用 `view_image` 加载三张产品图，并在生图 Prompt 中声明已加载图片角色。

## 图 1｜封面

- 直接引用：[[cover]]
- 已生成图片：`../../assets/generated/W20260629-T02-cover-scheme-a-preview-01.png`
- 图上文案：他又伸手 / 要手机
- 职责：抓住“孩子要手机”的高频痛点。

## 图 2｜用户真实处境

1. 图号与作用：图 2，场景解释。
2. 目标：把封面的冲突落到家长真实处境：不想硬抢，也不想立刻讲道理。
3. 使用的产品底图编号：第 2 张产品主体参考；第 1 张比例参考；第 3 张结构参考。
4. 实际生图前是否已用 `view_image` 加载该产品图：本次方案阶段未重新加载；实际生图前必须加载。
5. 使用的风格参考图编号：无。
6. 产品是否必须出现：必须出现。
7. 产品位置和画面比例：桌面中部偏下，占 20%—25%；手机在远桌角弱出现。
8. 真实场景：家里饭前或下午，手机被放到桌角，家长手把底座和几只动物块推到桌面中间。
9. 主视觉焦点：家长手把玩具推近，孩子手还在手机和玩具之间。
10. 构图：3:4 竖图，侧俯拍，桌面生活痕迹明显，上方留字。
11. 动作：家长把玩具推到孩子面前，不是把玩具举起来展示。
12. 光线：普通窗边自然光，自动曝光略不均。
13. 情绪：冲突降下来一点，语气克制。
14. 小红书原生真实感：桌面有纸巾、水杯、绘本或铅笔，不整齐布景。
15. 拍摄者与拍摄理由：家长站在桌边约 1 米处，看到孩子没有继续盯手机而转向桌面，顺手拍下。
16. 必须保留的不完美：桌沿轻微歪斜，手机边缘略裁切，手部轻微动作模糊。
17. 文字决策：有字。精确文字：`别先急着` / `讲道理`，左上，粗黑体，黑色 + 暖橙。
18. Prompt：

```text
Generate a 3:4 vertical Xiaohongshu carousel image that looks like a real parent-phone snapshot during an ordinary home table moment, not a product shoot. Use loaded Image 2 only to preserve the animal balance blocks' shapes, colors, printed patterns, rectangular balance bar and curved rocking base; use loaded Image 1 only for child-hand and tabletop scale; use loaded Image 3 only for size and component proportions.

Scene: a black-screen phone rests weakly near the far table corner. A parent hand is sliding the animal blocks, balance bar and curved base into the middle of the table while a 2-4-year-old child is partly visible from the side, not looking at the camera. The toy appears because the parent is offering a concrete next action, not presenting a product.

Composition: side-top phone snapshot, toy occupies 20-25% of the lower frame, phone stays secondary. Include ordinary table clutter: tissue, water cup, small book, pencil, snack wrapper. Use auto exposure, auto white balance, handheld framing, slightly tilted table edge, mild hand motion blur and retained shadows.

Text: add only these simplified Chinese words in the upper-left negative space, two lines, modern heavy sans-serif, no banner or sticker:
「别先急着」
「讲道理」

Avoid commercial product photography, ecommerce hero image, studio lighting, centered oversized product, child posing, eye contact, parent presenting the toy, phone UI/logo, sales badge, watermark, extra text, invented animals, changed toy colors, missing balance bar, missing curved base, artificial bokeh, cinematic grading and AI-plastic texture.
```

19. 禁止事项：不能写成戒手机教程；手机不能变成前景主角；产品不能整齐摆成商品目录。

## 图 3｜产品进入

1. 图号与作用：图 3，第一步动作。
2. 目标：证明“让孩子选一只动物”比讲规则更容易开始。
3. 使用的产品底图编号：第 2 张产品主体参考；第 1 张比例参考；第 3 张结构参考。
4. 实际生图前是否已用 `view_image` 加载该产品图：本次方案阶段未重新加载；实际生图前必须加载。
5. 使用的风格参考图编号：无。
6. 产品是否必须出现：必须出现。
7. 产品位置和画面比例：动物块局部占 30% 左右，强调“选一只”。
8. 真实场景：桌面上散着大象、鲸鱼、长颈鹿、鳄鱼等，孩子手指停在两只动物之间。
9. 主视觉焦点：孩子手正在犹豫选大象还是鲸鱼。
10. 构图：近一点的桌面抓拍，不露脸或只见下巴/肩膀。
11. 动作：孩子手指/小手正在拿起一只动物。
12. 光线：自然光，局部高光略亮。
13. 情绪：从对抗转向选择。
14. 小红书原生真实感：动物块散乱，不是规整陈列。
15. 拍摄者与拍摄理由：家长站在孩子侧后方约 80 厘米处，看到孩子开始选动物，按下快门。
16. 必须保留的不完美：局部裁切一只动物，手指轻微虚，桌面有使用痕迹。
17. 文字决策：有字。精确文字：`让他选一只`，右上或上方留白，黑色粗体。
18. Prompt：

```text
Generate a 3:4 vertical Xiaohongshu carousel image as a casual parent-phone close table snapshot. Use loaded Image 2 as the exact appearance reference for the colorful animal balance blocks; use loaded Image 1 for realistic hand-to-toy scale; use loaded Image 3 for component proportions. Preserve the elephant, whale, giraffe, crocodile and other animal block shapes, colors and printed patterns. Do not redesign or replace the toy.

Scene: on an ordinary home table, several animal blocks are scattered loosely. A 2-4-year-old child's hand is caught midway between two animal blocks, choosing which one to pick first. The child is not looking at the camera and is not posing. The phone is not the focus in this image; if visible, it stays tiny and far back.

The product is naturally in use, occupying about 30% of the frame. Use handheld smartphone framing from about 80 cm away, slightly top-down. Keep real tabletop marks, a cropped animal block at the edge, slight finger motion blur, uneven daylight and casual empty space.

Text: add only 「让他选一只」 in simple heavy Chinese sans-serif at the upper-right or top negative space, dark #2D2926, no textbox, no sticker, no poster layout.

Avoid commercial product photography, catalog arrangement, perfect symmetry, studio lighting, centered hero product, child model pose, eye contact, parent presenting the toy, invented animal species, changed colors, missing product components, extra fingers, distorted hands, watermark, logo, extra text, artificial bokeh and AI-plastic texture.
```

19. 禁止事项：不要把动物块变成普通方块积木；不要让孩子举着产品看镜头。

## 图 4｜解决方式

1. 图号与作用：图 4，动作替代。
2. 目标：展示注意力从屏幕转到“放上去，看晃不晃”。
3. 使用的产品底图编号：第 2 张产品主体参考；第 1 张比例参考；第 3 张结构参考。
4. 实际生图前是否已用 `view_image` 加载该产品图：本次方案阶段未重新加载；实际生图前必须加载。
5. 使用的风格参考图编号：无。
6. 产品是否必须出现：必须出现，长条和平衡底座必须清楚。
7. 产品位置和画面比例：中下部 25%—30%，手和底座为焦点。
8. 真实场景：孩子把第一只动物放到长条平衡条上，底座轻微倾斜。
9. 主视觉焦点：动物块刚落到平衡条上的瞬间。
10. 构图：桌面低角度或侧俯拍，保留底座晃动感。
11. 动作：孩子正在放动物，家长手不介入。
12. 光线：普通室内自然光，阴影保留。
13. 情绪：孩子开始观察。
14. 小红书原生真实感：不是成功搭好的展示，是刚开始的一步。
15. 拍摄者与拍摄理由：家长在桌侧约 1 米处，看到底座晃了一下，顺手记录。
16. 必须保留的不完美：底座略歪、手有轻微动感、桌面反光不均。
17. 文字决策：有字。精确文字：`放上去` / `先看它晃不晃`，左上，简洁黑字。
18. Prompt：

```text
Generate a 3:4 vertical Xiaohongshu carousel image that looks like a real parent-phone snapshot of a child starting to use the animal balance toy. Use loaded Image 2 to preserve the product appearance, colors, animal shapes, printed details, rectangular balance bar and curved rocking base. Use loaded Image 1 for child-hand scale and loaded Image 3 for component proportions.

Scene: on a lived-in home table, a child's hand is placing the first animal block onto the rectangular balance bar sitting on the curved rocking base. The base is slightly tilted as if it just wobbled. The child is not looking at the camera; only the side of the child or hands are visible. The phone is out of focus or not visible.

Product placement: the balance bar, curved base and one or two animal blocks occupy 25-30% of the lower-middle frame. Other blocks are scattered casually nearby. Keep the toy realistic and not enlarged into a hero object.

Camera: parent stands about 1 meter away at table side, ordinary smartphone main camera, handheld framing, normal auto-exposure and auto white balance. The shutter is pressed because the base wobbled and the child paused to look. Keep a mild tilted table edge, slight hand motion blur, retained shadows and everyday clutter.

Text: add only these simplified Chinese words, two lines, in upper-left negative space, heavy Chinese sans-serif, dark #2D2926:
「放上去」
「先看它晃不晃」
No banner, no sticker, no decorative graphic.

Avoid ecommerce product image, studio light, commercial family scene, centered oversized product, perfect balance arrangement, child posing, eye contact, extra fingers, distorted hand, changed animal colors, invented animals, missing curved base, missing balance bar, phone UI, watermark, logo, extra text, artificial bokeh, cinematic grading and AI-plastic surfaces.
```

19. 禁止事项：不能变成益智证明图；不能写“锻炼专注力”。

## 图 5｜产品证明

1. 图号与作用：图 5，机制反馈。
2. 目标：证明这个玩法有即时反馈，倒了也能继续。
3. 使用的产品底图编号：第 2 张产品主体参考；第 1 张比例参考；第 3 张结构参考。
4. 实际生图前是否已用 `view_image` 加载该产品图：本次方案阶段未重新加载；实际生图前必须加载。
5. 使用的风格参考图编号：无。
6. 产品是否必须出现：必须出现。
7. 产品位置和画面比例：动物倒下区域 25%—30%。
8. 真实场景：几只动物刚倒在底座旁，孩子手准备重新拿一只。
9. 主视觉焦点：倒下的动物 + 重新伸出的手。
10. 构图：桌面近景，略乱但能看清动物轮廓。
11. 动作：孩子准备重来。
12. 光线：室内自然光，有桌面阴影。
13. 情绪：不是失败，是游戏继续。
14. 小红书原生真实感：保留倒下后的散乱状态。
15. 拍摄者与拍摄理由：家长在桌侧约 90 厘米处，看到孩子倒了以后又伸手拿下一只，拍下。
16. 必须保留的不完美：动物块有轻微遮挡，画面一角有纸巾或杯子，桌面划痕可见。
17. 文字决策：有字。精确文字：`倒了` / `也能马上重来`，上方留白。
18. Prompt：

```text
Generate a 3:4 vertical Xiaohongshu carousel image as a real parent-phone tabletop snapshot after the animal balance toy has just fallen. Use loaded Image 2 as the product appearance reference and preserve the animal block shapes, colors, printed patterns, rectangular balance bar and curved rocking base. Use loaded Image 1 for realistic hand scale and loaded Image 3 for size consistency.

Scene: several animal blocks have just tumbled beside the balance bar and curved base on an ordinary wooden or laminate table. A child's hand is reaching back in to pick another animal block, ready to try again. The child is not posing or looking at the camera; only hands or partial side view are visible. The scene should feel like a small game continuing, not a failure or a product display.

Product placement: fallen animals and base occupy 25-30% of the frame, lower-middle. Keep the arrangement naturally messy, with some overlap and partial occlusion, but product identities still recognizable.

Camera / realism: parent stands about 90 cm from the table and quickly captures the moment because the child immediately reaches for another piece. Use ordinary smartphone auto exposure, auto white balance, handheld framing, slight table tilt, real tabletop scratches, soft retained shadows and a little background clutter.

Text: add only these simplified Chinese words in upper negative space, two lines, modern heavy Chinese sans-serif:
「倒了」
「也能马上重来」
Use dark #2D2926 for the first line and warm orange #D9653B for the second line. No banners, no stickers, no poster frame.

Avoid commercial product photography, neat catalog layout, studio lighting, hero product close-up, staged child pose, eye contact, crying child, exaggerated drama, invented animals, changed colors, missing product components, extra fingers, distorted hands, sales badge, watermark, logo, extra text, artificial bokeh, cinematic grading and AI-plastic texture.
```

19. 禁止事项：不能拍成孩子崩溃或教育惩罚；不能夸张成“失败教育”。

## 图 6｜行动建议

1. 图号与作用：图 6，边界收束。
2. 目标：把产品定位成“先接住几分钟”的桌面动作，不夸大替代手机。
3. 使用的产品底图编号：第 2 张产品主体参考；第 1 张比例参考；第 3 张结构参考。
4. 实际生图前是否已用 `view_image` 加载该产品图：本次方案阶段未重新加载；实际生图前必须加载。
5. 使用的风格参考图编号：无。
6. 产品是否必须出现：必须出现。
7. 产品位置和画面比例：产品 20%—25%，手机在远处仍可见。
8. 真实场景：孩子继续摆动物，手机还在桌角但不再是画面中心。
9. 主视觉焦点：孩子低头继续摆，手机退到背景。
10. 构图：稍远一点的手机抓拍，给结尾文案留空间。
11. 动作：孩子正在放第二只或第三只动物。
12. 光线：普通家庭自然光，白平衡略漂。
13. 情绪：松一口气，但不制造“成功戒屏”的结果。
14. 小红书原生真实感：桌面半乱，产品处于半完成状态。
15. 拍摄者与拍摄理由：家长站在桌侧约 1.2 米处，看到孩子继续摆了一会儿，拍下收尾画面。
16. 必须保留的不完美：画面边缘裁到杯子或绘本，水平线略歪，背景不完全干净。
17. 文字决策：有字。精确文字：`不是戒手机` / `是先接住几分钟`，左上或上方留白。
18. Prompt：

```text
Generate a 3:4 vertical Xiaohongshu carousel closing image that looks like a casual parent-phone snapshot, not a commercial product photo. Use loaded Image 2 as the exact product appearance reference for the animal balance blocks, rectangular balance bar and curved rocking base; use loaded Image 1 for realistic child-toy scale; use loaded Image 3 for component proportions.

Scene: an ordinary home table after the screen-time conflict has softened. A black-screen phone remains in the far table corner, secondary and not visually important. The child is looking down and continuing to place a second or third animal block onto or near the balance bar. The child is not looking at the camera and not presenting the toy. The toy is part of a small ongoing tabletop activity.

Product placement: the toy appears in a partial-use state, occupying 20-25% of the frame. Some animals are scattered, one or two are near the balance bar and curved base. Keep scale realistic and product details traceable to the reference images.

Camera / realism: parent stands about 1.2 meters away and presses the shutter because the child has stayed with the tabletop activity for a few minutes. Ordinary smartphone main-camera view, auto exposure, auto white balance, handheld composition, slightly uneven daylight, mild framing imbalance, visible tabletop wear and incidental clutter.

Text: add only these simplified Chinese words, two lines, in upper-left or top negative space, modern heavy Chinese sans-serif:
「不是戒手机」
「是先接住几分钟」
First line dark #2D2926, second line warm orange #D9653B. No banner, textbox, badge, sticker, speech bubble or poster layout.

Avoid promising screen-time cure, commercial product photography, ecommerce hero image, studio light, centered oversized toy, symmetrical catalog arrangement, child posing, eye contact, parent presenting the product, phone UI/logo, sales badge, watermark, logo, extra text, invented animals, changed colors, missing curved base, missing balance bar, extra fingers, distorted hands, artificial bokeh, cinematic grading and AI-plastic texture.
```

19. 禁止事项：不能写“戒手机神器”；不能让手机完全消失，否则失去选题闭环。

## 全组一致性检查

- [x] 每张都是独立 3:4 竖图，不是九宫格或拼贴。
- [x] 图 1-6 服务同一个痛点解决型选题和场景替代型内容驱动。
- [x] 图 2-6 分别承担不同职责：处境、选择、放置、反馈、边界。
- [x] 每张产品图用途明确，没有模糊写“参考产品图”。
- [x] 实际生图前仍需逐张重新 `view_image` 加载产品图。
- [x] 每张独立判断有字，文字均为短句，且服务理解。
- [x] 没有承诺戒手机、提升专注力、开发智力或改善自控力。
- [x] 产品外观、颜色、结构、材质和比例以产品图为保真基线。
- [x] 图 2-6 是正文驱动的新场景创作，不是同一张商品图重复加字。
- [x] 整组遵守真实连续性，允许自然拍摄差异，不做广告统一棚拍。
- [x] 每张都说明拍摄者、机位、距离、拍摄理由和真实不完美。
- [x] 非产品特写图中人物不看镜头、不展示产品，产品不是无理由放大的商业主角。
- [x] 每张按已验证案例结构仿写，但没有复制案例人物、服装、餐厅和环境物件。
- [x] 有字图的精确文字已写入 Prompt 并随图生成；无后期叠字假设。
- [x] 如果后续成图产品不能严格保真，应切换到抠图合成路径。

## 修改记录

- 2026-06-28：封面方案 A 确认后创建图 2-6 轮播导演方案和可执行 Prompt。
