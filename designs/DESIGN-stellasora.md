---
version: alpha
name: StellaSora-style-design-system
description: |
  A content-agnostic, airy cel-pop & travel-journal UI design system ("Turquoise Breeze, Deep Indigo & Mint Stationery") distilled from the visual language of Stella Sora and its CN/Global/JP web properties. Unlike dark dystopian terminals or heavy classical fantasy chrome, this system feels bright, buoyant, and tactile — built around ice-white blueprint canvases (`#ffffff`, `#f7fafe`, `#eff4fa`), calming deep twilight-indigo structural ink and contrast bands (`#2e3a63`, `#3b4474`, `#232b4d`), and refreshing aqua-turquoise highlights (`#1bc7c9`, `#22d0d2`) paired with seafoam mint (`#c9f2ee`, `#e6f9f2`), sunny yellow (`#f6c844`), sage lime (`#bbe5a3`), and coral-rose (`#ce5a69`) pop accents. Tactile character comes from generous rounded cards (`16px`) anchored by thick `4px–6px` indigo bottom edges, full-pill buttons (`9999px`) and pill-in-groove toggles, notched ticket-stub list strips, dashed notebook dividers, postage-stamp icon frames, hanging active nav shields, and clean four-point star (`✦`) + map-pin micro-markers. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  turquoise-primary: "#1bc7c9"
  turquoise-bright: "#22d0d2"
  turquoise-deep: "#0d8386"
  turquoise-gradient-end: "#29d8d1"
  mint-pastel: "#9be6df"
  mint-soft: "#c9f2ee"
  mint-wash: "#e6f9f2"
  indigo-deep: "#1e2849"
  indigo-canvas: "#2e3a63"
  indigo-surface: "#3b4474"
  indigo-elevated: "#495484"
  indigo-dark-band: "#232b4d"
  canvas-white: "#ffffff"
  surface-ice: "#f7fafe"
  surface-cloud: "#eff4fa"
  surface-blueprint: "#e8eff7"
  border-blueprint: "#dce6f2"
  border-dashed: "#b9c7dc"
  ink-heading: "#2b334e"
  ink-body: "#4a5578"
  ink-muted: "#636e91"
  on-indigo: "#ffffff"
  on-indigo-soft: "rgba(255,255,255,0.82)"
  on-indigo-muted: "rgba(255,255,255,0.62)"
  hairline-indigo: "rgba(255,255,255,0.16)"
  shadow-indigo: "rgba(46,58,99,0.14)"
  pop-yellow: "#f6c844"
  pop-sage: "#bbe5a3"
  pop-coral: "#ce5a69"
  pop-coral-ink: "#b84454"
  semantic-warning: "#f5a623"

typography:
  display-hero:
    fontFamily: SourceHanSansCN-Heavy
    fontSize: 52px
    fontWeight: 900
    lineHeight: 1.15
    letterSpacing: 0.03em
  display-lg:
    fontFamily: SourceHanSansCN-Heavy
    fontSize: 38px
    fontWeight: 900
    lineHeight: 1.2
    letterSpacing: 0.03em
  heading-xl:
    fontFamily: MiSans-Bold
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  heading-lg:
    fontFamily: MiSans-Bold
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: 0.02em
  heading-md:
    fontFamily: MiSans-Semibold
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.01em
  nav-link:
    fontFamily: MiSans-Semibold
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
  body-strong:
    fontFamily: SourceHanSansCN-Bold
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.55
    letterSpacing: 0
  body-md:
    fontFamily: SourceHanSansCN-Regular
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0
  body-sm:
    fontFamily: SourceHanSansCN-Regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  index-num:
    fontFamily: MiSans-Bold
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0.04em
  button-lg:
    fontFamily: MiSans-Bold
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  button-sm:
    fontFamily: MiSans-Semibold
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
  badge-sm:
    fontFamily: MiSans-Bold
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  caption-sm:
    fontFamily: SourceHanSansCN-Regular
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.02em

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 18px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 88px

components:
  button-turquoise-pill:
    backgroundColor: "{colors.turquoise-primary}"
    textColor: "{colors.indigo-deep}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-teal-solid:
    backgroundColor: "{colors.turquoise-deep}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-indigo-pill:
    backgroundColor: "{colors.indigo-surface}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-white-pill:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 42px
  button-yellow-pop:
    backgroundColor: "{colors.pop-yellow}"
    textColor: "{colors.indigo-deep}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 42px
  circle-arrow-button:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    rounded: "{rounded.full}"
    size: 44px
  toggle-groove-pill:
    backgroundColor: "{colors.indigo-dark-band}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 4px
    height: 44px
  toggle-thumb-active:
    backgroundColor: "{colors.turquoise-bright}"
    textColor: "{colors.indigo-deep}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 20px
    height: 36px
  toggle-thumb-inactive:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 20px
    height: 36px
  filter-bar-indigo:
    backgroundColor: "{colors.indigo-surface}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 12px
    height: 48px
  text-input-ice:
    backgroundColor: "{colors.surface-ice}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 44px
  card-notebook-lip:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-ticket-stub:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 18px 20px
  card-dashed-folder:
    backgroundColor: "{colors.surface-ice}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  panel-indigo-band:
    backgroundColor: "{colors.indigo-canvas}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 48px 32px
  panel-mint-wash:
    backgroundColor: "{colors.mint-wash}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  speech-bubble-pill:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 10px 20px
  badge-category-chip:
    backgroundColor: "{colors.mint-soft}"
    textColor: "{colors.indigo-deep}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  badge-coral-accent:
    backgroundColor: "{colors.pop-coral-ink}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  badge-sage-dark:
    backgroundColor: "{colors.indigo-elevated}"
    textColor: "{colors.pop-sage}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  stamp-icon-frame:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    rounded: "{rounded.xs}"
    size: 48px
  pagination-star-bar:
    backgroundColor: "transparent"
    textColor: "{colors.on-indigo}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 8px 0px
  nav-active-shield:
    backgroundColor: "{colors.turquoise-primary}"
    textColor: "{colors.indigo-deep}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.xs}"
    padding: 8px 16px
  primary-nav-light:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-heading}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 68px
  mobile-nav-drawer:
    backgroundColor: "{colors.indigo-canvas}"
    textColor: "{colors.on-indigo}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: 24px
  footer-section:
    backgroundColor: "{colors.indigo-dark-band}"
    textColor: "{colors.on-indigo-soft}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 48px 32px
---

## Overview

这是一套提炼自《星塔旅人》（Stella Sora）中/英/日三端官方网站与界面美学的**通用清新赛璐璐 × 手账波普 UI 设计系统（Airy Cel-Pop & Travel-Journal Minimalism）**。如果说暗黑终端追求肃杀精密，古典奇幻追求温润厚重，那么这套风格的核心情绪则是**“晴空、轻盈、明快、富有手工温度的现代活力感”**。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取色彩体系、柔和圆角与厚底边卡片、票根/手账微几何、轻弹性交互与通用组件原语**，**绝不干预或规定目标产品的内容题材、栏目数量、文案口吻或视觉素材类型**。无论用于创意工具、教育/笔记应用、社区产品、独立开发者个人主页还是轻量化 SaaS 站，信息架构与内容都必须 100% 服务于目标产品本身，严禁强行编造奇幻公路旅行、旅人档案、秘纹/露营车、虚构符文文字或二次元角色立绘。

整套系统以**清透冰白与浅蓝图灰**（`{colors.canvas-white}`、`{colors.surface-ice}`、`{colors.surface-cloud}`）为主画布，用沉稳柔和的**深靛青（Deep Indigo）**（`{colors.indigo-canvas}` / `{colors.indigo-surface}`）取代生硬纯黑作为文字墨色、卡片厚底边与深色对比区块，再以极具清新呼吸感的**晴空松石青（Aqua Turquoise）**（`{colors.turquoise-primary}`）与**海盐薄荷绿**（`{colors.mint-soft}`、`{colors.mint-wash}`）点亮所有互动节点。大圆角卡片、胶囊按钮、滑槽开关、邮票锯齿小徽标、虚线笔记本横线与左侧带半圆缺口的票根列表，共同营造出既现代整洁又活泼讨喜的触觉体验。

**核心特征（Key Characteristics）：**
- **冰白晴空 × 深靛青 × 松石薄荷三色秩序**：彻底告别纯黑压迫感，以蓝紫色调的深靛青统领深色面与阴影，与清透松石青、海盐薄荷形成极具空气感的夏日配色。
- **赛璐璐“厚底边”与手账卡片语法**：核心圆角卡片（`18px`）底缘附 `4px–6px` 深靛青实心厚底边，像一枚轻盈跃出纸面的精装卡片；辅以虚线边框、错位叠纸底层与半圆缺口票根条，充满巧思却不凌乱。
- **圆润胶囊与滑槽开关（Pill-in-Groove）**：主 CTA、筛选栏、气泡提示统一采用 `{rounded.full}`（`9999px`）胶囊；特色双态切换采用深靛青凹槽内嵌可滑动的松石青/纯白圆角滑块，手感 Q 弹。
- **极简四角星（`✦`）与定位图钉（Pin）微标**：用精致小巧的四角星点亮当前页码、票根装饰与导航激活盾标，用简约地图针指示当前选中项，轻盈俏皮。
- **蓝图暗格与边缘半调点阵**：在大面积纯白/薄荷背景或深靛青底幕中隐现极淡方格蓝图线、圆弧罗盘线稿或卡片边沿渐隐点阵，让扁平色块层次饱满。

## Colors

> **风格提取来源：** 综合实测提取自 `stellasora.yostar.cn`（中文站）、`stellasora.global`（国际站）、`stellasora.jp`（日文站多子页）及清新轻动作 UI 色彩规范，已剥离全部游戏专属业务命名，保留纯通用语义色板。

### Turquoise & Mint Primary Signals
- **Aqua Turquoise（晴空松石青）** (`{colors.turquoise-primary}` — `#1bc7c9`)：整套视觉最鲜明的品牌主色。用于主胶囊按钮、悬挂式导航激活盾标、选中边框、地图针标记、四角星高亮与进度条；常向 `{colors.turquoise-gradient-end}`（`#29d8d1`）做微幅清新渐变。
- **Bright Aqua（亮松石青）** (`{colors.turquoise-bright}` — `#22d0d2`)：滑槽开关激活滑块、高亮按钮悬停态与光点点缀。
- **Deep Teal Action（高对比深青）** (`{colors.turquoise-deep}` — `#0d8386`)：当需要在青色背景上放置**纯白文字**时使用（对比度 `4.68:1`），解决高明度亮松石青上白字对比度偏低的问题。
- **Mint Pastel（清透薄荷）** (`{colors.mint-pastel}` — `#9be6df`)：辅助色块、图表高亮与柔和装饰元素。
- **Soft Seafoam Mint（浅海盐薄荷）** (`{colors.mint-soft}` — `#c9f2ee`)：票根卡片左侧竖条底色、浅色分类标签与轻盈强调底块。
- **Mint Wash（薄荷空气底）** (`{colors.mint-wash}` — `#e6f9f2`)：功能介绍区块的大面积柔和薄荷渐层起色（向 `#ffffff` 过渡）。

### Deep Twilight Indigo (Dark Ink & Contrast Surfaces)
本系统**以深靛青全面取代冷硬纯黑**，使所有文字、边框与深色区块都自带柔和晴空纵深感：
- **Deep Indigo Ink（深海靛黑）** (`{colors.indigo-deep}` — `#1e2849`)：用于亮松石青 `{colors.turquoise-primary}`、暖明黄 `{colors.pop-yellow}` 与浅薄荷 `{colors.mint-soft}` 表面上的高对比主文字（对比度 `7.2:1`–`12.2:1`）。
- **Indigo Contrast Canvas（靛青深色章节底）** (`{colors.indigo-canvas}` — `#2e3a63`)：深色对比章节、资源/下载区、移动端导航抽屉的主画布底色，常叠极淡四瓣菱星暗纹与罗盘线稿。
- **Indigo Structural Surface（经典靛蓝结构面）** (`{colors.indigo-surface}` — `#3b4474`)：深色胶囊按钮、筛选条外框、以及浅色卡片底部的 `4px–6px` 标志性厚实底边。
- **Indigo Elevated（提亮靛蓝层）** (`{colors.indigo-elevated}` — `#495484`)：深色筛选栏渐变终色、暗色次级徽章底色与悬停提亮面。
- **Dark Indigo Band（深沉页脚靛蓝）** (`{colors.indigo-dark-band}` — `#232b4d`)：页脚底幕、滑槽开关内凹槽底色与深色章节渐变暗端。

### Ice-White Blueprint Light Surfaces
- **Pure White（晴空白）** (`{colors.canvas-white}` — `#ffffff`)：主页面底色、顶部固定导航栏、核心内容卡片与气泡容器。
- **Ice White（冰透微蓝白）** (`{colors.surface-ice}` — `#f7fafe`)：次级背景、虚线手账卡片与输入框柔和底色。
- **Cloud Mist（云雾浅灰蓝）** (`{colors.surface-cloud}` — `#eff4fa`)：交替浅色区块与微妙分区铺底。
- **Blueprint Tint（蓝图浅底）** (`{colors.surface-blueprint}` — `#e8eff7`)：带方格线暗纹的展示底面或占位骨架色。
- **Blueprint Hairline（蓝图细框）** (`{colors.border-blueprint}` — `#dce6f2`)：浅色卡片外框、输入框描边与细网格线。
- **Dashed Notebook Border（笔记本虚线）** (`{colors.border-dashed}` — `#b9c7dc`)：`1.5px dashed` 手账卡片外框与文本行间虚线。

### Text Inks, Shadows & Pop Accents
- **Heading Indigo Ink（标题靛蓝墨字）** (`{colors.ink-heading}` — `#2b334e`)：白底与浅蓝底上的所有大标题、导航文字与卡片主标题（对比度 `12.6:1`）。
- **Body Slate Indigo（正文蓝灰墨）** (`{colors.ink-body}` — `#4a5578`)：长文段落与说明文字（于 `#ffffff` 上对比度 `7.4:1`）。
- **Muted Indigo Caption（辅助浅靛灰）** (`{colors.ink-muted}` — `#636e91`)：日期、注释与次要元信息（于 `#ffffff` 上对比度 `5.0:1`）。
- **On Indigo Text**：暗靛底纯白 `{colors.on-indigo}`（`#ffffff`）、柔白正文 `{colors.on-indigo-soft}`（`rgba(255,255,255,0.82)`）、次要灰白 `{colors.on-indigo-muted}`（`rgba(255,255,255,0.62)`）与细框线 `{colors.hairline-indigo}`（`rgba(255,255,255,0.16)`）。
- **Cool Indigo Shadow（冷靛柔和阴影）** (`{colors.shadow-indigo}` — `rgba(46,58,99,0.14)`)：用带靛蓝倾向的柔和投影替代发脏的纯黑灰阴影。
- **Pop Accents（活力糖果点缀色）**：
  - **Sunny Yellow（明快暖黄）** (`{colors.pop-yellow}` — `#f6c844`)：高亮活力胶囊、文件夹索引标签与收藏标。
  - **Sage Lime（清新鼠尾草绿）** (`{colors.pop-sage}` — `#bbe5a3`)：深靛底面上的轻快高亮文字与正向微标（于 `#495484` 上对比度 `6.0:1`）。
  - **Coral Rose（珊瑚莓红）** (`{colors.pop-coral}` — `#ce5a69` 装饰描边与重点线条；`{colors.pop-coral-ink}` — `#b84454` 用于白字徽章与高对比报错，对比度 `5.1:1`)。
  - **Warm Amber（提醒琥珀）** (`{colors.semantic-warning}` — `#f5a623`)：系统提醒与状态提示色。

## Typography

### Font Family
系统选用**“圆润利落现代人文无衬线（MiSans）+ 扎实清晰黑体（Source Han Sans）”**的组合，彻底抛弃冰冷尖锐的工业机械字形，强调轻松、清澈、年轻化的阅读体验：
- **MiSans**（`Semibold` / `Bold`）：圆润平衡、现代友善的人文几何无衬线体，承担核心标题、按钮文案、导航栏、数字编号（`01.`、`02.`）与微型标签，自带轻快现代气息。
- **Source Han Sans SC / Noto Sans SC**（`Regular` / `Bold` / `Heavy`）：特粗（`Heavy`）用于首屏与大型章节标题制造赛璐璐海报感；常规（`Regular`）用于正文与说明段落，清晰耐读。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-hero}` | 52px | 900 | 1.15 | 0.03em | 首屏特粗主视觉展示标题 |
| `{typography.display-lg}` | 38px | 900 | 1.2 | 0.03em | 章节一级特粗海报大标题 |
| `{typography.heading-xl}` | 28px | 700 | 1.3 | 0.02em | 专题标题、卡片组主标头 |
| `{typography.heading-lg}` | 22px | 700 | 1.35 | 0.02em | 二级区块标题、弹窗主标题 |
| `{typography.index-num}` | 20px | 700 | 1.1 | 0.04em | 章节序号（`01.`、`02.`）与关键数值 |
| `{typography.heading-md}` | 18px | 600 | 1.4 | 0.01em | 卡片标题、列表重点条目 |
| `{typography.body-strong}` | 16px | 700 | 1.55 | 0 | 导语、高亮小节句 |
| `{typography.nav-link}` | 15px | 600 | 1.2 | 0.04em | 顶部导航项与移动端抽屉菜单 |
| `{typography.button-lg}` | 15px | 700 | 1.2 | 0.04em | 主/次大号胶囊按钮文字 |
| `{typography.body-md}` | 15px | 400 | 1.65 | 0 | 标准正文段落、手账卡片阅读文本、输入框 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 摘要、气泡提示语、辅助说明 |
| `{typography.button-sm}` | 13px | 600 | 1.2 | 0.04em | 滑槽开关、筛选胶囊与页码文字 |
| `{typography.badge-sm}` | 12px | 700 | 1.2 | 0.05em | 分类标签、状态小徽章 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0.02em | 发布日期、页脚版权与图注 |

### Principles
1. **特粗主标 × 轻盈正文的赛璐璐反差**：大标题大胆采用 `800–900` 字重配合微宽字距，显得饱满有活力；正文迅速回到 `15px / 400 / 1.65` 的清爽节奏，绝不沉重。
2. **手账式编号与虚线分行**：列表与章节善用清晰等宽序号（`01.`、`02.`、`2026-12-01`），详情卡片中段文字间可用 `1px dashed {colors.border-dashed}` 轻柔隔行，形如精致笔记页。
3. **无压迫感的色彩对比**：浅色画布上所有标题和正文均用蓝紫倾向的 `{colors.ink-heading}` / `{colors.ink-body}`，视觉温度远优于死板纯黑。

### Note on Font Substitutes
本系统所用的核心字体均为免费可商用开源/公开字体，几乎零替换成本：
- **中文与数字主力**：直接使用免费商用的 **MiSans (500 / 600 / 700)** + Google Fonts **Noto Sans SC (400 / 700 / 900)**。
- **英文圆润活力补充**：可搭配 **Plus Jakarta Sans (600 / 700 / 800)** 或 **Nunito / Poppins (600 / 700)**，与圆润胶囊与手账几何高度契合。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 微调用于滑槽内边距与厚底边厚度）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (88px)。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面结构、滚屏方式（自由纵滚或分段浏览）与栏目命名完全由目标产品自身决定；本设计系统提供轻快明朗的通用编排原则：
  - **明亮通透的 12 列栅格**：桌面端主容器最大宽 `1200px–1320px`（`24px` 槽宽），浅色区与深靛青对比区交替推进，节奏轻快。
  - **叠纸式与斜切焦点区块**：需要突出重点功能或专题展示时，可用小幅倾斜（`-2deg` 至 `-4deg`）的深靛青背景带，或底层错位偏移 `8px–12px` 的多色叠纸卡片制造活力动感。
  - **左侧控制 + 右侧画廊分栏**：资源/列表页适合左侧放置 `{component.toggle-groove-pill}` 滑槽切换器或筛选胶囊、右侧铺开 3–4 列清晰卡片网格，底部配居中四角星页码条 `{component.pagination-star-bar}`。

### Whitespace Philosophy
留白是一种**“晴空空气感”**。以大面积冰白 `{colors.canvas-white}` / `{colors.surface-ice}` 和淡薄荷渐层 `{colors.mint-wash}` 托起清爽卡片，让页面像一本排版舒朗的旅行手账或精致杂志，每个信息块都透气、友好、一眼即懂。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 晴空/靛蓝底幕 | 纯色、淡薄荷渐变或极淡蓝图格/菱星暗纹 | 页面主画布、深靛青对比章节、页脚 |
| 1 — 虚线与蓝图细框 | `1px solid {colors.border-blueprint}` 或 `1.5px dashed {colors.border-dashed}` | 输入框、手账折页卡、段落虚线分割 |
| 2 — 赛璐璐厚底边立体感 | 底部 `4px–6px solid {colors.indigo-surface}` 实心厚边 + 轻冷靛投影 `0 8px 20px {colors.shadow-indigo}` | 核心内容卡 `{component.card-notebook-lip}`、票根卡 |
| 3 — 叠纸错位与高悬浮件 | 底层偏置色卡 + 柔和扩散冷靛影 `0 12px 28px {colors.shadow-indigo}` | 顶栏导航、悬浮气泡 `{component.speech-bubble-pill}`、主胶囊按钮、弹层弹窗 |

系统的立体感不靠厚重黑阴影，而是靠**“清晰的靛蓝厚底边 + 轻透蓝紫投影 + 错位叠纸”**打造轻巧 Q 弹的赛璐璐卡片层次。

### Decorative Depth
装饰质感必须**轻盈、清透、克制**，单屏精选 1–2 项点缀即可：
- **蓝图方格与罗盘线稿**：浅蓝灰底面铺极细 `24px–32px` 浅蓝方格；深靛青区块角落可隐约叠印极低透明度（`5%–8%`）的几何星轨/罗盘圆环线稿与凹面菱星平铺暗纹。
- **卡片边缘半调点阵（Halftone Edge Fade）**：在白色大卡的顶部或底部内缘加一层由淡蓝灰向透明消散的细密圆点渐变，增添印刷插画感。
- **文件夹顶缘色签（Folder Tabs）**：错位叠放的卡片顶部可露出 2–3 个圆角小色签（松石青、明黄、珊瑚红），直观暗示多页签或手账分类。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 全宽顶栏、深靛青通栏章节、页脚 |
| `{rounded.xs}` | 4px | 紧凑方角分类芯片、邮票锯齿图标框、导航激活方块 |
| `{rounded.sm}` | 8px | 小型缩略图卡与紧凑弹窗 |
| `{rounded.md}` | 12px | 票根列表卡、文本输入框、二级信息块 |
| `{rounded.lg}` | 18px | 标志性主内容大卡（配厚底边或虚线手账外框） |
| `{rounded.full}` | 9999px | 所有主/次胶囊按钮、滑槽开关、筛选条、气泡提示与正圆箭头钮 |

核心形态律：**“18px 饱满圆润大卡 + 9999px 胶囊与滑槽开关 + 4px 精致小标签”**，整体柔和友善、毫无尖锐压迫感。

### Playful Stationery Micro-Motifs
以下是完全去题材化的标志性微几何元件：
- **四角星标点（`✦`）**：置于激活页码正下方、票根竖条中央、激活导航盾标内或标题两侧，统一视觉锚点。
- **简约地图针（Pin Marker）**：用于选中卡片左上角、激活滑槽开关旁或副标题前缀，俏皮地指示“当前所在位置”。
- **票根半圆缺口（Ticket-Stub Notch）**：列表卡片左侧拼一条 `24px–32px` 宽的 `{colors.mint-soft}` 薄荷竖带，上下边缘内切半圆小缺口并居中印一枚白色 `✦`。
- **邮票锯齿边框（Stamp Frame）**：专题图标或小头像外围可包裹一圈纯白锯齿状邮票贴纸外框，轻盈有趣。
- **向下尖角盾标（Hanging Shield）**：纯白顶部导航栏的激活项可向下探出一枚松石青五边形盾标（`▼`），醒目又不呆板。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——清新摄影、产品截图、插画、UI 演示、手绘图标或纯排版均可自然融入。
- 大图展示帧采用 `{rounded.lg}`（`18px`）圆角配 `2px–3px` 纯白或松石青描边，选中态可在左上角叠加一枚小巧松石青定位针。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、创意站点或内容产品。

### Buttons

**`button-turquoise-pill`** — 晴空松石青主胶囊按钮
- 背景 `{colors.turquoise-primary}`（可选向 `{colors.turquoise-gradient-end}` 的清新横向渐变），文字 `{colors.indigo-deep}`，字体 `{typography.button-lg}`，内边距 `12px 28px`，高度 `46px`，圆角 `{rounded.full}`。
- 页面最核心的主行动入口，悬停配轻微上浮与弹性缩放（`scale(1.03)`）。

**`button-teal-solid`** — 高对比深青白字按钮
- 背景 `{colors.turquoise-deep}`，文字 `{colors.on-indigo}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.full}`，适合需要在青色按钮上保持纯白文案的场景。

**`button-indigo-pill`** — 深靛青稳重主/次按钮
- 背景 `{colors.indigo-surface}`，文字 `{colors.on-indigo}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.full}`，在纯白与淡薄荷画布上极其稳重清晰。

**`button-white-pill`** — 晴空白辅助胶囊
- 背景 `{colors.canvas-white}`，描边 `1.5px solid {colors.border-blueprint}`，文字 `{colors.ink-heading}`，高度 `42px`，圆角 `{rounded.full}`，阴影 `0 4px 12px {colors.shadow-indigo}`。

**`button-yellow-pop`** — 暖黄活力亮点胶囊
- 背景 `{colors.pop-yellow}`，文字 `{colors.indigo-deep}`，字体 `{typography.button-sm}`，高度 `42px`，圆角 `{rounded.full}`，用于限时提示、重点推荐或活泼次级 CTA。

**`circle-arrow-button`** — 正圆弹性翻页箭钮
- 背景 `{colors.canvas-white}`，图标 `{colors.ink-heading}`，尺寸 `44×44px`，圆角 `{rounded.full}`，阴影 `0 4px 12px {colors.shadow-indigo}`，按压带轻弹性回弹。

### Toggles, Filters & Inputs

**`toggle-groove-pill`** + **`toggle-thumb-active`** + **`toggle-thumb-inactive`** — 滑槽式双态胶囊切换器
- 外层凹槽采用 `{colors.indigo-dark-band}`（高度 `44px`，`padding: 4px`，`{rounded.full}`）；选中滑块亮起 `{colors.turquoise-bright}` 配 `{colors.indigo-deep}` 文字并滑向激活侧，未选中滑块为纯白 `{colors.canvas-white}` 配 `{colors.ink-heading}`，右侧可附简约松石青定位针指示状态。

**`filter-bar-indigo`** — 深靛青胶囊筛选栏
- 背景 `{colors.indigo-surface}`（可选向 `{colors.indigo-elevated}` 微渐变），高度 `48px`，圆角 `{rounded.full}`，内部承载多个分类筛选胶囊与激活高亮项。

**`text-input-ice`** — 冰白柔和输入框
- 背景 `{colors.surface-ice}`，描边 `1.5px solid {colors.border-blueprint}`，文字 `{colors.ink-heading}`，高度 `44px`，圆角 `{rounded.md}`（`12px`）；聚焦态切换为 `2px solid {colors.turquoise-primary}` 清晰青环。

### Cards, Panels & Surfaces

**`card-notebook-lip`** — 厚底边赛璐璐主卡片
- 背景 `{colors.canvas-white}`，文字 `{colors.ink-heading}`（正文 `{colors.ink-body}`），圆角 `{rounded.lg}`（`18px`），内边距 `24px`，底部附 `5px solid {colors.indigo-surface}` 实心厚底边与轻冷靛投影 `0 8px 20px {colors.shadow-indigo}`。

**`card-ticket-stub`** — 票根式列表卡片
- 背景 `{colors.canvas-white}`，圆角 `{rounded.md}`（`12px`），内边距 `18px 20px`，左侧拼一条带上下半圆缺口的 `{colors.mint-soft}` 竖条（居中白色 `✦`），右侧排布分类芯片、日期与标题，极其适合资讯与更新日志。

**`card-dashed-folder`** — 虚线手账叠纸卡片
- 背景 `{colors.surface-ice}`，外框 `1.5px dashed {colors.border-dashed}`，圆角 `{rounded.lg}`（`18px`），内边距 `24px`，后方可选偏移叠一层浅蓝/淡黄背卡，顶部可露圆角小色签。

**`panel-indigo-band`** — 深靛青对比通栏
- 背景 `{colors.indigo-canvas}`（可选叠淡菱星平铺暗纹与罗盘线稿），文字 `{colors.on-indigo}`（正文 `{colors.on-indigo-soft}`），内边距 `48px 32px`，圆角 `{rounded.none}`，用于在明亮页面中制造沉静高对比的视觉切换。

**`panel-mint-wash`** — 淡薄荷呼吸面板
- 背景 `{colors.mint-wash}`（可向 `#ffffff` 垂直柔和渐隐），文字 `{colors.ink-heading}`，内边距 `24px`，圆角 `{rounded.lg}`（`18px`），适合产品特性亮点或引导区块。

**`speech-bubble-pill`** — 胶囊提示气泡
- 背景 `{colors.canvas-white}`，描边 `1.5px solid {colors.border-blueprint}`，文字 `{colors.ink-heading}`，字体 `{typography.body-sm}`，圆角 `{rounded.full}`，阴影 `0 6px 16px {colors.shadow-indigo}`，用于轻量短评、引言或功能提示。

### Badges, Ornaments & Navigation

**`badge-category-chip`** / **`badge-coral-accent`** / **`badge-sage-dark`** — 分类与活力微标
- 圆角 `{rounded.xs}`（`4px`），字体 `{typography.badge-sm}`，内边距 `3px 10px`。日常浅底分类用浅薄荷 `{colors.mint-soft}` 配深靛字；重点/精选角标用珊瑚红 `{colors.pop-coral-ink}` 配纯白字（饰边可用 `{colors.pop-coral}`）；深靛青底面上的正向微标用 `{colors.indigo-elevated}` 配鼠尾草绿 `{colors.pop-sage}`。

**`stamp-icon-frame`** — 邮票锯齿小徽章框
- `48×48px` 纯白背景配锯齿贴纸边缘，承载区块小图标或头像，为标题旁增加轻快的手工印刷趣味。

**`pagination-star-bar`** — 四角星页码导航
- 居中横排数字页码与 `« ‹ › »` 箭头，当前激活页码高亮 `{colors.turquoise-bright}` 并在其正下方点亮一枚小巧松石青四角星（`✦`）。

**`primary-nav-light`** + **`nav-active-shield`** — 晴空白顶栏与激活盾标
- 顶栏纯白 `{colors.canvas-white}`，高 `68px`，底部带轻冷靛投影 `0 4px 16px {colors.shadow-indigo}`。当前导航项用松石青实心块或向下悬垂的五边形盾标 `{component.nav-active-shield}` 高亮，右侧放置主胶囊按钮。

**`mobile-nav-drawer`** — 移动端深靛青抽屉
- 背景 `{colors.indigo-canvas}`，文字 `{colors.on-indigo}`，行间以 `{colors.hairline-indigo}` 分隔，激活项以松石青四角星与高亮文字标示。

**`footer-section`** — 深靛蓝沉稳页脚
- 背景 `{colors.indigo-dark-band}`，文字 `{colors.on-indigo-soft}`（次要注释 `{colors.on-indigo-muted}`），内边距 `48px 32px`，圆角 `{rounded.none}`，背景可叠极淡罗盘暗纹温柔收束全站。

## Do's and Don'ts

### Do
- **严格隔离视觉语言与业务题材**：本规范只负责明快晴空色彩、手账/票根卡片与轻弹性交互，绝不干预目标产品的页面结构、真实文案或视觉素材。
- **用深靛青体系全面替代生硬纯黑**：文字用 `{colors.ink-heading}` / `{colors.ink-body}`，阴影用冷靛透明影 `{colors.shadow-indigo}`，深色面用 `{colors.indigo-canvas}`，保证整体清澈不脏。
- **保持“松石青 + 深靛青”的主次关系**：大面积留给冰白与薄荷浅底，糖果点缀色（`{colors.pop-yellow}`、`{colors.pop-coral}`、`{colors.pop-sage}`、`{colors.semantic-warning}`）仅作小面积点睛。
- **善用赛璐璐厚底边与轻量弹性微动效**：卡片底部 `4px–6px` 深靛边与按钮/弹窗的轻弹簧回弹（`cubic-bezier(0.34, 1.56, 0.64, 1)`，`220ms–320ms`）是这套风格最具活力的辨识点。
- **严格守住亮松石青上的文字对比度**：亮松石青 `{colors.turquoise-primary}` 上优先放深靛黑字 `{colors.indigo-deep}`；若必须使用白字，底色切换为高对比深青 `{colors.turquoise-deep}`。

### Don't
- **严禁强行植入无关的二次元冒险/旅行剧情或角色资产**：不要把普通个人主页、SaaS 工具或技术站硬写成“冒险旅途”“角色档案”“露营车手账”，也不要编造虚构符文乱码或硬加动漫角色立绘。
- **不要把高饱和马卡龙色同时铺满全屏**：过多高饱和糖果色大面积碰撞会显得幼稚杂乱，必须依靠大面积纯白/冰白与深靛青稳住高级感。
- **不要使用纯黑重投影或尖锐 0px 粗野卡片**：厚重黑灰阴影和冰冷硬直角会破坏晴空呼吸感与轻快亲和力。
- **不要让每张卡片同时叠满票根、虚线、厚底边和邮票锯齿**：同一区块只选用 1 种核心卡片造型（如列表用票根卡、主推用厚底边卡），保持简洁利落。
- **不要在亮松石青 `#1bc7c9` 上直接放小号浅灰或白色正文**：对比度不足会影响移动端可读性。

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 主内容区上限 `1320px` 居中，两侧留出清爽冰白蓝图呼吸空间 |
| desktop | `1280px–1599px` | 默认桌面布局：`68px` 纯白顶栏、3–4 列卡片网格、完整左侧滑槽切换 + 右侧内容布局 |
| laptop / tablet-landscape | `901px–1279px` | 栅格间距收紧至 `16px–20px`，标题字号平滑微缩，保留横向顶栏 |
| tablet-portrait | `768px–900px` | 顶栏折叠为右上角松石青三道杠菜单 + `{component.mobile-nav-drawer}`；左侧筛选栏转为顶部横向胶囊滚动条 |
| mobile | `<= 767px` | 顶栏高 `56px`，单列或双列流畅堆叠，`{typography.display-hero}` 缩至 `34px–40px`，区块间距由 `{spacing.section}`（88px）收紧至 `48px` |

### Touch Targets
- 所有主/次胶囊按钮高度 `42px–46px`、滑槽开关 `44px`、正圆翻页箭钮 `44×44px`、输入框 `44px`，移动端抽屉导航行高 `>= 52px`，天然契合移动端触控人体工学。
- 弹簧微缩放与卡片悬浮上移态包裹在 `@media(any-hover:hover)` 内，避免触屏端出现粘滞缩放。

### Collapsing Strategy
- **纯白顶栏 → 紧凑移动顶栏**：`900px` 以下隐藏中间链接，保留左上标志、右上紧凑主 CTA 与松石青汉堡图标，点击展开 `{component.mobile-nav-drawer}`。
- **左侧滑槽开关 + 右侧网格 → 上下流式**：移动端将 `{component.toggle-groove-pill}` 居中置顶，下方紧接 1–2 列卡片网格与居中的 `{component.pagination-star-bar}`。
- **票根与厚底边卡片**：窄屏保留 `12px–18px` 圆角、左侧窄薄荷条与底边厚边（厚底边可从 `5px` 微调至 `4px`），简化后方多层叠纸装饰以保持小屏干净利落。

### Image & Media Behavior
- 媒体展示框在各断点保持固定比例（`16:9` 或 `4:3`）与清晰圆角；首屏主图底部在移动端可使用斜向白色半调点阵边缘过渡到正文区。
- 深靛青画布上的罗盘线稿与暗纹在小屏适当降低透明度（`3%–5%`），防止干扰小字号正文。

## Iteration Guide

1. **先立内容架构，再映射本设计系统**：任何手账、票根或滑槽组件都应为真实信息服务，绝不为了凑视觉样式增加冗余装饰模块。
2. **严格引用 Frontmatter Token**：开发与评审中直接引用 `{colors.turquoise-primary}`、`{colors.indigo-canvas}`、`{component.card-notebook-lip}`、`{component.toggle-groove-pill}` 等键名。
3. **编辑后执行一致性检验**：运行 `npx @google/design.md lint DESIGN-stellasora.md`（或等价校验脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **控制单屏卡片形态种类**：同屏优先统一使用一种卡片原语（厚底边卡 / 票根卡 / 虚线手账卡），依靠色彩与留白而非繁杂造型制造节奏。
5. **亮暗区块有节奏交替**：以冰白/淡薄荷浅色为主场，在专题或页脚切入 `{component.panel-indigo-band}` 深靛青通栏，保持页面明快又富有层次。
6. **动效遵循轻弹性原则**：过渡时长控制在 `200ms–320ms`，仅在按钮、滑槽和弹窗上施加克制回弹，正文滚动与大容器保持平滑稳重。

## Known Gaps

- **高密度企业后台表格与复杂多步表单**：本规范聚焦展示站、内容平台与轻量化应用，尚未展开超大金融/ERP 数据表格与复杂树形选择器的细粒度样式。
- **全暗黑模式（Pure Dark Mode）**：系统提供深靛青对比章节与抽屉，但整体以浅色晴空体验为核心；若需完整夜间模式开关，建议基于 `{colors.indigo-dark-band}` 与 `{colors.indigo-canvas}` 扩展全量暗色表单与卡片变体。
- **物理弹簧曲线 Token 化**：文档定义了轻弹性微交互方向，但未在 YAML Frontmatter 中为每类组件绑定独立物理弹簧（stiffness/damping）数值 Token。
- **多语种混排细节**：中文与日文分别适配 `Source Han Sans SC / JP` 与 `MiSans`，在英文密集长文场景建议搭配 `Plus Jakarta Sans` 或 `Inter` 微调行高与字距。
