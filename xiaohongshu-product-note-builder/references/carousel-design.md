# 图 2-6 轮播导演方案

## 目录

1. 进入条件
2. 六图职责
3. 单图字段
4. Prompt 规则
5. 输出与保存
6. 验收

## 1. 进入条件

必须读取：

- `product-analysis.md`
- `topics.md` 中选定的 `topic_id`
- `notes/Txx/body.md`，状态必须是 `approved`
- `notes/Txx/cover.md`
- `assets/source/` 中的产品原图

缺少 approved 正文或封面时停止，不跳级生成轮播。

## 2. 六图职责

- 图 1：封面，直接引用 `cover.md`，不重新设计。
- 图 2：用户真实处境，让读者确认“这在说我”。
- 图 3：产品自然进入场景，不硬切商品展示。
- 图 4：放大可证明的产品事实或细节。
- 图 5：回应主要顾虑或展示比较标准。
- 图 6：情绪收束、收藏理由或轻评论引导。

每张图只承载一个视觉钩子、一个情绪和一个停留点。正文没有的承诺不能出现在图片里。

## 3. 单图字段

图 2-6 每张必须写：

1. 图号与作用。
2. 目标。
3. 使用的产品底图编号。
4. 使用的风格参考图编号；没有就写“无”。
5. 产品是否必须出现。
6. 产品位置和画面比例。
7. 真实场景。
8. 主视觉焦点。
9. 构图。
10. 动作。
11. 光线。
12. 情绪。
13. 小红书原生真实感。
14. 精确图中文字、换行、位置和字体感觉。
15. 图生图或合成 Prompt。
16. 禁止事项。

不得模糊写“参考产品图”。多张产品图必须逐张分工。

## 4. Prompt 规则

每张图按以下顺序：

1. 指定产品底图和保真要求。
2. 中文描述真实场景、动作和产品位置。
3. 描述构图、光线、情绪和手机抓拍感。
4. 指定图中文字；如采用后期叠字，明确“底图不加字，文字后期叠加”。
5. 写负面约束。

产品保护基线：

```text
Use the uploaded product image as the exact product subject reference.
Preserve its shape, texture, color, handmade imperfections, structure,
proportions and details. Do not redesign, smooth, recolor, replace or
regenerate a similar object.
```

默认视觉：自然光、真实生活场景、手机抓拍、轻微不完美、不过度精修、不像淘宝海报。

## 5. 输出与保存

保存为 `notes/Txx/carousel.md`：

```yaml
---
product_id: P0001
topic_id: T01
status: draft
created: YYYY-MM-DD
updated: YYYY-MM-DD
source_body: "[[body]]"
source_cover: "[[cover]]"
---
```

正文结构：

```text
# T01 六图轮播

正文：[[body]]
封面：[[cover]]

## 图 1｜封面
- 直接引用：[[cover]]

## 图 2｜用户真实处境
完整 16 项字段

## 图 3｜产品进入
完整 16 项字段

## 图 4｜产品细节
完整 16 项字段

## 图 5｜顾虑或比较
完整 16 项字段

## 图 6｜收束
完整 16 项字段

## 全组一致性检查
## 修改记录
```

如果后续生成图片，把结果保存到 `assets/generated/`，命名 `T01-01-cover.png`、`T01-02-scene.png` 等，并回写实际文件链接。

## 6. 验收

- [ ] 每张都是独立 3:4 竖图，不是九宫格或拼贴。
- [ ] 图 2-6 分别承担不同职责，没有重复产品展示。
- [ ] 每张产品图用途明确。
- [ ] 图中文字与正文一致，没有错字、乱码或漏字。
- [ ] 文字不遮挡产品关键细节。
- [ ] 产品外观、颜色、结构、材质和比例不变。
- [ ] 产品不能严格保真时已经切换到合成路径。
- [ ] `carousel.md` 已保存。
