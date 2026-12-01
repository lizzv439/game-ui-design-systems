---
version: alpha
name: StarRail-style-design-system
description: |
  A content-agnostic, Art Deco Space-Opera UI design system ("Celestial Obsidian, Champagne Brass-Gold & Architectural Ivory") distilled from the visual language of Honkai: Star Rail and its official web ecosystem. Distinct from warm rustic parchment or stark industrial brutalism, this system fuses 1920s Art Deco symmetry and gilded luxury with sleek modern sci-fi precision: deep starry obsidian-indigo canvases (`#0c0f1d`, `#1b1d2a`, `#242734`), luminous champagne brass-gold structural highlights (`#e1b066`, `#debe79`, `#db9a45`, `#dbc291`), and crisp architectural ivory contrast pills (`#f1f4f9`, `#ffffff`). Signature geometry pairs asymmetric opposite-corner rounded cards (`border-radius: 0 15px 0 15px`) with `1px` inset hairline double-frames, single-corner 45-degree chamfered tabs, stepped gold corner brackets, concentric orbital astrolabe rings, four-point stars (`✦`), diamond-ticked dividers, and gold-rimmed circular medallion controls. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  gold-brass: "#e1b066"
  gold-champagne: "#debe79"
  gold-brand: "#db9a45"
  gold-hover: "#e8b86f"
  gold-pressed: "#b57731"
  gold-pale: "#dbc291"
  gold-bronze: "#bd955b"
  gold-glow: "rgba(225,176,102,0.38)"
  gold-tint: "rgba(225,176,102,0.14)"
  canvas-black: "#000000"
  canvas-void-button: "#020407"
  canvas-obsidian: "#0c0f1d"
  surface-footer: "#111111"
  surface-obsidian-panel: "#1b1d2a"
  surface-obsidian-card: "#242734"
  surface-obsidian-elevated: "#343746"
  surface-scrim-navy: "rgba(5,8,17,0.8)"
  surface-glass-cosmic: "rgba(20,23,47,0.68)"
  surface-nav-dark: "rgba(0,0,0,0.82)"
  surface-ivory: "#f1f4f9"
  canvas-white: "#ffffff"
  on-dark: "#ffffff"
  ink-obsidian: "#0c0f1d"
  body-dark: "#d2d2d2"
  muted-dark: "#a0a4ac"
  caption-dark: "#7b7f8a"
  hairline-inset: "rgba(255,255,255,0.3)"
  hairline-dark: "rgba(255,255,255,0.14)"
  hairline-gold: "rgba(189,149,91,0.55)"
  border-slate: "#3c3f50"
  error: "#9e2830"
  warning: "#f49a34"
  success: "#2cc98a"
  accent-crimson: "#f84f36"
  accent-emerald: "#46de9d"
  accent-ice: "#47c7fd"
  accent-violet: "#df54ff"
  accent-solar: "#ffeb61"
  accent-indigo: "#6e67d0"
  accent-silver: "#b2adad"

typography:
  watermark-italic:
    fontFamily: Barlow Condensed
    fontSize: 96px
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: 0.06em
  display-hero:
    fontFamily: RPG_CN_Condensed
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0.06em
  display-section:
    fontFamily: RPG_CN_Condensed
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  heading-xl:
    fontFamily: Noto Sans SC
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.03em
  heading-lg:
    fontFamily: Noto Sans SC
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0.03em
  heading-md:
    fontFamily: Noto Sans SC
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.02em
  counter-deco:
    fontFamily: Barlow Condensed
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.08em
  nav-link:
    fontFamily: Noto Sans SC
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.06em
  body-strong:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.55
    letterSpacing: 0.01em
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
    fontFamily: Noto Sans SC
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.06em
  button-sm:
    fontFamily: Noto Sans SC
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.05em
  micro-label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.14em
  caption-sm:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.02em

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  deco: 15px
  lg: 20px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  button-obsidian-gold:
    backgroundColor: "{colors.canvas-void-button}"
    textColor: "{colors.gold-brand}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-gold-filled:
    backgroundColor: "{colors.gold-brass}"
    textColor: "{colors.ink-obsidian}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-gold-hover:
    backgroundColor: "{colors.gold-hover}"
    textColor: "{colors.ink-obsidian}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 28px
    height: 46px
  button-ivory-pill:
    backgroundColor: "{colors.surface-ivory}"
    textColor: "{colors.ink-obsidian}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 10px 24px
    height: 40px
  button-outline-gold:
    backgroundColor: "transparent"
    textColor: "{colors.gold-champagne}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 10px 22px
    height: 42px
  medallion-ring-button:
    backgroundColor: "{colors.surface-scrim-navy}"
    textColor: "{colors.gold-champagne}"
    rounded: "{rounded.full}"
    size: 42px
  tab-chamfer-default:
    backgroundColor: "{colors.surface-obsidian-panel}"
    textColor: "{colors.muted-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xs}"
    padding: 8px 18px
    height: 38px
  tab-chamfer-active:
    backgroundColor: "{colors.surface-ivory}"
    textColor: "{colors.ink-obsidian}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xs}"
    padding: 8px 18px
    height: 38px
  text-input-obsidian:
    backgroundColor: "{colors.surface-obsidian-panel}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 44px
  card-deco-diagonal:
    backgroundColor: "{colors.surface-glass-cosmic}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.deco}"
    padding: 24px
  card-obsidian-panel:
    backgroundColor: "{colors.surface-obsidian-panel}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  card-stepped-bracket:
    backgroundColor: "{colors.surface-obsidian-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: 20px
  modal-cosmic-glass:
    backgroundColor: "{colors.surface-obsidian-panel}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  list-row-gold-bar:
    backgroundColor: "transparent"
    textColor: "{colors.body-dark}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 16px 0px
  divider-diamond-rule:
    backgroundColor: "{colors.hairline-gold}"
    rounded: "{rounded.none}"
    height: 1px
  pagination-chamfer-dot:
    backgroundColor: "{colors.gold-champagne}"
    rounded: "{rounded.xs}"
    height: 6px
  badge-gold-deco:
    backgroundColor: "{colors.gold-champagne}"
    textColor: "{colors.ink-obsidian}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  badge-obsidian-meta:
    backgroundColor: "{colors.surface-obsidian-elevated}"
    textColor: "{colors.gold-pale}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  badge-error-crimson:
    backgroundColor: "{colors.error}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  primary-nav:
    backgroundColor: "{colors.surface-nav-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 68px
  floating-outline-rail:
    backgroundColor: "{colors.surface-obsidian-panel}"
    textColor: "{colors.muted-dark}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.md}"
    padding: 16px
  mobile-nav-drawer:
    backgroundColor: "{colors.canvas-obsidian}"
    textColor: "{colors.on-dark}"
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

这是一套提炼自《崩坏：星穹铁道》（Honkai: Star Rail）中/英官方站点与 HoYoWiki 知识库界面的**通用装饰艺术 × 太空歌剧 UI 设计系统（Art Deco Space-Opera Minimalism）**。它跳脱了冰冷极简工业风与温润古典羊皮纸，创造性地将 **1920 年代装饰艺术（Art Deco）的对称几何与奢华黄铜金**，植入到**深邃宇宙黑曜石与现代星际终端**之中，呈现出轻奢、精密、仪式感极强的复古未来美学。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取黑曜石×香槟黄铜金色彩体系、对角不对称圆角与单切角几何、星盘轨道微纹、阶梯角括与通用 UI 原语**，**绝不干预或规定目标产品的业务领域、信息架构、文案口吻或配图类型**。无论用于高端科技品牌站、AI 平台、创意工作室、知识库文档还是个人作品集，所有栏目与文案都应 100% 服务于目标产品本身，严禁强行编造星穹列车、跃迁、命途/遗器/光锥、星际开拓或二次元角色立绘等无关题材。

整套视觉系统通过**“深空黑曜石压底 + 建筑象牙白高反差反转 + 香槟黄铜金勾勒结构”**建立非凡的高级感：常规大面板沉入静谧的 `#0c0f1d` / `#1b1d2a` 星空墨蓝，高频切换按钮与关键胶囊则果断反转为明亮的建筑象牙白 `{colors.surface-ivory}`（`#f1f4f9`）配黑曜石墨字；介于黑白之间，由极其克制的香槟黄铜金（`#e1b066` / `#debe79` / `#db9a45`）以细线、阶梯角括、星盘刻度与四角星串联起全站的奢华秩序。

**核心特征（Key Characteristics）：**
- **黑曜石 × 香槟黄铜金 × 象牙白三阶质感**：比古典羊皮纸更冷峻锐利，比纯黑工业风更具人文华丽感；黑白反转按钮配细金勾边极具星际头等舱质感。
- **标志性对角不对称圆角与单角斜切**：卡片采用极具辨识度的**对角圆角**（`border-radius: 0 15px 0 15px` —— 左上/右下保持直角、右上/左下柔和圆弧），内部再套 `1px` 内缩细白线；层级标签则采用**右下角 45° 单斜切角**。
- **Art Deco 星盘与阶梯几何微件**：阶梯状金线边角括号、同心细金星盘轨道环、带菱形/圆点端头的细线分割、金圈圆形微章按钮与斜体低透明金色巨型水印字。
- **高密度知识与宏大展示双栖**：既能胜任全屏暗空展示页（深空毛玻璃 + 左侧垂直极细联系轨），又能完美驾驭高信息密度知识库（黑曜石模块化卡片 + 右侧粘性目录浮动轨）。

## Colors

> **风格提取来源：** 综合实测提取自 `sr.mihoyo.com/main`（中文主站）、`hsr.hoyoverse.com`（国际服主站及品牌 `--brand-*` / `--global-*` 变量表）与 `wiki.hoyolab.com/pc/hsr/*`（95 项真实 CSS 变量，含 `--light-brand-golden-*` / `--dark-brand-golden-*` 与黑曜石壳层色板），已剥离所有游戏专有命名。

### Champagne Brass-Gold Accents
- **Brass Gold（主黄铜金）** (`{colors.gold-brass}` — `#e1b066`)：最具代表性的 Art Deco 金属高亮色。用于激活态垂直短金条、高亮边框、金色实心主按钮及低透明斜体水印字（`opacity: 0.4`）。
- **Champagne Gold（香槟浅金）** (`{colors.gold-champagne}` — `#debe79`)：激活分页符、头像/卡片精选描边、线框金钮文字与圆形徽章金环。
- **Brand Gold（品牌暖金）** (`{colors.gold-brand}` — `#db9a45`)：深黑主按钮 `{component.button-obsidian-gold}` 上的标志性烫金字色（悬停提亮至 `{colors.gold-hover}` `#e8b86f`，按压沉至 `{colors.gold-pressed}` `#b57731`）。
- **Pale Champagne（淡香槟金）** (`{colors.gold-pale}` — `#dbc291`)：暗面元信息标签与高光文字。
- **Antique Bronze（古铜金）** (`{colors.gold-bronze}` — `#bd955b`)：次级装饰线条、边框与星盘刻度。
- **Gold Glow & Tint**：微弱金晕 `{colors.gold-glow}`（`rgba(225,176,102,0.38)`）与极淡铺底 `{colors.gold-tint}`（`rgba(225,176,102,0.14)`）。

### Cosmic Obsidian & Architectural Ivory Surfaces
- **Pure Black & Void Button**：极黑 `{colors.canvas-black}`（`#000000`）与深渊黑按钮底 `{colors.canvas-void-button}`（`#020407`，与 `{colors.gold-brand}` 对比度 `8.2:1`）。
- **Cosmic Obsidian Canvas（星际黑曜石主底）** (`{colors.canvas-obsidian}` — `#0c0f1d`)：深邃带微弱午夜靛蓝倾向的主画布与移动抽屉底色。
- **Footer Charcoal（稳重炭黑页脚）** (`{colors.surface-footer}` — `#111111`)：独立收尾页脚底面。
- **Obsidian Panel（主黑曜石面板）** (`{colors.surface-obsidian-panel}` — `#1b1d2a`)：高密度阅读模块、弹窗、输入框与浮动目录轨的标准容器底色。
- **Obsidian Card（提亮黑曜石卡）** (`{colors.surface-obsidian-card}` — `#242734`)：二级内容卡片、阶梯角括卡片与表头底色。
- **Obsidian Elevated（深灰蓝次层）** (`{colors.surface-obsidian-elevated}` — `#343746`)：暗色元信息徽章、分段底轨与卡片悬停提亮层。
- **Translucent Cosmic Glass**：深空暗幕 `{colors.surface-scrim-navy}`（`rgba(5,8,17,0.8)`）、半透星蓝玻璃 `{colors.surface-glass-cosmic}`（`rgba(20,23,47,0.68)`）与固定导航暗纱 `{colors.surface-nav-dark}`（`rgba(0,0,0,0.82)`）。
- **Architectural Ivory（建筑象牙白反转面）** (`{colors.surface-ivory}` — `#f1f4f9`) 与 `{colors.canvas-white}`（`#ffffff`）：用于深暗宇宙背景上极度醒目的白色胶囊按钮与激活态单斜切标签，配合 `{colors.ink-obsidian}` 形成 17.4:1 的极致高奢对比。

### Text Inks, Borders & Optional 7-Hue Categorical Accents
- **On Dark Pure White（高亮纯白）** (`{colors.on-dark}` — `#ffffff`)：暗底大标题与核心主文。
- **Obsidian Ink（浅/金底墨黑字）** (`{colors.ink-obsidian}` — `#0c0f1d`)：铺设在 `{colors.surface-ivory}`、`{colors.gold-brass}`、`{colors.gold-champagne}` 上的极深蓝黑文字（对比度 `9.7:1`–`17.4:1`）。
- **Body Dark（主正文浅灰）** (`{colors.body-dark}` — `#d2d2d2`)：长文阅读正文与列表标题。
- **Muted Dark（次要灰银）** (`{colors.muted-dark}` — `#a0a4ac`)：目录未选项、页脚链接与辅助文本（于 `#111111` 上对比度 `7.6:1`）。
- **Caption Dark（低权重注脚灰）** (`{colors.caption-dark}` — `#7b7f8a`)：时间戳与最弱层级辅助注释。
- **Hairlines & Borders**：内缩细白框 `{colors.hairline-inset}`（`rgba(255,255,255,0.3)`）、常规暗线 `{colors.hairline-dark}`（`rgba(255,255,255,0.14)`）、装饰细金线 `{colors.hairline-gold}`（`rgba(189,149,91,0.55)`）、输入暗框 `{colors.border-slate}`（`#3c3f50`）。
- **Semantic States**：深绯红报错 `{colors.error}`（`#9e2830`，配白字对比度 `7.6:1`）、警示琥珀 `{colors.warning}`（`#f49a34`）、成功青绿 `{colors.success}`（`#2cc98a`）。
- **Optional 7-Hue Celestial Accents（可选多维分类/图表色，仅限极小面积图标或标签点缀）**：珊瑚赤 `{colors.accent-crimson}`（`#f84f36`）、翡翠青 `{colors.accent-emerald}`（`#46de9d`）、星冰蓝 `{colors.accent-ice}`（`#47c7fd`）、电光紫 `{colors.accent-violet}`（`#df54ff`）、星芒黄 `{colors.accent-solar}`（`#ffeb61`）、深空靛紫 `{colors.accent-indigo}`（`#6e67d0`）、银灰 `{colors.accent-silver}`（`#b2adad`）。

## Typography

### Font Family
系统以**“修长压缩鎏金展示体 + 精致人文无衬线正文 + 装饰艺术数字计数”**构筑空间歌剧般的优雅排印：
- **RPG_CN_Condensed（官方压缩展示黑体）**：字形略微修长挺拔，搭配 `{colors.gold-brass}` 或纯白与宽字距（`0.05em–0.06em`），自带 Art Deco 海报的建筑纵深感。
- **Barlow Condensed / Adelle**：用于英文大标、超大斜体金色水印（`0.4` 透明）与典雅的 `01 / 05` 计数器。
- **Noto Sans SC / PingFang SC / Inter**：用于高密度参数表格、正文阅读、导航栏与微标，克制严谨且跨语种排版高度稳定。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.watermark-italic}` | 96px | 700 | 0.9 | 0.06em | 背景低透明斜体金色水印字母（`opacity: 0.4`） |
| `{typography.display-hero}` | 52px | 700 | 1.15 | 0.06em | 首屏修长展示主标题（常配两侧细金星标） |
| `{typography.display-section}` | 36px | 700 | 1.2 | 0.05em | 章节一级鎏金/纯白大标题 |
| `{typography.heading-xl}` | 28px | 700 | 1.3 | 0.03em | 详情页主标头、弹窗主标题 |
| `{typography.counter-deco}` | 28px | 600 | 1 | 0.08em | 典雅大号分式页码（`01 / 05`）与进度计数 |
| `{typography.heading-lg}` | 20px | 600 | 1.35 | 0.03em | 二级区块标题、卡片组标头 |
| `{typography.heading-md}` | 17px | 600 | 1.4 | 0.02em | 卡片主标题、信息表分组标题 |
| `{typography.body-strong}` | 16px | 600 | 1.55 | 0.01em | 列表重点标题、键值表主项 |
| `{typography.nav-link}` | 15px | 500 | 1.2 | 0.06em | 固定顶栏导航链接与移动抽屉项 |
| `{typography.button-lg}` | 15px | 600 | 1.2 | 0.06em | 主行动按钮文案 |
| `{typography.body-md}` | 15px | 400 | 1.65 | 0 | 标准正文阅读段落、说明文档与输入框文本 |
| `{typography.body-sm}` | 14px | 400 | 1.55 | 0 | 卡片摘要、表格数据与次要描述 |
| `{typography.button-sm}` | 13px | 600 | 1.2 | 0.05em | 单斜切标签、象牙白胶囊钮与线框金钮 |
| `{typography.micro-label}` | 12px | 500 | 1.2 | 0.14em | 宽字距英文微标、分类徽章与轨边竖字 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0.02em | 浮动目录项、日期与页脚细则 |

### Principles
1. **建筑对称与舒展字距**：所有核心标题普遍保持 `0.03em–0.06em` 微宽字距，左右对称嵌一枚细小四角星（`✦`）或水平菱形金线，自带纪念碑般的庄重与浪漫。
2. **多语言弹性排印**：按钮与标签预留充足水平内边距，确保中/英文切换时文字不挤压斜切边角或内缩框线。
3. **正文轻盈耐读**：在华丽的金黑外框之内，正文回归干净无衬线 `{typography.body-md}`（`15px / 1.65`），保持长文与复杂信息表的高效率阅读。

### Note on Font Substitutes
官方 `RPG_CN_Condensed` 与 `Adelle` 属于定制/商业授权字体，在通用 Web 项目中推荐以下免费开源 Google Fonts 组合：
- **修长展示标题替代**：英文用 **Cinzel (600 / 700)**（经典 Art Deco 仪式感）或 **Barlow Condensed (600 / 700)**（现代修长几何感）；中文用 **Noto Serif SC (700)**（偏奢华古典）或 **Noto Sans SC (700)** 略微收窄字宽并拉宽 `0.05em` 字距。
- **正文与数据通用栈**：**Inter (400 / 500 / 600)** + **Noto Sans SC (400 / 600)**。

## Layout

### Spacing System
- **基准单位**：`4px` / `8px` 双阶体系（呼应实测 `--global-spacing-1..13` 4px 步进）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (96px)。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面板块、滚动节奏与功能组织完全取决于目标产品自身；本系统提供两种高度通用的 Art Deco 空间框架：
  - **展示型深空画廊框架**：顶部固定深黑阴影导航条 + 左侧极细垂直联系/引导线（缀同心圆点） + 居中对角圆角毛玻璃主卡片，卡片内缩 `1px` 细白框。
  - **高密度模块化阅读框架**：主体单列/双列黑曜石模块卡片（`max-width: 960px–1120px`）+ 右侧粘性悬浮目录与快捷操作栏 `{component.floating-outline-rail}`，适合文档、知识库、产品参数页或长篇专题。

### Whitespace Philosophy
留白是一种**“深邃静谧的星际剧场感”**。让大面积午夜黑曜石 `{colors.canvas-obsidian}` 沉淀视觉重量，把金线、象牙白胶囊与内容卡片置于剧场追光中央，做到华丽而不杂乱、精密而不拥挤。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 深空黑曜底 | 纯色深空底或极淡星轨/圆弧暗纹 | 主画布（`{colors.canvas-obsidian}`）、页脚 |
| 1 — 细框与双层内框 | 外轮廓 `1px solid {colors.border-slate}` + 内缩 `6px` 细线 `{colors.hairline-inset}` / `{colors.hairline-gold}` | 对角圆角卡 `{component.card-deco-diagonal}`、阶梯角括卡 |
| 2 — 黑曜石模块化面板 | `{colors.surface-obsidian-panel}` / `{colors.surface-obsidian-card}` + 极轻投影 | 知识库阅读区块、表单输入、浮动目录轨 |
| 3 — 高透星际毛玻璃 | `{colors.surface-glass-cosmic}` + `backdrop-filter: blur(24px–40px)` + 顶栏深影 `0 1px 9px 1px rgba(0,0,0,0.64)` | 固定导航顶栏、悬浮覆层卡与独立模态弹窗 `{component.modal-cosmic-glass}` |

### Decorative Depth
- **星盘同心轨道与 45° 引导线**：在专题页或图表背景中用极细 `{colors.hairline-gold}` 勾勒同心圆环、虚线圆弧、刻度圈与带小菱形端头的 45° 斜向引出线。
- **阶梯状金线边角括号（Stepped Corner Brackets）**：在精选展示卡片四角使用双阶梯折线金框，比普通直角括号更具 1920s Art Deco 建筑浮雕感。
- **低透明斜体金色水印**：重要人物/专题摘要背后置入 `opacity: 0.4` 的大号斜体 `{colors.gold-brass}` 英文关键词，营造电影字幕般的纵深。
- **破框视觉张力（可选）**：重点主图或产品渲染图允许顶部微微探出对角圆角卡片的上细框线，制造精致立体层次。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 全宽导航条、页脚、列表行与细金分割线 |
| `{rounded.xs}` | 4px | 单斜切角标签、不对称分页小点、金属徽章 |
| `{rounded.sm}` | 8px | 黑金主按钮、金色实心按钮、线框金钮、输入框与阶梯角括卡 |
| `{rounded.md}` | 12px | 黑曜石阅读面板、浮动目录轨与通用容器 |
| `{rounded.deco}` | 15px | **标志性对角圆角卡片**（实际应用为 `border-radius: 0 15px 0 15px` —— 左上/右下 `0px`，右上/左下 `15px`） |
| `{rounded.lg}` | 20px | 大型独立毛玻璃模态弹窗 |
| `{rounded.full}` | 9999px | 象牙白反转胶囊按钮与金圈正圆微章控制键 |

### Art Deco Geometric Micro-Motifs
- **对角双圆角 + 内缩细框**：`border-radius: 0 15px 0 15px` 搭配内缩 `5px–6px` 的 `1px solid {colors.hairline-inset}`，一眼即识。
- **右下角 45° 单斜切标签**：切换步骤或档位的紧凑标签采用 `clip-path: polygon(0 0, 100% 0, 100% calc(100% - 8px), calc(100% - 8px) 100%, 0 100%)`，激活时整体亮为象牙白 `{colors.surface-ivory}`。
- **激活竖向短金条**：列表行激活时在最左侧亮起一枚 `3px–4px` 宽、约 `20px` 高的 `{colors.gold-brass}` 实心短竖条。
- **菱形与四角星端头线**：水平分割线中央或两端缀极小空心菱形或 `✦` 四角星。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——高端硬件/工业产品图、暗调摄影、架构可视化、界面演示或精选插画均可展现极佳质感。
- 图片容器可选用对角圆角 `0 15px 0 15px` 或带阶梯金线角括的 `8px` 圆角暗框，非激活缩略图略微压暗以突出当前选中项。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、品牌官网或知识库产品。

### Buttons

**`button-obsidian-gold`** — 深渊黑烫金主按钮
- 背景 `{colors.canvas-void-button}`（悬停 `#101113`），描边 `1px solid {colors.hairline-gold}`，文字 `{colors.gold-brand}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.sm}`（`8px`）。
- 极其克制高雅的品牌主按钮，适合重要提交与预约动作。

**`button-gold-filled`** + **`button-gold-hover`** — 香槟黄铜金实心主按钮
- 默认背景 `{colors.gold-brass}`，悬停 `{colors.gold-hover}`，按压 `{colors.gold-pressed}`；文字统一 `{colors.ink-obsidian}`，高度 `46px`，圆角 `{rounded.sm}`（`8px`）。

**`button-ivory-pill`** — 象牙白反转胶囊按钮
- 背景 `{colors.surface-ivory}`，文字 `{colors.ink-obsidian}`，字体 `{typography.button-sm}`，高度 `40px`，圆角 `{rounded.full}`。
- 暗色黑曜石面板中最干脆醒目的次级/阅读切换胶囊。

**`button-outline-gold`** — 香槟金线框次级按钮
- 背景透明，描边 `1px solid {colors.hairline-gold}`，文字 `{colors.gold-champagne}`，高度 `42px`，圆角 `{rounded.sm}`（`8px`）；悬停铺设极淡 `{colors.gold-tint}`。

**`medallion-ring-button`** — 金圈正圆微章控制键
- 背景 `{colors.surface-scrim-navy}`，描边 `1px solid {colors.gold-champagne}`，图标 `{colors.gold-champagne}`，尺寸 `42×42px`，圆角 `{rounded.full}`，用于轮播箭钮、音频控制与快捷工具键。

### Tabs & Inputs

**`tab-chamfer-default`** + **`tab-chamfer-active`** — 单斜切角档位标签
- 右下角应用 `8px` 45° 单斜切，高度 `38px`。默认态 `{colors.surface-obsidian-panel}` 配 `{colors.muted-dark}`；激活态翻转为明亮象牙白 `{colors.surface-ivory}` 配 `{colors.ink-obsidian}` 墨字，层次瞬间拉开。

**`text-input-obsidian`** — 黑曜石输入框
- 背景 `{colors.surface-obsidian-panel}`，描边 `1px solid {colors.border-slate}`，文字 `{colors.on-dark}`，高度 `44px`，圆角 `{rounded.sm}`（`8px`）；聚焦态描边切为 `1.5px solid {colors.gold-brass}` 配微金晕 `{colors.gold-glow}`。

### Cards, Panels & Lists

**`card-deco-diagonal`** — 对角圆角内框展示卡
- 背景 `{colors.surface-glass-cosmic}` 叠 `backdrop-filter: blur(20px)`，外轮廓采用 `border-radius: 0 15px 0 15px`（引用 `{rounded.deco}`），内缩 `6px` 嵌套 `1px solid {colors.hairline-inset}` 细框，内边距 `24px`。

**`card-obsidian-panel`** — 模块化黑曜石阅读面板
- 背景 `{colors.surface-obsidian-panel}`，描边 `1px solid {colors.hairline-dark}`，圆角 `{rounded.md}`（`12px`），内边距 `24px`，用于文档章节、键值参数表与结构化信息展示。

**`card-stepped-bracket`** — 阶梯金线角括精选卡
- 背景 `{colors.surface-obsidian-card}`，四角缀 Art Deco 阶梯状细金角括 `{colors.hairline-gold}`，圆角 `{rounded.sm}`（`8px`），内边距 `20px`。

**`modal-cosmic-glass`** — 深空装饰艺术模态弹窗
- 背景 `{colors.surface-obsidian-panel}`，外包 `1px solid {colors.hairline-gold}`，圆角 `{rounded.lg}`（`20px`），内边距 `32px`，右上角可隐现极淡星盘圆弧水印。

**`list-row-gold-bar`** — 竖金条细线列表行
- 透明底，底边 `1px solid {colors.hairline-dark}`，文字 `{colors.body-dark}`，内边距 `16px 0`；激活或悬停时左侧亮起 `3px × 20px` `{colors.gold-brass}` 竖条且文字提亮至 `{colors.on-dark}`。

### Ornaments, Badges, Navigation & Footer

**`divider-diamond-rule`** — 菱形端头细金分割线
- `1px` `{colors.hairline-gold}` 细线，两端或正中嵌一枚细小菱形或四角星（`✦`）。

**`pagination-chamfer-dot`** — 不对称切角分页指示块
- 高度 `6px`，默认暗灰微块，激活态拉长并亮起 `{colors.gold-champagne}`，左上角略作圆角修饰。

**`badge-gold-deco`** / **`badge-obsidian-meta`** / **`badge-error-crimson`** — 鎏金、暗曜与绯红徽章
- 圆角 `{rounded.xs}`（`4px`），内边距 `3px 10px`。鎏金用于精选主标；黑曜淡金用于元数据标签；深绯红 `{colors.error}` 配纯白字用于错误/重要告警（可选 7 色分类点缀可作微型圆点辅标）。

**`primary-nav`** — 深黑阴影固定顶栏
- 背景 `{colors.surface-nav-dark}`，高度 `68px`，阴影 `0 1px 9px 1px rgba(0,0,0,0.64)`，圆角 `{rounded.none}`。链接保持宽字距 `{typography.nav-link}`，右侧配金圈圆形工具键与黑金主按钮。

**`floating-outline-rail`** — 右侧悬浮目录与快捷轨
- 背景 `{colors.surface-obsidian-panel}`，描边 `1px solid {colors.hairline-dark}`，圆角 `{rounded.md}`（`12px`），粘性停靠于长页面右侧，当前阅读章节以 `{colors.gold-brass}` 与左侧小菱形标示。

**`mobile-nav-drawer`** — 移动端深空抽屉
- 背景 `{colors.canvas-obsidian}`，条目间以 `1px solid {colors.hairline-dark}` 分割，当前项点亮 `{colors.gold-champagne}` 与左侧短金条。

**`footer-section`** — 炭黑深空页脚
- 背景 `{colors.surface-footer}`，顶边 `1px solid {colors.border-slate}`，文字 `{colors.muted-dark}`，内边距 `48px 32px`，圆角 `{rounded.none}`。

## Do's and Don'ts

### Do
- **严格隔离设计语言与具体业务内容**：只应用黑曜石×香槟黄铜金×象牙白的配色、对角圆角与 Art Deco 微几何；页面栏目、真实文案与视觉资产完全由目标产品自身决定。
- **把“黑曜石 + 象牙白反转”作为高效层级工具**：用暗色面板承载长内容，用高对比 `{colors.surface-ivory}` 象牙白胶囊与单斜切激活标签迅速标出关键操作。
- **克制使用香槟黄铜金，确保轻奢不俗艳**：金色聚焦于 `1px` 细框、阶梯角括、星盘细线、竖向小金条与核心主按钮，单屏面积控制在 `10%` 以内。
- **保持对角圆角（`0 15px 0 15px`）方向一致**：全站统一“左上/右下直角、右上/左下圆角”的方向，配合内缩 `1px` 细框形成高度辨识的家族语言。
- **在所有金色与象牙白表面强制使用黑曜石深墨字 `{colors.ink-obsidian}`**：保证高对比度与精致质感。

### Don't
- **严禁强行编造无关太空列车或游戏剧情内容**：不要为企业站、技术工具或个人主页硬加“星穹列车”“跃迁抽卡”“遗器/光锥/命途面板”或强塞二次元角色立绘。
- **不要把高饱和亮黄（`#FFFF00`）当成黄铜金**：本系统的金色是低饱和暖调香槟黄铜（`#e1b066` / `#debe79` / `#db9a45`），过度刺眼的柠檬黄会破坏 Art Deco 优雅气质。
- **不要在每块卡片上同时堆砌星盘、阶梯角括、对角圆角与水印**：每个区块精选 1–2 个几何特征即可，保留黑曜石底面的静谧高级感。
- **不要硬编码固定像素宽度导致移动端横滚**：所有容器在窄屏必须优雅流式折叠。

## Responsive Behavior

### Breakpoints

| Name | Width / Condition | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 内容容器上限 `1360px` 居中，保留左侧细线联系轨与右侧粘性目录轨 |
| desktop | `1280px–1599px` | 默认桌面布局：`68px` 固定顶栏、完整对角圆角展示卡与双栏/模块阅读区 |
| laptop | `1024px–1279px` | 栅格槽宽收紧至 `16px–20px`，右侧浮动目录轨贴边收敛 |
| tablet | `768px–1023px` | 顶栏折叠为汉堡抽屉，右侧浮动目录轨收起为右下悬浮“目录”圆钮 |
| mobile | `<= 767px`（含 `<= 479px` portrait） | 全宽流式单列排布（严禁沿用桌面固定 `font-size: 50px` 造成横滚），顶栏 `56px` 展开 `{component.mobile-nav-drawer}`，`{typography.display-hero}` 缩至 `32px–38px`，对角圆角微调为 `0 12px 0 12px`，区块间距由 `{spacing.section}`（96px）收紧至 `48px` |

### Touch Targets
- 所有主/次按钮高度 `40px–46px`，金圈圆形微章按钮 `42×42px`（移动端扩至 `44×44px`），输入框 `44px`，单斜切标签高度 `38px`（配上下外距确保 `>= 44px` 点击热区），移动端抽屉条目高度 `>= 52px`。
- 金色悬停提亮、列表竖金条浮现与微金晕效果包裹在 `@media(any-hover:hover)` 内，避免触屏粘滞。

### Collapsing Strategy
- **顶部导航 → 移动端深空抽屉**：`1024px` 以下隐藏横向链接，保留左侧品牌标与右侧主按钮/汉堡触发键，展开 `{component.mobile-nav-drawer}`。
- **右侧粘性目录轨 → 悬浮目录圆钮**：`1024px` 以下隐藏 `{component.floating-outline-rail}`，在右下角提供一枚 `{component.medallion-ring-button}` 点击展开目录抽屉。
- **多列卡片与参数表**：移动端收至单列流式排布，单斜切标签栏改为可横向平滑滚动条，隐藏过大的背景斜体水印以保持洁净。

### Image & Media Behavior
- 展示图保持固定几何比例（`16:9` 或 `4:3`），对角圆角与内缩框线在窄屏等比微缩。
- 移动端若遇性能瓶颈，可将 `blur(40px)` 宇宙毛玻璃平滑降级为 `blur(10px)` + `rgba(20,23,47,0.88)` 高不透明深蓝底，确保文字清晰锐利。

## Iteration Guide

1. **内容与结构优先，Art Deco 语法为内容加冕**：先定产品真实栏目，再映射本规范的色彩与通用组件。
2. **直接引用 Frontmatter Token**：设计与研发协作中精确使用 `{colors.canvas-obsidian}`、`{colors.gold-brass}`、`{colors.surface-ivory}`、`{component.card-deco-diagonal}`、`{component.tab-chamfer-active}`。
3. **编辑后执行校验**：运行 `npx @google/design.md lint DESIGN-starrail.md`（或等价校验脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **保持对角圆角与单斜切语法的克制统一**：主展示卡用 `0 15px 0 15px`，紧凑档位切换用右下 `8px` 单斜切，阅读面板用规整 `12px` 圆角，层次井然不冲突。
5. **状态变体显式建项**：参照 `{component.button-gold-filled}` / `{component.button-gold-hover}` 与 `{component.tab-chamfer-default}` / `{component.tab-chamfer-active}` 单独建立 YAML 条目。

## Known Gaps

- **官方桌面站点依赖 UA 分流而非纯 CSS 断点**：实测中 `sr.mihoyo.com/main` 与 `hsr.hoyoverse.com` 在桌面 UA 缩小至 `390px` 时保持 `font-size: 50px` 横滚（移动端由服务端/UA 切换 `.mobile` 样式），本文档在 `Responsive Behavior` 中已按现代响应式 Web 最佳实践补齐流畅折叠规范。
- **日间浅色主题未内置**：本设计系统为纯粹的深空黑曜石原生美学，虽含象牙白反转按钮与标签，但未定义全白浅色页面底色体系。
- **商业/定制字体替代边界**：`RPG_CN_Condensed` 与 `Adelle` 为定制/商业字体，公开 Web 项目请使用开源替代方案（`Cinzel` / `Barlow Condensed` + `Noto Sans SC` / `Noto Serif SC` + `Inter`）。
- **星盘/粒子动效实现代码未内嵌**：文档规范了同心轨道与微光动效原则，具体 Canvas/SVG 实现需结合目标前端技术栈编写。
