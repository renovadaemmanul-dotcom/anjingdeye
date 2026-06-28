# 原生手机直拍视觉基线

## 1. 默认模式

封面和轮播默认使用：

```yaml
visual_mode: native_phone_snapshot
```

核心判断：画面必须像真实生活先发生，家长随后顺手拿手机记录；不能像为了展示商品而组织人物、布景和灯光。

只有用户明确要求广告创意、棚拍、详情页或海报时，才退出该模式。

生成 Prompt 前同时读取 `native-phone-prompt-example.md`。该文件是用户确认过视觉方向的仿写案例；本文件负责硬规则，案例文件负责 Prompt 组织方式。

## 2. 参考图分工

- 产品图只锁定产品外观、颜色、结构、材质和比例。
- 手机直拍参考图只参考拍摄距离、人物状态、自然光、构图松弛感和普通环境。
- 禁止复制参考图中的人物长相、服装、家具、地点、文字和其他产品。
- 没有风格参考图时仍执行本基线，不虚构“已经参考某张图”。

### 产品图加载门禁

涉及实物产品保真的封面、轮播或任何图生图任务，不能只把本地图片路径写进 Prompt，也不能只按文字描述生成。

在调用生图工具前必须完成：

1. 用 `view_image` 打开每张需要参与保真的本地产品图，让图片真实进入当前对话上下文。
2. 明确每张已加载图片的角色，例如“产品主体参考 / 使用比例参考 / 尺寸比例参考 / 细节参考”。
3. 生图 Prompt 必须写“使用已加载的第 N 张图作为某角色参考”，而不是只写文件路径。
4. 如果没有完成图片加载，只能输出文字方案或 Prompt，不得声称已经按产品底图生成。

原因：只写路径或文字描述时，生图模型无法可靠看到真实产品，只会生成“像这个品类”的图；这不满足本项目的产品保真要求。

## 3. 写 Prompt 前必须回答

每张图先写清：

1. 谁拍的。
2. 拍摄者站在哪里，离主体大约多远。
3. 拍摄前正在发生什么。
4. 为什么这个瞬间值得顺手拍下来。
5. 人物正在做什么，且为什么没有看镜头。
6. 产品为什么自然出现在这里，以及占画面多少。
7. 保留哪一处真实不完美：轻微裁切、水平线偏斜、动作模糊、自动曝光差、白平衡漂移、背景生活痕迹，至少选择一项。

产品特写可以没有人物，但必须解释产品是“刚被使用、暂时放下或使用过程中的状态”，不能摆成商品陈列。

## 4. Prompt 必须写成具体拍摄事实

必须包含以下信息，不使用只有形容词的“真实手机感”：

```text
This is a casual parent-phone snapshot of an existing moment, not a photo arranged to display a product.
State who takes the photo, camera position, approximate distance, the ongoing action and why the shutter is pressed now.
The person does not look at the camera or present the product.
Use an ordinary phone main-camera field of view, normal auto-exposure and auto white balance.
Keep at least one believable imperfection such as a mild crop, slightly tilted horizon, small motion blur, clipped highlight, retained shadow or everyday background clutter.
The product appears because it is being used and is not enlarged into a hero object.
```

不要把 `iPhone 15 Pro`、`8K`、`hyperrealistic`、固定胶片型号当作真实感。真实感来自事件、拍摄关系和合理瑕疵。

## 5. 文字规则

- 先判断无字或有字。
- 有字时仍把精确中文写进 Prompt，与图片一起生成。
- 文字采用小红书原生的简单白字或单色粗黑字；不使用大色块、价格牌、徽章、贴纸、复杂字体组合和促销层级。
- 文字不能把一张生活照片变成广告海报。

## 6. 统一反广告约束

每条生图 Prompt 必须包含与当前画面相关的以下约束：

```text
No commercial product photography.
No advertising key visual or ecommerce hero image.
No studio lighting, rim light or cinematic commercial lighting.
No centered oversized hero product or symmetrical catalog arrangement.
No staged child model pose, eye contact with the camera or presenting the product.
No luxury showroom interior or spotless styled tabletop.
No cinematic color grading, artificial bokeh or glamour shallow depth of field.
No decorative props added only for design.
No poster layout, banner, badge, sticker, price or promotional graphic.
No excessive sharpness, skin smoothing or AI-plastic texture.
```

## 7. 成图硬门槛

出现任意一项，直接判定广告感过重并重生：

- 未先加载产品图、只靠文字描述生成产品图。
- 人物看镜头、摆拍或主动展示产品。
- 产品无理由居中放大；非细节证明图中产品超过画面 40%。
- 背景像专门布景，桌面和家居不合理地毫无生活痕迹。
- 出现影棚光、轮廓光、商业调色或大面积人工虚化。
- 出现大色块、装饰字、促销标签或复杂海报排版。
- 人物、家具或产品呈现过度平滑的 AI 塑料质感。

除产品特写外，成图还必须同时满足：

- 有一个正在发生的动作。
- 能解释拍摄者为什么在此刻按下快门。
- 产品是生活事件的一部分，而不是被陈列的主角。
- 产品外观必须能追溯到已加载产品图，而不是仅符合文字描述。
- 至少保留一处合理的不完美。
- 人物不配合镜头。

## 8. 整组连续性

整组保持同一产品、账号视角和生活世界，但允许不同图片出现曝光、白平衡、光线、距离和构图变化。连续性来自同一个家庭叙事，不来自六张照片完全相同的广告视觉。

## 9. 案例使用原则

- 按 `native-phone-prompt-example.md` 的九个模块仿写。
- 保留结构和因果关系，替换产品、人群、动作、微场景、拍摄理由、环境信息、文字和产品风险。
- 不复制案例中的男孩、黄色衣服、餐厅、桌椅、植物或包。
- 案例结果只代表视觉偏好验证，不代表平台数据验证。
