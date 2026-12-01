---
version: alpha
name: DeltaForce-style-design-system
description: |
  A content-agnostic, modern tactical HUD UI design system ("Night-Vision Phosphor Emerald & Matte Gunmetal") distilled from the visual language of Delta Force and its official web properties. Built for high-efficiency telemetry, rapid scanning, and disciplined visual restraint, the system anchors every view in deep phosphor-tinted obsidian and matte gunmetal surfaces (`#000000`, `#020807`, `#0b0f0f`, `#111618`, `#272e33`), illuminated surgically by signature night-vision emerald (`#0ff796` / `#11f89e`) and high-urgency tactical orange (`#ff6c00`) or olive-gold (`#f4cf67`). Typography pairs ultra-tall condensed uppercase display headers (`DharmaGothicE` / `Barlow Condensed`) and wide-tracked eyebrow labels (`0.18em`) with precision DIN engineering figures (`DIN-2014`) and crisp neutral sans-serif prose. Geometry stays razor-sharp at `0px` with selective `50%` circular outlined icon controls, characterized by jagged stepped diagonal section seams, outer-framed glow buttons, detached flanking tab tick marks, vertical emerald date pipes, corner L-brackets, and scroll-faded list masks. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  emerald-primary: "#0ff796"
  emerald-bright: "#11f89e"
  emerald-mid: "#12e38d"
  emerald-deep: "#10c47c"
  emerald-glow: "rgba(10,241,170,0.45)"
  emerald-tint: "rgba(15,247,150,0.16)"
  on-signal: "#000000"
  accent-orange: "#ff6c00"
  accent-orange-tint: "rgba(255,108,0,0.22)"
  accent-gold: "#f4cf67"
  canvas-black: "#000000"
  canvas-phosphor-black: "#020807"
  canvas-obsidian: "#0b0f0f"
  surface-slate-dark: "#111618"
  surface-gunmetal: "#272e33"
  surface-gunmetal-hover: "#464a4a"
  surface-panel-glass: "rgba(33,38,39,0.78)"
  surface-card-charcoal: "rgba(49,49,52,0.74)"
  surface-dropdown-dark: "rgba(16,20,20,0.88)"
  surface-scrim: "rgba(0,0,0,0.75)"
  on-dark: "#ffffff"
  ink-offwhite: "#e7e7e7"
  body-muted: "#b8b8b8"
  nav-muted: "#9d9e9e"
  caption-muted: "#727476"
  border-dark: "rgba(255,255,255,0.14)"
  border-gunmetal: "#4b5055"
  border-hairline: "rgba(138,138,138,0.45)"
  border-emerald: "#11f8a0"
  error: "#ff3b3b"
  warning: "#ffb020"
  info: "#00d4ff"

typography:
  display-hero:
    fontFamily: DharmaGothicE_ExBold
    fontSize: 80px
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: 0.02em
  display-section:
    fontFamily: DharmaGothicE_ExBold
    fontSize: 56px
    fontWeight: 800
    lineHeight: 0.96
    letterSpacing: 0.02em
  heading-xl:
    fontFamily: Noto Sans SC
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.02em
  heading-lg:
    fontFamily: Noto Sans SC
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.01em
  heading-md:
    fontFamily: DIN-2014_Demi
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0.04em
  eyebrow-tracked:
    fontFamily: DIN-2014_Regular
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.18em
  nav-primary:
    fontFamily: Noto Sans SC
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  nav-micro:
    fontFamily: DIN-2014_Regular
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: 0.08em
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
    lineHeight: 1.6
    letterSpacing: 0
  body-sm:
    fontFamily: Noto Sans SC
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  telemetry-lg:
    fontFamily: DIN-2014_Demi
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.04em
  telemetry-sm:
    fontFamily: DIN-2014_Regular
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.06em
  button-lg:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.04em
  button-sm:
    fontFamily: DIN-2014_Demi
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.08em
  caption-sm:
    fontFamily: Noto Sans SC
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.02em

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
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
  button-emerald-primary:
    backgroundColor: "{colors.emerald-primary}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 28px
    height: 48px
  button-emerald-framed:
    backgroundColor: "{colors.emerald-deep}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 32px
    height: 48px
  button-tactical-outline:
    backgroundColor: "{colors.surface-panel-glass}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 10px 24px
    height: 42px
  button-orange-priority:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 10px 22px
    height: 42px
  button-gold-secondary:
    backgroundColor: "{colors.accent-gold}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 10px 22px
    height: 42px
  icon-circle-outline:
    backgroundColor: "transparent"
    textColor: "{colors.ink-offwhite}"
    rounded: "{rounded.full}"
    size: 36px
  tab-tick-default:
    backgroundColor: "transparent"
    textColor: "{colors.nav-muted}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 10px 18px
    height: 42px
  tab-tick-active:
    backgroundColor: "transparent"
    textColor: "{colors.emerald-primary}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 10px 18px
    height: 42px
  rail-tab-default:
    backgroundColor: "{colors.canvas-obsidian}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  rail-tab-active:
    backgroundColor: "{colors.emerald-mid}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  text-input-hud:
    backgroundColor: "{colors.surface-slate-dark}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 10px 14px
    height: 44px
  text-input-hud-focused:
    backgroundColor: "{colors.canvas-obsidian}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 10px 14px
    height: 44px
  card-gunmetal:
    backgroundColor: "{colors.surface-card-charcoal}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 20px
  card-gunmetal-active:
    backgroundColor: "{colors.surface-panel-glass}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 20px
  panel-telemetry:
    backgroundColor: "{colors.surface-slate-dark}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 24px
  panel-dropdown-dark:
    backgroundColor: "{colors.surface-dropdown-dark}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 8px 0px
  feature-column-dark:
    backgroundColor: "{colors.surface-gunmetal}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 24px
  scroll-track-orange:
    backgroundColor: "{colors.accent-orange}"
    rounded: "{rounded.none}"
    height: 4px
  seam-divider-emerald:
    backgroundColor: "{colors.emerald-primary}"
    rounded: "{rounded.none}"
    height: 2px
  badge-emerald:
    backgroundColor: "{colors.emerald-primary}"
    textColor: "{colors.on-signal}"
    typography: "{typography.nav-micro}"
    rounded: "{rounded.none}"
    padding: 2px 8px
  badge-orange:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.on-signal}"
    typography: "{typography.nav-micro}"
    rounded: "{rounded.none}"
    padding: 2px 8px
  eyebrow-bar:
    backgroundColor: "{colors.canvas-obsidian}"
    textColor: "{colors.emerald-primary}"
    typography: "{typography.eyebrow-tracked}"
    rounded: "{rounded.none}"
    padding: 6px 12px
  primary-nav-framed:
    backgroundColor: "{colors.surface-dropdown-dark}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    height: 60px
  mobile-nav-drawer:
    backgroundColor: "{colors.canvas-phosphor-black}"
    textColor: "{colors.ink-offwhite}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    padding: 24px
  footer-section:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.nav-muted}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 48px 32px
---

## Overview

这是一套提炼自《三角洲行动》（Delta Force）中/英官方站点与战术 HUD 界面的**通用现代军工战术风 UI 设计系统（Modern Mil-Spec & Night-Vision Phosphor HUD）**。它以**极低眩光的哑光枪灰与夜视仪墨黑**为基底，用具有极强夜视显像穿透力的**荧光翡翠绿**（`#0ff796`）确立交互信号，再以克制的**战术橙**（`#ff6c00`）或**橄榄金**（`#f4cf67`）承载高危/高优焦点，整体呈现出精准、肃杀、高速响应的现代防御软件与精密仪器质感。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取色彩体系、压缩字体排印、锐角与外框几何、刻度分割线及通用 HUD 组件样式**，**绝不干预或规定目标产品的业务领域、信息架构、文案口吻或视觉素材**。无论是开发者平台、安全监控控制台、性能分析工具、AI 产品介绍还是个人作品集，内容结构与文案都必须 100% 服务于目标产品本身，严禁强行编造武器改装、撤离点、干员/载具参数、战术小队或任何军事射击题材文案与配图。

与纯平面暗黑工业风不同，本系统的辨识度来自**光学磷光反馈与高精度战术瞄具微几何**：组件主体保持 `{rounded.none}`（`0px`）锐角与哑光半透明枪灰底面，但通过**外层独立细框线**、**底边分离式刻度短横（Flanking Ticks）**、**折线阶梯状翡翠绿区块接缝**、**顶缘倒三角缺口**、**日期左侧垂直绿竖线**以及**极克制的磷光投影**（`0 0 12px rgba(10,241,170,0.45)`），让深色界面在保持高度理性的同时拥有利落、锐利的动态张力。

**核心特征（Key Characteristics）：**
- **哑光枪灰墨黑 × 荧光翡翠绿 × 战术橙**：以带微弱墨绿/冷钢倾向的黑灰（`#020807`、`#0b0f0f`、`#111618`、`#272e33`）替代无情绪纯灰，让 `#0ff796` 荧光翡翠绿在任何屏幕上都能瞬间跳脱。
- **高瘦压缩大标 + 宽字距眉标 + DIN 工程数据**：用极高瘦的压缩粗体全大写制造强烈视觉冲击，上方叠 `0.18em` 拉宽字距的微型眉标（如 `S Y S T E M` / `O V E R V I E W`），数字与日期全部采用等宽对齐的 DIN 工程字形。
- **锐角零圆角 + 悬浮外框结构**：面板、按钮、卡片、导航栏统一 `{rounded.none}`（`0px`）；重点按钮采用“实心核心 + 外扩 3–4px 细边框线”的双层战术结构，仅社交/工具小图标使用 `50%` 正圆细线框形成点缀。
- **分离式刻度线与折线接缝**：激活标签底边带左右断开的微短刻度线；章节之间可用折线阶梯状发光绿边切分，强化精确制图与硬核终端节奏。
- **快进快出、无冗余弹跳的机械响应**：微交互与切屏利落干脆，用边框瞬间亮起、文字磷光微亮与边沿渐变滚动遮罩传达专业效率感。

## Colors

> **风格提取来源：** 综合实测提取自 `df.qq.com`（中文主站与活动门户）、`playdeltaforce.com`（国际服主站与档案子页）及现代战术 HUD 色彩分析，已完全去除游戏专属条目名称，抽象为通用语义色板。

### Phosphor Emerald & Tactical Signals
- **Phosphor Emerald（主荧光翡翠绿）** (`{colors.emerald-primary}` — `#0ff796`)：整套系统最核心的标志性信号色。用于主行动按钮、导航悬停高亮与下划线、激活标签文字与底刻度线、区块折线发光接缝及重点指标聚焦。
- **Bright Emerald Border（亮翠边框绿）** (`{colors.emerald-bright}` — `#11f89e`)：激活卡片边框、日期左侧垂直分隔细条（`| 2026.12.01`）与高亮焦点边线。
- **Mid Emerald Fill（中翠绿填充）** (`{colors.emerald-mid}` — `#12e38d`)：侧栏激活标签与渐变按钮中段主色。
- **Deep Emerald Action（沉稳翡翠绿）** (`{colors.emerald-deep}` — `#10c47c`)：大面积双层外框主 CTA 填充底色，比荧光绿略收敛，适合大按钮耐看呈现。
- **Phosphor Glow（磷光微晕）** (`{colors.emerald-glow}` — `rgba(10,241,170,0.45)`)：激活控件外围极克制的夜视仪磷光投影与文字微光。
- **Emerald Soft Tint（翡翠半透铺底）** (`{colors.emerald-tint}` — `rgba(15,247,150,0.16)`)：选中行、状态面板与轻度聚焦态的半透明底色。
- **On Signal Ink（亮信号底绝对黑字）** (`{colors.on-signal}` — `#000000`)：铺设在 `{colors.emerald-primary}`、`{colors.accent-orange}`、`{colors.accent-gold}` 上的强制纯黑文字（对比度 `6.6:1`–`14.7:1`）。
- **Tactical Orange（高优战术橙）** (`{colors.accent-orange}` — `#ff6c00`)：高关注度次级强调色，用于重点专栏小标题、垂直高亮分割线、滚动进度指示条与紧急/精选行动按钮（配 `{colors.accent-orange-tint}` 半透铺底）。
- **Tactical Olive-Gold（哑光军工金）** (`{colors.accent-gold}` — `#f4cf67`)：可选的温暖金属替代强调色，用于次级重点高亮、列表悬停反馈或特殊栏目区分。

### Matte Gunmetal & Obsidian Surfaces
- **Pure Black Base（绝对黑底幕）** (`{colors.canvas-black}` — `#000000`)：全局底层画布、深黑页脚与最高反差展示背景。
- **Phosphor Green-Black（墨绿夜视黑）** (`{colors.canvas-phosphor-black}` — `#020807`)：带有极微弱冷绿倾向的深暗画布，用于媒体展示区与移动端全屏抽屉，与 `#0ff796` 具备天然色相呼应。
- **Obsidian Ground（暗夜黑曜底）** (`{colors.canvas-obsidian}` — `#0b0f0f`)：默认深色主体内容画布与侧轨未选中基底。
- **Dark Slate Panel（冷钢暗面板）** (`{colors.surface-slate-dark}` — `#111618`)：数据面板、表单输入容器与独立遥测信息块基底。
- **Matte Gunmetal（哑光枪灰层）** (`{colors.surface-gunmetal}` — `#272e33`)：次级特性列卡片与深灰结构面板，悬停可轻提至 `{colors.surface-gunmetal-hover}`（`#464a4a`）。
- **Translucent Gunmetal（半透枪灰面板）** (`{colors.surface-panel-glass}` — `rgba(33,38,39,0.78)`)：悬浮于背景图或暗色渐变之上的激活态卡片与战术线框按钮底面。
- **Translucent Charcoal Card（半透炭灰卡）** (`{colors.surface-card-charcoal}` — `rgba(49,49,52,0.74)`)：常规列表卡片默认表面，兼顾背景穿透感与文字清晰度。
- **Dark Nav & Dropdown（深墨导航与下拉）** (`{colors.surface-dropdown-dark}` — `rgba(16,20,20,0.88)`)：悬浮外框顶栏与二级下拉菜单面板。
- **Modal Scrim（遮罩压暗）** (`{colors.surface-scrim}` — `rgba(0,0,0,0.75)`)：弹窗与加载状态的全屏深黑遮罩。

### Text Inks, Borders & Semantic
- **On Dark Pure White（高亮纯白）** (`{colors.on-dark}` — `#ffffff`)：大标题、激活卡片标题与焦点图标。
- **Off-White Primary Ink（哑光冷白主字）** (`{colors.ink-offwhite}` — `#e7e7e7`)：绝大多数暗底正文、卡片标题与常规按钮文字，比纯白柔和不刺眼（于 `#0b0f0f` 上对比度 `15.8:1`）。
- **Muted Body（次要说明灰）** (`{colors.body-muted}` — `#b8b8b8`)：卡片摘要、辅助段落与次级数据描述。
- **Nav Muted（未激活导航灰）** (`{colors.nav-muted}` — `#9d9e9e`)：顶栏未选中项、页脚链接与次要标签（于 `#000000` 上对比度 `7.7:1`）。
- **Caption Muted（微标暗灰）** (`{colors.caption-muted}` — `#727476`)：双行导航中的极小英文副标与低优先级注释。
- **Borders & Hairlines**：暗面基础框 `{colors.border-dark}`（`rgba(255,255,255,0.14)`）、枪灰结构框 `{colors.border-gunmetal}`（`#4b5055`）、导航竖线 `{colors.border-hairline}`（`rgba(138,138,138,0.45)`）、翡翠高亮框 `{colors.border-emerald}`（`#11f8a0`）。
- **Semantic Feedback**：危险/错误 `{colors.error}`（`#ff3b3b`）、警告 `{colors.warning}`（`#ffb020`）、扫描/信息 `{colors.info}`（`#00d4ff`）。

## Typography

### Font Family
系统采用**“超窄压缩大标 + DIN 工程数字体 + 中性硬朗黑体”**三轨组合：
- **DharmaGothicE ExBold**：极窄高、重字重的全大写压缩展示体，用于首屏主标与区块英文大字（如 `NEWS`、`SYSTEM`、`OVERVIEW`），纵向张力极强且极其节省横向宽度。
- **DIN-2014**（`Light` / `Regular` / `Demi`）：源自德国工业标准的经典几何工程无衬线体，负责宽字距眉标（`letter-spacing: 0.18em`）、日期、参数指标、按钮英文标签与状态码，确保数字对齐稳定、理性专业。
- **Noto Sans SC / Source Han Sans SC**（`Regular` / `Medium` / `Bold`）：所有中文导航、标题、卡片正文与说明文本的统一基底，横平竖直、零圆润修饰，与硬核军工框架无缝贴合。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-hero}` | 80px | 800 | 0.92 | 0.02em | 首屏高压缩大号主视觉展示标 |
| `{typography.display-section}` | 56px | 800 | 0.96 | 0.02em | 区块一级全大写压缩英文标题 |
| `{typography.heading-xl}` | 36px | 700 | 1.2 | 0.02em | 页面级中文主标题 |
| `{typography.heading-lg}` | 24px | 700 | 1.3 | 0.01em | 二级区块标题、卡片焦点大标 |
| `{typography.telemetry-lg}` | 22px | 600 | 1.1 | 0.04em | 关键数值、大号计数器与指标读数 |
| `{typography.heading-md}` | 20px | 600 | 1.25 | 0.04em | 英文小节主标、特性栏橙色标题 |
| `{typography.body-strong}` | 16px | 700 | 1.5 | 0 | 卡片加粗标题、筛选标签与强调句 |
| `{typography.button-lg}` | 16px | 700 | 1.2 | 0.04em | 主行动按钮（翡翠绿大按钮）文案 |
| `{typography.nav-primary}` | 15px | 700 | 1.2 | 0.04em | 顶部导航主链接与移动抽屉条目 |
| `{typography.body-md}` | 15px | 400 | 1.6 | 0 | 标准正文段落、说明文档与输入框文本 |
| `{typography.body-sm}` | 14px | 400 | 1.5 | 0 | 卡片摘要、下拉菜单项、特性说明 |
| `{typography.eyebrow-tracked}` | 13px | 500 | 1.2 | 0.18em | 拉宽字距的全大写眉标（`S Y S T E M`） |
| `{typography.button-sm}` | 13px | 600 | 1.2 | 0.08em | 战术线框按钮、橙/金次级按钮与侧轨标签 |
| `{typography.telemetry-sm}` | 13px | 400 | 1.2 | 0.06em | 日期（`11.23.2026`）、坐标编码与状态参数 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0.02em | 页脚法律链接、细则说明与图注 |
| `{typography.nav-micro}` | 11px | 400 | 1.15 | 0.08em | 双行导航微字英文副标、紧凑角标 |

### Principles
1. **眉标拉宽 × 主标压窄的极致反差**：在区块左上角将极小英文眉标拉宽至 `0.18em` 字距（`{typography.eyebrow-tracked}`），正下方紧贴超高瘦压缩大标题（`{typography.display-section}`），一宽一窄形成鲜明建筑感。
2. **数据稳定防抖**：所有时间戳、编号、百分比与指标统一使用等宽数字（`font-variant-numeric: tabular-nums`），配合左侧 `2px` 翡翠绿竖线（`| 11.23.2026`）快速锚定视觉起读点。
3. **双语紧凑叠排可选**：顶部导航支持上行加粗中文 `{typography.nav-primary}` + 下行极小暗灰英文 `{typography.nav-micro}`，兼顾中文阅读直觉与硬核仪器排印感。

### Note on Font Substitutes
商业字体（`DharmaGothicE_ExBold`、`DIN-2014`）在通用 Web 项目中推荐以下免费开源 Google Fonts 组合：
- **`DharmaGothicE_ExBold` 替代**：**Barlow Condensed (700 / 800)** 或 **Anton / Bebas Neue**，配合 `line-height: 0.92–0.96` 复现高瘦压缩标题张力。
- **`DIN-2014` 替代**：**Barlow (400 / 500 / 600)** 或 **Rajdhani (500 / 600)**，兼具德国工程字体几何利落感；纯数据/代码行可搭配 **JetBrains Mono**。
- **中文基底**：直接使用 **Noto Sans SC (400 / 700)** 或 **HarmonyOS Sans SC**。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 精细微调用于双层外框间距与刻度短横偏移）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (96px)。
- **可选宽屏比例缩放**：常规网页优先采用标准 `px/rem` 响应式容器（`max-width: 1280px–1440px`）；强全屏视觉展示页可选用按 `3840px` 宽屏等比缩放的流式 `rem`（`100 / 3840 * 100vw`）保持多分辨率构图锁死。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面模块数、滚动方式与功能排布由目标产品决定；本设计系统提供通用的战术 HUD 空间组织范式：
  - **悬浮框式顶栏**：桌面导航条可距离视口顶部悬空 `12px–16px`、左右略微内收并外包 `1px` 细枪灰边框，比传统通栏黑条更具终端视窗感。
  - **折线阶梯区块过渡**：相邻章节之间可用斜切或折线阶梯状边界过渡，并在接缝沿线勾勒 `2px` 荧光翡翠绿细光边 `{component.seam-divider-emerald}`。
  - **左右主次分栏与右缘工具条**：内容展示常见“左侧大图/主视窗（60%）+ 右侧堆叠式半透枪灰卡片列（40%）+ 最右缘细橙色滚动指示条”；长页面右侧可悬停一列正圆细线框图标按钮 `{component.icon-circle-outline}`。
  - **边缘渐隐滚动列表**：高密度垂直菜单或索引列表推荐应用 `mask-image: linear-gradient(180deg, transparent 0%, #000 20%, #000 80%, transparent 100%)`，让列表上下边缘如终端视口般柔和隐入暗底。

### Whitespace Philosophy
留白是一种**“暗夜静默区与视野降噪”**。核心信息卡片与操作键紧贴网格与边缘吸附，大面积低对比墨黑与柔和冷烟雾背景承担呼吸空间，避免过多边框线割裂视线，确保关键翡翠绿与橙色信号在毫秒内被捕捉。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 深暗底幕 | 无边框、无阴影，墨黑或夜视墨绿黑底面 | 页面主画布（`{colors.canvas-black}` / `{colors.canvas-obsidian}` / `{colors.canvas-phosphor-black}`）、页脚 |
| 1 — 哑光枪灰与细框 | `1px solid {colors.border-dark}` 或 `{colors.border-gunmetal}` + 半透枪灰面 | 常规卡片 `{component.card-gunmetal}`、导航栏、下拉菜单、输入框 |
| 2 — 翡翠激活框与磷光 | `1.5px solid {colors.border-emerald}` + 克制磷光 `box-shadow: 0 0 12px {colors.emerald-glow}` | 激活卡片 `{component.card-gunmetal-active}`、主按钮、激活标签 |
| 3 — 外扩双框与压暗浮层 | 实心按钮外扩 `3px–4px` 细绿外框 + `drop-shadow(0 12px 18px rgba(0,0,0,0.55))` + `{colors.surface-scrim}` | 首屏/重点外框主按钮 `{component.button-emerald-framed}`、模态确认弹窗 |

系统刻意克制大面积模糊毛玻璃（多数表面采用高不透明度哑光半透枪灰，保障跨设备清晰度与性能），主要通过**锐利边框变色 + 局部磷光微晕**标示空间层级。

### Decorative Depth
- **分离式刻度下划线**：激活标签底部的 `1px solid {colors.emerald-primary}` 横线左右各断开 `4px–6px` 后再接一段 `3px–4px` 微短绿线，瞬间呈现军用瞄具刻度感。
- **边角 L 形瞄具括号（`⌜ ⌝ ⌞ ⌟`）**：在重要标题或信息框四角放置 `6px–10px` 极细直角短线，替代完整厚边框。
- **45° 斜切短条与 `+` 十字暗网格**：用 `transform: skew(-45deg)` 制作倾斜状态块或进度小格；在大面积地图/数据面板底面点缀极稀疏的 `+` 十字刻度。
- **右侧竖向 `MORE` 窄条**：卡片右缘可嵌入宽 `24px–28px` 的极窄暗条，内排 90° 旋转全大写 `MORE` 与指向右侧的小翡翠绿三角箭头。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 绝对默认：所有按钮、卡片、面板、标签、导航条、进度条、状态角标与下拉菜单 |
| `{rounded.xs}` | 2px | 输入框与微型提示标签的极克制防锯齿微倒角 |
| `{rounded.sm}` | 4px | 极少数系统设置/辅助弹层控件 |
| `{rounded.md}` | 8px | 第三方合规弹层或独立模态框（与战术锐角区隔） |
| `{rounded.full}` | 9999px | 正圆细线框社交/快捷图标按钮 `{component.icon-circle-outline}` 与微小状态圆点 |

核心形态律：**“98% 锐利零圆角 + 局部斜切/外框 + 极少数正圆图标点缀”**，彻底保持硬朗果决的军工终端轮廓。

### Tactical Geometric Micro-Motifs
- **顶缘居中倒三角缺口**：暗色线框战术按钮或卡片顶边中央可嵌入一个 `6px` 向下指向的实心 `{colors.emerald-primary}` 小三角，如准星锁定般指向文字核心。
- **垂直信息竖线（`|`）**：日期或副标题左侧使用 `2px` 实心 `{colors.emerald-bright}` 竖线分隔；重点特性列之间使用 `2px` 实心 `{colors.accent-orange}` 竖线分隔。
- **独立外框包裹主 CTA**：重要实心绿按钮外侧留出 `3px–4px` 透明空隙，再套一层 `1px solid {colors.border-emerald}` 细框线，形成高度辨识的双层锁定按钮。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——产品界面截图、终端演示、数据仪表盘、实景/硬件摄影、暗调 3D 模型或纯文字排版均可自然契合。
- 媒体展示框默认采用锐利 `{rounded.none}`（`0px`）与 `16:9` 宽银幕比例，外框使用 `1px solid {colors.border-gunmetal}`，激活或播放态切为 `{colors.border-emerald}`。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、控制台或产品官网。

### Buttons

**`button-emerald-primary`** — 翡翠绿主力实心按钮
- 背景 `{colors.emerald-primary}`，文字 `{colors.on-signal}`，字体 `{typography.button-lg}`，内边距 `12px 28px`，高度 `48px`，圆角 `{rounded.none}`。
- 悬停附加克制磷光 `box-shadow: 0 0 12px {colors.emerald-glow}`，用于页面最高优先级主行动。

**`button-emerald-framed`** — 双层外框锁定主按钮
- 内核背景 `{colors.emerald-deep}`（可选极淡等高线底纹），文字 `{colors.on-signal}`，高度 `48px`，圆角 `{rounded.none}`；外侧间隔 `4px` 套一层 `1px solid {colors.border-emerald}` 独立细框。
- 用于首屏主 CTA 或重点订阅/提交入口。

**`button-tactical-outline`** — 准星线框暗按钮
- 背景 `{colors.surface-panel-glass}`，描边 `1px solid {colors.border-emerald}`，文字 `{colors.ink-offwhite}`，字体 `{typography.button-sm}`，高度 `42px`，圆角 `{rounded.none}`；顶边中央可带一枚向下指向的翡翠绿小三角。
- 悬停时底色转为 `{colors.emerald-tint}` 并提亮文字至 `{colors.on-dark}`。

**`button-orange-priority`** — 战术橙高优跳转按钮
- 背景 `{colors.accent-orange}`，文字 `{colors.on-signal}`，字体 `{typography.button-sm}`，高度 `42px`，圆角 `{rounded.none}`，用于“查看全部 / 紧急操作 / 精选入口”。

**`button-gold-secondary`** — 哑光军工金次级按钮
- 背景 `{colors.accent-gold}`，文字 `{colors.on-signal}`，字体 `{typography.button-sm}`，高度 `42px`，圆角 `{rounded.none}`，适合在特定专题区块作为温和次级行动入口。

**`icon-circle-outline`** — 正圆细线框图标按钮
- 背景透明，描边 `1px solid {colors.border-dark}`，图标 `{colors.ink-offwhite}`，尺寸 `36×36px`，圆角 `{rounded.full}`；悬停切换边框与图标至 `{colors.emerald-primary}`。

### Tabs, Rails & Inputs

**`tab-tick-default`** + **`tab-tick-active`** — 分离刻度标签组
- 透明底、高度 `42px`、圆角 `{rounded.none}`。默认态文字 `{colors.nav-muted}`；激活态文字切为 `{colors.emerald-primary}`，底边附 `1px solid {colors.emerald-primary}` 主线及左右断开的微短刻度横杠。

**`rail-tab-default`** + **`rail-tab-active`** — 侧轨竖向切换标签
- 默认态背景 `{colors.canvas-obsidian}`、文字 `{colors.ink-offwhite}`、底边 `1px solid {colors.border-dark}`；激活态翻转为 `{colors.emerald-mid}`（可选纵向翡翠绿渐变）配 `{colors.on-signal}` 纯黑字，适合左侧或右侧主类目切换。

**`text-input-hud`** + **`text-input-hud-focused`** — 战术输入框
- 默认态背景 `{colors.surface-slate-dark}`、描边 `1px solid {colors.border-gunmetal}`、文字 `{colors.ink-offwhite}`、高度 `44px`、圆角 `{rounded.xs}`（`2px`）。
- 聚焦态底色沉至 `{colors.canvas-obsidian}`，描边切为 `1.5px solid {colors.emerald-primary}` 配极轻磷光。

### Cards, Panels & Dividers

**`card-gunmetal`** + **`card-gunmetal-active`** — 哑光枪灰内容卡片
- 默认态背景 `{colors.surface-card-charcoal}`，描边 `1px solid {colors.border-dark}`，文字 `{colors.ink-offwhite}`（摘要 `{colors.body-muted}`），内边距 `20px`，圆角 `{rounded.none}`。
- 激活态背景切换至 `{colors.surface-panel-glass}`，外框亮起 `1.5px solid {colors.emerald-bright}`，日期前附垂直翡翠绿细竖线，右侧可嵌竖排 `MORE` 窄条。

**`panel-telemetry`** — 暗钢数据遥测面板
- 背景 `{colors.surface-slate-dark}`，描边 `1px solid {colors.border-gunmetal}`，四角可选配极细 `L` 形瞄具括号，文字 `{colors.ink-offwhite}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.none}`。

**`panel-dropdown-dark`** — 暗墨下拉菜单
- 背景 `{colors.surface-dropdown-dark}`，描边 `1px solid {colors.border-hairline}`，文字 `{colors.ink-offwhite}`，圆角 `{rounded.none}`，悬停行铺设 `{colors.surface-gunmetal-hover}` 或 `{colors.emerald-tint}`。

**`feature-column-dark`** — 枪灰多列特性块
- 背景 `{colors.surface-gunmetal}`，文字 `{colors.ink-offwhite}`，内边距 `24px`，圆角 `{rounded.none}`；小节标题可使用 `{colors.accent-orange}` 配同色垂直左侧分割线，拉开强烈冷暖节奏。

**`scroll-track-orange`** — 战术橙指示滚动条
- 宽度/高度 `4px` 实心 `{colors.accent-orange}`，圆角 `{rounded.none}`，作为暗色列表右侧的高辨识度位置指示器。

**`seam-divider-emerald`** — 翡翠绿章节接缝线
- 厚度 `2px` 实心 `{colors.emerald-primary}` 配微弱磷光，用于水平或折线阶梯状区块切换边界。

### Badges, Navigation & Footer

**`badge-emerald`** + **`badge-orange`** — 高对比状态微标
- 字体 `{typography.nav-micro}`，内边距 `2px 8px`，圆角 `{rounded.none}`，文字均为 `{colors.on-signal}`。绿色用于 `NEW / ONLINE / ACTIVE`，橙色用于 `HOT / PRIORITY / BETA`。

**`eyebrow-bar`** — 宽字距眉标条
- 背景 `{colors.canvas-obsidian}`（或透明无底），文字 `{colors.emerald-primary}`（或 `{colors.ink-offwhite}`），字体 `{typography.eyebrow-tracked}`（`0.18em` 字距），圆角 `{rounded.none}`，置于大号压缩标题上方作为模块定位标。

**`primary-nav-framed`** — 悬浮框式顶栏
- 背景 `{colors.surface-dropdown-dark}`，描边 `1px solid {colors.border-hairline}`，高度 `60px`，圆角 `{rounded.none}`。左侧放品牌标与竖向细分隔线，中段放全大写或双行导航项（悬停高亮 `{colors.emerald-primary}` 并亮起底部细绿条），右侧放紧凑工具图标与主行动按钮。

**`mobile-nav-drawer`** — 移动端墨绿黑全屏抽屉
- 背景 `{colors.canvas-phosphor-black}`，文字 `{colors.ink-offwhite}`，内边距 `24px`，圆角 `{rounded.none}`，行间以 `1px solid {colors.border-dark}` 分割，当前激活行点亮 `{colors.emerald-primary}`。

**`footer-section`** — 纯黑极简页脚
- 背景 `{colors.canvas-black}`，文字 `{colors.nav-muted}`，字体 `{typography.caption-sm}`，内边距 `48px 32px`，圆角 `{rounded.none}`。包含居中排列的 `{component.icon-circle-outline}` 社媒图标行、竖线分隔的全大写链接行与底部低权重声明。

## Do's and Don'ts

### Do
- **严格隔离视觉风格与业务题材**：本规范仅提供夜视翡翠绿 + 哑光枪灰 + DIN/压缩字排的现代战术美学，绝不干涉目标产品的真实栏目、内容与文案口吻。
- **保持暗色基底带有微弱冷钢/墨绿倾向**：优先使用 `{colors.canvas-phosphor-black}`、`{colors.canvas-obsidian}`、`{colors.surface-gunmetal}`，让界面与 `{colors.emerald-primary}` 形成有机统一的光学氛围。
- **用“眉标拉宽 + 主标压窄”建立高辨识度版头**：`0.18em` 宽字距小号英文眉标搭配极窄高压缩大标题，是整套风格最省力也最出效果的排印公式。
- **在亮绿、亮橙、亮金表面上强制使用纯黑字**：`{colors.on-signal}`（`#000000`）确保高饱和信号色块在强光和弱光环境下都清晰锐利。
- **善用细节微件体现精密感**：用分离式刻度下划线、日期左绿竖线、顶边小三角缺口和四角 L 括号提升质感，而不是堆砌廉价背景特效。

### Don't
- **严禁强行植入军事射击或游戏题材内容**：不要为通用软件、AI 产品或个人站点编造武器参数、弹药读数、撤离倒计时、干员档案、小队雷达或虚构军事行动文案。
- **不要滥用大面积霓虹发光或赛博紫粉渐变**：磷光仅限激活边框与核心按钮的克制微晕，切忌变成刺眼花哨的电竞 RGB 灯效。
- **不要把高饱和荧光绿和战术橙大面积同时平铺**：默认以 `{colors.emerald-primary}` 为主交互信号，`{colors.accent-orange}` 严格控制在滚动条、竖线或单个重点标签的小面积点缀。
- **不要使用柔和的大圆角卡片（`12px–24px`）或胶囊主按钮**：圆润外形会迅速破坏现代军工 HUD 干脆凌厉的轮廓张力。
- **不要在暗底上使用无衬线手写体或可爱圆体**：所有字形必须保持几何、硬朗、平直的工业标准感。

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 主内容区上限 `1440px` 居中，保留悬浮外框顶栏与右缘悬浮圆形工具图标列 |
| desktop | `1280px–1599px` | 默认桌面布局：60px 悬浮框顶栏、左右主次分栏、分离刻度标签与侧轨列表 |
| laptop | `1024px–1279px` | 顶栏内边距收紧，右侧悬浮图标列贴近边缘，展示大字按比例微缩 |
| tablet | `768px–1023px` | 顶栏转为汉堡触发键 + `{component.mobile-nav-drawer}`；左右分栏转为上下堆叠，隐藏折线接缝中的复杂微装饰 |
| mobile | `<= 767px` | 全宽单列排布，`{typography.display-hero}` 缩至 `40px–48px`，`{typography.display-section}` 缩至 `32px–36px`，区块间距由 `{spacing.section}`（96px）收紧至 `48px`；主 CTA 按钮全宽堆叠 |

### Touch Targets
- 所有主/次按钮高度保持 `42px–48px`（`{component.button-emerald-primary}`、`{component.button-emerald-framed}`、`{component.button-tactical-outline}`、`{component.button-orange-priority}`），输入框 `44px`，移动端抽屉导航行高 `>= 52px`；`36×36px` 圆形图标按钮在移动端扩大至 `44×44px` 触控热区。
- 边框亮起、文字磷光与悬停位移态均包裹在 `@media(any-hover:hover)` 内，避免触屏粘滞。

### Collapsing Strategy
- **悬浮框顶栏 → 贴边移动端顶栏**：`768px` 以下取消顶栏四周外边距，改为全宽 `56px` 贴顶暗栏（左置精简 Logo，右置主操作键与三道杠抽屉触发键）。
- **大图 + 卡片列表分栏**：移动端将主视觉媒体置顶，下方依次堆叠 2–3 张简化版 `{component.card-gunmetal}`（隐藏右侧竖向 `MORE` 窄条，改为整卡可点）。
- **双色信号条与侧轨**：右侧垂直滚动指示条与侧边竖向类目轨在窄屏下转为顶部横向可滚动的 `{component.tab-tick-active}` 标签条。

### Image & Media Behavior
- 媒体视窗保持 `16:9` 宽银幕裁切与 `0px` 锐角，不因窄屏拉伸变形。
- 暗色卡片与文字覆层在移动端略微提高底色不透明度（`0.85–0.92`），保障户外强光下的高对比阅读体验。

## Iteration Guide

1. **内容与信息架构优先，视觉语言后置套用**：先规划目标产品的真实模块与文案，再映射到本规范的色彩与通用组件，切忌为了“像战术 HUD”生造无关面板。
2. **严格使用 Frontmatter 标准 Token**：在设计与代码评审中直接引用 `{colors.emerald-primary}`、`{colors.surface-gunmetal}`、`{component.button-emerald-framed}`、`{typography.eyebrow-tracked}`。
3. **修改后运行一致性校验**：执行 `npx @google/design.md lint DESIGN-deltaforce.md`（或等价检查脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **控制信号色比例**：同一屏内 `{colors.emerald-primary}` 承担主交互焦点，`{colors.accent-orange}` 仅用于极少量进度/重点标示，其余 85% 以上区域沉淀在哑光枪灰与墨黑中。
5. **状态变体显式建项**：新增禁用、警告或高亮卡片变体时参照 `{component.card-gunmetal}` / `{component.card-gunmetal-active}` 单独建立 YAML 组件条目。
6. **保持几何纯净**：新建模块优先组合“哑光枪灰面板 + `1px` 细框 + 宽字距眉标 + 翡翠绿竖线/刻度”四件套，避免随意引入圆角、柔和渐变或新亮色。

## Known Gaps

- **浅色模式（Light Mode）未内置**：本设计系统为纯粹的暗色原生战术界面，若业务必须支持白底日间阅读模式，建议参考高明度工业规范单独派生浅色变量表，而非简单反色。
- **高密度实时遥测图表与复杂表格**：当前已定义核心面板、输入、标签与进度条，但多轴折线图、热力图与超高密度多列数据表格的细粒度交互规范尚未展开。
- **商业字体替换边界**：`DharmaGothicE_ExBold` 与 `DIN-2014` 为商业授权字体，公开 Web 部署请使用开源替代栈（`Barlow Condensed` / `Anton` + `Barlow` / `Rajdhani` + `Noto Sans SC`）。
- **动效与音效联动细节**：文档明确了“快进快出、无多余回弹”的机械动效原则，但尚未量化具体 `cubic-bezier` 曲线与可选 Web Audio 微提示音规范。
