---
version: alpha
name: BlueArchive-style-design-system
description: |
  A content-agnostic, daylight sky-blue & slanted-parallelogram UI design system ("Flat Design 2.0 / Modern Youth Digital-Pop") distilled from the visual language of Blue Archive and its official web ecosystem. Anchored by crisp sunlit white and faceted ice-grey canvases (`#ffffff`, `#f4f8fc`, `#eaf2fb`), calm academic navy-slate ink (`#263952`, `#142136`), and luminous sky-azure (`#128afa`, `#1ea7fd`, `#0c72d6`), the system injects unmistakable kinetic momentum through uniformly slanted parallelograms (`skewX(-12deg)` with counter-skewed upright content), energetic confirm yellow (`#ffe135`), and friendly pop rose-pink (`#fb8e9c`, `#cc3d60`). Depth is achieved via Flat 2.0 translucency (`rgba(255,255,255,0.92)` frosted cards, dark slate translucent headers/overlays `#1a2330`), ultra-low-contrast faceted equilateral triangle mosaics, diagonal `///` hatch dividers, notched top-left card bevels, thin concentric orbital rings, and crisp sky-tinted drop shadows. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  azure-brand: "#128afa"
  azure-action: "#0c72d6"
  azure-sky: "#1ea7fd"
  azure-hover: "#4db8ff"
  azure-tint: "#e3f3ff"
  azure-checker: "#78d6ff"
  action-yellow: "#ffe135"
  action-yellow-hover: "#ffea66"
  rose-pastel: "#fb8e9c"
  rose-action: "#cc3d60"
  canvas-white: "#ffffff"
  surface-ice: "#f4f8fc"
  surface-sky-pale: "#eaf2fb"
  surface-mosaic-grey: "#e2ecf6"
  surface-frosted-white: "rgba(255,255,255,0.92)"
  surface-slate-dark: "#1a2330"
  surface-slate-card: "#243142"
  surface-nav-glass: "rgba(22,31,44,0.88)"
  surface-overlay-dark: "rgba(20,28,39,0.82)"
  navy-deep: "#142136"
  navy-ink: "#263952"
  slate-body: "#4a5e78"
  slate-muted: "#5e718a"
  on-dark: "#ffffff"
  on-dark-muted: "#b8c7d9"
  border-sky: "#c8dff5"
  border-hairline: "rgba(38,57,82,0.14)"
  border-dark: "rgba(255,255,255,0.16)"
  shadow-sky: "rgba(31,47,70,0.12)"
  error: "#e0485a"
  success: "#1da875"

typography:
  display-outline:
    fontFamily: FuturaPT-Bold
    fontSize: 64px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 0.04em
  display-hero:
    fontFamily: FuturaPT-Bold
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0.03em
  heading-xl:
    fontFamily: Noto Sans SC
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.02em
  heading-lg:
    fontFamily: Noto Sans SC
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: 0.02em
  heading-md:
    fontFamily: Noto Sans SC
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0.01em
  eyebrow-slash:
    fontFamily: FuturaPT-Medium
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.1em
  nav-primary:
    fontFamily: FuturaPT-Bold
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.06em
  nav-sub:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.04em
  body-strong:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: Noto Sans SC
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0
  body-sm:
    fontFamily: Noto Sans SC
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  counter-num:
    fontFamily: FuturaPT-Bold
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0.05em
  button-lg:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  button-sm:
    fontFamily: FuturaPT-Bold
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.06em
  badge-sm:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  caption-sm:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.02em

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 10px
  lg: 14px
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
  button-skew-yellow:
    backgroundColor: "{colors.action-yellow}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-skew-yellow-hover:
    backgroundColor: "{colors.action-yellow-hover}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-skew-azure:
    backgroundColor: "{colors.azure-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-skew-white:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 26px
    height: 46px
  button-skew-rose:
    backgroundColor: "{colors.rose-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 10px 22px
    height: 42px
  button-pill-outline:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 40px
  icon-circle-utility:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.navy-ink}"
    rounded: "{rounded.full}"
    size: 40px
  tab-skew-default:
    backgroundColor: "{colors.surface-sky-pale}"
    textColor: "{colors.slate-body}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xs}"
    padding: 8px 20px
    height: 38px
  tab-skew-active:
    backgroundColor: "{colors.azure-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xs}"
    padding: 8px 20px
    height: 38px
  text-input-sky:
    backgroundColor: "{colors.surface-ice}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 14px
    height: 44px
  card-frosted-bevel:
    backgroundColor: "{colors.surface-frosted-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  card-header-azure:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px
  card-header-bar:
    backgroundColor: "{colors.azure-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.none}"
    padding: 10px 16px
  card-checker-sky:
    backgroundColor: "{colors.azure-checker}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    padding: 18px
  panel-dark-tablet:
    backgroundColor: "{colors.surface-overlay-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 28px
  panel-rose-message:
    backgroundColor: "{colors.rose-pastel}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  divider-hatch-cyan:
    backgroundColor: "{colors.azure-sky}"
    rounded: "{rounded.none}"
    height: 6px
  badge-sky-pill:
    backgroundColor: "{colors.azure-sky}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.full}"
    padding: 3px 12px
  badge-rose-tag:
    backgroundColor: "{colors.rose-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  primary-nav-light:
    backgroundColor: "{colors.surface-frosted-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    height: 64px
  primary-nav-dark:
    backgroundColor: "{colors.surface-nav-glass}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    height: 64px
  mobile-card-drawer:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    padding: 16px
  footer-section:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.slate-body}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 40px 32px
---

## Overview

这是一套提炼自《蔚蓝档案》（Blue Archive）官方多端网页与界面美学的**通用晴空蓝白 × 倾斜平行四边形现代 UI 设计系统（Flat Design 2.0 / Modern Youth Digital-Pop）**。它在明朗通透的晴空白底上，通过**统一斜率的倾斜平行四边形几何、低对比度三角晶面纹理、干净的蔚蓝与高能确认黄撞色**，营造出极具速度感、青春秩序感与高科技数字平板质感的视觉语言。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取蓝白晴空色彩体系、统一倾斜平行四边形语法、三角晶面底纹、斜杠分割线与通用组件形态**，**绝不干预或规定目标产品的业务领域、页面栏目、文案语气或视觉素材**。无论是校园/教育产品、效率工具、科技品牌主页、开发文档还是个人作品集，所有内容架构与真实文案都必须 100% 服务于目标产品本身，严禁强行植入学院、学生档案、光环、MomoTalk、基沃托斯或二次元角色立绘等无关题材。

整套系统奉行**“Flat Design 2.0（轻拟物扁平）”**原则：拒绝厚重的纯黑阴影与繁复拟物金属，转而使用高不透明度磨砂白面板（`{colors.surface-frosted-white}`）、微幅线性光泽渐变与极其轻盈的冷海蓝阴影（`{colors.shadow-sky}`）。当需要展现强交互驱动力或重点视觉切换时，系统用**高能亮黄**（`{colors.action-yellow}`）承担核心行动按钮、用**蔚蓝**（`{colors.azure-action}` / `{colors.azure-sky}`）统领常规系统秩序、用**潮流柔粉/玫红**（`{colors.rose-pastel}` / `{colors.rose-action}`）打破理性冷调并点亮消息或精选节点，让用户一眼就能建立清晰的操作直觉。

**核心特征（Key Characteristics）：**
- **统一斜率的倾斜平行四边形（Dynamic Slant）**：按钮、标签页、状态条与重点卡片普遍采用 `transform: skewX(-10deg ~ -14deg)` 倾斜外形（内部文字反向 `skewX(+10deg ~ +14deg)` 保持端正易读），配 `4px–6px` 微圆角，打破 90° 直角矩形的沉闷，赋予界面前倾的速度感。
- **晴空蓝白主调 × 黄粉语义驱动**：以纯净晴空白与冰蓝灰承载 80% 视觉呼吸空间，用“蔚蓝 = 系统秩序、明黄 = 核心推进、柔粉/玫红 = 特殊高亮/沟通”的三色直觉降低认知成本。
- **低对比度三角晶面与斜杠微质感**：纯色按钮与画布绝非单调死板，内部常隐约铺设极低透明度的等边三角形马赛克纹路，模块间以清脆的 `///` 斜线带与极细同心圆环分割。
- **轻透悬浮白卡与顶角切边**：信息卡片采用高透磨砂白底 + 左上角深蓝灰小斜切角标 + 标题左侧亮蓝竖条，既有科技终端的干练，又不失清新亲和。
- **干脆轻弹的动效节奏**：按钮微缩按压反馈、轻阻尼回弹弹窗与斜向马赛克/切面转场，让每一次交互都爽快利落。

## Colors

> **风格提取来源：** 综合实测提取自 `bluearchive-cn.com`（中文站 5 屏三角马赛克交互与蓝白体系）、`bluearchive.jp`（日文站多子页、Typekit 字体栈、暗蓝透顶栏、左上切角白卡与移动端蓝白棋盘格）以及经典 Flat 2.0 按钮三色体系，已剥离全部游戏专有命名，仅保留纯通用语义色板。

### Sky Azure & Brand Blues
- **Brand Azure（标志蔚蓝）** (`{colors.azure-brand}` — `#128afa`)：品牌主识别色，用于大号空心描边展示字、同心圆环装饰、激活导航指示与高亮边线。
- **Action Azure（高对比行动蓝）** (`{colors.azure-action}` — `#0c72d6`)：白字实心主按钮、激活倾斜标签与卡片顶部纯蓝标题栏的专用深蔚蓝（与 `#ffffff` 对比度 `4.69:1`，兼顾高饱和晴空感与 AA 可读性）。
- **Bright Sky Cyan（亮晴空天蓝）** (`{colors.azure-sky}` — `#1ea7fd`)：亮天蓝微标、斜杠分割线 `///`、标题左侧竖条与深墨字高亮标签（与 `{colors.navy-deep}` 对比度 `6.1:1`）。
- **Azure Hover（悬停晴空蓝）** (`{colors.azure-hover}` — `#4db8ff`)：链接、线框图标与辅助交互元素的悬停提亮态。
- **Soft Sky Tint（极浅天蓝晕）** (`{colors.azure-tint}` — `#e3f3ff`)：卡片选中微铺底与轻提示背景。
- **Checker Sky（棋盘格冰天蓝）** (`{colors.azure-checker}` — `#78d6ff`)：移动端或列表区与纯白交替排布的清爽亮天蓝卡片面（强制配 `{colors.navy-deep}` 深墨字，对比度 `8.9:1`）。

### Action Yellow & Pop Rose Accents
- **Action Yellow（高能确认黄）** (`{colors.action-yellow}` — `#ffe135`)：最具操作驱动力的核心确认/主行动按钮底色、装饰三角线框与手写体点缀色（配 `{colors.navy-deep}` 对比度 `12.1:1`），悬停提亮至 `{colors.action-yellow-hover}`（`#ffea66`）。
- **Pastel Rose（柔粉沟通色）** (`{colors.rose-pastel}` — `#fb8e9c`)：温和明快的柔粉色，用于轻消息条、通知面板或打破蓝白冷调的温馨点缀（配 `{colors.navy-deep}` 对比度 `6.8:1`）。
- **Pop Rose Action（高对比玫红）** (`{colors.rose-action}` — `#cc3d60`)：用于需要纯白文字的精选按钮、重要角标与特殊入口（与 `#ffffff` 对比度 `4.74:1`）。

### Daylight White & Translucent Slate Surfaces
- **Daylight White（晴空纯白）** (`{colors.canvas-white}` — `#ffffff`)：主画布、清爽页脚、白色主卡片与移动端叠卡抽屉基底。
- **Ice Surface（冰白微蓝面）** (`{colors.surface-ice}` — `#f4f8fc`)：输入框与次级浅色阅读区域底面。
- **Pale Sky Surface（浅天蓝次面）** (`{colors.surface-sky-pale}` — `#eaf2fb`)：未激活倾斜标签、列表交替行与辅助色带。
- **Faceted Mosaic Grey（三角晶面浅灰蓝）** (`{colors.surface-mosaic-grey}` — `#e2ecf6`)：背景等边三角形马赛克拼接的微对比填色。
- **Frosted White（高透磨砂白）** (`{colors.surface-frosted-white}` — `rgba(255,255,255,0.92)`)：悬浮于图片或天蓝底纹之上的透明感主内容卡与浅色顶栏，配合 `backdrop-filter: blur(12px)`。
- **Dark Slate Tablet（暗蓝灰平板底）** (`{colors.surface-slate-dark}` — `#1a2330`)：用于深色媒体轮播带、暗色对比区与卡片左上角斜切装饰块，次级暗卡层用 `{colors.surface-slate-card}`（`#243142`）。
- **Dark Translucent Header & Overlay**：`{colors.surface-nav-glass}`（`rgba(22,31,44,0.88)` 深色半透固定顶栏）与 `{colors.surface-overlay-dark}`（`rgba(20,28,39,0.82)` 暗色双栏浮窗面板）。

### Navy Inks, Borders & Semantic
- **Deep Navy（深海靛黑）** (`{colors.navy-deep}` — `#142136`)：亮黄、亮天蓝与柔粉底色上的高对比文字墨色。
- **Academic Navy Ink（学院深蓝墨字）** (`{colors.navy-ink}` — `#263952`)：晴空白底上的主标题、正文核心与图标色（对比度 `11.5:1`）。
- **Slate Body（蓝灰常规正文）** (`{colors.slate-body}` — `#4a5e78`)：长文阅读段落、页脚链接与常规说明（对比度 `6.5:1`）。
- **Slate Muted（蓝灰浅辅字）** (`{colors.slate-muted}` — `#5e718a`)：时间戳、辅助注释与次要元信息（于 `#ffffff` 上对比度 `4.88:1`）。
- **On Dark**：暗色浮层主白字 `{colors.on-dark}`（`#ffffff`）与次要浅蓝灰 `{colors.on-dark-muted}`（`#b8c7d9`）。
- **Borders & Shadows**：浅蓝边框 `{colors.border-sky}`（`#c8dff5`）、浅面细线 `{colors.border-hairline}`（`rgba(38,57,82,0.14)`）、暗面细线 `{colors.border-dark}`（`rgba(255,255,255,0.16)`）、冷海蓝轻投影 `{colors.shadow-sky}`（`rgba(31,47,70,0.12)`）。
- **Semantic Feedback**：告警/错误 `{colors.error}`（`#e0485a`）、完成/正常 `{colors.success}`（`#1da875`）。

## Typography

### Font Family
系统采用**“几何先锋西文（Futura PT）+ 干净现代黑体（Noto Sans / Source Han Sans）”**的杂志化排印架构：
- **Futura PT**（`Medium` / `Bold`）：经典几何无衬线体，圆弧饱满、锐角干脆，用于全大写英文大标题、空心描边字、倾斜数字计数（`01 / 05`）、导航主标签与 `///` 斜杠眉标。
- **Noto Sans SC / Source Han Sans**（`Regular` / `Medium` / `Bold`）：中文标题、正文、按钮与卡片说明的统一字体，字面宽敞现代，在中高密度面板与小屏设备上都能保持极佳扫描效率。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-outline}` | 64px | 700 | 0.95 | 0.04em | 蔚蓝描边空心装饰大字（`color: transparent; -webkit-text-stroke: 1.5px`） |
| `{typography.display-hero}` | 48px | 700 | 1.1 | 0.03em | 首屏与大章节几何展示主标题 |
| `{typography.heading-xl}` | 32px | 700 | 1.25 | 0.02em | 页面级中文主标题 |
| `{typography.counter-num}` | 24px | 700 | 1.1 | 0.05em | 角落大号分式页码（`01 / 05`）与数据读数 |
| `{typography.heading-lg}` | 22px | 700 | 1.35 | 0.02em | 区块大标题、浮窗面板标题 |
| `{typography.heading-md}` | 18px | 700 | 1.4 | 0.01em | 卡片纯蓝标题栏文案、小节标题 |
| `{typography.body-strong}` | 16px | 700 | 1.5 | 0 | 重点列表标题与强调句 |
| `{typography.button-lg}` | 16px | 700 | 1.2 | 0.04em | 倾斜平行四边形主/次按钮文案 |
| `{typography.nav-primary}` | 15px | 700 | 1.2 | 0.06em | 顶栏导航主链接与移动端叠卡菜单 |
| `{typography.body-md}` | 15px | 400 | 1.65 | 0 | 标准正文段落、磨砂白卡片说明、输入框 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 卡片摘要、消息条内容与次级文字 |
| `{typography.eyebrow-slash}` | 13px | 600 | 1.2 | 0.1em | 带斜杠的杂志感眉标（如 `ARCHIVE /// OVERVIEW`） |
| `{typography.button-sm}` | 13px | 700 | 1.2 | 0.06em | 倾斜标签、胶囊线框按钮与次级动作文案 |
| `{typography.badge-sm}` | 12px | 700 | 1.2 | 0.04em | 分类胶囊徽章与状态微标 |
| `{typography.nav-sub}` | 12px | 500 | 1.2 | 0.04em | 双行导航中的辅助说明语 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0.02em | 页脚链接、日期与微注 |

### Principles
1. **高跳跃率杂志排印（High Jump Rate）**：超大号空心描边英文字母（`64px`）与紧凑精致的 `13px` 斜杠眉标、`15px` 磨砂卡正文形成鲜明节奏差，呈现出类似潮流时尚杂志与现代数字平板 OS 的清爽版式。
2. **外斜内正的阅读守则**：虽然按钮、标签与横幅外框采用 `-12deg` 倾斜平行四边形，但内部中文与正文必须施加反向 `+12deg` 校正保持直立，确保阅读毫无眩晕感（仅装饰性超大英文或纯数字偶发保留轻斜体）。
3. **蓝灰分级替代刺眼纯黑**：正文与次要信息沿 `{colors.navy-ink}` → `{colors.slate-body}` → `{colors.slate-muted}` 逐级降对比，清爽透气。

### Note on Font Substitutes
`Futura PT`（Adobe Fonts）为商业授权字体，在通用 Web 项目中推荐以下免费开源 Google Fonts 组合：
- **`Futura PT` 替代**：**Jost (500 / 700)**（最忠实于 Futura 几何基因的开源字体）或 **Montserrat (600 / 700)**，用于全大写标题、空心描边字与数字计数器。
- **中文与多语言基底**：直接使用 **Noto Sans SC (400 / 500 / 700)** 或 **HarmonyOS Sans SC**；英文长文可配 **Inter**。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 微调用于倾斜按钮水平补偿与内边距对齐）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (88px)。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面结构、滚屏方式（自由纵滚或分屏展示）与板块名称完全取决于目标产品自身；本系统提供标志性的晴空杂志化编排范式：
  - **清爽 12 列主容器**：桌面端主内容区最大宽 `1240px–1360px`（`24px` 槽宽），卡片网格常见 3 列（带纯蓝标题栏的圆角图集卡）或交替蓝白棋盘格矩阵。
  - **不对称倾斜构图**：重点图文区善用倾斜边框相框（倾斜 `3deg–6deg`）叠加背后的细黄线三角形或浅蓝同心圆环，打破枯燥居中排布。
  - **通透顶栏 + 轻盈边角控制**：顶栏可选磨砂晴空白或暗蓝灰半透条，右上角搭配整齐的正圆小工具按钮 `{component.icon-circle-utility}`；页面底部或侧边可保留极简分式序号（`01 / 05`）与双三角下拉提示符（`∇`）。

### Whitespace Philosophy
留白是**“被阳光照亮的洁净空气”**。大面积纯白与低对比度浅灰蓝三角马赛克让视线彻底放松，高饱和的明黄按钮与天蓝标签在洁净画布上只需占据极小面积就能立刻主导操作流向。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 晴空晶面底幕 | 纯白或低对比度等边三角形马赛克平铺 | 主画布、清爽纯白页脚（配水平 `+` 十字行） |
| 1 — 平面斜杠与细边 | `1px solid {colors.border-sky}` / `{colors.border-hairline}` + 蓝白斜杠分割条 | 列表分隔、标签行、输入框边框 |
| 2 — Flat 2.0 微光浮面 | 极轻线性微渐变 + `inset 0 1px 0 rgba(255,255,255,0.4)` + 轻海蓝影 `0 4px 12px {colors.shadow-sky}` | 倾斜按钮、纯蓝顶栏卡片、正圆工具键 |
| 3 — 高透磨砂浮窗层 | `{colors.surface-frosted-white}` 或 `{colors.surface-overlay-dark}` + `backdrop-filter: blur(12px)` + `0 10px 24px {colors.shadow-sky}` | 切角磨砂信息卡 `{component.card-frosted-bevel}`、暗色双栏浮窗 `{component.panel-dark-tablet}`、导航顶栏 |

### Decorative Depth
装饰元素始终保持**极淡、精致、几何化**，绝不喧宾夺主：
- **低对比三角晶面纹理（Faceted Triangle Texture）**：铺在按钮内部（白/黄/蓝表面叠 `6%–10%` 透明度的浅色三角形拼接）和页面浅灰底幕中，让 Flat 2.0 色块拥有独特的压克力/贴纸质感。
- **对角斜杠分割带（`///` Hatch Bar）**：高度 `6px` 的等距 45° 天蓝斜线带 `{component.divider-hatch-cyan}`，用于分隔导航下方、筛选栏与内容区。
- **极细同心圆环与 `+` 十字行**：背景局部可穿插 `1px` 天蓝同心细圆环（配极小轨道圆点），页脚或留白底部可排列一行浅灰 `+` 十字瞄准符号。
- **三角马赛克斜向擦除转场（可选）**：页面或标签大切换时，可用快速划过的白色三角形马赛克或斜切遮罩（`250ms–350ms`）强化速度感。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 全宽导航条、页脚、纯蓝卡片内顶条与斜杠分割带 |
| `{rounded.xs}` | 4px | 倾斜标签页、状态微标、棋盘格紧凑列表块 |
| `{rounded.sm}` | 6px | 标志性倾斜平行四边形主/次按钮、文本输入框 |
| `{rounded.md}` | 10px | 磨砂切角信息卡、纯蓝顶栏媒体卡、暗色平板浮窗、柔粉消息面板 |
| `{rounded.lg}` | 14px | 大型专题横幅卡与独立弹窗容器 |
| `{rounded.full}` | 9999px | 极简白底线框胶囊按钮、天蓝分类胶囊微标与正圆小工具图标按钮 |

核心几何特征：**“统一 `-12deg` 倾斜微圆角按钮（`6px`）+ `10px` 轻透磨砂卡 + 零碎细三角/斜杠微件”**，动感利落又不失现代亲和力。

### Slanted & Geometric Micro-Motifs
- **标准倾斜角（Standard Skew）**：倾斜组件统一使用 `transform: skewX(-12deg)`（视觉范围 `10deg–15deg`），内部子容器强制应用 `transform: skewX(12deg)` 回正文字与图标。
- **左上角深色切角倒角（Top-Left Bevel Accent）**：在磨砂白卡片 `{component.card-frosted-bevel}` 左上角嵌套一枚深蓝灰斜切小三角折角，配标题左侧 `4px` 圆角亮蓝竖条，瞬间建立高级数字平板识别度。
- **空心三角指向箭（`◁` / `▷` / `∇`）**：翻页按钮与下拉引导采用极简等边空心天蓝三角形，呼应全站三角形母题。
- **六边形裁切头像（可选）**：在需要突出视觉活力的图标或头像矩阵中，可采用圆角正六边形（`clip-path`）替代普通方框。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——明亮产品截图、实景/校园/建筑摄影、简洁图表、UI 展示或插画均可自然适配。
- 图集卡片推荐使用 `{component.card-header-azure}` 结构（顶部纯蓝标题条 + 下方 `16:9` 干净图片），或带轻度投影的 `10px` 圆角全出血缩略图。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、科技产品站或内容平台。

### Buttons

**`button-skew-yellow`** + **`button-skew-yellow-hover`** — 高能明黄倾斜主按钮
- 背景 `{colors.action-yellow}`（悬停 `{colors.action-yellow-hover}`，内部叠极淡三角晶面纹理），文字 `{colors.navy-deep}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.sm}`（`6px`），外框 `skewX(-12deg)`、内文 `skewX(12deg)`，阴影 `0 4px 10px {colors.shadow-sky}`。
- 用于页面最核心的行动推进与确认操作。

**`button-skew-azure`** — 蔚蓝倾斜系统主按钮
- 背景 `{colors.azure-action}`（叠加微幅上浅下深光泽与淡三角纹），文字 `{colors.on-dark}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.sm}`（`6px`），`skewX(-12deg)`。
- 用于常规主要操作、提交与进入核心功能。

**`button-skew-white`** — 晴空白倾斜次级按钮
- 背景 `{colors.canvas-white}`，描边 `1.5px solid {colors.border-sky}`，文字 `{colors.navy-ink}`，高度 `46px`，圆角 `{rounded.sm}`（`6px`），`skewX(-12deg)`，适合取消、返回与次要选择。

**`button-skew-rose`** — 潮流玫红倾斜精选按钮
- 背景 `{colors.rose-action}`，文字 `{colors.on-dark}`，字体 `{typography.button-sm}`，高度 `42px`，圆角 `{rounded.sm}`（`6px`），`skewX(-12deg)`，用于特殊精选入口或高亮提醒操作。

**`button-pill-outline`** — 极简白底胶囊跳转键
- 背景 `{colors.canvas-white}`，描边 `1.5px solid {colors.border-sky}`，文字 `{colors.navy-ink}`，字体 `{typography.button-sm}`，高度 `40px`，圆角 `{rounded.full}`，常在右侧附一枚空心天蓝小三角 `▷` 或天蓝圆点。

**`icon-circle-utility`** — 正圆悬浮工具按钮
- 背景 `{colors.canvas-white}`，描边 `1px solid {colors.border-hairline}`，图标 `{colors.navy-ink}`，尺寸 `40×40px`，圆角 `{rounded.full}`，阴影 `0 3px 8px {colors.shadow-sky}`；悬停边框与图标切为 `{colors.azure-brand}`。

### Tabs & Inputs

**`tab-skew-default`** + **`tab-skew-active`** — 倾斜平行四边形标签组
- 高度 `38px`，圆角 `{rounded.xs}`（`4px`），`skewX(-12deg)`（内文回正）。默认态 `{colors.surface-sky-pale}` 配 `{colors.slate-body}`；激活态翻转为 `{colors.azure-action}` 配纯白字。

**`text-input-sky`** — 冰蓝清爽输入框
- 背景 `{colors.surface-ice}`，描边 `1.5px solid {colors.border-sky}`，文字 `{colors.navy-ink}`，高度 `44px`，圆角 `{rounded.sm}`（`6px`）；聚焦态切为纯白底 + `2px solid {colors.azure-brand}` 清晰蓝框。

### Cards & Panels

**`card-frosted-bevel`** — 磨砂切角悬浮信息卡
- 背景 `{colors.surface-frosted-white}` 叠 `backdrop-filter: blur(12px)`，文字 `{colors.navy-ink}`（正文 `{colors.slate-body}`），圆角 `{rounded.md}`（`10px`），阴影 `0 10px 24px {colors.shadow-sky}`。左上角点缀一枚深蓝灰 `{colors.surface-slate-dark}` 小斜切饰角，标题左侧配 `4px` 亮天蓝 `{colors.azure-sky}` 竖条。

**`card-header-azure`** + **`card-header-bar`** — 纯蓝顶栏展示卡片
- 容器纯白 `{colors.canvas-white}`、圆角 `{rounded.md}`（`10px`）、`overflow: hidden`、阴影 `0 6px 16px {colors.shadow-sky}`；顶部铺设 `{colors.azure-action}` 实心蓝条 `{component.card-header-bar}` 展示标题，下方平整承载 `16:9` 图片或核心内容。

**`card-checker-sky`** — 蓝白交替棋盘格列表块
- 与纯白块交替排布在紧凑列表矩阵中，背景 `{colors.azure-checker}`，文字 `{colors.navy-deep}`，圆角 `{rounded.xs}`（`4px`），内边距 `18px`，清爽醒目。

**`panel-dark-tablet`** — 暗蓝灰平板浮窗面板
- 背景 `{colors.surface-overlay-dark}` 叠 `backdrop-filter: blur(10px)`，描边 `1px solid {colors.border-dark}`，文字 `{colors.on-dark}`（辅字 `{colors.on-dark-muted}`），圆角 `{rounded.md}`（`10px`），顶部可附一条 `{component.divider-hatch-cyan}` 斜杠细带。

**`panel-rose-message`** — 柔粉轻沟通/提示面板
- 背景 `{colors.rose-pastel}`，文字 `{colors.navy-deep}`，圆角 `{rounded.md}`（`10px`），内边距 `16px 20px`，用于消息通知、公告提示或温馨短评块。

### Dividers, Badges, Navigation & Footer

**`divider-hatch-cyan`** — 天蓝对角斜杠分割带
- 高度 `6px` 重复 45° 天蓝 `{colors.azure-sky}` 平行细斜线（`repeating-linear-gradient(-45deg, #1ea7fd 0 2px, transparent 2px 6px)`），贯穿于导航下方或列表中间。

**`badge-sky-pill`** + **`badge-rose-tag`** — 天蓝胶囊标与玫红强调标
- 前者 `{colors.azure-sky}` 配 `{colors.navy-deep}`、全胶囊 `{rounded.full}`，用于资讯分类；后者 `{colors.rose-action}` 配纯白字、`{rounded.xs}`（`4px`），用于重点/新上线提示。

**`primary-nav-light`** / **`primary-nav-dark`** — 晴空白或暗蓝灰双模式顶栏
- 高度 `64px`，圆角 `{rounded.none}`。浅色模式为 `{colors.surface-frosted-white}` 配深蓝字与激活项蔚蓝三角游标；深色模式为 `{colors.surface-nav-glass}` 配纯白字与顶缘 `3px` 亮天蓝激活条。

**`mobile-card-drawer`** — 移动端叠卡白抽屉
- 背景透明叠放多张纯白 `{colors.canvas-white}` 独立菜单卡，每行带微阴影与双行天蓝/深蓝标签（英文大标 + 中文副标），整洁轻快。

**`footer-section`** — 纯白极简十字标页脚
- 背景 `{colors.canvas-white}`，文字 `{colors.slate-body}`，内边距 `40px 32px`，顶边 `1px solid {colors.border-hairline}`。法律链接以竖线 `|` 分隔居中排布，最底部水平点缀一行极淡灰 `+` 十字定位符。

## Do's and Don'ts

### Do
- **严格保持内容中立与视觉解耦**：只应用晴空蓝白、倾斜平行四边形、三角晶面与 Flat 2.0 轻拟物语法，绝不干预目标产品的真实业务模块、文案语气与图片题材。
- **全站统一倾斜斜率**：所有平行四边形按钮、标签与横幅应共享同一角度（如 `-12deg`），且务必对内部文字做反向 `+12deg` 回正处理。
- **坚持“蓝定秩序、黄推行动、粉做破冰”的色彩分工**：大面积留给晴空白与冰蓝灰，明黄仅放核心 CTA，柔粉/玫红克制用于消息或精选提醒。
- **给大面积纯色按钮与画布注入极淡三角晶面纹理**：`6%–10%` 透明度的低对比几何三角拼接是拉开高级感的关键细节。
- **使用蓝灰阶墨字与冷海蓝阴影**：用 `{colors.navy-ink}`、`{colors.slate-body}` 和 `{colors.shadow-sky}` 维持全站清澈透亮，远离发脏的纯灰黑。

### Don't
- **严禁强行编造无关校园/二次元设定**：不要为工具站、个人简介或商业产品硬加“学生档案”“学院派系”“MomoTalk 聊天室”“光环图标”或二次元角色立绘。
- **不要把大段正文放进倾斜容器里不回正**：整段歪斜的文字会大幅降低可读性；正文容器始终保持水平垂直端正，仅按钮、标签与装饰横幅使用倾斜形态。
- **不要同时使用多种杂乱的倾斜角度**：同一页面混用 `-8deg`、`-20deg`、`-35deg` 会破坏精密现代感。
- **不要把亮天蓝 `#1ea7fd` 或亮黄 `#ffe135` 直接配白色文字**：亮天蓝与亮黄底上必须强制使用深海靛黑 `{colors.navy-deep}`；若需白字蓝钮，务必选用高对比 `{colors.azure-action}`（`#0c72d6`）。
- **不要叠加厚重黑灰投影或复杂拟物金属渐变**：坚持 Flat 2.0 的轻透空气感。

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 主内容区上限 `1360px` 居中，背景三角晶面与极细同心圆环自然铺展 |
| desktop | `1280px–1599px` | 默认桌面布局：`64px` 顶栏、3 列纯蓝顶栏卡片网格、完整倾斜按钮组与不对称图文排布 |
| laptop | `1024px–1279px` | 栅格槽宽收紧至 `16px–20px`，空心描边大字按比例微缩 |
| tablet | `768px–1023px` | 顶栏切换为左上天蓝三道杠菜单键 + 居中 Logo；3 列卡片收至 2 列 |
| mobile | `<= 767px` | 顶栏高 `56px`，点击菜单滑出 `{component.mobile-card-drawer}` 白色叠卡抽屉；列表可切为清晰的蓝白 2 列棋盘格 `{component.card-checker-sky}` 或单列流式排布，`{typography.display-hero}` 缩至 `32px–38px`，区块间距由 `{spacing.section}`（88px）收紧至 `48px` |

### Touch Targets
- 所有倾斜主/次按钮高度 `42px–46px`、输入框 `44px`、正圆工具按钮 `40×40px`（移动端扩至 `44×44px`），移动端白色叠卡抽屉每项高度 `>= 52px`，完全满足 WCAG 移动端触控面积标准。
- 按钮微缩按压、卡片微浮与边框提亮态均包裹在 `@media(any-hover:hover)` 内，防止触屏粘滞。

### Collapsing Strategy
- **顶部导航 → 左侧白色叠卡抽屉**：`1024px` 以下隐藏横向链接，切换为左上亮天蓝三道杠按钮，展开左停靠的 `{component.mobile-card-drawer}` 白色卡片列表。
- **倾斜平行四边形按钮在窄屏的处理**：全宽按钮在手机端可适当减小斜率（`-12deg` → `-6deg`）或采用右侧单边斜切，防止左右尖角在窄屏溢出裁切。
- **桌面暗色浮窗 → 移动端晴空白/天蓝棋盘格**：窄屏下可将复杂的暗色双栏列表转为极清爽的白/天蓝交替网格，并以 `{component.divider-hatch-cyan}` 水平斜杠带分隔，大幅提升户外强光阅读体验。

### Image & Media Behavior
- 卡片图片保持 `16:9` 或 `4:3` 固定比例与 `10px` 规整圆角，移动端仅减列数不拉伸。
- 磨砂白面板在低性能移动设备上可将 `blur(12px)` 优雅降级为 `rgba(255,255,255,0.96)` 高不透明白底，保证文字清晰锐利。

## Iteration Guide

1. **先敲定产品自身信息架构，再套用本视觉体系**：倾斜、三角晶面与三色体系是为真实内容提速的包装，绝不喧宾夺主。
2. **严格引用 Frontmatter Token**：开发与设计评审中直接使用 `{colors.azure-action}`、`{colors.action-yellow}`、`{component.button-skew-yellow}`、`{component.card-frosted-bevel}` 等标准键名。
3. **编辑后执行校验**：运行 `npx @google/design.md lint DESIGN-bluearchive.md`（或等价校验脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **保持倾斜语法克制有序**：页面中仅按钮、筛选标签、分类条与局部装饰横幅采用 `-12deg` 倾斜；长文段落、表格与表单输入区域保持端正水平。
5. **状态变体独立建项**：新增悬停、激活或禁用状态时参照 `{component.button-skew-yellow}` / `{component.button-skew-yellow-hover}` 与 `{component.tab-skew-default}` / `{component.tab-skew-active}` 单独建立 YAML 组件项。
6. **区分亮蓝与深蓝的文字搭配**：白字按钮和标题条始终走 `{colors.azure-action}`（`#0c72d6`），深靛墨字标签和斜杠装饰走 `{colors.azure-sky}`（`#1ea7fd`）。

## Known Gaps

- **国际服官网实测受限于地区访问**：本次实测完整采集了国服（`bluearchive-cn.com`）与日服（`bluearchive.jp`）及游戏内 Flat 2.0 规范；国际服官网（`bluearchive.nexon.com`）因地区服务限制返回提示页，未实测其独有页面组件。
- **完整暗黑模式（Full Dark Mode）**：系统内置了暗蓝灰顶栏与平板浮窗 `{component.panel-dark-tablet}`，但整体设计语言以晴空白为主场；若产品需要全站深色模式开关，可基于 `{colors.surface-slate-dark}` 与 `{colors.surface-slate-card}` 镜像扩展输入与卡片变体。
- **商业字体替换边界**：`Futura PT` 与日系 `FOT-Rodin` / `FOT-Seurat` 属于商业授权字体，公开 Web 部署请使用开源替代组合（`Jost` / `Montserrat` + `Noto Sans SC` / `HarmonyOS Sans SC`）。
- **三角马赛克转场动画代码未内嵌**：文档描述了三角晶面擦除转场与微弹回弹原则，具体 SVG/Canvas 动画实现需按目标前端框架按需编写。
