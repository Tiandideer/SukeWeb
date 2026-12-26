# CLAUDE.md — SUKE Acrylic 展示网站

这个文件是给 Claude Code 的长期背景。每次打开本项目，请先完整阅读本文件，再开始任何任务。

## 项目概况

- SUKE Acrylic 的静态 B2B 展示网站。SUKE 是中国的家族 PMMA（亚克力板）制造企业。
- 目标受众：海外 OEM 买家，主要来自照明和显示行业（澳大利亚、欧洲、美国）。
- 这是品牌展示网站，不是电商平台。
- 技术栈：纯 HTML / CSS / JS，无框架，无构建工具。
- 部署：GitHub + Vercel。Di 手动完成 GitHub 发布。
- 仓库路径：`E:\A亚可力力\SukeWeb`
- 用户背景：Di 没有编程背景，由她自己维护网站。指令请尽量简洁、明确。

## 设计规范

- 主色（深海军蓝）：`#172B63`
- 强调色（强调蓝）：`#2563EB`，用于浅色背景上的按钮、边框、hover、图标（变量 `--color-accent`）
- 冰蓝：`#A9D4EE`，用于深色背景上的强调文字（导航 hover/当前页、首屏副标题、页脚小标题）（变量 `--color-accent-light`）
- 不再使用金色 `#D4A017`
- 浅灰背景：`#F5F6F8`
- 字体：Inter
- 导航栏始终为纯色，不做滚动变化。
- 下拉菜单文字：`#666666`，hover 时变强调蓝 `#2563EB`。
- 顶部导航使用全大写（ALL CAPS）；下拉菜单和卡片标题使用 Title Case。
- 卡片结构：产品名和描述使用固定高度的预留区域，保证按钮在水平方向对齐。
- 英文拼写统一使用澳式英语（colour、customisation、optimise 等）。

## 页面结构

- 已完成的核心页面：`index.html`、`products.html`、`about.html`
- 11 个产品详情页，共 5 个分类。文件名对应产品 slug，例如 `clear-pmma-sheet.html`、`light-guide-sheet.html`。
- **页面文件名不要改**，改名会导致链接失效。产品显示名称可以改，文件名不能改。
- 导航栏下拉链接：每个 HTML 文件都有自己的导航栏副本。新增页面时，必须同步更新所有 HTML 文件的导航链接。
- Key Features 区块：固定两列，每列最多三行。
- Customisation 和 Applications 卡片：使用 `flex` + `justify-content:center` 实现自动居中。
- Related Products 卡片：整张卡片都必须包在 `<a>` 标签里，保证整卡可点击。

## 当前阶段：图片替换

- 网站的页面结构已经完成，当前阶段是把灰色占位图替换为真实照片。
- 优先级：About 区图片 → 首页和产品列表页的卡片图 → 应用场景图。
- **进度不写在这里。** 每次开始任务前，请先用 `git log` 和直接检查文件（HTML 里是否还有文字占位框、`images/products/[slug]/` 里已有哪些图片）确认现在做到哪一步，不要凭印象判断。

### 图片源和目标

- 源文件夹（在项目外，不要修改）：`E:\A亚可力力\产品工厂图片&视频\产品照片\`
- 源文件夹名称与项目 slug 不一致。请直接查看源文件夹里的实际文件夹名和图片，按产品名称自己对应到网站的产品 slug（11 个产品详情页的文件名就是 slug）。有任何对应不确定的，停下来问 Di，不要猜。
- 素材根目录 `E:\A亚可力力\产品工厂图片&视频\` 下有两组产品图，不要混淆：
  - `产品照片\`：每个产品一个子文件夹，里面是该产品的 **About 区**图片（按末尾数字编号，如 `Clear PMMA1.png`）。已全部放进项目，作为参考即可。
  - `Applications\`：每个产品一个子文件夹，里面是该产品的**应用场景图**，**按场景名命名**（如 `Display Protection.png`）。这是尚未放进项目的部分。
  - 其他文件夹（`工厂照片（已修图）`、`相机照片`、`图片缓存`、`网络素材`）是通用素材库，除非 Di 明确指定，否则不要使用。
- 源文件夹名称和项目 slug 的对应关系很直观（产品英文名对应 slug，例如 `Clear PMMA Sheet` → `clear-pmma-sheet`）。几个需要注意的：`pc` → `polycarbonate-pc-sheet`，`ps` → `polystyrene-ps-sheet`，`PMMA Light Guide Sheet (LGP)` → `light-guide-sheet`，`Blue-Light Absorbing ... (Amber Tint)` → `blue-light-absorbing-pmma-sheet`，`Blue-Light Reflective ... (Blue Tint)` → `blue-light-reflective-pmma-sheet`。`Applications` 里的 PC 文件夹叫 `Polycarbonate (PC)  Sheet`（两个空格），PS 文件夹叫 `Polystyrene (PS) Sheet`。
- 目标结构：`images/products/[slug]/about-1.png`、`about-2.png` 等。
- 图片格式统一为 PNG。
- **原始照片不要移动或删除。** 只复制需要的文件到项目里，并按命名规则重命名。
- HTML 中的占位引用过去使用 `.jpg`，但实际文件是 `.png`。写入新引用时统一使用 `.png`。

### 应用场景图（Applications）的特别说明

截至 2026-10-13，源文件夹里共 43 张，按产品如下（文件名即场景名）：

| 产品 | 张数 | 场景 |
|---|---|---|
| Amber Tint（防蓝光吸收） | 3 | Display Protection、Industrial Protection、Optical Eyewear |
| Blue Tint（防蓝光反射） | 3 | Display Protection、Industrial Protection、Optical Eyewear |
| Clear PMMA | 5 | Commercial Signage、Display Cabinets、Industrial Protection、Museum Displays、Skylight Systems |
| Coloured PMMA | 4 | Architectural Facades、Art Installations、Illuminated Signage、Noise Barrier |
| Frosted PMMA | 5 | Channel Letters、Commercial Signage、Decorative Lighting、Interior Applications、Interior Screens |
| Opal PMMA Diffuser | 5 | Illuminated Signage、Backlit Displays、Custom Applications、Display Lighting、LED Panel Lighting |
| PMMA Diffuser | 4 | Architectural Lighting、Channel Letters、Creative Lighting、LED Panel Lighting |
| LGP（光导板） | 5 | Architectural Lighting、Backlit Displays、Creative Lighting、Custom Applications、LED Panel Lighting |
| PC | 3 | Daylighting Systems、Bus Shelters、Industrial Protection |
| PS | 4 | Backlighting、Panel Lighting、Retail Displays、Signage |
| Prismatic PMMA | 2 | Lighting Diffusers、Panel Lighting |

这个表只是帮助你理解，实际以磁盘上的文件为准，开始前请重新列出确认。

处理应用图时请注意：

1. **按场景名对应，不要按顺序对应。** 先打开每个产品详情页，读出 Applications 区块里每张卡片的场景标题，再去源文件夹找同名图片。页面卡片的标题和文件名可能有大小写或措辞差异（例如页面写 “LED Panel Lighting”，文件也叫 “LED Panel Lighting”），有拿不准的就列出来问 Di。
2. 部分文件名有**前导空格或末尾空格**（例如 ` Illuminated Signage.png`、` Architectural Lighting.png`、` Daylighting Systems.png`、` Backlighting.png`、`Noise Barrier .png`）。匹配时要去掉首尾空格，复制到项目里的文件名不要带空格。
3. **LGP 应用图格式混乱**：3 张 `.jpeg`（Architectural Lighting、Backlit Displays、LED Panel Lighting）、1 张 `.jfif`（Creative Lighting）、1 张 `.png`（Custom Applications）。请统一转成 PNG 放进项目；尺寸不一致时用 CSS `object-fit` 处理，裁切问题逐张目视检查后让 Di 决定，不要批量裁切。
4. 项目里应用图的目标文件名，请先查看对应 HTML 里现有的占位引用（过去约定是 `app-1`、`app-2` 这种按序号命名）。按页面里卡片的顺序编号，并在报告里列出“场景名 → 目标文件名”的对应表给 Di 确认。
5. 页面卡片数量与源文件夹图片数量不一致时，不要自行增删卡片，停下来问 Di。

## 工作规则

1. 只修改指令中指定的部分，不要改动其他内容。
2. 每次修改完成后，先报告具体改了哪些文件、哪些行，再等待 Di 确认。
3. 不要自动执行 `git commit`，由 Di 手动提交。
4. 遇到不确定的地方，先问，不要猜测。
5. 不确定源文件对应哪个产品时，停下来让 Di 确认。

## 恢复中断任务的话术

如果上一次会话被中断，Di 会使用这句话：

> 请检查 [文件名] 是否已创建、内容是否完整，未完成的部分请按照上一条指令继续完成。
