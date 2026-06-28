# 原生手机直拍 Prompt 已验证案例

## 案例状态

- 产品：P0001 动物平衡积木。
- 用途：小红书 3:4 竖版封面。
- 验证类型：用户使用本 Prompt 生成图片后确认，画面更接近真实手机随手拍。
- 已验证结果：人物背侧视角、不看镜头；餐厅桌面存在餐具、包、植物和磨损；产品处于半完成玩法状态；手机退到背景；文字直接生成在画面中。
- 证据边界：只证明本次视觉生成方向更符合用户偏好，不代表已经验证点击率、互动率或转化率。
- 样图：`../product-library/products/P0001-animal-balance-blocks/assets/generated/T01-01-cover-native-phone-verified.png`

## 完整 Prompt

```text
Create a new 3:4 vertical Xiaohongshu cover as a casual parent-phone snapshot of an existing real-life moment, not an edit of the original product photo, not a staged product display, and not a commercial lifestyle shoot.

Image A is the primary product appearance reference. Strictly preserve the recognizable shapes, colors, printed patterns, count, and relative scale relationships of the 10 animal balance blocks, the rectangular balance bar, and the curved rocking base. Do not redesign, beautify, simplify, or replace the toy.
Image B is only a usage-scale reference for how the toy relates to a young child’s hands and a tabletop, not a styling reference.

Scene:
A real everyday parent-child dining scene during ordinary daytime play, with the feeling of “waiting for food and the child is quietly playing on their own.” The setting should feel like a lived-in casual restaurant corner, café seating area, or ordinary family dining environment — not a styled home set, not a studio, and not a showroom.

A 2–4-year-old child sits naturally at the table in a candid side or rear three-quarter view, focused on the toy and not looking at the camera. The child has already picked up the blue shark block and is in the middle of placing it onto the balance bar. The hand holding the shark should show slight natural motion blur, as if caught mid-action by a phone camera. The child looks absorbed, calm, curious, and independently engaged.

The toy should appear beside the child as part of real play, not as the main hero object. It should occupy only about 25–30% of the frame. Other animal blocks should be scattered casually and naturally where they were just handled, with a believable partial play state rather than a neat arranged set. Some animals can already be on the balance bar, while others rest on the tabletop nearby in a relaxed, irregular way.

A black-screen smartphone lies face-down in the far background or along the table edge, visually unimportant and easy to miss at first glance. It should not become a foreground prop or composition center.

Camera / realism:
The image must look like it was shot by a parent standing about 1.2 meters away at the side of the table, using an ordinary smartphone main camera. Use a normal everyday phone-camera field of view, automatic exposure, automatic white balance, and ordinary handheld framing. The image should feel like “I saw this moment and quickly took a photo,” not “I composed a product shot.”

Visual authenticity requirements:
- Slightly imperfect composition
- Mildly tilted table edge
- Slight random framing imbalance
- Some empty space that feels accidental rather than designed
- A little real-life clutter or environmental information in the background
- Normal tabletop wear, minor scratches, or use marks
- A small clipped window highlight or slightly bright patch from daylight
- Mixed ambient light or mildly uneven light is okay
- Subtle phone-image noise and realistic texture
- No polished cinematic grading
- No fake luxury aesthetic
- No artificial bokeh
- No oversharpening
- No skin smoothing
- No AI-plastic surfaces

Background:
Keep the environment believable and incidental. It can include ordinary chairs, tableware, a wall, plants, bags, or dining details, but all should feel unstyled and secondary. The background should support the sense of a real moment happening in life, with moderate visual information, not a minimal catalog backdrop.

Text:
Integrate only the following simplified Chinese text into the upper-left negative space, exactly and with no extra words, as two lines:
「拿什么」
「接住他？」

Use a modern heavy Chinese sans-serif.
First line color: #2D2926
Second line color: #D9653B

Do not use a banner, textbox, large color block, decorative sticker, speech bubble, or poster frame. Keep the text readable at mobile thumbnail size. Do not cover the child’s hand, the phone, or the product.

Critical constraints:
Do not add or alter invented animal species, duplicate animals, missing key components, changed animal colors, changed toy geometry, exaggerated toy scale, phone UI, phone logo, extra fingers, distorted hands, crying child, eye contact with camera, sales badge, price, watermark, logo, extra text, decorative sticker, hard studio shadow, rim light, centered hero composition, symmetrical arrangement, or ecommerce poster styling.

Avoid:
- commercial product photography
- key visual advertising look
- studio-lit family scene
- highly designed composition
- perfect balance / perfect symmetry
- parent hand presenting or offering the toy
- child posing for camera
- a spotless designer tabletop
- excessive depth of field blur
- staged “cute moment” performance

The final image should feel like a real Xiaohongshu-native parent snapshot: slightly messy, warm, unforced, believable, and emotionally true.
```

## 仿写时必须保留的结构

后续不是复制这段文字，而是保留以下九个模块和因果关系：

1. **任务定性**：先声明是真实生活瞬间，不是商品展示或商业生活方式拍摄。
2. **参考图分工**：产品主体参考与使用比例参考分开，不把商品图当场景模板。
3. **生活微场景**：写出人物当时正在做什么，例如等饭、收拾桌面、出门前或睡前，而不是只写“家庭场景”。
4. **进行中动作**：人物不看镜头，动作停在中间；产品处于半完成、刚使用或暂时放下状态。
5. **产品退后**：产品是生活事件的一部分；非细节图占比通常 15%—30%，不做英雄主角。
6. **拍摄关系**：写明谁拍、距离、机位和为什么此刻按下快门。
7. **真实随机性**：自动曝光、自动白平衡、手持取景、轻微倾斜、动作模糊、高光溢出、磨损和环境信息至少组合三项。
8. **简单文字**：有字时直接写精确中文、位置和颜色，但禁止色块、贴纸和海报框架。
9. **双层约束**：先保护产品事实，再禁止广告构图、影棚感、摆拍和 AI 塑料感。

## 每次必须替换的变量

- `Image A / Image B` 的实际文件和用途。
- 产品名称、组件、数量、颜色、结构和保真要点。
- 人物身份、年龄范围和正在进行的自然动作。
- 具体微场景与拍摄理由。
- 产品出现位置和合理占比。
- 环境中真实存在但不抢戏的物件。
- 当张图片应该保留的随机性和瑕疵。
- 精确中文文案、位置、字体感觉和颜色。
- 与当前产品对应的错误生成风险。

## 禁止机械复制

- 不默认复制男孩、黄色衣服、餐厅、深色木桌、植物和手提包。
- 不默认每张都使用“等饭”场景；场景必须来自正文和选题。
- 不为了模仿样图而改变产品外观或用户人群。
- 不把“背景杂乱”理解成堆满无关物品；环境信息必须真实、次要且能解释地点。
- 不因样图生成成功就跳过文字、手部和产品结构检查。

## 压缩版骨架

```text
Generate a 3:4 vertical Xiaohongshu image that looks like a real [拍摄者] phone snapshot during [具体生活微场景], not a product shoot. Use [产品图] only to preserve [产品保真要点], and use [比例图] only for realistic scale. Show [人物] not looking at the camera, caught midway through [自然动作]. The product appears because it is being used, occupies [合理占比], and remains in a believable partial-use state. The photographer stands [机位与距离] and presses the shutter because [拍摄理由]. Use ordinary smartphone auto exposure, auto white balance and handheld framing. Keep [至少三项真实随机性]. Include incidental but unstyled [环境信息]. Add only [精确文字] at [位置] in [字体与颜色], without banners or decorative graphics. Protect [产品结构风险]. Avoid commercial photography, hero composition, studio light, staged posing, styled sets, cinematic grading, artificial bokeh and AI-plastic texture.
```
