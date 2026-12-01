---
version: alpha
name: Genshin-style-design-system
description: |
  A content-agnostic, modern-classical UI design system ("Celestial Parchment & Slate Minimalism") distilled from the visual language of Genshin Impact and its companion web properties. Rather than relying on heavy skeuomorphic fantasy chrome or stark black-and-white minimalism, the system balances three refined tonal anchors: warm bone-ivory parchment (`#ece5d8`, `#f4efe8`), deep twilight slate-navy (`#2c323d`, `#3b4354`), and muted antique champagne gold (`#d3bc8e`), accented sparingly by luminous sky-cyan (`#69e0ff`) for active navigation states and an optional clean seven-hue categorical palette. Structural elegance comes from generous pill buttons (`9999px`), soft rounded panels (`16px`), inset double hairline frames, subtle beveled glass highlights (`inset 1px 1px 2px`), atmospheric backdrop blurs, and symmetrical micro-ornaments — four-point stars (`✦`) and 45-degree rotated diamonds (`◆`) used purely as dividers, rail nodes, and corner finials. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  gold-primary: "#d3bc8e"
  gold-hover: "#dcc9a5"
  gold-pressed: "#bb9b6c"
  gold-soft: "#e7d8b3"
  gold-warm: "#cca574"
  gold-dark: "#997754"
  gold-tint: "rgba(211,188,142,0.16)"
  glow-cyan: "#69e0ff"
  glow-cyan-soft: "rgba(105,224,255,0.22)"
  canvas-parchment: "#ece5d8"
  surface-ivory: "#f4efe8"
  surface-cream: "#f0eae0"
  surface-paper-clean: "#fafafa"
  canvas-light-neutral: "#f0f0f0"
  border-parchment: "#dbd1bf"
  border-parchment-strong: "#cbbda7"
  canvas-slate-deep: "#2c323d"
  surface-slate: "#3b4354"
  surface-slate-elevated: "#4a5366"
  surface-slate-muted: "#586172"
  surface-charcoal: "#393b40"
  surface-shadow-dark: "#313743"
  surface-footer: "#121212"
  surface-glass-nav: "rgba(17,17,17,0.75)"
  surface-glass-dark: "rgba(18,18,18,0.8)"
  surface-glass-light: "rgba(255,255,255,0.12)"
  ink-slate: "#3b4255"
  ink-deep: "#24333c"
  ink-muted: "#6b655c"
  on-dark: "#ffffff"
  on-dark-warm: "#ece5d8"
  body-dark: "rgba(255,255,255,0.85)"
  muted-dark: "rgba(255,255,255,0.65)"
  hairline-dark: "rgba(255,255,255,0.12)"
  hairline-gold: "rgba(211,188,142,0.45)"
  accent-coral: "#ff6640"
  accent-azure: "#00c0ff"
  accent-mint: "#33d7a0"
  accent-violet: "#cc80ff"
  accent-meadow: "#90cc00"
  accent-ice: "#7af2f2"
  accent-amber: "#ffb00d"

typography:
  display-xl:
    fontFamily: HYWenHei
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  display-lg:
    fontFamily: HYWenHei
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.03em
  heading-xl:
    fontFamily: HYWenHei
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  heading-lg:
    fontFamily: HYWenHei
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0.02em
  heading-md:
    fontFamily: HYWenHei
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0.02em
  nav-link:
    fontFamily: HYWenHei
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.06em
  body-lg:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.6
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
  button-lg:
    fontFamily: HYWenHei
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
  button-md:
    fontFamily: HYWenHei
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
  badge-sm:
    fontFamily: HYWenHei
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.06em
  caption-md:
    fontFamily: Noto Sans SC
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-sm:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.02em

rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  xl: 20px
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
  button-primary-dark:
    backgroundColor: "{colors.surface-charcoal}"
    textColor: "{colors.gold-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-primary-light:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink-slate}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-gold-filled:
    backgroundColor: "{colors.gold-primary}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-gold-hover:
    backgroundColor: "{colors.gold-hover}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 46px
  button-slate-pill:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 42px
  button-glass:
    backgroundColor: "{colors.surface-glass-light}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 44px
  button-outline-gold:
    backgroundColor: "transparent"
    textColor: "{colors.gold-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 42px
  tab-ornament-default:
    backgroundColor: "transparent"
    textColor: "{colors.muted-dark}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.sm}"
    padding: 10px 16px
    height: 42px
  tab-ornament-active:
    backgroundColor: "{colors.gold-tint}"
    textColor: "{colors.gold-soft}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.sm}"
    padding: 10px 16px
    height: 42px
  filter-capsule-default:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 36px
  filter-capsule-active:
    backgroundColor: "{colors.gold-primary}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 36px
  text-input-parchment:
    backgroundColor: "{colors.surface-ivory}"
    textColor: "{colors.ink-slate}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 44px
  text-input-slate:
    backgroundColor: "{colors.surface-shadow-dark}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 44px
  search-capsule:
    backgroundColor: "{colors.surface-shadow-dark}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 8px 18px
    height: 40px
  panel-parchment:
    backgroundColor: "{colors.canvas-parchment}"
    textColor: "{colors.ink-slate}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  panel-slate:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  modal-framed:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-editorial-light:
    backgroundColor: "{colors.surface-paper-clean}"
    textColor: "{colors.ink-slate}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 20px
  card-framed-dark:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 16px
  card-glass-overlay:
    backgroundColor: "{colors.surface-glass-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 20px
  divider-diamond:
    backgroundColor: "{colors.hairline-gold}"
    rounded: "{rounded.none}"
    height: 1px
  rail-diamond-node:
    backgroundColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
    size: 8px
  badge-gold:
    backgroundColor: "{colors.gold-warm}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.sm}"
    padding: 4px 10px
  badge-category:
    backgroundColor: "{colors.surface-slate-elevated}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.sm}"
    padding: 4px 10px
  primary-nav:
    backgroundColor: "{colors.surface-glass-nav}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 66px
  mobile-nav-drawer:
    backgroundColor: "{colors.canvas-slate-deep}"
    textColor: "{colors.on-dark-warm}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: 24px
  footer-section:
    backgroundColor: "{colors.surface-footer}"
    textColor: "{colors.muted-dark}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 48px 32px
---

## Overview

这是一套提炼自《原神》官方网页生态与界面美学的**通用现代古典奇幻风 UI 设计系统（Celestial Parchment & Slate Minimalism）**。它不同于传统奇幻界面繁复厚重的拟物雕花，也不同于冷酷工业风的绝对黑与零圆角；相反，它用**温润的象牙羊皮纸色**、**沉静优雅的暮光蓝灰**与**克制的香槟哑光金**构建出一种“轻盈、通透、带微妙仪式感”的现代数字视觉语言。

> **重要范围声明（内容完全解耦）：** 本规范**仅定义色彩体系、字体层级、圆角比例、双层内描边、微几何装饰与通用组件形态**，**绝不干预或规定目标产品的业务题材、页面栏目、文案语气或配图类型**。无论用于个人简介、知识库、AI 产品主页、工具面板还是作品集，页面结构与内容都必须 100% 服务于目标产品本身，严禁强行植入奇幻 RPG 设定、角色抽卡、元素技能、冒险等级、虚构角色立绘或特定游戏术语。

整套系统支持两种天然和谐、可按页面性格自由搭配的表面模式：
1. **温润羊皮纸浅色模式（Parchment Light）**：以 `{colors.canvas-parchment}`（`#ece5d8`）和 `{colors.surface-ivory}`（`#f4efe8`）替代刺眼纯白，搭配柔和深蓝灰墨字 `{colors.ink-slate}`（`#3b4255`）与暖金描边 `{colors.border-parchment}`，长时间阅读极度舒适，自带典雅手账与典籍质感。
2. **暮光蓝灰深色模式（Twilight Slate Dark）**：以 `{colors.canvas-slate-deep}`（`#2c323d`）和 `{colors.surface-slate}`（`#3b4354`）作为核心容器底色，表面叠 `inset 1px 1px 2px` 玻璃倒角高光、内缩金色细框与温润米白字 `{colors.on-dark-warm}`，再以高透磨砂玻璃与星芒/菱形分割线点亮呼吸感。

**核心特征（Key Characteristics）：**
- **经典三原色秩序**：温润羊皮纸 `{colors.canvas-parchment}` × 暮光蓝灰 `{colors.surface-slate}` × 哑光香槟金 `{colors.gold-primary}`，用低饱和优雅撞色取代廉价高饱和纯色。
- **双层内描边与微雕装饰（Inset Framing）**：卡片、弹窗与按钮不靠粗重外框，而是在 `16px` 圆角或 `9999px` 胶囊内侧缩进 `4px–6px` 勾勒 `1px` 细金线或半透白线，并在四角或分割线两端点缀极细小的**四角星（`✦`）与 45° 菱形（`◆`）**。
- **胶囊主按钮 + 微倒角高光面板**：核心操作采用手感圆润的 `{rounded.full}` 胶囊按钮（可配左侧圆形图标徽标与细金环），容器卡片则采用 `{rounded.lg}`（`16px`）配轻度内高光与柔和扩散投影。
- **通透光影与呼吸感**：顶部导航与悬浮视窗广泛运用 `backdrop-filter: blur(16px–40px)` 毛玻璃，激活导航项以克制的冰蓝光晕 `{colors.glow-cyan}` 轻盈点亮。
- **刚柔并济的高清晰字排**：以字面开阔、起落笔利落的现代无衬线粗黑（如 `HYWenHei` 或开源替代 `Noto Sans SC` / `Plus Jakarta Sans`）承担标题与控件，确保大小屏均清晰醒目且不失温润亲和力。

## Colors

> **风格提取来源：** 综合提取自 `ys.mihoyo.com`（中文官网与品牌 `:root[brand=hk4e]` 样式变量）、`genshin.hoyoverse.com`（国际服官网）、`wiki.hoyolab.com`（高密度知识库阅读界面 `--light-grey-white-*` / `--dark-grey-blue-*` / `--light-brand-golden-*` 变量体系）及经典界面色彩规范，已剥离全部游戏专属业务命名，保留纯通用语义色板。

### Brand Gold & Celestial Glow
- **Champagne Gold（香槟哑光金）** (`{colors.gold-primary}` — `#d3bc8e`)：系统最核心的标志性强调色。用于边框、激活标签、分隔装饰、暗色按钮文字以及深色模式下的实心高亮按钮底色，典雅克制而不俗艳。
- **Gold Hover（浅香槟金悬停态）** (`{colors.gold-hover}` — `#dcc9a5`)：金色填充按钮或金框控件悬停时的柔和提亮色。
- **Gold Pressed（古铜金按压态）** (`{colors.gold-pressed}` — `#bb9b6c`)：金色按钮按压态与深色描边压暗。
- **Soft Pale Gold（柔光浅金）** (`{colors.gold-soft}` — `#e7d8b3`)：暗底上的高亮金字、激活标签文字与光效高光点。
- **Warm Ochre Gold（暖琥珀金）** (`{colors.gold-warm}` — `#cca574`)：实心小徽章、装饰标题下划线与重点提示色带。
- **Muted Bronze（沉稳古铜）** (`{colors.gold-dark}` — `#997754`)：暗色次级装饰边、低调图标与弱强调金属线。
- **Gold Soft Tint（淡金半透铺底）** (`{colors.gold-tint}` — `rgba(211,188,142,0.16)`)：激活态标签页、选中行与微妙高亮区域的低干扰底色。
- **Celestial Cyan Glow（天光青晕）** (`{colors.glow-cyan}` — `#69e0ff`)：顶部导航栏当前激活/悬停项的标志性星光青色文字晕染（`text-shadow: 0 0 10px #69e0ff, 0 0 20px #69e0ff`），以及高清晰度交互指引光点。
- **Cyan Soft Tint（天光青半透）** (`{colors.glow-cyan-soft}` — `rgba(105,224,255,0.22)`)：下拉菜单悬停项与轻量交互光圈。

### Parchment & Light Surfaces
- **Parchment Canvas（经典羊皮纸底）** (`{colors.canvas-parchment}` — `#ece5d8`)：最具辨识度的浅色主面板与浅色主按钮底色。相比纯白显著降低眩光，自带温润典雅的纸张呼吸感。
- **Warm Ivory（暖象牙白）** (`{colors.surface-ivory}` — `#f4efe8`)：羊皮纸上的提亮输入区、内嵌卡片与重点阅读区块。
- **Cream Surface（柔奶白）** (`{colors.surface-cream}` — `#f0eae0`)：浅色界面的过渡中间层与次级面板。
- **Clean Paper Card（清爽白纸卡片）** (`{colors.surface-paper-clean}` — `#fafafa`)：资讯/文档列表页的高清晰卡片表面，悬停可提亮至纯白并浮现柔和外环。
- **Neutral Light Canvas（浅灰阅读画布）** (`{colors.canvas-light-neutral}` — `#f0f0f0`)：新闻列表、长文归档等高密度浅色页面的清爽底幕。
- **Parchment Border（羊皮纸浅框线）** (`{colors.border-parchment}` — `#dbd1bf`)：浅色面板的双层内描边、输入框边界与细分割线。
- **Parchment Strong Border（羊皮纸深框线）** (`{colors.border-parchment-strong}` — `#cbbda7`)：浅色卡片外轮廓与清晰分隔线。

### Twilight Slate & Glass Dark Surfaces
- **Deep Twilight Slate（暮光深蓝灰底）** (`{colors.canvas-slate-deep}` — `#2c323d`)：深色界面的主画布与移动端抽屉底色，偏冷蓝灰调，比纯黑更富空气感与层次。
- **Slate Card Surface（经典蓝灰面板）** (`{colors.surface-slate}` — `#3b4354`)：卡片、弹窗、侧边块与胶囊按钮的经典中深蓝灰底色，常叠加 `inset 1px 1px 2px` 顶部白光倒角。
- **Slate Elevated（提亮蓝灰层）** (`{colors.surface-slate-elevated}` — `#4a5366`)：蓝灰容器悬停态、标签底色与微妙垂直渐变顶部起色。
- **Slate Muted（柔蓝灰次层）** (`{colors.surface-slate-muted}` — `#586172`)：未激活次级控件与较浅暗灰结构块。
- **Charcoal Action（炭灰主按钮底）** (`{colors.surface-charcoal}` — `#393b40`)：搭配香槟金字 `{colors.gold-primary}` 的经典深色确认按钮与筛选激活条。
- **Recessed Shadow Slate（沉降深槽灰）** (`{colors.surface-shadow-dark}` — `#313743`)：暗色输入框、搜索胶囊内凹槽与按钮按压沉降底色。
- **Footer Obsidian（页脚深炭黑）** (`{colors.surface-footer}` — `#121212`)：页面最底部稳重收尾的极深炭灰底面。
- **Glass Nav Bar（半透导航黑纱）** (`{colors.surface-glass-nav}` — `rgba(17,17,17,0.75)`)：顶部固定导航栏底色，滚动时平滑加深至 `rgba(17,17,17,0.85)`。
- **Glass Dark Overlay（深色半透视窗）** (`{colors.surface-glass-dark}` — `rgba(18,18,18,0.8)`)：盖在摄影或大图之上的半透明暗色信息卡片。
- **Glass Light Fill（透亮毛玻璃面）** (`{colors.surface-glass-light}` — `rgba(255,255,255,0.12)`)：配合 `backdrop-filter: blur(24px–40px)` 的通透悬浮玻璃按钮。

### Text Inks & Hairlines
- **Slate Ink（蓝灰主墨字）** (`{colors.ink-slate}` — `#3b4255`)：羊皮纸 `{colors.canvas-parchment}` 与浅色卡片上的主文字色，比纯黑柔和高级，对比度约 7.9:1。
- **Deep Navy Ink（深海墨字）** (`{colors.ink-deep}` — `#24333c`)：用于香槟金 `{colors.gold-primary}` / 暖金 `{colors.gold-warm}` 按钮和徽章上的高对比文字（对比度 5.7:1–8.3:1）。
- **Muted Warm Ink（浅底暖灰辅字）** (`{colors.ink-muted}` — `#6b655c`)：浅色羊皮纸与白纸卡片上的日期、摘要与说明文案（于 `#ece5d8` 上对比度约 4.7:1）。
- **On Dark Pure White（暗底纯白）** (`{colors.on-dark}` — `#ffffff`)：暗色界面大标题、高亮图标与玻璃按钮文字。
- **On Dark Warm Parchment（暗底温润米白）** (`{colors.on-dark-warm}` — `#ece5d8`)：蓝灰面板 `{colors.surface-slate}` 与胶囊按钮上的主正文色，视觉过渡比纯白更柔和耐看（对比度约 7.8:1）。
- **Body Dark（暗底常规白）** (`{colors.body-dark}` — `rgba(255,255,255,0.85)`)：暗色长文段落与阅读内容。
- **Muted Dark（暗底次要灰白）** (`{colors.muted-dark}` — `rgba(255,255,255,0.65)`)：区块副标题、未选中标签与页脚文字。
- **Hairline Dark（暗底极细线）** (`{colors.hairline-dark}` — `rgba(255,255,255,0.12)`)：卡片内部分割线、玻璃边框与微妙高光边。
- **Hairline Gold（微金装饰框线）** (`{colors.hairline-gold}` — `rgba(211,188,142,0.45)`)：经典双层内描边、菱形分割线与弹窗内框线。

### Optional Categorical & Semantic Accents
以下 7 种清透高辨识度色调源自同一套明快清澈的色彩哲学，仅作为**可选的多维度分类标签、数据图表或系统状态色**，严禁大面积铺底：
- **Coral Red（珊瑚赤红）** (`{colors.accent-coral}` — `#ff6640`)：错误提示、删除警示或第一分类色。
- **Sky Azure（晴空天蓝）** (`{colors.accent-azure}` — `#00c0ff`)：信息提示、链接状态或第二分类色。
- **Mint Teal（清风薄荷）** (`{colors.accent-mint}` — `#33d7a0`)：成功状态、完成标记或第三分类色。
- **Luminous Violet（星暮淡紫）** (`{colors.accent-violet}` — `#cc80ff`)：特色标签或第四分类色。
- **Meadow Green（生机草绿）** (`{colors.accent-meadow}` — `#90cc00`)：增长指标、环保/正向标签或第五分类色。
- **Ice Cyan（澄澈冰青）** (`{colors.accent-ice}` — `#7af2f2`)：冷调数据高亮或第六分类色。
- **Warm Amber（流光琥珀）** (`{colors.accent-amber}` — `#ffb00d`)：注意提醒、星级高亮或第七分类色。

## Typography

### Font Family
系统的排印追求**“高清晰度现代无衬线骨架 + 温润略带人文收笔的典雅气质”**：
- **HYWenHei（汉仪文黑，85W/定制权重）**：最具辨识度的展示与 UI 字体。字面宽敞饱满、笔画粗细匀称、折角干净略带柔和笔势，无论在 4K 大屏还是小尺寸按钮与角标中都具备极强辨识度，既有现代产品的效率感，又自带温和典雅的故事感。
- **Noto Sans SC / PingFang SC / Inter**：用于长文段落、正文说明、资讯列表摘要与密集表格内容，避免标题粗黑在大段阅读中显得沉重。
- **可选古典衬线点缀**：在极少数仪式感封面大标题或引言中，可克制搭配 **Cinzel**（英文全大写）或 **Noto Serif SC**，与主体无衬线形成优雅层次。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 48px | 700 | 1.2 | 0.04em | 首屏主视觉大标题 |
| `{typography.display-lg}` | 36px | 700 | 1.25 | 0.03em | 页面核心章节大标题 |
| `{typography.heading-xl}` | 28px | 700 | 1.3 | 0.02em | 弹窗主标题、重要区块标题 |
| `{typography.heading-lg}` | 22px | 600 | 1.35 | 0.02em | 二级区块标题、卡片组大标 |
| `{typography.heading-md}` | 18px | 600 | 1.35 | 0.02em | 面板区块标头、装饰标签页文字、卡片标题 |
| `{typography.button-lg}` | 16px | 600 | 1.2 | 0.04em | 大号胶囊主/次操作按钮 |
| `{typography.body-lg}` | 16px | 500 | 1.6 | 0 | 导语、高亮正文与重点列表项 |
| `{typography.nav-link}` | 15px | 500 | 1.2 | 0.06em | 顶部导航条链接与移动端抽屉菜单项 |
| `{typography.body-md}` | 15px | 400 | 1.65 | 0 | 标准正文段落、羊皮纸/蓝灰面板阅读内容、输入框文本 |
| `{typography.button-md}` | 14px | 600 | 1.2 | 0.04em | 常规胶囊按钮、筛选标签、玻璃按钮 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 卡片摘要、搜索框文本、辅助说明 |
| `{typography.caption-md}` | 13px | 400 | 1.5 | 0 | 发布日期、作者元信息与注释 |
| `{typography.badge-sm}` | 12px | 600 | 1.2 | 0.06em | 分类标签、状态微标与角标 |
| `{typography.caption-sm}` | 12px | 400 | 1.45 | 0.02em | 页脚版权信息、图注与极小辅助文案 |

### Principles
1. **舒展的字距与居中对称感**：标题与导航普遍带有 `0.02em–0.06em` 的微宽字距，常配合对称的左右菱形装饰线居中排布，传递从容、开阔的节奏。
2. **克制的文字阴影保障通透可读**：当白色或米白文字叠加在摄影图或渐变背景上时，附加极轻的柔和阴影（`text-shadow: 0 2px 6px rgba(0,0,0,0.2)`），绝不使用生硬厚重的黑色描边字。
3. **标题有温度、正文重效率**：标题与按钮使用带清晰特征的展示体（`HYWenHei` 及其替代），长段正文迅速回到中性易读的无衬线常规字重（`400` / `1.65` 行高）。

### Note on Font Substitutes
`HYWenHei`（汉仪文黑）为商业授权字体。通用 Web 项目中推荐以下免费开源替代方案：
- **中文展示与 UI 替代**：**Noto Sans SC (600 / 700)** 或 **HarmonyOS Sans SC (500 / 700)**，配合 `0.03em–0.05em` 字距模拟开阔饱满的字面感；若追求更典雅的古典气息，标题可选 **Noto Serif SC (600 / 700)**。
- **英文展示与 UI 替代**：**Plus Jakarta Sans (600 / 700)** 或 **Outfit (500 / 600)**（几何圆润且现代干净），配合 **Cinzel (600)** 用于极少数仪式感大标。
- **正文通用栈**：`Inter`, `Noto Sans SC`, `PingFang SC`, `Microsoft YaHei`, `sans-serif`。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 精细微调用于内描边缩进与图标间距）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (88px)。
- **内缩边框留白**：凡带双层内描边的卡片或弹窗，内框通常向内缩进 `4px–6px`，正文内容区再留足 `{spacing.lg}`（`24px`）至 `{spacing.xl}`（`32px`）呼吸内边距。

### Grid & Container
- **内容驱动，不锁定固定栏目模板**：页面的模块划分、滚屏方式与信息层级完全由目标产品决定。本设计系统提供通用的空间编排法则：
  - **12 列舒展容器**：桌面端主内容区最大宽度 `1200px–1360px`（`24px` 槽宽），卡片网格常见 3–4 列；信息密集型页面（如知识库、文档或后台）支持左侧粘性目录栏 + 主阅读画布的 `240px + 1fr` 结构。
  - **开阔视口呼吸感**：主视觉区与内容区块保持充足边缘留白，不把元素顶满屏幕四角；浮层面板与导航条尽量停靠视野边缘，把中央空间完整留给核心内容或主图。
  - **可选垂直菱形锚点轨**：长页面侧边可放置一条极细半透明竖线（`2px rgba(255,255,255,0.16)`），串联旋转 45° 的小菱形节点 `{component.rail-diamond-node}`，当前激活节点放大并套上外圈菱形环。

### Whitespace Philosophy
留白是一种**“空气感与澄澈度”**。通过大面积温润羊皮纸 `{colors.canvas-parchment}` 或深邃暮光蓝灰 `{colors.canvas-slate-deep}` 铺陈出安静的视觉底场，再用对称的细金线与星芒分割章节，让读者像翻阅一本装帧精美的现代图鉴或典籍一样从容浏览，毫无压迫与拥挤感。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 静谧画布 | 无投影，纯色或极淡微妙底纹 | 主页面画布（`{colors.canvas-parchment}` / `{colors.canvas-slate-deep}` / `{colors.canvas-light-neutral}`）、页脚 |
| 1 — 细框与双层内描边 | `1px solid {colors.border-parchment}` 或 `{colors.hairline-gold}` 内缩框线 | 卡片、输入框、区块分割线、内框装饰 |
| 2 — 倒角高光浮面 | `box-shadow: inset 1px 1px 2px rgba(255,255,255,0.1), 0 8px 16px rgba(0,0,0,0.25)` | 蓝灰主内容卡片 `{component.panel-slate}`、胶囊按钮、顶部导航阴影 |
| 3 — 通透毛玻璃层 | `backdrop-filter: blur(16px–40px)` + 半透面 + `1px` 细高光边 | 顶部导航栏、悬浮玻璃按钮 `{component.button-glass}`、图片覆层卡片 `{component.card-glass-overlay}` |
| 4 — 聚焦弹窗浮层 | 底层背景暗化 + `blur(12px–24px)` + 强柔和投影 `0 12px 28px rgba(0,0,0,0.45)` | 居中模态弹窗 `{component.modal-framed}`、重要确认框与悬浮抽屉 |

### Decorative Depth
装饰元素必须**克制、对称、低干扰**，点到为止：
- **倒角玻璃微光（Beveled Edge）**：在深蓝灰圆角面板顶部与左侧赋予 `inset 1px 1px 2px rgba(255,255,255,0.1)` 极细内高光，瞬间带来温润玉石/精细工艺品般的微立体质感。
- **微妙背景暗纹**：在大面积羊皮纸或蓝灰面板角落可叠印极低透明度（`3%–6%`）的细点阵、极简几何星芒或同心圆弧线，避免大纯色面显得空洞。
- **精致悬浮光晕与轻弹性动效**：浅色列表卡片悬停时可在外圈 `-3px` 处浮现 `3px solid rgba(57,59,64,0.15)` 柔和围框；弹窗出现与按钮按压可配合轻盈的缓出微缩放（`scale(0.96) -> scale(1)`，`180ms–260ms`）。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 全宽顶部导航栏、页脚、全出血横幅与 45° 旋转菱形微件 |
| `{rounded.sm}` | 4px | 清爽资讯/文章列表卡片、紧凑分类徽章与装饰标签页底块 |
| `{rounded.md}` | 8px | 文本输入框、轻量提示框与半透明覆层信息卡 |
| `{rounded.lg}` | 16px | 核心容器标准：蓝灰主卡片、羊皮纸内容面板、带内框的模态弹窗 |
| `{rounded.xl}` | 20px | 大号柔和动作容器、底部悬浮操作条 |
| `{rounded.full}` | 9999px | 标志性胶囊主/次按钮、筛选胶囊、搜索框与正圆图标/头像容器 |

核心几何节奏：**“16px 温润主容器 + 9999px 优雅胶囊按钮 + 4px/8px 紧凑信息件”**，辅以菱形与四角星的锐利尖角形成“外圆润、内精致”的刚柔平衡。

### Ornamental Geometric Micro-Motifs
以下装饰符号是整套风格极具辨识度、且完全独立于具体题材的纯平面元素：
- **菱形端头分割线（`•───◆───•` / `◆──────◆`）**：用 `1px` `{colors.hairline-gold}` 或 `{colors.hairline-dark}` 细线，在左右两端或正中央嵌入 `6px–8px` 实心/空心 45° 旋转菱形，取代平庸的整行横线。
- **四角星标点（`✦`）**：克制地用于标题两侧对称修饰、重要列表项前导符、激活标签下方的居中指示光点，或大面积色块后的极淡水印。
- **双层内框与角落微饰（Inset Frame）**：在 `{rounded.lg}` 卡片内部缩进 `5px` 勾勒 `1px solid {colors.hairline-gold}`，并在四个内角处留出极微小的星芒或菱形角标。
- **按钮左侧圆形微章（Optional Pill Emblem）**：经典主确认胶囊按钮可在文案左侧内嵌一个 `20px–24px` 的正圆深色/金色微章（内置 `✓`、`×`、`→` 或 `✦` 图标），大幅提升按钮的精致辨识度。

### Media & Visual Framing
- 本设计系统**不限定配图题材**——实景摄影、产品界面截图、建筑与器物图、数据图表、极简插画或纯文字排版均可自然融入。
- 矩形媒体卡片采用 `{rounded.sm}`（列表缩略图）或 `{rounded.lg}`（精选展示卡），头像与核心图标容器优先采用正圆形（`50%`）配 `1px–2px` 香槟金细环。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、网站或内容平台。

### Buttons

**`button-primary-dark`** — 炭灰金字主胶囊按钮
- 背景 `{colors.surface-charcoal}`，文字 `{colors.gold-primary}`，字体 `{typography.button-lg}`，内边距 `12px 28px`，高度 `46px`，圆角 `{rounded.full}`，内侧可配 `1px solid {colors.hairline-gold}` 细环。
- 适合浅色羊皮纸画布上的核心主 CTA，稳重精致。

**`button-primary-light`** — 羊皮纸浅色确认胶囊
- 背景 `{colors.canvas-parchment}`，文字 `{colors.ink-slate}`，字体 `{typography.button-lg}`，内边距 `12px 28px`，高度 `46px`，圆角 `{rounded.full}`，内侧带 `1px solid {colors.border-parchment}` 细环，左侧可选嵌圆形图标微章。
- 适合深色蓝灰弹窗或暗色页面上的经典高辨识度确认按钮。

**`button-gold-filled`** + **`button-gold-hover`** — 香槟金实心主按钮
- 默认背景 `{colors.gold-primary}`，悬停提亮至 `{colors.gold-hover}`，按压沉至 `{colors.gold-pressed}`；文字统一使用 `{colors.ink-deep}`，字体 `{typography.button-lg}`，圆角 `{rounded.full}`，高度 `46px`。
- 暗色界面中最高优先级的行动按钮，温润亮眼且高对比。

**`button-slate-pill`** — 暮光蓝灰边框胶囊
- 背景 `{colors.surface-slate}`（可选自 `{colors.surface-slate-elevated}` 向 `{colors.surface-slate}` 的微妙渐变），描边 `1.5px solid {colors.gold-primary}`，文字 `{colors.on-dark-warm}`，字体 `{typography.button-md}`，高度 `42px`，圆角 `{rounded.full}`。
- 用于暗色面板中的常规操作与次级确认。

**`button-glass`** — 通透毛玻璃按钮
- 背景 `{colors.surface-glass-light}` 叠 `backdrop-filter: blur(24px)`，描边 `1px solid rgba(255,255,255,0.3)`，文字 `{colors.on-dark}`，字体 `{typography.button-md}`，高度 `44px`，圆角 `{rounded.full}`。
- 专门用于浮在大图、Banner 或渐变主视觉之上的轻盈行动入口。

**`button-outline-gold`** — 香槟金线框胶囊
- 背景透明，描边 `1px solid {colors.gold-primary}`，文字 `{colors.gold-primary}`，字体 `{typography.button-md}`，高度 `42px`，圆角 `{rounded.full}`。
- 用于暗底上的低权重次级操作（如取消、返回、了解更多）。

### Tabs, Filters & Inputs

**`tab-ornament-default`** + **`tab-ornament-active`** — 菱形星芒标签页
- 默认态透明底、文字 `{colors.muted-dark}`、字体 `{typography.heading-md}`、高度 `42px`、圆角 `{rounded.sm}`。
- 激活态铺设极淡 `{colors.gold-tint}`、文字提亮至 `{colors.gold-soft}`，底边居中附一条细金线配小菱形/四角星光点。

**`filter-capsule-default`** + **`filter-capsule-active`** — 筛选胶囊组
- 默认态背景 `{colors.surface-slate}`、文字 `{colors.on-dark-warm}`、高度 `36px`、圆角 `{rounded.full}`。
- 激活态切换为 `{colors.gold-primary}` 背景 + `{colors.ink-deep}` 深墨字，直观清晰。

**`text-input-parchment`** — 羊皮纸浅色输入框
- 背景 `{colors.surface-ivory}`，描边 `1px solid {colors.border-parchment}`，文字 `{colors.ink-slate}`，字体 `{typography.body-md}`，内边距 `10px 16px`，高度 `44px`，圆角 `{rounded.md}`。聚焦态边框切换为 `1.5px solid {colors.gold-pressed}`。

**`text-input-slate`** — 蓝灰暗色输入框
- 背景 `{colors.surface-shadow-dark}`，描边 `1px solid {colors.hairline-dark}`，文字 `{colors.on-dark-warm}`，字体 `{typography.body-md}`，内边距 `10px 16px`，高度 `44px`，圆角 `{rounded.md}`。聚焦态边框切换为 `1.5px solid {colors.gold-primary}`。

**`search-capsule`** — 胶囊搜索框
- 背景 `{colors.surface-shadow-dark}`，描边 `1px solid {colors.hairline-dark}`，文字 `{colors.on-dark-warm}`，字体 `{typography.body-sm}`，内边距 `8px 18px`，高度 `40px`，圆角 `{rounded.full}`。

### Panels, Modals & Cards

**`panel-parchment`** — 温润羊皮纸内容面板
- 背景 `{colors.canvas-parchment}`，文字 `{colors.ink-slate}`（辅助文案用 `{colors.ink-muted}`），描边 `1px solid {colors.border-parchment}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.lg}`（`16px`）。
- 适合文档正文、文章详情、表单页与高可读性阅读容器。

**`panel-slate`** — 暮光蓝灰主面板
- 背景 `{colors.surface-slate}`，文字 `{colors.on-dark-warm}`，阴影 `inset 1px 1px 2px rgba(255,255,255,0.1), 0 8px 16px rgba(0,0,0,0.25)`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.lg}`（`16px`）。
- 暗色站点与工具后台的主力信息模块容器。

**`modal-framed`** — 双层金线模态弹窗
- 背景 `{colors.surface-slate}`（浅色模式可切 `{colors.canvas-parchment}`），文字 `{colors.on-dark-warm}`，内边距 `{spacing.xl}`（`32px`），圆角 `{rounded.lg}`（`16px`），内缩 `6px` 嵌套 `1px solid {colors.hairline-gold}` 细框与顶部菱形标题分割线，底层叠暗化毛玻璃遮罩。

**`card-editorial-light`** — 浅色清爽文章/列表卡片
- 背景 `{colors.surface-paper-clean}`，文字 `{colors.ink-slate}`，内边距 `20px`，圆角 `{rounded.sm}`（`4px`），左侧可选加 `3px` 分类色条；悬停时外圈浮现柔和 `3px` 浅灰边框环。

**`card-framed-dark`** — 精细内框展示卡片
- 背景 `{colors.surface-slate}`，文字 `{colors.on-dark}`，内边距 `{spacing.md}`（`16px`），圆角 `{rounded.lg}`（`16px`），内置 `1px solid {colors.hairline-gold}` 四角菱形微饰框，图文之间以居中 `•───◆───•` 分隔。

**`card-glass-overlay`** — 大图覆层暗玻璃卡
- 背景 `{colors.surface-glass-dark}` 叠加 `backdrop-filter: blur(12px)`，文字 `{colors.on-dark}`，内边距 `20px`，圆角 `{rounded.md}`（`8px`），阴影 `0 4px 12px rgba(0,0,0,0.35)`。

### Ornaments & Badges

**`divider-diamond`** — 菱形端头装饰分割线
- `1px` 细线（`{colors.hairline-gold}` 或 `{colors.hairline-dark}`），两端或中央嵌入对称 `6px–8px` 45° 旋转菱形或四角星，替代普通实线 `<hr>`。

**`rail-diamond-node`** — 垂直导览菱形节点
- `8×8px` 正方形旋转 `45deg`（`{colors.on-dark}`），默认缩放 `0.35` 附着在侧边细线上，激活态放大至 `1.0` 并套外圈细框。

**`badge-gold`** — 暖金精选标签
- 背景 `{colors.gold-warm}`，文字 `{colors.ink-deep}`，字体 `{typography.badge-sm}`，内边距 `4px 10px`，圆角 `{rounded.sm}`（`4px`），用于重点标记、版本徽章或精选标签。

**`badge-category`** — 蓝灰常规分类标
- 背景 `{colors.surface-slate-elevated}`，文字 `{colors.on-dark-warm}`，字体 `{typography.badge-sm}`，内边距 `4px 10px`，圆角 `{rounded.sm}`（`4px`），可按需搭配可选 7 色分类圆点（如 `{colors.accent-azure}`、`{colors.accent-mint}`、`{colors.accent-coral}`、`{colors.accent-violet}`、`{colors.accent-meadow}`、`{colors.accent-ice}`、`{colors.accent-amber}`）。

### Navigation & Footer

**`primary-nav`** — 半透明固定顶栏
- 背景 `{colors.surface-glass-nav}` 叠加 `backdrop-filter: blur(12px)`，文字 `{colors.on-dark}`，高度 `66px`，阴影 `0 3px 7px rgba(0,0,0,0.35)`，圆角 `{rounded.none}`。
- 激活与悬停导航项使用 `{colors.glow-cyan}` 天光青微光与顶部/底部细光带，下拉子菜单落地为深炭灰配 `{colors.glow-cyan-soft}` 悬停行。

**`mobile-nav-drawer`** — 移动端暮光蓝灰抽屉
- 背景 `{colors.canvas-slate-deep}`，文字 `{colors.on-dark-warm}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.none}`，条目间使用 `{colors.hairline-dark}` 分隔，激活项以 `{colors.gold-primary}` 与左侧小四角星标示。

**`footer-section`** — 深炭灰稳重页脚
- 背景 `{colors.surface-footer}`，文字 `{colors.muted-dark}`，字体 `{typography.caption-sm}`，内边距 `48px 32px`，圆角 `{rounded.none}`，顶部可用一条极细 `{colors.hairline-gold}` 菱形分割线优雅承接正文。

## Do's and Don'ts

### Do
- **严守“只借视觉、不干涉内容”原则**：将本规范用于任意主题的产品与网页，页面栏目、真实文案和配图完全依据产品本身需求设计。
- **用“羊皮纸 + 暮光蓝灰 + 香槟金”建立高辨识度调性**：避免用生硬的 `#FFFFFF` 纯白和 `#000000` 纯黑对撞，改用 `#ece5d8` 与 `#3b4255` / `#3b4354` 营造温润高级感。
- **善用克制的双层内描边与星芒/菱形微件**：在主弹窗、精选卡片与章节分隔处适当点缀内缩金线、`✦` 与 `◆`，赋予页面精致手工艺质感。
- **保持清晰圆角层级**：主按钮一律使用舒展的 `{rounded.full}` 胶囊，核心面板使用 `{rounded.lg}`（`16px`），密集列表卡片使用 `{rounded.sm}`（`4px`）。
- **让玻璃质感与背景充分留白**：在大面积图片或柔和渐变上合理叠加 `backdrop-filter` 磨砂与轻度内高光，营造轻盈通透的层次。
- **在香槟金底色上坚持使用深墨字**：所有金色按钮与徽章上配 `{colors.ink-deep}`（`#24333c`），保证高对比可读性。

### Don't
- **严禁强行编造无关奇幻题材或角色内容**：不要为个人站、企业产品或 AI 工具硬加“祈愿/抽卡”“元素属性面板”“角色档案立绘”“原石/冒险等级”或任何游戏世界观文案。
- **不要过度堆砌古典花纹变成沉重繁琐的复古拟物**：四角星与菱形必须极简、细巧、对称，切忌满屏巴洛克卷草纹、粗重厚金边框或泛黄做旧污渍贴图。
- **不要使用刺眼的亮黄（`#FFFF00`）替代香槟金**：核心金色是低饱和哑光香槟 `{colors.gold-primary}`（`#d3bc8e`），过高饱和度会立刻显得廉价。
- **不要把 7 种可选分类色同时大面积平铺在界面上**：它们仅限用于极小面积的状态圆点、徽章边框或图表区分。
- **不要在大段正文中使用粗重展示字或发光文字阴影**：`{colors.glow-cyan}` 光晕仅用于顶部导航激活项或极少数强调锚点，正文保持干净利落。
- **不要混用生硬的零圆角粗野按钮**：核心主按钮应保持柔和胶囊形态，与暗色蓝灰/温润羊皮纸的优雅气质统一。

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| ultrawide | `>= 1680px` | 主内容区上限 `1360px` 居中，两侧保留充裕呼吸留白与可选垂直菱形锚点轨 |
| desktop | `1280px–1679px` | 默认桌面布局：`66px` 半透固定顶栏、3–4 列卡片网格、完整双层内框卡片 |
| laptop | `1024px–1279px` | 栅格间距收紧至 `16px–20px`，侧边目录栏可收起为悬浮图标停靠条 |
| tablet | `768px–1023px` | 顶栏切换为紧凑菜单入口，多列网格收至 2 列，弹窗宽度适配 `90vw` |
| mobile | `<= 767px` | 顶栏收缩至 `56px` 高，`{component.mobile-nav-drawer}` 抽屉接管导航；卡片转为 1–2 列流式堆叠，`{typography.display-xl}` 缩至 `32px–36px`，章节间距由 `{spacing.section}`（88px）收紧至 `48px` |

### Touch Targets
- 主/次胶囊按钮高度维持 `42px–46px`（`{component.button-primary-dark}`、`{component.button-primary-light}`、`{component.button-gold-filled}`），输入框高度 `44px`，移动端抽屉菜单条目高度 `>= 48px`，完整符合移动端 WCAG 触控面积要求。
- 列表卡片外环悬停态、导航青色光晕悬停态包裹在 `@media(any-hover:hover)` 内，避免触屏端粘滞高亮。

### Collapsing Strategy
- **顶部导航**：`768px` 以下收拢为左侧品牌标 + 右侧简洁图标与菜单键，点击滑出 `{component.mobile-nav-drawer}` 暮光蓝灰抽屉。
- **左侧目录/筛选侧栏**：在 `1024px` 以下从常驻侧边栏折叠为浮动的“目录/筛选”触发按钮，点击呼出羊皮纸或蓝灰半屏抽屉。
- **双层内描边与装饰微件**：移动端保留核心 `16px` 圆角、居中菱形分割线与胶囊按钮；适当简化过密的四角微饰与背景水印，确保小屏简洁清晰。
- **弹窗与表单**：移动端弹窗内边距由 `32px` 收紧至 `20px`，底部确认/取消双胶囊按钮保持等宽并排或全宽纵向堆叠。

### Image & Media Behavior
- 媒体卡片在不同断点保持固定宽高比（`16:9`、`4:3` 或 `1:1`），仅调整列数；圆形头像在各尺寸下始终保持 `1:1` 正圆与 `1px` 细金边。
- 若在移动端因性能限制需降级高模糊毛玻璃（`blur(40px)`），可平滑回退为 `blur(12px)` 并略微提高半透底色不透明度（`0.85–0.92`），保障文字对比度不下降。

## Iteration Guide

1. **内容优先，风格服从内容**：构建任何新页面时先敲定真实信息架构与文案，再按本规范映射色彩、字排与通用组件，绝不为凑视觉效果虚构无关板块。
2. **严格引用标准 Token**：开发与设计评审中直接使用 `{colors.canvas-parchment}`、`{colors.surface-slate}`、`{colors.gold-primary}`、`{component.button-primary-light}` 等键名，避免口语化近似取色。
3. **修改后运行一致性校验**：执行 `npx @google/design.md lint DESIGN-genshin.md`（或等价脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **明确当前页面的主表面极性**：一个页面或模块应明确以“羊皮纸浅色面”或“暮光蓝灰深色面”为主导（可局部互为弹窗/抽屉反差），避免无逻辑地随机交替底色。
5. **状态变体独立成项**：为按钮、标签或卡片新增状态时参照 `{component.button-gold-filled}` / `{component.button-gold-hover}` 与 `{component.filter-capsule-default}` / `{component.filter-capsule-active}` 单独建立 YAML 条目。
6. **克制装饰密度**：每个区块最多使用 1 条菱形分割线与适度四角星点缀，保持画面通透高级而非堆砌繁杂。

## Known Gaps

- **浅色羊皮纸与深色蓝灰的全量双主题映射表**：当前组件列表同时涵盖了浅色羊皮纸与深色蓝灰的核心常用原语，但未为每一个组件逐一成对列出 `-light` / `-dark` 双版本，完整双主题应用可按色彩章节的对应关系成对扩展。
- **复杂数据表格与高密度图表规范**：文档提供了 7 种可选分类强调色，但尚未定义多系列图表网格线、悬停 Tooltip 数值格式化及超大表格分页器细则。
- **动效物理参数量化**：文档归纳了轻盈弹性微缩放与渐进错开（Stagger）原则，但尚未为每个组件绑定精确的弹簧刚度/阻尼或贝塞尔曲线 Token。
- **商业字体替代边界**：`HYWenHei` 为商业授权字体，公开 Web 部署请严格切换至开源替代组合（`Noto Sans SC` / `HarmonyOS Sans SC` + `Plus Jakarta Sans` / `Outfit`）。
