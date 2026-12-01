---
version: alpha
name: Endfield-style-design-system
description: |
  A content-agnostic, high-key neo-industrial UI design system ("Architectural White, Carbon Black & Safety Yellow") distilled from the visual language of Arknights: Endfield and its companion web ecosystem. Distinct from dark-only sci-fi terminals, this system leads with bright, sterile architectural white and cool concrete greys (`#ffffff`, `#f5f6fa`, `#f2f1ef`, `#eeeeee`), punctuated by stark carbon-black structural blocks (`#101010`, `#191919`, `#262626`) and high-visibility industrial safety yellow (`#ffd800`) — with optional dark-mode volt-lime (`#cbff40`) and razor-thin CMY calibration accents. Borrowing from Swiss graphic design, CAD blueprints, and precision hardware manuals, it pairs razor-sharp `0px` architectural blocks and full-height rotated vertical side rails with selective `9999px` capsule action pills, circular arrow controls, hollow stroked background display typography, diagonal caution hatch patterns, topographic contour lines, and `+` registration grids. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  brand-yellow: "#ffd800"
  brand-yellow-deep: "#e9ba15"
  brand-yellow-wash: "rgba(255,216,0,0.16)"
  accent-volt: "#cbff40"
  accent-volt-tint: "rgba(203,255,64,0.14)"
  on-yellow: "#000000"
  canvas-white: "#ffffff"
  surface-offwhite: "#f5f6fa"
  surface-warm-grey: "#f2f1ef"
  surface-soft-grey: "#f8f8f8"
  surface-concrete: "#eeeeee"
  surface-cool-grey: "#e6e8ed"
  canvas-obsidian: "#101010"
  canvas-dark: "#191919"
  surface-carbon: "#262626"
  surface-dark-card: "#282828"
  surface-carbon-hover: "#484848"
  surface-dark-item: "rgba(255,255,255,0.06)"
  surface-scrim: "rgba(0,0,0,0.4)"
  ink-primary: "#262626"
  ink-secondary: "#4d4d4d"
  ink-muted: "#787878"
  on-dark: "#ffffff"
  body-dark: "#d4d8dd"
  muted-dark: "#9b9b9b"
  disabled-bg-light: "#b4b4b4"
  disabled-text-dark: "#6e6e6e"
  border-light: "#eeeeee"
  border-concrete: "#d2d2d2"
  border-mid: "#9b9b9b"
  border-dark: "rgba(255,255,255,0.12)"
  border-dark-strong: "rgba(255,255,255,0.3)"
  cmy-cyan: "#0098dc"
  cmy-magenta: "#e6007a"
  error: "#f96f68"
  warning: "#f5a623"
  success: "#48d2a0"

typography:
  hollow-watermark:
    fontFamily: Novecentosanswide-Bold
    fontSize: 120px
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: 0.04em
  display-hero:
    fontFamily: Novecentosanswide-Bold
    fontSize: 72px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0.03em
  display-cn:
    fontFamily: HarmonyOS_Sans_SC-Black
    fontSize: 48px
    fontWeight: 900
    lineHeight: 1.15
    letterSpacing: 0.02em
  section-en:
    fontFamily: Novecentosanswide-DemiBold
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: 0.05em
  rail-vertical:
    fontFamily: Novecentosanswide-Bold
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.12em
  heading-lg:
    fontFamily: HarmonyOS_Sans_SC-Bold
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  heading-md:
    fontFamily: HarmonyOS_Sans_SC-Bold
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: 0.01em
  heading-en:
    fontFamily: SpaceGrotesk-Bold
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.04em
  counter-num:
    fontFamily: Gilroy-Medium
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: 0.04em
  body-strong:
    fontFamily: HarmonyOS_Sans_SC-Bold
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: HarmonyOS_Sans_SC-Regular
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0
  body-sm:
    fontFamily: HarmonyOS_Sans_SC-Regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  button-lg:
    fontFamily: HarmonyOS_Sans_SC-Bold
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  button-sm:
    fontFamily: Gilroy-ExtraBold
    fontSize: 13px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: 0.06em
  meta-code:
    fontFamily: SpaceGrotesk-Medium
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0.06em
  micro-tag:
    fontFamily: Gilroy-ExtraBold
    fontSize: 11px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: 0.1em
  caption-sm:
    fontFamily: HarmonyOS_Sans_SC-Regular
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  rail: 52px
  section: 96px

components:
  button-carbon-primary:
    backgroundColor: "{colors.surface-carbon}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
    height: 44px
  button-carbon-hover:
    backgroundColor: "{colors.surface-carbon-hover}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
    height: 44px
  button-yellow-primary:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 24px
    height: 46px
  button-yellow-pill:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 10px 26px
    height: 42px
  button-volt-dark:
    backgroundColor: "{colors.accent-volt}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
    height: 44px
  button-secondary-light:
    backgroundColor: "{colors.surface-warm-grey}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 24px
    height: 44px
  button-striped-cta:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 28px
    height: 48px
  button-outline-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 10px 20px
    height: 40px
  circle-arrow-control:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.full}"
    size: 40px
  pill-switcher-default:
    backgroundColor: "{colors.surface-concrete}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 36px
  pill-switcher-active:
    backgroundColor: "{colors.surface-carbon}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 36px
  pill-switcher-yellow:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 36px
  text-input-light:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 14px
    height: 44px
  text-input-dark:
    backgroundColor: "{colors.surface-dark-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 14px
    height: 44px
  section-title-bar:
    backgroundColor: "transparent"
    textColor: "{colors.ink-primary}"
    typography: "{typography.section-en}"
    rounded: "{rounded.none}"
    padding: 0px
  vertical-ribbon-yellow:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.rail-vertical}"
    rounded: "{rounded.none}"
    padding: 24px 12px
  vertical-ribbon-concrete:
    backgroundColor: "{colors.surface-concrete}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.rail-vertical}"
    rounded: "{rounded.none}"
    padding: 24px 12px
  card-lab-light:
    backgroundColor: "{colors.surface-offwhite}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  card-carbon-dark:
    backgroundColor: "{colors.surface-dark-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  dialog-card-light:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 28px
  list-row-light:
    backgroundColor: "transparent"
    textColor: "{colors.ink-primary}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 16px 0px
  progress-bar-yellow:
    backgroundColor: "{colors.brand-yellow}"
    rounded: "{rounded.none}"
    height: 4px
  badge-yellow-tag:
    backgroundColor: "{colors.brand-yellow}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.micro-tag}"
    rounded: "{rounded.none}"
    padding: 3px 8px
  badge-status-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.brand-yellow}"
    typography: "{typography.micro-tag}"
    rounded: "{rounded.none}"
    padding: 3px 8px
  side-nav-rail:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.micro-tag}"
    rounded: "{rounded.none}"
    padding: 0px
  mobile-top-header:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    height: 54px
  footer-section:
    backgroundColor: "{colors.canvas-obsidian}"
    textColor: "{colors.muted-dark}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 48px 32px
---

## Overview

这是一套提炼自《明日方舟：终末地》（Arknights: Endfield）官网与配套视觉生态的**通用高明度新工业极简设计系统（High-Key Neo-Industrial & Hardware-Manual Minimalism）**。如果说传统暗黑科幻界面像昏暗的地下指挥室，那么这套风格更像**明亮的无尘工业实验室、精密硬件工程说明书与瑞士当代工业包装的结合体**。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取色彩体系、多轨几何字排、结构侧轨、硬件制图纹样与通用 UI 原语**，**绝不干预或规定目标产品的内容题材、栏目数量、文案口吻或配图类型**。无论应用于 AI 工具主页、硬件/软件产品官网、技术文档、个人作品集还是设计系统站，页面架构与真实内容都应 100% 服务于目标产品本身，严禁强行编造废土开拓、自动化产线、角色档案、塔卫二或特定游戏术语与立绘。

与全暗黑终端不同，本系统以**高明度建筑纯白与浅水泥灰**（`{colors.canvas-white}`、`{colors.surface-offwhite}`、`{colors.surface-concrete}`）为主舞台，交替穿插**碳黑高反差章节**（`{colors.canvas-obsidian}`、`{colors.canvas-dark}`），并以极具冲击力的**工程警示黄**（`{colors.brand-yellow}` — `#ffd800`）作为核心空间锚点与结构色带。在极度理性克制的平涂色块与 `1px` 细线之上，界面借助**大号空心描边水印字、90° 旋转竖向色带、斜向警示条纹、等高线暗纹、`+` 十字定位点阵与极细三色 CMY 校准条**，营造出令人过目难忘的现代工业产品级质感。

**核心特征（Key Characteristics）：**
- **亮白主舞台 × 碳黑反差 × 工程黄锚点**：打破工业风只能“黑底发光”的刻板印象，以大面积纯净亮灰白保证清爽呼吸感，再以实心 `#ffd800` 工程黄与 `#262626` 碳黑切出极强视觉焦点。
- **结构锐角与功能胶囊的双重几何**：主体容器、色带、媒体帧与列表严格坚持 `{rounded.none}`（`0px`）；而核心导航动作、筛选切换与页码控制则果断使用 `{rounded.full}`（`9999px`）胶囊或正圆箭头，形成鲜明“结构硬朗、触点灵动”的手感反差。
- **标志性竖向结构轨与旋转排版**：桌面端常采用极窄常驻左侧图标栏（`{spacing.rail}` 约 `46px–56px`）以及贯穿区块高度的亮黄/浅灰竖向侧带，内嵌 90° 旋转全大写英文大字。
- **精密制图与硬件说明书母题**：斜向警戒条纹、空心描边字（`-webkit-text-stroke`）、地形等高线、刻度圆盘准星、`+` 十字网格与 `6×2` 微点阵，让纯平界面充满高级工业设计细节。
- **零阴影依赖的平面层次**：常规区块几乎不使用柔和弥散阴影，而是通过明度块切分、`1px` 细线与黑白黄高对比翻转确立信息层级。

## Colors

> **风格提取来源：** 综合提取自 `endfield.hypergryph.com`、`endfield.gryphline.com`（含 `.hg-sdk-skin-ef` 与默认暗色主题完整 CSS 变量）、`comic.hypergryph.com/talos-ii-historicus/` 及现代工业极简界面规范，已剥离所有游戏与平台专属命名，仅保留纯通用语义色板。

### Brand Yellow & High-Key Accents
- **Industrial Safety Yellow（工程警示黄）** (`{colors.brand-yellow}` — `#ffd800`)：整套视觉的绝对主角。用于竖向结构色带、核心高亮块、顶部/底部分隔粗条、进度条填充、选中胶囊与重点角标；在亮白与碳黑两种底面上都拥有极高辨识度。
- **Deep Gold-Yellow（沉稳强调黄）** (`{colors.brand-yellow-deep}` — `#e9ba15`)：在浅白背景上需要以黄色作为文字强调时使用，比 `#ffd800` 略深以提升可读性。
- **Yellow Grid Wash（浅黄底透晕）** (`{colors.brand-yellow-wash}` — `rgba(255,216,0,0.16)`)：浅色展示区背后的极淡黄色网格铺底或选中区域微弱铺色。
- **Volt Lime（暗色电光黄绿，可选替代）** (`{colors.accent-volt}` — `#cbff40`)：纯暗色主题或工具浮层下的先锋替代高亮色，常搭配极淡铺底 `{colors.accent-volt-tint}`（`rgba(203,255,64,0.14)`）。
- **On Yellow Ink（亮黄底绝对黑字）** (`{colors.on-yellow}` — `#000000`)：铺设在 `{colors.brand-yellow}` 或 `{colors.accent-volt}` 上的文字与图标一律强制纯黑（对比度 `14.9:1`–`18.6:1`）。
- **CMY Calibration Micro-Accents（印刷校准微色标）**：`{colors.cmy-cyan}`（`#0098dc`）与 `{colors.cmy-magenta}`（`#e6007a`），仅与 `{colors.brand-yellow}` 组成 `2px–3px` 极细三色校准条点缀于区块边角，绝不大面积使用。

### Architectural Light Surfaces
- **Lab White（建筑纯白主画布）** (`{colors.canvas-white}` — `#ffffff`)：桌面与移动端主背景、常驻左侧导航轨、移动端顶栏、清晰弹窗容器与极简留白画布。
- **Cool Off-White（冷调微灰白）** (`{colors.surface-offwhite}` — `#f5f6fa`)：浅色信息卡片与列表项默认基底，与纯白底拉开柔和理性的冷调层次。
- **Warm Concrete Off-White（暖灰白次面）** (`{colors.surface-warm-grey}` — `#f2f1ef`)：次级浅灰按钮、卡片悬停态与温和分区底色。
- **Soft Neutral Grey（极浅雾灰）** (`{colors.surface-soft-grey}` — `#f8f8f8`)：禁用输入态或极低权重说明块底色。
- **Architectural Concrete（清水混凝土浅灰）** (`{colors.surface-concrete}` — `#eeeeee`)：中性竖向结构带、未激活筛选胶囊、细分割线与次级信息带。
- **Cool Grey Panel（冷水泥面板）** (`{colors.surface-cool-grey}` — `#e6e8ed`)：高密度模块或图注区域的冷灰结构块。

### Carbon Dark Surfaces
- **Obsidian Footer（深碳黑底）** (`{colors.canvas-obsidian}` — `#101010`)：全站收尾页脚与极深展示章节底色。
- **Dark Chapter Canvas（暗灰主画布）** (`{colors.canvas-dark}` — `#191919`)：与亮白章节交替出现的深色对比区块、视频/媒体沉浸展示区与深色状态徽章底色。
- **Carbon Action Surface（炭黑核心按钮/导航块）** (`{colors.surface-carbon}` — `#262626`)：亮白页面上的主力深色按钮、激活筛选胶囊与品牌标志方块底色。
- **Dark Card Surface（暗色卡片面）** (`{colors.surface-dark-card}` — `#282828`)：暗色章节中的内容卡片与暗色输入框底色。
- **Carbon Hover（炭黑悬停态）** (`{colors.surface-carbon-hover}` — `#484848`)：`{colors.surface-carbon}` 按钮悬停提亮态。
- **Dark Subtle Item（暗底微亮行）** (`{colors.surface-dark-item}` — `rgba(255,255,255,0.06)`)：暗色列表项与工具条悬停铺底。
- **Modal Scrim（遮罩暗幕）** (`{colors.surface-scrim}` — `rgba(0,0,0,0.4)`)：弹窗与侧滑抽屉底层半透压暗。

### Text Inks, Borders & Semantic
- **Primary Ink（主炭黑墨字）** (`{colors.ink-primary}` — `#262626`)：浅色建筑画布上的主标题、正文、图标与高对比边框（比纯黑略柔和，对比度 `15.1:1`）。
- **Secondary Ink（次深灰正文）** (`{colors.ink-secondary}` — `#4d4d4d`)：浅色表面上的副标题、摘要正文与次级按钮文字（对比度 `7.5:1`–`8.4:1`）。
- **Muted Ink（浅底中性灰辅字）** (`{colors.ink-muted}` — `#787878`)：浅底日期、占位提示与辅助元数据（于 `#ffffff` 上对比度 `4.5:1`）。
- **On Dark（暗底纯白）** (`{colors.on-dark}` — `#ffffff`)：暗色区块标题、炭黑按钮文字与暗色卡片主文案。
- **Body Dark（暗底冷浅灰）** (`{colors.body-dark}` — `#d4d8dd`)：暗色界面长文与辅助说明（于 `#191919` 上对比度 `12.3:1`）。
- **Muted Dark（暗底灰元信息）** (`{colors.muted-dark}` — `#9b9b9b`)：深色页脚链接与低权重元信息（于 `#101010` 上对比度 `6.8:1`）。
- **Disabled Tokens**：`{colors.disabled-bg-light}`（`#b4b4b4` 浅色禁用按钮底）与 `{colors.disabled-text-dark}`（`#6e6e6e` 极低优先级暗底版权细字/禁用文）。
- **Hairline Borders**：浅底细线 `{colors.border-light}`（`#eeeeee`）、清晰灰线 `{colors.border-concrete}`（`#d2d2d2`）、输入边框 `{colors.border-mid}`（`#9b9b9b`）；暗底细线 `{colors.border-dark}`（`rgba(255,255,255,0.12)`）与强暗框 `{colors.border-dark-strong}`（`rgba(255,255,255,0.3)`）。
- **Semantic States**：错误 `{colors.error}`（`#f96f68`）、警告 `{colors.warning}`（`#f5a623`）、成功/正常 `{colors.success}`（`#48d2a0`）。

## Typography

### Font Family
系统采用**“宽体几何展示西文 + 现代新无衬线数据体 + 利落现代中文黑体”**的当代工业字排体系：
- **Novecento Sans Wide**（`Medium` / `DemiBold` / `Bold`）：宽扁规整的全大写几何展示体，承担巨型空心描边水印字、章节主英文大标与 90° 旋转竖排侧带标语。
- **Space Grotesk & Gilroy**（`Light` / `Medium` / `Bold` / `ExtraBold`）：兼具精密感与现代亲和力的几何/新无衬线字体，用于界面英文标头、分式计数器（`01 / 06`）、日期编码（`2026.12.01`）、微型角标与紧凑按钮。
- **HarmonyOS Sans SC / Source Han Sans SC**（`Regular` / `Bold` / `Black`）：中文标题与正文基底。相比传统方正黑体更干净、重心更现代、字怀更通透，与亮白工业画布及高对比黄色色块极为契合。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.hollow-watermark}` | 120px | 700 | 0.9 | 0.04em | 仅描边无填充的背景巨型空心英文水印（`1px` 细描边） |
| `{typography.display-hero}` | 72px | 700 | 0.95 | 0.03em | 首屏全大写几何展示主标题 |
| `{typography.display-cn}` | 48px | 900 | 1.15 | 0.02em | 页面级超粗中文大标题 |
| `{typography.section-en}` | 36px | 600 | 1.05 | 0.05em | 区块标题栏英文大标（常配中文副标与延伸细线） |
| `{typography.rail-vertical}` | 28px | 700 | 1 | 0.12em | 竖向黄色/浅灰结构带内的 90° 旋转大写标题 |
| `{typography.heading-lg}` | 28px | 700 | 1.3 | 0.02em | 区块中文主标题、弹窗主标题 |
| `{typography.counter-num}` | 24px | 500 | 1.1 | 0.04em | 大号分式序号与数据指标（如 `01 / 06`） |
| `{typography.heading-md}` | 20px | 700 | 1.35 | 0.01em | 卡片标题、二级栏目主标 |
| `{typography.heading-en}` | 18px | 700 | 1.25 | 0.04em | 英文小节标题与数据面板头部 |
| `{typography.body-strong}` | 16px | 700 | 1.5 | 0 | 列表行加粗标题、重点导语 |
| `{typography.body-md}` | 15px | 400 | 1.65 | 0 | 标准阅读正文、说明段落与输入框文字 |
| `{typography.button-lg}` | 15px | 700 | 1.2 | 0.04em | 主/次行动按钮与条纹大按钮文字 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 卡片摘要、次要说明文字 |
| `{typography.button-sm}` | 13px | 800 | 1.2 | 0.06em | 筛选胶囊、线框按钮与紧凑动作标签 |
| `{typography.meta-code}` | 13px | 500 | 1.3 | 0.06em | 日期（`2026.12.01`）、技术参数与编号前缀 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0 | 页脚文案、图注与辅助细则 |
| `{typography.micro-tag}` | 11px | 800 | 1.2 | 0.1em | `NEW`、`LIVE`、状态微标与侧轨微字 |

### Principles
1. **空心与实心字形交替制造空间层次**：将背景装饰字做成 `color: transparent; -webkit-text-stroke: 1px #d2d2d2` 的空心线框字，前景再用极黑实心粗体压住，在不增加色块重量的前提下创造极强平面纵深。
2. **水平 + 垂直正交排印**：善用 `writing-mode: vertical-rl` 或 `-90deg` 旋转将章节英文标签嵌入竖向色带中，与横向正文构成利落的瑞士网格正交关系。
3. **等宽对齐数字**：计数器、版本号、日期统一开启 `font-variant-numeric: tabular-nums`，保证数字切换或滚动时纹丝不动。

### Note on Font Substitutes
商业授权字体（`Novecento Sans Wide`、`Gilroy`）在通用 Web 项目中可无缝替换为以下免费开源方案：
- **`Space Grotesk` (500 / 700)**：直接来自 Google Fonts，同时胜任英文展示、数据与 UI 标签，极具现代工业硬件气质。
- **`Montserrat` (600 / 700 / 800)** 或 **`Syne` (700)**：开启全大写与宽字距，替代 `Novecento Sans Wide` 制作宽体标题与空心描边水印字。
- **`Plus Jakarta Sans` (500 / 700 / 800)**：几何圆润干净，完美替代 `Gilroy` 用于胶囊标签与数字计数。
- **中文基底**：直接使用 **HarmonyOS Sans SC**（免费商用）或 Google Fonts **Noto Sans SC (400 / 700 / 900)**。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 精细微调）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.rail}` (52px 桌面端窄幅常驻左侧图标轨) · `{spacing.section}` (96px 区块垂直间距)。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面结构、章节数量与滚动方式由目标产品自身内容决定；本设计系统提供极具辨识度的通用空间框架：
  - **可选极窄左侧导航轨（`{spacing.rail}` 46px–56px）**：桌面端可将顶部导航转化为贴靠屏幕左缘的纯白极窄垂直轨——顶部放实心黑底方形品牌标，中段放垂直图标锚点（选中态加粗纯黑高亮），底部放工具开关与一个醒目的竖向黑色胶囊主 CTA。若产品更适合常规顶栏，也可直接采用纯白/碳黑水平顶栏。
  - **亮暗交替的章节节律**：页面主体以大面积亮白 `{colors.canvas-white}` / 浅灰 `{colors.surface-offwhite}` 承载核心阅读与展示，在需要强调媒体、视频或高对比沉浸体验的区块切入整幅暗炭黑 `{colors.canvas-dark}`，形成强烈明暗呼吸感。
  - **带竖向色带的非对称分栏**：重要区块可在左侧或右侧嵌入一条通高 `48px–72px` 的亮黄 `{colors.brand-yellow}` 或浅灰 `{colors.surface-concrete}` 竖向结构带，右侧衔接 12 列主内容区（最大宽 `1280px–1360px`），瞬间建立鲜明的工业产品画册质感。

### Whitespace Philosophy
本系统的留白是**“高明度画廊与无尘实验室式的极净留白”**。亮白底色并非空无一物，而是允许超大号核心标题、清晰摄影/产品图或数据模块在纯净空间里获得极高视觉权重，所有辅助线条与警示色块像精密卡尺一样卡在边界与角落。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 纯净平涂面 | 无投影、无多余渐变，靠纯白/浅灰/碳黑/亮黄的明度切块区隔 | 主画布、亮暗交替章节、竖向结构带、媒体网格 |
| 1 — `1px` 精密制图线 | `1px solid {colors.border-light}` / `{colors.border-concrete}` / `{colors.border-dark}` | 列表分割线、标题延伸线、卡片外框、输入框内描边（`inset 0 0 0 1px`） |
| 2 — 纹理与空心字景深 | 极淡 `+` 十字点阵、地形等高线、空心描边水印字、45° 警戒斜纹 | 区块背景层次、抽屉顶栏、条纹按钮表面 |
| 3 — 浮层弹窗投影 | `box-shadow: 0 10px 24px rgba(0,0,0,0.25)` 或 `0 0 24px rgba(0,0,0,0.5)` + `{colors.surface-scrim}` 底层压暗 | 居中模态弹窗 `{component.dialog-card-light}`、侧滑菜单与轻量提示框 |

普通卡片与区块默认**零外部投影**；视觉深度主要来自高对比明度翻转、叠加图形纹样与精细的 `1px` 内描边。

### Decorative Depth
以下工业制图纹样应克制使用（单屏建议不超过 2 种，低透明度不干扰正文）：
- **斜向警戒与细斜纹（Diagonal Caution Hatch）**：用于抽屉顶栏、条纹 CTA 按钮底纹、暗色筛选条与移动端底部装饰条，45° 等距细斜线自带强烈工程机械气质。
- **地形等高线与 `+` 十字定位网格**：在亮白或亮黄竖带上铺设极低透明度的等高线线条或稀疏 `+` 注册十字，呼应精密测绘与 CAD 图纸。
- **刻度圆盘准星（Tick-Mark Dial）**：在暗色展示章节背景中置入极细旋转刻度圆环，强化仪器观测感。
- **3 色 CMY 校准边条与微点阵**：在标题栏或区块角落放一条 `2px` 宽的青/品红/黄短色标或 `6×2` 极小圆点矩阵，作为画龙点睛的硬件印刷细节。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 绝对主力：页面区块、亮/暗卡片、竖向黄/灰结构带、条纹 CTA、列表、媒体框、状态角标、进度条 |
| `{rounded.xs}` | 2px | 移动端极紧凑微按钮倒角 |
| `{rounded.sm}` | 4px | 通用表单按钮（炭黑/电光绿/浅灰）、输入框、Cookie/底部提示按钮 |
| `{rounded.md}` | 8px | 轻量提示条（Toast）与小型弹出浮层 |
| `{rounded.lg}` | 12px | 居中独立模态弹窗容器（与锐角主页面形成清晰浮层区隔） |
| `{rounded.full}` | 9999px | 精选交互胶囊（筛选器、切换条、高亮圆角按钮、缩放指示）与 `50%` 正圆翻页箭头 |

几何节奏：**“锐利 `0px` 建筑主体 + `4px` 精准表单件 + `9999px` 灵动胶囊/圆钮”**，既保持极硬朗的工业秩序，又在高频触控点上提供友好的点击区分度。

### Hardware-Manual Micro-Motifs
- **标题栏斜箭锁字（Section Title Lockup）**：左侧小型实心黑/黄斜角箭头方块 + 中间上下叠排的“全大写英文主标 + 中文副标” + 右侧一直延伸到边缘的 `1px` `{colors.border-concrete}` 水平细线。
- **左侧亮黄粗竖条**：暗色条纹按钮或重点摘要左侧加 `4px–6px` 实心 `{colors.brand-yellow}` 边条。
- **L 形转角括号**：重要展示卡或状态窗的角落用极细 `L` 形直角线段框住，强化工业封装感。
- **反色混合模式抬头**：独立弹窗顶栏可选 `mix-blend-mode: difference` 与极简几何底纹，营造高冷科技感。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——工业/硬件摄影、产品 UI 界面、3D 渲染、架构示意图、摄影作品集或纯排版均可高度适配。
- 媒体卡片与视频帧默认采用锐利 `{rounded.none}`（`0px`）与规整 `16:9` 比例；首屏主图底部可使用平滑白色渐隐融入 `{colors.canvas-white}`，实现“无界画册”过渡。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意网站、产品文档或应用界面。

### Buttons

**`button-carbon-primary`** + **`button-carbon-hover`** — 炭黑主力按钮
- 默认背景 `{colors.surface-carbon}`，悬停提亮至 `{colors.surface-carbon-hover}`，文字 `{colors.on-dark}`，字体 `{typography.button-lg}`，内边距 `12px 24px`，高度 `44px`，圆角 `{rounded.sm}`（`4px`）。
- 亮白页面上最稳健通用的主力确认按钮。

**`button-yellow-primary`** — 工程黄锐角主按钮
- 背景 `{colors.brand-yellow}`，文字 `{colors.on-yellow}`，字体 `{typography.button-lg}`，内边距 `12px 24px`，高度 `46px`，圆角 `{rounded.none}`（`0px`）。
- 用于高优先级行动区块、侧边展开块或强视觉引导按钮。

**`button-yellow-pill`** — 工程黄高亮胶囊按钮
- 背景 `{colors.brand-yellow}`，文字 `{colors.on-yellow}`，字体 `{typography.button-lg}`，内边距 `10px 26px`，高度 `42px`，圆角 `{rounded.full}`（`9999px`）。
- 用于阅读、启动或精选卡片中的醒目主动作入口。

**`button-volt-dark`** — 暗色电光黄绿主按钮（暗色主题可选）
- 背景 `{colors.accent-volt}`，文字 `{colors.on-yellow}`，字体 `{typography.button-lg}`，高度 `44px`，圆角 `{rounded.sm}`（`4px`），适合纯暗黑工具界面。

**`button-secondary-light`** — 浅暖灰次级按钮
- 背景 `{colors.surface-warm-grey}`，文字 `{colors.ink-secondary}`，字体 `{typography.button-lg}`，高度 `44px`，圆角 `{rounded.sm}`（`4px`），搭配 `1px solid {colors.border-concrete}` 描边。

**`button-striped-cta`** — 斜纹暗色工业大按钮
- 背景 `{colors.canvas-dark}`（叠加低对比 45° 斜纹底纹），左侧配 `4px–6px` 实心 `{colors.brand-yellow}` 强调竖条，文字 `{colors.on-dark}`，高度 `48px`，圆角 `{rounded.none}`。
- 用于“查看更多 / 探索全部”等章节末尾高辨识度跳转按钮。

**`button-outline-dark`** — 暗底锐利线框按钮
- 背景透明，描边 `1px solid {colors.border-dark-strong}`，文字 `{colors.on-dark}`，字体 `{typography.button-sm}`，高度 `40px`，圆角 `{rounded.sm}`（`4px`）。

**`circle-arrow-control`** — 正圆轮播翻页箭钮
- 背景 `{colors.canvas-white}`，图标 `{colors.ink-primary}`，尺寸 `40×40px`，圆角 `{rounded.full}`，用于暗色或大图展示区的上一项/下一项切换。

### Switchers, Filters & Inputs

**`pill-switcher-default`** / **`pill-switcher-active`** / **`pill-switcher-yellow`** — 高对比筛选胶囊组
- 高度 `36px`，内边距 `8px 18px`，字体 `{typography.button-sm}`，圆角 `{rounded.full}`。
- 浅色底默认态为 `{colors.surface-concrete}` 配 `{colors.ink-primary}`；选中态翻转为炭黑 `{colors.surface-carbon}` 配纯白字，或在重点专题中翻转为 `{colors.brand-yellow}` 配纯黑字。

**`text-input-light`** — 浅色精密输入框
- 背景 `{colors.canvas-white}`，文字 `{colors.ink-primary}`，内描边 `inset 0 0 0 1px {colors.border-mid}`，字体 `{typography.body-md}`，高度 `44px`，圆角 `{rounded.sm}`（`4px`）；聚焦态描边切为 `1.5px solid {colors.ink-primary}`。

**`text-input-dark`** — 暗色精密输入框
- 背景 `{colors.surface-dark-card}`，文字 `{colors.on-dark}`，内描边 `inset 0 0 0 1px {colors.border-dark}`，高度 `44px`，圆角 `{rounded.sm}`（`4px`）；聚焦态描边切为 `1.5px solid {colors.brand-yellow}`。

### Structural Headers, Ribbons & Cards

**`section-title-bar`** — 斜箭双语章节头
- 左侧实心黑/黄斜角图标块 + 中间 `{typography.section-en}` 全大写英文与中文副标 + 右侧贯穿至容器边缘的 `1px solid {colors.border-concrete}` 水平细线，圆角 `{rounded.none}`。

**`vertical-ribbon-yellow`** + **`vertical-ribbon-concrete`** — 通高竖向结构色带
- 分别为亮黄 `{colors.brand-yellow}`（配纯黑字与极淡等高线暗纹）与浅水泥灰 `{colors.surface-concrete}`（配炭黑字），宽 `48px–72px`，内嵌 `{typography.rail-vertical}` 90° 旋转全大写英文标语，圆角 `{rounded.none}`。

**`card-lab-light`** — 浅灰实验室平面卡
- 背景 `{colors.surface-offwhite}`，文字 `{colors.ink-primary}`，描边 `1px solid {colors.border-light}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.none}`，边角可选点缀 `3px` CMY 校准短条。

**`card-carbon-dark`** — 碳黑沉浸信息卡
- 背景 `{colors.surface-dark-card}`，文字 `{colors.on-dark}`（正文 `{colors.body-dark}`），描边 `1px solid {colors.border-dark}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.none}`。

**`dialog-card-light`** — 亮白独立模态弹窗
- 背景 `{colors.canvas-white}`，文字 `{colors.ink-primary}`，内边距 `28px`，圆角 `{rounded.lg}`（`12px`），阴影 `0 10px 24px rgba(0,0,0,0.25)`，顶部可配细斜纹标头条。

**`list-row-light`** — 极简细线列表行
- 透明底，文字 `{colors.ink-primary}`，字体 `{typography.body-strong}`，内边距 `16px 0`，底边 `1px solid {colors.border-concrete}`，圆角 `{rounded.none}`，悬停背景微亮至 `{colors.surface-warm-grey}` 或左侧亮起黄色指示块。

### Indicators, Navigation & Footer

**`progress-bar-yellow`** — 工程黄锐角进度条
- 实心 `{colors.brand-yellow}`，高度 `4px`，圆角 `{rounded.none}`，支持桌面端沿左侧垂直铺展、移动端切换为底部横向铺展。

**`badge-yellow-tag`** + **`badge-status-dark`** — 工业警示角标与状态微标
- 字体 `{typography.micro-tag}`，圆角 `{rounded.none}`，内边距 `3px 8px`。前者采用黄底黑字（用于 `NEW` / `HOT` / 重点标），后者采用黑底黄字（用于 `[REC]` / `LIVE` / 状态码）。

**`side-nav-rail`** — 桌面端极窄左侧纯白导航轨
- 背景 `{colors.canvas-white}`，宽度 `{spacing.rail}`（`46px–56px`），右缘 `1px solid {colors.border-light}`，圆角 `{rounded.none}`。顶部实心黑色品牌方块，中部垂直图标导航，底部功能图标 + 竖向黑色胶囊 CTA。

**`mobile-top-header`** — 移动端纯白固定顶栏
- 背景 `{colors.canvas-white}`，文字 `{colors.ink-primary}`，高度 `54px`，底边 `1px solid {colors.border-light}`，圆角 `{rounded.none}`。左置品牌标志，右置灰方图标按钮、黑色主 CTA 与三道杠菜单键。

**`footer-section`** — 深碳黑稳重页脚
- 背景 `{colors.canvas-obsidian}`，文字 `{colors.muted-dark}`（最低权重细则可用 `{colors.disabled-text-dark}`），字体 `{typography.caption-sm}`，内边距 `48px 32px`，圆角 `{rounded.none}`，底部移动端可叠加暗斜纹背景。

## Do's and Don'ts

### Do
- **坚持“纯视觉赋能、绝不干涉内容”**：只复用本规范的亮白/碳黑/工程黄体系、网格与硬件说明书纹样；页面栏目、文案口吻与视觉资产必须完全围绕目标产品自身设计。
- **大胆拥抱亮白主画布与碳黑高反差**：让 70% 以上的阅读与展示面保持明亮清爽的纯白/浅灰，仅在核心媒体区与页脚切入碳黑，让工程黄 `{colors.brand-yellow}` 的每一次出现都极具冲击力。
- **维持“锐角主体 + 精选胶囊”的形态纪律**：卡片、色带、列表、进度条保持 `{rounded.none}`（`0px`），高频筛选与重点交互才启用 `{rounded.full}` 胶囊和正圆箭头。
- **善用正交排印与空心描边字**：通过 `writing-mode` 竖向色带与描边空心水印字，用极简平面手法制造强烈的当代工业设计辨识度。
- **在所有亮黄与电光绿底色上强制纯黑字**：`{colors.on-yellow}`（`#000000`）是不可妥协的高对比底线。

### Don't
- **严禁强行植入无关的工业游戏/科幻剧情设定**：不要给普通产品、个人主页或软件官网编造“管理员”“集成工业产线”“角色档案”“塔卫二/开拓计划”或强加二次元立绘。
- **不要在亮白底面上直接用 `#ffd800` 写小号正文**：高明度亮黄在白底上对比度极低；白底强调文字请改用炭黑底反白黄字（`{component.badge-status-dark}`）或较深的 `{colors.brand-yellow-deep}` 仅作粗饰。
- **不要把全屏涂成刺眼的纯黄色块**：工程黄是锚点色与色带色，面积通常控制在单屏 `5%–15%` 以内。
- **不要给平面卡片加柔和彩色光晕或毛玻璃大圆角**：这套风格的魅力在于利落的平面印刷感与高对比清晰边缘，避免向柔和奇幻风或赛博霓虹漂移。
- **不要滥用过多装饰纹样**：单屏内等高线、斜纹、CMY 校准条与 `+` 网格只选 1–2 项点缀即可，过度堆砌会破坏无尘实验室般的极简秩序。

## Responsive Behavior

### Breakpoints

| Name | Width / Condition | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 内容容器上限 `1360px`，保留 `{spacing.rail}` 左侧常驻纯白轨与通高竖向黄/灰结构带 |
| desktop | `1280px–1599px` | 默认桌面布局：左导航轨 + 亮暗交替主内容区 + 3–4 列锐角卡片网格 |
| laptop | `1024px–1279px` | 栅格槽宽收紧至 `16px–20px`，大号展示字与空心水印字按比例微缩 |
| tablet | `768px–1023px` | 左侧导航轨切换为 `{component.mobile-top-header}` 顶栏；通高竖向结构带转为水平顶部黄/灰标题条 |
| mobile | `<= 767px`（含 `@media(orientation:portrait)`） | 固定 `54px` 白色顶栏，单列流式排布，进度条由左侧竖向转为底部横向；`{typography.display-hero}` 缩至 `36px–44px`，区块间距从 `{spacing.section}`（96px）收紧至 `48px`；弹窗按钮圆角由 `4px` 收紧至 `{rounded.xs}`（`2px`）或全宽堆叠 |

### Touch Targets
- 所有主/次按钮高度维持 `42px–48px`，输入框高度 `44px`，筛选胶囊高 `36px`（配合外围间距确保 `>= 44px` 有效点击热区），正圆翻页箭头 `40×40px`，移动端顶栏高度 `54px`、底部单栏主按钮全宽铺展，完整满足触控规范。
- 精细悬停态（如 `{component.button-carbon-hover}`、列表行高亮与图标位移）须包裹在 `@media(any-hover:hover)` 内，避免触屏粘滞悬停。

### Collapsing Strategy
- **左侧常驻轨 → 顶部白条**：`1024px` 以下隐藏 `{component.side-nav-rail}`，切换为 `{component.mobile-top-header}`（左标 + 右图标/主按钮/三道杠抽屉）。
- **竖向旋转色带 → 水平色带**：桌面端通高左侧 `{component.vertical-ribbon-yellow}` 在窄屏转为贴顶水平黄色通栏，文字回正为横向排布，避免挤压正文宽度。
- **底部横向提示条 → 纵向堆叠**：如通知栏/隐私横幅在竖屏下由左右双栏自动折为纵向堆叠并放大确认按钮为全宽。
- **多列媒体与卡片网格**：桌面 3–4 列依次收至平板 2 列、手机 1 列（或带底部斜纹进度指示的横向滑动卡片）。

### Image & Media Behavior
- 主视觉大图底部在亮白模式下统一通过白色渐隐（`linear-gradient(180deg, transparent, #ffffff)`）自然衔接正文，窄屏调整裁切重心保证主体不偏离。
- 卡片缩略图严格保持 `16:9` 或 `1:1` 几何比例与 `0px` 锐角，不因断点缩放变形。

## Iteration Guide

1. **先确定产品自身的内容结构，再应用本视觉系统**：严禁为了让页面“像终末地”而强行编造无关板块或虚构工业叙事。
2. **严格引用 Frontmatter Token**：在代码与评审中直接使用 `{colors.brand-yellow}`、`{colors.canvas-white}`、`{colors.surface-carbon}`、`{component.button-carbon-primary}` 等标准键名。
3. **修改后运行一致性检查**：执行 `npx @google/design.md lint DESIGN-endfield.md`（或等价脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **控制工程黄面积占比**：将 `{colors.brand-yellow}` 聚焦在竖向结构带、关键 CTA、进度条与少量角标上，保持高明度画廊般的冷静克制。
5. **状态变体独立成项**：参照 `{component.button-carbon-primary}` / `{component.button-carbon-hover}` 与 `{component.pill-switcher-default}` / `{component.pill-switcher-active}`，将新增状态显式写入 YAML `components`。
6. **区分亮暗两套主按钮逻辑**：亮白画布优先采用炭黑主按钮 `{component.button-carbon-primary}` 配亮黄锚点；暗炭画布优先采用亮黄 `{component.button-yellow-primary}` 或电光绿 `{component.button-volt-dark}` 配纯黑字。

## Known Gaps

- **暗色主题下全量组件镜像表**：当前组件列表以“亮白主画布 + 局部暗黑对比区”为主，已提供 `{colors.canvas-dark}`、`{colors.surface-dark-card}`、`{colors.surface-dark-item}` 与 `{colors.accent-volt}` 等完整暗色 Token，若构建全暗黑后台界面可据此镜像扩展其余表单与列表变体。
- **复杂工程图表与节点连线规范**：虽然本风格极具工程蓝图气质，但文档聚焦通用 Web UI，未展开流程图节点、多折线仪表盘或 CAD 级画布交互的细粒度规范。
- **商业字体替换边界**：`Novecento Sans Wide` 与 `Gilroy` 为商业授权字体，公开 Web 项目请使用开源替代组合（`Space Grotesk` + `Montserrat` / `Plus Jakarta Sans` + `HarmonyOS Sans SC` / `Noto Sans SC`）。
- **细微动效曲线参数**：文档规定了干脆、无多余回弹的机械位移与进度条切换方向，但尚未量化各微交互的精确时间函数。
