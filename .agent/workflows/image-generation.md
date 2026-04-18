---
description: IDE 图片生成技能 - 利用 generate_image 工具生成时尚电商所需的各类产品图片
---

# 图片生成技能（IDE generate_image 工具）

本技能定义了如何使用 IDE 内置的 `generate_image` 工具为时尚电商平台生成高质量的产品图片资源。

> 🎯 **核心原则**：所有图片必须达到商业级品质，适用于电商详情页、广告投放、社交媒体推广等场景。

> 🔴 **一致性原则（最高优先级）**：当用户提供了参考图片时，**必须使用 `ImagePaths` 参数传入原图**，
> 并在提示词中明确要求保留原始服装的所有设计细节。**严禁仅用文字描述凭空生成**，这会导致生成结果与原图严重不一致！

---

## 1. 两种生成模式

### 🔴 模式 A：基于参考图生成（优先使用）

**适用场景**：用户提供了产品实拍图、模特图或任何参考图片。

**核心规则**：
- **必须**在每次 `generate_image` 调用中通过 `ImagePaths` 传入用户的原始参考图
- 提示词必须使用**编辑指令**（"Edit this image..."），而非从零描述服装
- 提示词中必须包含**保留指令**（"Keep the exact garment unchanged..."）
- 服装的颜色、材质、剪裁、细节（拉链/纽扣/口袋等）必须与原图完全一致

### 模式 B：纯文本生成（备选）

**适用场景**：用户没有提供参考图片，仅给出文字描述。

**核心规则**：
- 使用第 4 节的纯文本提示词模板
- 需要尽可能详细地描述服装的每个设计细节

> ⚠️ **判断规则**：如果用户在对话中附带了图片，**一律视为参考图，走模式 A**。
> 只有在用户明确表示"不需要参考图"或没有提供任何图片时，才使用模式 B。

---

## 2. 图片资源类型总览

### 2.1 基础展示类

| 资源类型 | 推荐用途 | 风格要求 | 说明 |
|---------|---------|---------|------|
| **产品主图** | 商品列表/详情页首图 | 纯白/浅灰背景，突出产品 | 电商标准展示 |
| **模特上身图** | 详情页搭配展示 | 真实场景/简洁背景 | 展示穿着效果 |
| **多角度展示图** | 详情页轮播图 | 统一背景，多角度 | 正面/侧面/背面/45°全方位 |
| **挂拍展示图** | 商品列表/SKU 备选图 | 衣架悬挂，自然垂感 | 展示服装自然廓形 |
| **折叠展示图** | 商品缩略/包装展示 | 整齐折叠，俯拍 | 展示折叠后质感 |
| **平铺展示图** | 面料/细节展示 | 俯拍角度，柔和光线 | 展示材质和工艺 |

### 2.2 细节 & 卖点类

| 资源类型 | 推荐用途 | 风格要求 | 说明 |
|---------|---------|---------|------|
| **细节特写图** | 详情页面料/工艺展示 | 微距/局部特写，高清 | 展示面料纹理、缝线、五金件 |
| **卖点标注图** | 详情页产品亮点 | 清晰标注，信息图风格 | 标注设计亮点和功能 |
| **色卡变体图** | SKU 颜色选择器 | 统一构图，仅换颜色 | 展示同款不同色 |
| **尺码对比图** | 尺码选择参考 | 不同体型模特对比 | 辅助用户选码 |

### 2.3 场景 & 营销类

| 资源类型 | 推荐用途 | 风格要求 | 说明 |
|---------|---------|---------|------|
| **场景氛围图** | Banner / 广告投放 | 生活化场景，品牌质感 | 传达品牌调性 |
| **搭配组合图** | 套装推荐/交叉销售 | 多件单品组合陈列 | 促进关联购买 |
| **社交媒体图** | Instagram / 小红书 | 正方形/竖版，吸引眼球 | 适配社交平台 |
| **Banner 横幅** | 首页/活动页 | 宽幅，留出文字区域 | 支持叠加文案 |
| **品牌 Lookbook** | 品牌形象/季节企划 | 高级质感，统一色调 | 传递品牌故事 |
| **促销活动图** | 大促/限时折扣/新品 | 视觉冲击，紧迫感 | 活动营销专用 |
| **直播封面图** | 直播间/短视频封面 | 抓眼球，竖版 | 直播带货专用 |
| **买家秀风格图** | UGC 内容/评价区 | 生活化随拍风格 | 增强真实可信度 |

---

## 3. 生成规范与约束

### 3.1 通用质量标准

- **分辨率**：生成图片默认为高分辨率，适配 Retina 显示
- **色彩空间**：sRGB，确保屏幕显示一致性
- **构图**：遵循三分法则，主体占画面 60%-80%
- **光线**：自然柔和光，避免过曝或过暗
- **背景**：干净无杂物，根据类型选择纯色/场景

### 3.2 一致性质量标准 ⭐ 最重要

> 🔴 **以下规则在使用参考图（模式 A）时必须严格遵守：**

- **服装外观一致**：颜色、花纹、材质纹理必须与原图一致
- **设计细节一致**：拉链、纽扣、口袋、领型、袖型、缝线等硬件和结构细节必须与原图一致
- **剪裁版型一致**：宽松/修身/廓形等版型必须与原图一致
- **不凭空添加**：不得添加原图中不存在的设计元素（如原图没有口袋就不能生成带口袋的）
- **不遗漏特征**：原图中的显著特征（如特殊领型、装饰性纽扣排列）必须被保留

### 3.3 禁止事项 ⚠️

> ⚠️ **以下内容在生成时必须避免：**
>
> - **第三方品牌 Logo**：Nike、Adidas、Gucci、LV 等任何可识别品牌标识
> - **人脸辨识度过高**：避免生成可辨识的真人面孔（可使用背影/侧面/局部）
> - **版权图案**：迪士尼、漫威等受版权保护的图案
> - **不当展示**：任何违背审美或尊严的展示方式
> - **文字内容**：除非特别需要，避免在图中生成文字（AI 文字渲染质量低）

### 3.4 文件命名规范

```
[类型]-[品类]-[颜色/特征]-[序号].png

类型前缀：
product   - 产品主图        model     - 模特上身图
angle     - 多角度展示图    hanger    - 挂拍展示图
folded    - 折叠展示图      flatlay   - 平铺展示图
detail    - 细节特写图      feature   - 卖点标注图
colorvar  - 色卡变体图      sizecomp  - 尺码对比图
scene     - 场景氛围图      combo     - 搭配组合图
social    - 社交媒体图      banner    - Banner 横幅
lookbook  - 品牌 Lookbook   promo     - 促销活动图
live      - 直播封面图      ugc       - 买家秀风格图

示例：
product-dress-red-floral-01.png
model-tshirt-white-casual-01.png
angle-coat-grey-front-01.png
angle-coat-grey-back-02.png
hanger-blazer-navy-studio-01.png
detail-jeans-denim-stitch-01.png
colorvar-tshirt-black-01.png
promo-summer-sale-01.png
live-dress-floral-cover-01.png
ugc-sweater-beige-casual-01.png
```

### 3.5 输出目录结构 ⭐ 必须遵守

所有生成的图片 **必须** 保存到项目工作区的 `output/` 目录下，按品类和类型分类存放：

```
output/
├── reference/        # 用户原始参考图
│
│── # ── 基础展示类 ──
├── product/          # 产品主图（白底/灰底）
├── model/            # 模特上身图
├── angle/            # 多角度展示图（正/侧/背/45°）
├── hanger/           # 挂拍展示图
├── folded/           # 折叠展示图
├── flatlay/          # 平铺展示图
│
│── # ── 细节 & 卖点类 ──
├── detail/           # 细节特写图（面料/五金/缝线）
├── feature/          # 卖点标注图
├── colorvar/         # 色卡变体图
├── sizecomp/         # 尺码对比图
│
│── # ── 场景 & 营销类 ──
├── scene/            # 场景氛围图
├── combination/      # 搭配组合图
├── social/           # 社交媒体图
├── banner/           # Banner 横幅
├── lookbook/         # 品牌 Lookbook
├── promo/            # 促销活动图
├── live/             # 直播封面图
└── ugc/              # 买家秀风格图
```

> 🔴 **关键规则**：`generate_image` 工具生成的图片会保存到 IDE 内部的 artifact 目录，
> **你必须在生成后立即使用 `cp` 命令将图片复制到项目工作区的 `output/` 目录下**。
> 不执行此步骤视为任务未完成！

---

## 4. 提示词模板体系 —— 模式 A（基于参考图）⭐ 核心

> 🔴 **以下模板仅用于用户提供了参考图片的情况。**
> **每个 `generate_image` 调用都必须设置 `ImagePaths` 参数为用户提供的原始图片路径。**

### 4.1 一致性保留通用前缀

**所有基于参考图的提示词的开头，都必须包含以下"一致性锚定"前缀：**

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.
```

> 💡 **技巧**：这段前缀是强制性的。它的作用是在提示词最前面锚定"以原图为准"的约束，
> 防止后续的场景/风格描述覆盖服装细节。

---

### 4.2 产品主图（白底/灰底）⭐

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Transform this into a professional e-commerce product shot:
- Remove the original background and replace with a pure white studio background
- Re-light the garment with clean, even studio lighting (soft key light + fill light)
- Show the garment laid flat or on an invisible mannequin, centered in frame
- Ensure sharp focus on fabric texture and construction details
- Commercial catalog quality, perfectly styled, no wrinkles
NO brand logos, NO text, NO watermarks.
```

---

### 4.3 模特上身图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Place this exact garment on a [模特描述: e.g., young man / young woman] in a fashion editorial setting:
- Pose: [拍摄角度: front view / three-quarter / side profile / back view]
- Background: [背景: minimal white studio / simple neutral backdrop]
- Lighting: soft natural lighting, fashion magazine quality
- Mood: [情绪: confident / relaxed / elegant]
- The garment fit and drape should look natural and realistic on the model's body
- Pair with [下装搭配: e.g., black trousers, dark jeans]
NO identifiable face features, use [back view / partial profile / cropped above chin].
NO brand logos, NO text.
```

**角度与用途对照：**

| 拍摄角度 | 英文描述 | 适用场景 |
|---------|---------|---------|
| 正面全身 | `front full-body view` | 整体效果展示 |
| 四分之三侧 | `three-quarter angle` | 立体剪裁展示 |
| 侧面 | `side profile view` | 线条/廓形展示 |
| 背面 | `back view` | 背部设计细节 |
| 半身特写 | `waist-up close shot` | 上装细节 |
| 腿部特写 | `legs detail shot` | 裤装/鞋履展示 |

---

### 4.4 场景氛围图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create an atmospheric lifestyle fashion photograph:
- Scene: [场景描述: café terrace / city street at golden hour / minimalist loft interior]
- The model is wearing this exact garment, styled naturally in the environment
- Cinematic color grading, [色调: warm tones / cool tones], shallow depth of field
- Editorial fashion mood, aspirational lifestyle imagery
- Season vibe: [季节氛围: spring freshness / summer vibrancy / autumn warmth / winter elegance]
- Pair with [下装/配饰搭配]
NO brand logos, NO identifiable faces, NO third-party trademarks.
```

**季节场景推荐：**

| 季节 | 推荐场景 | 色调方向 |
|------|---------|---------|
| 春季 | 花园、露台、咖啡馆 | 浅粉/淡绿/奶油色 |
| 夏季 | 海滩、度假村、阳台 | 明亮蓝/白/珊瑚色 |
| 秋季 | 城市街道、公园、落叶 | 暖橘/酒红/深棕 |
| 冬季 | 室内壁炉、雪景、夜景 | 深蓝/银灰/象牙白 |

---

### 4.5 平铺展示图（Flat Lay）

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create a professional flat lay photograph of this exact garment:
- Lay the garment flat, neatly arranged, top-down bird's eye view
- Surface: [背景材质: marble / light wood / linen fabric]
- Style with complementary accessories nearby: [配件搭配: e.g., watch, wallet, sneakers]
- Soft diffused lighting, no harsh shadows
- Clean minimalist composition, fashion editorial flat lay style
- Ensure fabric texture and material quality are clearly visible
NO brand logos, NO text, NO watermarks.
```

---

### 4.6 搭配组合图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create a curated outfit composition showing this garment as the hero piece:
- Add complementary items around it: [搭配单品: e.g., black trousers, white sneakers, crossbody bag]
- Layout: [布局: neatly arranged / styled vignette / layered overlap]
- Harmonious color palette: [配色方案]
- Shot on [背景: off-white linen / light wood] with styling props
- Suggests a complete look for [场合: office / date night / weekend casual]
- Bird's eye view, professional styling, commercial quality
NO brand logos, NO text.
```

---

### 4.7 社交媒体图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create an Instagram-ready fashion content photo featuring this exact garment:
- Composition: [竖版 9:16 / 正方形 1:1] aspect ratio
- The garment worn by a model, [风格: clean minimal / moody editorial / bright and airy]
- Eye-catching composition with the garment as the visual focal point
- Social media optimized, scroll-stopping visual impact
- Filter style: [滤镜风格: warm film grain / cool desaturated / vibrant saturated]
NO brand logos, NO text overlay, NO watermarks.
```

---

### 4.8 Banner 横幅

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create a wide format fashion banner image featuring this exact garment:
- Aspect ratio: 16:9 wide format
- [左侧/右侧] negative space reserved for text overlay
- The garment shown on a model or displayed prominently on [one side]
- Background: [背景处理: gradient blur / solid color / subtle pattern]
- Premium brand aesthetic, cohesive color scheme: [配色]
- Luxury fashion brand quality
NO text rendered in image, NO brand logos.
```

---

### 4.9 品牌 Lookbook

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create a high-end fashion lookbook photograph featuring this exact garment:
- Collection: [季节] [年份] editorial spread
- The model wearing this garment, styled in [造型方向]
- Setting: [场景: minimalist studio / architectural space / natural landscape]
- Cinematic lighting, fashion forward aesthetic
- Color grading: [色调方向: cool grey tones / warm neutral tones]
- Magazine-quality editorial fashion photography
NO brand logos, NO identifiable faces, NO text.
```

---

### 4.10 多角度展示图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Create a [角度: front view / side view / back view / 45-degree angle] shot of this exact garment:
- Show the garment on the same model/mannequin, [角度描述]
- Pure white studio background, consistent with product main image
- Same lighting setup across all angles for a cohesive set
- Sharp focus, commercial catalog quality
- Capture how the garment looks from this specific angle, showing [该角度特有的细节]
NO brand logos, NO text, NO watermarks.
```

> 💡 **使用技巧**：为同一件服装生成 4 个角度（正/侧/背/45°），用于详情页轮播。
> 保持 ImagePaths 不变，仅修改角度描述部分。

---

### 4.11 挂拍展示图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Show this exact garment hanging on a [衣架类型: premium wooden hanger / slim velvet hanger / metal clip hanger]:
- Front-facing view, garment hanging naturally with realistic drape and gravity
- Pure white or light grey studio background
- Soft even lighting, slight shadow beneath for depth
- The garment should look like it does in a high-end boutique display
- Show natural fabric drape, silhouette shape, and sleeve hang
- Commercial quality, clean and professional
NO brand logos, NO text, NO watermarks.
```

---

### 4.12 折叠展示图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

Show this exact garment neatly folded in a retail store display style:
- Bird's eye / slightly elevated angle view
- The garment is cleanly folded, showing the key design feature (e.g., neckline, collar) on top
- Surface: [背景: pure white / light marble / premium gift box]
- Soft studio lighting, crisp shadows
- Convey a sense of premium packaging and retail quality
- Fabric texture clearly visible on the folded surface
NO brand logos, NO text, NO watermarks.
```

---

### 4.13 细节特写图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a macro close-up detail shot focusing on [特写部位]:
- [特写部位选择: fabric texture / zipper hardware / snap buttons / stitching lines / collar construction / cuff detail / hem finishing / pocket detail / label area]
- Extreme close-up, showing the fine detail at near-macro level
- Shallow depth of field, the detail area in razor-sharp focus
- Soft diffused lighting to reveal texture and material quality
- Show the craftsmanship and quality of construction
- Background naturally blurred (bokeh from the garment itself)
NO brand logos, NO text, NO watermarks.
```

**常见特写部位：**

| 特写目标 | 英文描述 | 用途 |
|---------|---------|------|
| 面料纹理 | `fabric weave texture and material grain` | 展示面料品质 |
| 拉链/五金 | `metal zipper pull and teeth detail` | 展示五金件质感 |
| 纽扣/按扣 | `button/snap closure hardware detail` | 展示闭合件细节 |
| 缝线工艺 | `stitching lines and seam construction` | 展示做工品质 |
| 领口结构 | `neckline/collar construction detail` | 展示领型设计 |
| 袖口细节 | `cuff finishing and hem detail` | 展示收边工艺 |
| 口袋设计 | `pocket design and construction` | 展示口袋细节 |
| 内衬/标签 | `inner lining and care label area` | 展示内部品质 |

---

### 4.14 卖点标注图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a product feature highlight image based on this garment:
- Show the garment clearly with clean white/light background
- The composition should leave space for potential callout annotations
- Highlight up to [数量] key design features by emphasizing them visually:
  [特征1]: [描述]
  [特征2]: [描述]
  [特征3]: [描述]
- The garment should be well-lit with slight emphasis lighting on feature areas
- Clean, informational, commercial presentation style
NO brand logos, NO text rendered in image (text will be added in post-processing), NO watermarks.
```

> 💡 **后处理建议**：生成后使用 imagemagick 或前端覆盖层添加文字标注箭头和说明。

---

### 4.15 色卡变体图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same fabric texture, same design details
(neckline, closure type, buttons/snaps/zippers, stitching, pockets, sleeve style, fit/silhouette).
Do NOT alter, add, or remove any design elements of the clothing.

CHANGE ONLY THE COLOR: Transform the garment color to [目标颜色: e.g., navy blue / burgundy / cream white / olive green].
- Keep every other aspect identical: same pose, same background, same lighting
- The new color should look natural and realistic on the same fabric material
- Maintain fabric texture visibility at the new color
- Same composition and framing as the reference
- This should look like the exact same product in a different colorway
NO brand logos, NO text, NO watermarks.
```

> 💡 **批量使用**：为同一款服装生成多个颜色版本，每次调用只改 `目标颜色` 字段。

---

### 4.16 尺码对比图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a size comparison visualization showing this exact garment on [数量] models of different body types:
- Model 1: [体型1: petite/slim build, approximately 160cm] wearing size [尺码1: S]
- Model 2: [体型2: average build, approximately 170cm] wearing size [尺码2: M]
- Model 3: [体型3: athletic/broader build, approximately 180cm] wearing size [尺码3: L]
- All models standing in a row, same pose, same white studio background
- Same garment, same color, showing how the fit changes across sizes
- Clean, informational style for size reference
NO identifiable face features. NO brand logos, NO text, NO watermarks.
```

---

### 4.17 促销活动图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a promotional campaign image featuring this exact garment:
- Mood: [活动氛围: exciting sale energy / luxury new arrival / limited edition exclusive]
- Background: [背景风格: dynamic gradient / bold geometric shapes / festive confetti / seasonal theme]
- The garment displayed prominently as the hero product, [展示方式: on model / laid flat / floating]
- Leave [位置: top / bottom / right side] negative space for promotional text overlay
- Color scheme: [配色: red & gold for sale / black & gold for luxury / bright seasonal colors]
- High visual impact, attention-grabbing composition
NO text rendered in image (promotional copy will be added in post-processing).
NO brand logos, NO watermarks.
```

---

### 4.18 直播封面图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a vertical (9:16) livestream/short video cover image featuring this exact garment:
- The garment shown on a model in an engaging, dynamic pose
- Bright, well-lit setting with [背景: ring light studio / trendy room setup / lifestyle backdrop]
- Eye-catching, thumb-stopping composition optimized for mobile screens
- Energetic, approachable mood suitable for live commerce
- The garment should be the clear visual focus, taking up 60-70% of the frame
- Vibrant colors, high contrast, social media aesthetic
NO identifiable face features. NO brand logos, NO text overlay, NO watermarks.
```

---

### 4.19 买家秀风格图

**`ImagePaths`**: [用户提供的参考图路径]

```
Use the provided reference image as the primary source of truth.
Preserve the EXACT garment from the reference: same color, same fabric texture, same design details.
Do NOT alter, add, or remove any design elements of the clothing.

Create a realistic user-generated content (UGC) style photo featuring this exact garment:
- Shot style: casual smartphone photography look, slightly imperfect composition
- Setting: [场景: home mirror selfie / outdoor casual walk / café table / fitting room]
- Natural/ambient lighting (not studio-perfect), slight warm color cast
- The garment worn naturally in an everyday context, showing real-life styling
- Authentic feel: slightly candid, not overly posed
- This should look like a real customer's review photo, not a professional shoot
NO identifiable face features. NO brand logos, NO text, NO watermarks.
```

---

## 5. 提示词模板体系 —— 模式 B（纯文本生成，无参考图）

> 💡 **仅在用户没有提供任何参考图片时使用本节模板。**
> 如果用户提供了图片，必须使用第 4 节的基于参考图模板。

### 5.1 产品主图

```
Professional e-commerce product photography of a [服装描述].
Pure white background, studio lighting, high-end fashion photography style.
[服装细节: 面料/颜色/剪裁/纹理].
Clean composition, centered, sharp focus on fabric texture and details.
Commercial catalog quality, no wrinkles, perfectly styled.
NO brand logos, NO text, NO watermarks.
```

### 5.2 模特上身图

```
Fashion editorial photograph of a [模特描述] wearing [服装描述].
[拍摄角度: front view / three-quarter / side profile / back view].
[背景: minimal studio / urban street / natural outdoor].
Soft natural lighting, fashion magazine quality.
Focus on outfit styling and fit, [情绪: confident / relaxed / elegant].
NO identifiable face features, use [back view / partial profile / cropped above chin].
NO brand logos, NO text.
```

### 5.3 场景氛围图

```
Atmospheric lifestyle fashion photography.
[场景描述: café terrace / city street at golden hour / minimalist loft interior].
[人物描述] styled in [服装描述].
Cinematic color grading, warm tones, shallow depth of field.
Editorial fashion mood, aspirational lifestyle imagery.
[季节氛围: spring freshness / summer vibrancy / autumn warmth / winter elegance].
NO brand logos, NO identifiable faces, NO third-party trademarks.
```

### 5.4 平铺展示图（Flat Lay）

```
Professional flat lay photography of [服装/配饰描述].
Top-down bird's eye view on [背景材质: marble / light wood / linen fabric].
Styled with complementary accessories: [配件搭配].
Soft diffused lighting, no harsh shadows.
Clean minimalist composition, fashion editorial flat lay style.
Show fabric texture and material quality in detail.
NO brand logos, NO text, NO watermarks.
```

### 5.5 搭配组合图

```
Curated fashion outfit composition showing [多件单品描述].
[布局: neatly arranged / styled vignette / layered overlap].
Harmonious color palette: [配色方案].
Shot on [背景] with styling props: [道具].
Suggests a complete look for [场合: office / date night / weekend casual].
Professional styling, commercial quality.
NO brand logos, NO text.
```

### 5.6 社交媒体图

```
Instagram-ready fashion content photo.
[竖版 9:16 / 正方形 1:1] aspect ratio composition.
[主题描述], trendy aesthetic, [风格: clean minimal / moody editorial / bright and airy].
Eye-catching composition with [视觉焦点].
Social media optimized, scroll-stopping visual impact.
[滤镜风格: warm film grain / cool desaturated / vibrant saturated].
NO brand logos, NO text overlay, NO watermarks.
```

### 5.7 Banner 横幅

```
Wide format fashion banner image, [宽高比] aspect ratio.
[主题/活动描述], premium brand aesthetic.
[左侧/右侧] negative space reserved for text overlay.
[视觉主体描述] with [背景处理: gradient blur / solid color / subtle pattern].
Luxury fashion brand quality, cohesive color scheme: [配色].
NO text rendered in image, NO brand logos.
```

### 5.8 品牌 Lookbook

```
High-end fashion lookbook photography.
[季节] [年份] collection editorial spread.
[模特/服装描述], styled in [造型方向].
[场景: minimalist studio / architectural space / natural landscape].
Cinematic lighting, fashion forward aesthetic.
Consistent color grading using [色调方向].
Magazine-quality editorial fashion photography.
NO brand logos, NO identifiable faces, NO text.
```

### 5.9 多角度展示图

```
Professional e-commerce [角度: front / side / back / 45-degree] view of a [服装描述].
Pure white background, studio lighting, consistent with main product shot.
[服装细节].
Sharp focus, commercial catalog quality, show how the garment looks from [角度].
NO brand logos, NO text, NO watermarks.
```

### 5.10 挂拍展示图

```
Professional hanger shot of a [服装描述] on a premium [衣架类型: wooden / velvet] hanger.
Front-facing, natural fabric drape with realistic gravity.
Pure white or light grey studio background, soft shadow beneath.
Clean boutique display style, commercial quality.
NO brand logos, NO text, NO watermarks.
```

### 5.11 折叠展示图

```
Neatly folded [服装描述] in retail store display style.
Bird's eye view, showing [关键设计特征: collar / neckline] on top.
Surface: [背景: pure white / marble / gift box].
Soft studio lighting, premium packaging aesthetic.
NO brand logos, NO text, NO watermarks.
```

### 5.12 细节特写图

```
Macro close-up detail shot of [特写部位] on a [服装描述].
[特写部位: fabric texture / zipper / buttons / stitching / collar / cuff / pocket].
Extreme close-up, shallow depth of field, razor-sharp focus on the detail.
Soft diffused lighting revealing texture and craftsmanship.
NO brand logos, NO text, NO watermarks.
```

### 5.13 卖点标注图

```
Product feature highlight image of a [服装描述].
Clean white background, the garment clearly displayed.
Leave space for callout annotations around key features.
Well-lit with emphasis on [特征区域].
Informational commercial style.
NO brand logos, NO text in image, NO watermarks.
```

### 5.14 色卡变体图

```
Professional e-commerce product shot of a [服装描述].
Color: [目标颜色]. Same design, same style, different colorway.
Pure white background, studio lighting, identical composition to main product shot.
Natural color rendering on [面料材质].
NO brand logos, NO text, NO watermarks.
```

### 5.15 尺码对比图

```
Size comparison photo showing a [服装描述] on [数量] models of different body types.
Model 1: [体型1] wearing size [尺码1].
Model 2: [体型2] wearing size [尺码2].
Model 3: [体型3] wearing size [尺码3].
All models in a row, same pose, white studio background.
Clean, informational style for size reference.
NO identifiable faces, NO brand logos, NO text, NO watermarks.
```

### 5.16 促销活动图

```
Promotional campaign image featuring a [服装描述].
Mood: [活动氛围: sale energy / new arrival / limited edition].
Background: [背景风格: dynamic gradient / geometric / festive / seasonal].
The garment displayed prominently, [展示方式: on model / flat / floating].
[位置] negative space for promotional text.
High visual impact, attention-grabbing.
NO text in image, NO brand logos, NO watermarks.
```

### 5.17 直播封面图

```
Vertical 9:16 livestream cover image featuring a [服装描述].
Model in engaging dynamic pose wearing the garment.
Bright, well-lit [背景: ring light studio / trendy room].
Thumb-stopping composition for mobile, energetic mood.
The garment as clear visual focus, 60-70% of frame.
NO identifiable faces, NO brand logos, NO text, NO watermarks.
```

### 5.18 买家秀风格图

```
User-generated content (UGC) style casual photo of a [服装描述].
Smartphone photography look, [场景: mirror selfie / outdoor walk / café / fitting room].
Natural ambient lighting, warm casual color cast.
Authentic everyday styling, slightly candid, not studio-perfect.
Looks like a real customer review photo.
NO identifiable faces, NO brand logos, NO text, NO watermarks.
```

---

## 6. 标准生成流程

// turbo-all

### 步骤 1：初始化输出目录

每次生成任务开始前，确保输出目录存在：

```bash
mkdir -p output/{reference,product,model,angle,hanger,folded,flatlay,detail,feature,colorvar,sizecomp,scene,combination,social,banner,lookbook,promo,live,ugc}
```

### 步骤 2：⭐ 判断生成模式 & 保存参考图

**这是最关键的一步！必须首先判断用户是否提供了参考图片。**

```
判断逻辑：
1. 如果用户在消息中附带了图片 → 使用模式 A（基于参考图）
2. 如果用户只有文字描述、没有图片 → 使用模式 B（纯文本）

模式 A 的前置操作：
- 将用户提供的参考图保存到工作区（如果图片来自对话附件，先复制到 output/reference/ 目录）
- 记录参考图的绝对路径，后续每次 generate_image 调用都要传入
```

```bash
# 如果需要保存参考图到工作区
mkdir -p output/reference
# cp "用户图片路径" output/reference/original-[品类]-01.png
```

### 步骤 3：确认产品信息

```
- 品类（连衣裙/T恤/外套/...）
- 颜色 & 材质
- 设计特点 & 亮点（⚠️ 如果有参考图，从图中仔细观察提取）
- 目标受众
- 需要生成的图片类型（参考第 2 节）
```

> 🔴 **模式 A 特别注意**：仔细观察参考图中的每一个设计细节，包括但不限于：
> - 领型（圆领/V领/立领/翻领/...）
> - 闭合方式（拉链/纽扣/按扣/系带/...）
> - 面料纹理（纯色/条纹/格纹/花卉/...）
> - 版型（修身/宽松/廓形/...）
> - 特殊设计元素（装饰性按扣排列、拼接、褶皱、...）
> 这些细节将在提示词中被明确提及以增强一致性。

### 步骤 4：组装提示词

```
模式 A：
- 从第 4 节选择对应模板
- 每个提示词必须以"一致性锚定前缀"（4.1 节）开头
- 在此基础上根据图片类型补充场景/背景/角度等描述
- 设置 ImagePaths 为参考图路径

模式 B：
- 从第 5 节选择对应模板
- 填入具体产品信息
- 添加禁止事项约束
```

### 步骤 5：生成图片

使用 `generate_image` 工具：
- `ImageName`: 遵循命名规范（第 3.4 节）
- `Prompt`: 组装好的提示词
- `ImagePaths`: 🔴 **模式 A 必须设置为参考图路径**，模式 B 不设置

> 🔴 **模式 A 检查点**：在调用 `generate_image` 前，确认以下事项：
> - [ ] `ImagePaths` 已设置为用户参考图的绝对路径
> - [ ] `Prompt` 以一致性锚定前缀开头
> - [ ] `Prompt` 中没有与原图矛盾的服装描述

### 步骤 6：⭐ 保存图片到项目目录（必须执行）

> 🔴 **这是最关键的一步！生成后必须立即将图片复制到项目 output 目录。**

`generate_image` 工具的输出会包含图片的保存路径（形如 `/home/ubuntu/.gemini/antigravity/brain/xxx/image_name_xxx.png`），
必须使用 `cp` 命令将其复制到项目工作区：

```bash
# 将生成的图片复制到对应的输出目录
# GENERATED_PATH = generate_image 返回的文件路径
# TARGET_NAME = 按命名规范确定的文件名
# TYPE_DIR = 对应的类型子目录 (product/model/scene/...)

cp "$GENERATED_PATH" "output/$TYPE_DIR/$TARGET_NAME"

# 示例：
cp "/home/ubuntu/.gemini/antigravity/brain/xxx/product_dress_red_123.png" \
   "output/product/product-dress-red-floral-01.png"
```

### 步骤 7：质量检查

```
通用检查：
- 检查生成结果是否符合预期
- 确认无违禁内容
- 确认文件已成功保存到 output/ 目录

模式 A 额外检查（⭐ 一致性验证）：
- 服装颜色是否与原图一致？
- 领型/闭合方式是否与原图一致？
- 装饰细节（纽扣/拉链/按扣等）是否与原图一致？
- 版型（宽松/修身）是否与原图一致？
- 是否凭空添加了原图不存在的元素？
- 如果不一致，必须调整提示词重新生成！
```

### 步骤 8：后处理（如需要）

```
- 使用 imagemagick 调整尺寸
- 批量格式转换
- 生成不同规格的衍生图
```

---

## 7. 图片后处理脚本

### 7.1 尺寸调整

```bash
# 生成电商标准尺寸
GENERATED_IMAGE="[生成的图片路径]"
OUTPUT_DIR="output/product-images"
mkdir -p $OUTPUT_DIR

# 主图 - 正方形 800x800
convert $GENERATED_IMAGE -resize 800x800^ -gravity center -extent 800x800 $OUTPUT_DIR/main-800.jpg

# 详情页大图 - 750x宽度
convert $GENERATED_IMAGE -resize 750x $OUTPUT_DIR/detail-750w.jpg

# 缩略图 - 200x200
convert $GENERATED_IMAGE -resize 200x200^ -gravity center -extent 200x200 $OUTPUT_DIR/thumb-200.jpg

# 社交媒体 - 1080x1080 (Instagram)
convert $GENERATED_IMAGE -resize 1080x1080^ -gravity center -extent 1080x1080 $OUTPUT_DIR/social-1080.jpg

# Banner - 1920x600
convert $GENERATED_IMAGE -resize 1920x600^ -gravity center -extent 1920x600 $OUTPUT_DIR/banner-1920x600.jpg
```

### 7.2 批量处理

```bash
# 批量转换目录下所有图片为 WebP 格式
for img in output/raw/*.png; do
  basename=$(basename "$img" .png)
  convert "$img" -quality 85 "output/webp/${basename}.webp"
done

# 批量生成缩略图
for img in output/raw/*.png; do
  basename=$(basename "$img" .png)
  convert "$img" -resize 200x200^ -gravity center -extent 200x200 "output/thumbs/${basename}-thumb.jpg"
done
```

---

## 8. 品类速查提示词（仅模式 B）

> 💡 **使用方式**：直接复制以下提示词，替换方括号中的内容即可快速生成。
> ⚠️ **注意**：这些模板仅用于没有参考图的纯文本生成。如有参考图，请使用第 4 节模板。

### 女装

```
Professional fashion photography, [品类名] for women.
Color: [颜色], Material: [面料], Style: [风格].
[背景描述], studio lighting, sharp details.
E-commerce product shot, commercial quality.
NO logos, NO text, NO watermarks.
```

| 品类 | 关键词扩展 |
|------|----------|
| 连衣裙 | `flowing midi dress, A-line silhouette, elegant drape` |
| 半裙 | `pleated midi skirt, high-waist, feminine movement` |
| 衬衫 | `silk blouse, relaxed collar, refined details` |
| 针织开衫 | `oversized cardigan, chunky knit, cozy layering piece` |
| 大衣 | `wool overcoat, double-breasted, tailored fit` |
| 风衣 | `belted trench coat, classic cut, water-repellent` |

### 男装

```
Professional menswear product photography, [品类名].
Color: [颜色], Material: [面料], Fit: [版型].
[背景描述], clean modern studio lighting.
Sharp focus on construction and material quality.
NO logos, NO text, NO watermarks.
```

| 品类 | 关键词扩展 |
|------|----------|
| 西装 | `tailored suit jacket, notch lapel, slim fit, premium wool` |
| 衬衫 | `crisp dress shirt, spread collar, cotton poplin` |
| 休闲裤 | `chinos, tapered leg, cotton twill, smart casual` |
| 夹克 | `bomber jacket, ribbed cuffs, nylon shell` |
| Polo衫 | `piqué polo shirt, classic fit, ribbed collar` |

### 配饰

```
Luxury accessory product photography, [配饰描述].
[材质/工艺细节], premium quality.
[背景: dark velvet / marble surface / gradient studio].
Dramatic lighting highlighting [材质光泽/纹理].
Macro detail visible, editorial product shot.
NO logos, NO text, NO watermarks.
```

| 品类 | 关键词扩展 |
|------|----------|
| 手袋 | `structured leather handbag, gold hardware, smooth calfskin` |
| 围巾 | `cashmere scarf, herringbone pattern, fringed edges` |
| 腰带 | `leather belt, polished buckle, stitched edges` |
| 帽子 | `fedora hat, wool felt, grosgrain ribbon band` |
| 太阳镜 | `oversized sunglasses, acetate frame, gradient lens` |

---

## 9. 进阶技巧

### 9.1 增强参考图一致性的提示词技巧

当标准一致性前缀不够强时，可以追加以下强化指令：

```
# 强化一致性 - 逐项列出从原图观察到的关键特征
CRITICAL GARMENT DETAILS TO PRESERVE (observed from reference):
1. Neckline: [从原图观察, e.g., "collarless round neckline with V-shaped half-zip opening"]
2. Closure: [从原图观察, e.g., "center front metal zipper with 4 decorative snap buttons, 2 on each side"]
3. Color: [从原图观察, e.g., "heather grey melange cotton blend"]
4. Fit: [从原图观察, e.g., "oversized relaxed fit, dropped shoulders"]
5. Sleeves: [从原图观察, e.g., "short sleeves, slightly boxy cut"]
6. Details: [从原图观察, e.g., "visible stitching lines along raglan seams"]
These details MUST be exactly reproduced. Any deviation is unacceptable.
```

> 💡 **关键技巧**：花 30 秒仔细观察原图，将看到的每一个细节用英文列出来写进提示词，
> 比泛泛而谈 "keep the garment the same" 有效 10 倍。

### 9.2 多阶段生成策略

对于复杂场景，可以先生成产品主图（白底），再基于产品主图生成其他类型：

```
阶段 1: 参考图 → 产品主图（白底，最高一致性）
阶段 2: 产品主图 → 模特图 / 场景图 / 平铺图...（以产品主图为新参考）
```

这样可以先在白底环境中校准服装细节，再用校准后的图生成更复杂的场景。

### 9.3 风格一致性保持

在同一批次生成中，使用以下方式保持风格统一：

```
# 在每个提示词末尾附加统一的风格锚定语
Style anchor: [Consistent soft warm lighting, cream color palette, 
minimalist Scandinavian aesthetic, 35mm film texture].
```

### 9.4 A/B 测试变体

为同一产品生成多个风格变体进行测试：

```
变体 A (明亮清新)：bright airy lighting, white background, high key
变体 B (暗调质感)：moody dramatic lighting, dark background, low key  
变体 C (生活化)：lifestyle context, natural environment, candid feel
```

---

## 10. 生成前检查清单

### 通用检查

- [ ] 产品信息确认完整（品类/颜色/面料/特点）
- [ ] `output/` 目录结构已初始化
- [ ] 选择了正确的图片类型模板
- [ ] 提示词中包含品质约束关键词
- [ ] 提示词中包含禁止事项（NO logos, NO text...）
- [ ] 文件命名遵循规范
- [ ] 确认没有第三方品牌元素
- [ ] 确认不含可辨识人脸

### ⭐ 模式 A 额外检查（基于参考图）

- [ ] 已确认用户提供了参考图片
- [ ] 参考图路径已记录且可访问
- [ ] **每个 `generate_image` 调用都设置了 `ImagePaths`**
- [ ] **每个提示词都以一致性锚定前缀（4.1 节）开头**
- [ ] 已从原图中识别并在提示词中列出关键设计细节（9.1 节）
- [ ] 提示词中没有与原图矛盾的服装描述

## 11. 生成后检查清单

### 通用检查

- [ ] 图片主体清晰，无明显失真
- [ ] 颜色与预期一致
- [ ] 无违禁内容（品牌/版权/不当）
- [ ] 构图合理，适配目标展示位
- [ ] 多张图片风格统一
- [ ] ⭐ **图片已从 IDE artifact 目录复制到 `output/` 目录**
- [ ] 已按命名规范保存到正确子目录
- [ ] 如需后处理，已完成尺寸/格式调整
- [ ] 执行 `ls -la output/[类型目录]/` 确认文件存在

### ⭐ 模式 A 额外检查（一致性验证）

- [ ] 服装整体颜色与原图一致
- [ ] 领型/闭合方式与原图一致
- [ ] 装饰细节（纽扣/拉链/按扣数量和位置）与原图一致
- [ ] 面料纹理/花纹与原图一致
- [ ] 版型（宽松度/长度/肩线）与原图一致
- [ ] 未凭空添加原图不存在的设计元素
- [ ] 如有不一致，已调整提示词并重新生成
