---
version: alpha
name: Honkai3rd-style-design-system
description: |
  A content-agnostic, high-energy sci-fi HUD UI design system ("Electric Cyan, Amber-Gold & Deep-Space Glass") distilled from the visual language of Honkai Impact 3rd and its official web portals. Built around deep cosmic navy-black and dark steel grounds (`#0a0d13`, `#0c0c1a`, `#141e2d`, `#323339`), the system drives immediate visual contrast through a signature complementary pair — luminous electric cyan (`#37e7ff`, `#00c3ff`) and vibrant amber-gold (`#ffa827`, `#ffde00`) — accented by crisp light-fill sweep inversions (`#e8e8ea` with `#06060c` ink). Structural precision comes from sharp `0px–4px` chamfered/angled chrome, two-tone vertical accent bars (amber over cyan), open HUD corner-bracket media frames, left-to-right color-wipe hover transitions, `[NO.00]` monospaced index tags, left elongating dash rails, and right vertical capsule docks. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed content sections.

colors:
  cyan-primary: "#37e7ff"
  cyan-secondary: "#00c3ff"
  cyan-mid: "#009fd9"
  cyan-tint: "rgba(55,231,255,0.16)"
  amber-primary: "#ffa827"
  amber-bright: "#ffde00"
  amber-warm: "#ffb049"
  amber-tint: "rgba(255,168,39,0.16)"
  blue-action: "#2e6be6"
  blue-sdk: "#4a88fc"
  on-signal: "#06060c"
  canvas-black: "#000000"
  canvas-void: "#0a0d13"
  canvas-deep-space: "#0c0c1a"
  surface-indigo-glass: "rgba(20,23,47,0.72)"
  surface-navy-modal: "rgba(20,30,45,0.92)"
  surface-steel: "#2b2e33"
  surface-slate: "#323339"
  surface-card-tint: "rgba(255,255,255,0.08)"
  surface-card-hover: "rgba(255,255,255,0.14)"
  surface-glass-button: "rgba(255,255,255,0.1)"
  surface-sweep-light: "#e8e8ea"
  canvas-white: "#ffffff"
  on-dark: "#ffffff"
  body-light: "#ccd0d2"
  body-muted: "#9d9ca0"
  caption-muted: "#73747e"
  border-outline: "#504f5c"
  border-hairline: "rgba(255,255,255,0.16)"
  border-track: "rgba(255,255,255,0.25)"
  border-glass: "rgba(255,255,255,0.32)"
  error: "#ff5e41"
  accent-purple: "#9b8aff"
  accent-pink: "#ff9ee5"

typography:
  display-hero:
    fontFamily: Noto Sans SC
    fontSize: 56px
    fontWeight: 900
    lineHeight: 1.1
    letterSpacing: 0.04em
  display-section:
    fontFamily: Noto Sans SC
    fontSize: 36px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: 0.04em
  heading-lg:
    fontFamily: Noto Sans SC
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0.02em
  heading-md:
    fontFamily: Noto Sans SC
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0.02em
  nav-link:
    fontFamily: Noto Sans SC
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.05em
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
  code-index:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.08em
  micro-telemetry:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.14em
  button-lg:
    fontFamily: Noto Sans SC
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  button-sm:
    fontFamily: Noto Sans SC
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.05em
  badge-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.06em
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
  section: 96px

components:
  button-amber-primary:
    backgroundColor: "{colors.amber-primary}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xs}"
    padding: 12px 28px
    height: 46px
  button-cyan-primary:
    backgroundColor: "{colors.cyan-primary}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.xs}"
    padding: 12px 28px
    height: 46px
  button-blue-solid:
    backgroundColor: "{colors.blue-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 12px 26px
    height: 46px
  button-glass-frosted:
    backgroundColor: "{colors.surface-glass-button}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 10px 22px
    height: 42px
  button-outline-steel:
    backgroundColor: "transparent"
    textColor: "{colors.body-light}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.xs}"
    padding: 10px 20px
    height: 40px
  tab-wipe-default:
    backgroundColor: "transparent"
    textColor: "{colors.body-muted}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 8px 20px
    height: 40px
  tab-wipe-active:
    backgroundColor: "{colors.surface-sweep-light}"
    textColor: "{colors.on-signal}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    padding: 8px 20px
    height: 40px
  icon-tile-default:
    backgroundColor: "{colors.surface-card-tint}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.xs}"
    size: 48px
  icon-tile-active:
    backgroundColor: "{colors.canvas-white}"
    textColor: "{colors.on-signal}"
    rounded: "{rounded.xs}"
    size: 48px
  text-input-dark:
    backgroundColor: "{colors.surface-slate}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 14px
    height: 44px
  section-header-twotone:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-section}"
    rounded: "{rounded.none}"
    padding: 0px
  card-hud-frame:
    backgroundColor: "{colors.surface-indigo-glass}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 20px
  card-list-row:
    backgroundColor: "{colors.surface-card-tint}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 18px 20px
  card-modal-sdk:
    backgroundColor: "{colors.surface-navy-modal}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 28px
  dock-capsule-vertical:
    backgroundColor: "{colors.surface-card-tint}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    padding: 12px 6px
  progress-bar-cyan:
    backgroundColor: "{colors.cyan-primary}"
    rounded: "{rounded.none}"
    height: 3px
  progress-track-hairline:
    backgroundColor: "{colors.border-track}"
    rounded: "{rounded.none}"
    height: 1px
  rail-dash-amber:
    backgroundColor: "{colors.amber-primary}"
    rounded: "{rounded.none}"
    height: 3px
  badge-index-cyan:
    backgroundColor: "{colors.canvas-void}"
    textColor: "{colors.cyan-primary}"
    typography: "{typography.code-index}"
    rounded: "{rounded.none}"
    padding: 2px 6px
  badge-category-pill:
    backgroundColor: "{colors.surface-card-tint}"
    textColor: "{colors.body-light}"
    typography: "{typography.badge-sm}"
    rounded: "{rounded.xs}"
    padding: 3px 10px
  primary-nav:
    backgroundColor: "{colors.canvas-void}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 62px
  mobile-nav-drawer:
    backgroundColor: "{colors.canvas-deep-space}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: 24px
  footer-section:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.body-muted}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 40px 32px
---

## Overview

这是一套提炼自《崩坏3》（Honkai Impact 3rd）官方多端门户与现代科幻改版界面的**通用高能蓝黄切角科幻 UI 设计系统（High-Energy Cyan-Amber Sci-Fi HUD）**。它以**深空墨蓝与暗钢灰**为沉浸舞台，用极具冷暖互补张力的**电光天蓝青（`#37e7ff`）× 炽热琥珀金（`#ffa827`）**划分系统状态与行动焦点，并融合开放式边角括号、双色竖条标题头、左右平扫反色动效与斜切/棱角几何，打造出轻盈、锐利且充满动能的现代科幻视觉语言。

> **重要范围声明（内容完全解耦）：** 本规范**仅提取蓝黄互补色彩体系、锐角与切角框架、双色竖条与边角括号微件、平扫交互反馈及通用组件原语**，**绝不干预或规定目标产品的业务领域、页面栏目、文案语气或视觉素材**。无论是技术产品官网、AI 控制台、多媒体展示站还是个人作品集，所有内容结构与文案都必须 100% 服务于目标产品本身，严禁强行编造女武神、圣痕、星之环、休伯利安舰桥或二次元角色立绘等无关题材。

在交互气质上，本系统偏爱**“高反差瞬间平扫（Color Wipe）”**与**“低干扰光学细线”**：例如顶部导航激活时以 `0.5s` 琥珀金横向扫色配 `1px` 底线，筛选标签以亮浅灰 `#e8e8ea` 扫过并翻转为深黑字，列表行悬停则在底部 `1px` 轨道上展开一段加粗亮条；再配以左侧拉长的琥珀金章节短横与右侧贯通垂直细线上的细长圆角胶囊工具栏，让整个页面宛如一块高速响应的全息操作玻璃。

**核心特征（Key Characteristics）：**
- **蓝黄高能冷暖双主角**：电光青 `{colors.cyan-primary}`（`#37e7ff`）负责索引号、进度条与科幻数据骨架，琥珀金 `{colors.amber-primary}`（`#ffa827`）负责当前定位、导航高亮与核心行动召唤，冷暖互衬极具辨识度。
- **双色拼接竖条标题锁字**：区块主标题左侧配一段“上琥珀金 + 下电光青”的双色细竖条，附紧凑单行等宽微标，成为极简却高辨识度的版头锚点。
- **开放式 HUD 边角括号与像素角点**：媒体卡片与重点容器外包极细半透明框线（`rgba(255,255,255,0.16)`），四角加粗为开放式直角括号、微小像素方块或 `+` 十字刻度。
- **平扫反色与高透磨砂并存**：常规标签与图标采用干脆的纯色翻转（暗底浅字 ↔ 亮灰/纯白底深黑字），独立按钮与弹窗支持高模糊毛玻璃（`backdrop-filter: blur(40px)` 悬停收至 `blur(2px)` 形成清晰聚焦）。
- **锐利主体 + 克制切角/菱形动势**：内容容器坚持 `0px–4px` 硬朗边界，重点按钮与主视觉舞台可辅以斜切角、45° 旋转菱形背板或轻微 `skewX` 入场动势。

## Colors

> **风格提取来源：** 综合实测提取自 `bh3.mihoyo.com/main`（中文主门户）、`www.bh3.com`（高能切角专题页）、`honkaiimpact3.hoyoverse.com`（国际服门户及 HoYoverse Global Brand SDK `:root` 变量表）以及现代蓝黄切角科幻界面规范，已剥离全部游戏专属业务命名。

### Electric Cyan & Amber-Gold Complement
- **Electric Cyan（主电光青）** (`{colors.cyan-primary}` — `#37e7ff`)：核心科幻数据与结构高亮色。用于 `[NO.00]` 编号、3px 进度条、垂直节点刻度、双色标题竖条下半段与主青色按钮（辅以 `{colors.cyan-secondary}` `#00c3ff`、`{colors.cyan-mid}` `#009fd9` 与淡铺底 `{colors.cyan-tint}`）。
- **Amber-Gold（主琥珀金）** (`{colors.amber-primary}` — `#ffa827`)：冷暖互补的核心焦点色。用于顶栏当前激活文字与下划线、左侧拉长章节指示横条、双色标题竖条上半段及核心主行动按钮（辅以 `{colors.amber-warm}` `#ffb049`、高亮黄 `{colors.amber-bright}` `#ffde00` 与淡铺底 `{colors.amber-tint}`）。
- **Action Cobalt Blue（高对比钴蓝）** (`{colors.blue-action}` — `#2e6be6`)：用于白字实心系统按钮与链接（对比度 `4.8:1`），同色系高亮辅蓝为 `{colors.blue-sdk}`（`#4a88fc`）。
- **On Signal Ink（亮信号底深黑字）** (`{colors.on-signal}` — `#06060c`)：所有铺在 `{colors.cyan-primary}`、`{colors.amber-primary}`、`{colors.surface-sweep-light}` 与纯白激活方块上的极深墨黑字（对比度 `9.9:1`–`20.3:1`）。

### Deep Space & Dark Glass Surfaces
- **Pure Black Footer（极黑底幕）** (`{colors.canvas-black}` — `#000000`)：页面底部合规页脚与极暗遮罩基底。
- **Void Navy-Black（深空冷黑主画布）** (`{colors.canvas-void}` — `#0a0d13`)：全站主画布与顶部固定导航底色，带微弱蓝黑深度，比纯黑更富科幻空间感。
- **Deep Space Indigo（深邃紫蓝底）** (`{colors.canvas-deep-space}` — `#0c0c1a`)：移动端导航抽屉与深空渐变暗端。
- **Indigo Glass Panel（靛蓝半透面板）** (`{colors.surface-indigo-glass}` — `rgba(20,23,47,0.72)`)：HUD 媒体框、内容卡片与信息覆层的半透明深蓝基底。
- **Navy Modal Surface（深海蓝模态底）** (`{colors.surface-navy-modal}` — `rgba(20,30,45,0.92)`)：独立弹窗、表单对话框与提示卡的高不透明深蓝底。
- **Dark Steel & Slate**：结构灰 `{colors.surface-steel}`（`#2b2e33`）与暗钢板 `{colors.surface-slate}`（`#323339`），用于输入框与暗色次级控件。
- **Translucent White Tints**：常规列表行底 `{colors.surface-card-tint}`（`rgba(255,255,255,0.08)`）、列表悬停提亮 `{colors.surface-card-hover}`（`rgba(255,255,255,0.14)`）、高透玻璃按钮底 `{colors.surface-glass-button}`（`rgba(255,255,255,0.1)`）。
- **Light Sweep Inversion（亮灰反色面）**：`{colors.surface-sweep-light}`（`#e8e8ea` 筛选标签平扫填充）与 `{colors.canvas-white}`（`#ffffff` 侧边图标块激活反转面）。

### Text Inks, Hairlines & Semantic
- **On Dark Pure White（高亮纯白）** (`{colors.on-dark}` — `#ffffff`)：主标题、列表加粗标题与暗面主文本。
- **Light Steel Body（冷灰白正文）** (`{colors.body-light}` — `#ccd0d2`)：常规正文段落、线框按钮与次级标题（于 `#0a0d13` 上对比度 `12.5:1`）。
- **Muted Slate Text（次要灰字）** (`{colors.body-muted}` — `#9d9ca0`)：未激活标签、日期与页脚文本（对比度 `7.1:1`）。
- **Caption Dark Grey（低权重注脚）** (`{colors.caption-muted}` — `#73747e`)：辅助说明与最弱层级元数据。
- **Hairlines & Borders**：暗底标签描边 `{colors.border-outline}`（`#504f5c`）、极细容器框 `{colors.border-hairline}`（`rgba(255,255,255,0.16)`）、进度底轨 `{colors.border-track}`（`rgba(255,255,255,0.25)`）、毛玻璃高光边 `{colors.border-glass}`（`rgba(255,255,255,0.32)`）。
- **Semantic & Optional Accents**：错误警示 `{colors.error}`（`#ff5e41`），可选科幻辅助色电光紫 `{colors.accent-purple}`（`#9b8aff`）与粉紫 `{colors.accent-pink}`（`#ff9ee5`），仅限极小面积分类或图表点缀。

## Typography

### Font Family
系统以**干净高效率的无衬线黑体 + 等宽代码编号体**为核心，保证暗色高能界面在多终端下的清晰锐利：
- **Noto Sans SC / PingFang SC / Microsoft YaHei**：承担全部中文大标题、导航栏、列表标题、按钮与正文说明，笔画平直利落，通过极端字重对比（`400` 正文 vs `800–900` 主标）建立强烈科幻海报层级。
- **Inter / Tahoma / System UI**：英文导航与正文伴随字体，简洁中性。
- **JetBrains Mono / Monospace**：专门承载 `[NO.00]` 序号标签、`((•)) TELEMETRY` 微标与时间戳，强化科技终端精确感。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-hero}` | 56px | 900 | 1.1 | 0.04em | 首屏特粗展示主标题 |
| `{typography.display-section}` | 36px | 800 | 1.2 | 0.04em | 带双色竖条的章节主标题 |
| `{typography.heading-lg}` | 24px | 700 | 1.3 | 0.02em | 弹窗标题、精选卡片大标 |
| `{typography.heading-md}` | 18px | 700 | 1.4 | 0.02em | 二级栏目标题、卡片主标题 |
| `{typography.code-index}` | 16px | 700 | 1.2 | 0.08em | 电光青等宽索引号（`[NO.00]`–`[NO.07]`） |
| `{typography.body-strong}` | 16px | 700 | 1.5 | 0 | 列表行加粗主标题、导语 |
| `{typography.button-lg}` | 16px | 700 | 1.2 | 0.05em | 主行动按钮文案 |
| `{typography.nav-link}` | 15px | 600 | 1.2 | 0.05em | 固定顶栏导航项（含外链 `↗` 提示）与移动抽屉 |
| `{typography.body-md}` | 15px | 400 | 1.6 | 0 | 标准正文段落、说明文档与输入框文本 |
| `{typography.body-sm}` | 14px | 400 | 1.5 | 0 | 卡片摘要与辅助信息 |
| `{typography.button-sm}` | 13px | 600 | 1.2 | 0.05em | 平扫标签页、毛玻璃按钮、线框按钮 |
| `{typography.badge-sm}` | 12px | 600 | 1.2 | 0.06em | 分类微标与紧凑状态码 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0.02em | 日期、页脚声明与极小注释 |
| `{typography.micro-telemetry}` | 11px | 600 | 1.2 | 0.14em | 章节头下方的拉宽等宽微装饰文字 |

### Principles
1. **双色标题锁字与紧凑层级**：章节大标 `{typography.display-section}` 左侧紧贴琥珀金+电光青竖条，紧接一行低权重 `{typography.micro-telemetry}` 装饰行，迅速确立视觉起点。
2. **避免过度微缩字号**：参考现代桌面与移动双端体验教训，正文严守 `14px–15px`、辅助标签不低于 `11px–12px`，切忌为了追求“科幻精致感”将按钮和文字缩得难以点击和阅读。
3. **等宽编号对齐**：所有 `[NO.01]`、版本号、日期均使用等宽数字，确保轮播与列表切换时排版稳如磐石。

### Note on Font Substitutes
本系统天然兼容免费开源字体栈，无需额外商业授权：
- **中文与通用 UI**：直接使用 Google Fonts **Noto Sans SC (400 / 600 / 700 / 900)** 或 **HarmonyOS Sans SC**。
- **英文与数据编号**：搭配 **Inter (400 / 600 / 700)** 与 **JetBrains Mono (600 / 700)**（或 **Chakra Petch** 强化硬朗科幻折角感）。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（`4px` 微调用于双色竖条间距与角标偏移）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (96px)。

### Grid & Container
- **内容驱动，不锁定固定栏目**：页面结构、章节数量与滚动模式由目标产品自身决定；本规范提供高能科幻门户的通用空间组织原则：
  - **左右边缘遥测轨道**：桌面端可在左缘放置极简竖排短横章节指示器（当前项向右拉长并点亮 `{colors.amber-primary}` 配尾端小方块），右缘贯通一条 `1px` 半透明垂直细线并挂载细长圆角胶囊工具栏 `{component.dock-capsule-vertical}`。
  - **12 列深空主容器**：主内容区最大宽 `1280px–1360px`（`24px` 槽宽），避免硬编码超出 `1440px` 的固定像素宽度导致桌面端出现横向滚动条。
  - **清晰的浅层交互路径**：将多维筛选（平扫标签 + 列表）与类目切换（左侧竖排方块图标轨 + 右侧主内容）收敛在同一视口内，减少深层跳转。

### Whitespace Philosophy
留白是一种**“深邃宇宙中的低噪暗场”**。通过深空墨黑 `{colors.canvas-void}` 与柔和暗角渐变（`linear-gradient(to bottom, rgba(0,0,0,0.5), transparent)`）压暗背景干扰，让电光青进度条、琥珀金主按钮与亮白文字如全息投影般清晰悬浮。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 深空底幕 | 纯暗色或边缘暗角渐隐 | 主画布（`{colors.canvas-void}` / `{colors.canvas-deep-space}`）、页脚 |
| 1 — HUD 细框与角标 | `1px solid {colors.border-hairline}` + 开放式边角括号 / 像素角点 | 媒体框架、列表行底轨、侧边遥测竖线 |
| 2 — 半透靛蓝与平扫层 | `{colors.surface-indigo-glass}` 或 `{colors.surface-card-tint}` + 悬停亮度提亮/进度条展开 | HUD 信息卡片、列表条目、平扫标签页 |
| 3 — 动态模糊毛玻璃 | `{colors.surface-glass-button}` + `backdrop-filter: blur(40px)`（悬停收束至 `blur(2px)`） | 玻璃态悬浮按钮、工具栏胶囊 |
| 4 — 深蓝模态浮层 | `{colors.surface-navy-modal}` + `0 8px 24px rgba(0,0,0,0.35)` | 独立弹窗、账号/设置浮窗 `{component.card-modal-sdk}` |

### Decorative Depth
- **双色竖条前缀（Two-Tone Bar）**：`3px–4px` 宽的竖向短条，上半段 `{colors.amber-primary}`、下半段 `{colors.cyan-primary}`，无需复杂图形即可瞬间确立视觉品牌感。
- **边角括号与点阵边缘**：媒体框架四角用 `6px–8px` 极细白/青色直角边括住，外缘可衬一层极低透明度的细密点阵方格。
- **动态扫色与底轨伸展**：导航栏与标签页采用 `width: 0 -> 100%`（`0.35s–0.5s`）的平滑水平扫色，列表行底部 `1px` 轨道在悬停时平滑伸展 `3px` 加粗亮条，兼具机械精度与顺滑手感。
- **45° 旋转菱形与多边形切角**：重点展示区背后可放置一枚低对比度 45° 旋转菱形细框，核心行动按钮可选用右下角单切角或轻微斜切造型。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 主力框架：HUD 媒体框、列表行、平扫标签、进度条、导航栏与页脚 |
| `{rounded.xs}` | 2px | 锐利主/次按钮、侧边图标块与分类微标 |
| `{rounded.sm}` | 4px | 钴蓝系统按钮、毛玻璃按钮与暗色输入框 |
| `{rounded.md}` | 8px | 小型提示浮层与紧凑子卡片 |
| `{rounded.lg}` | 12px | 独立模态弹窗与账号/配置对话框（与硬朗主界面区隔） |
| `{rounded.full}` | 9999px | 右侧细长竖向工具胶囊、圆形分页点与局部服务器/筛选圆角胶囊 |

### Sci-Fi Micro-Motifs
- **索引编号框（`[NO.00]`）**：使用方括号包裹等宽两位序号并高亮 `{colors.cyan-primary}`，清晰标定章节与轮播项次。
- **外链斜箭提示（`↗`）**：导航中指向外部资源的链接统一附极简 `↗` 图标，提升信息透明度。
- **4 向放射小三角触发器**：圆形播放或展开按钮外围可环绕 4 枚指向圆心的细小三角刻度，充满精密仪器感。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——产品界面、3D 渲染、硬件/科技摄影、架构图、视频缩略图或纯排版均可自然融入。
- 媒体卡片默认 `16:9` 比例配 `1px` 细框与开放式边角括号，两侧非焦点预览图可降低饱和度与亮度以突出中央主视窗。

## Components

> 所有组件均为完全通用的 UI 原语，可直接复用于任意 Web 应用、科技门户或工具界面。

### Buttons

**`button-amber-primary`** — 琥珀金核心行动按钮
- 背景 `{colors.amber-primary}`，文字 `{colors.on-signal}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.xs}`（`2px`），可选右下角 `6px–8px` 斜切角。
- 用于页面最核心的确认、启动与行动召唤。

**`button-cyan-primary`** — 电光青主按钮
- 背景 `{colors.cyan-primary}`，文字 `{colors.on-signal}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.xs}`（`2px`），适合数据操作、探索与科技感主入口。

**`button-blue-solid`** — 钴蓝白字系统按钮
- 背景 `{colors.blue-action}`，文字 `{colors.on-dark}`，字体 `{typography.button-lg}`，高度 `46px`，圆角 `{rounded.sm}`（`4px`），适合表单提交与弹窗确认。

**`button-glass-frosted`** — 动态模糊毛玻璃按钮
- 背景 `{colors.surface-glass-button}` 叠 `backdrop-filter: blur(40px)`（悬停收至 `blur(2px)` 清晰透亮），描边 `1px solid {colors.border-glass}`，文字 `{colors.on-dark}`，高度 `42px`，圆角 `{rounded.sm}`（`4px`）。

**`button-outline-steel`** — 暗钢线框次级按钮
- 背景透明，描边 `1px solid {colors.border-outline}`，文字 `{colors.body-light}`，高度 `40px`，圆角 `{rounded.xs}`（`2px`），适合 `< 返回`、取消或辅助跳转。

### Tabs, Icon Rails & Inputs

**`tab-wipe-default`** + **`tab-wipe-active`** — 平扫反色标签页
- 高度 `40px`，描边 `1px solid {colors.border-outline}`，圆角 `{rounded.none}`。默认态透明底配 `{colors.body-muted}`；激活/悬停态由左向右平滑扫入 `{colors.surface-sweep-light}` 并翻转文字为 `{colors.on-signal}`。

**`icon-tile-default`** + **`icon-tile-active`** — 竖向类目方块轨
- `48×48px`，圆角 `{rounded.xs}`（`2px`）。默认态 `{colors.surface-card-tint}` 描边 `1px solid {colors.border-hairline}` 配白图标；激活态整体反转为纯白 `{colors.canvas-white}` 配深黑 `{colors.on-signal}` 图标，辨识度极高。

**`text-input-dark`** — 暗钢输入框
- 背景 `{colors.surface-slate}`，描边 `1px solid {colors.border-outline}`，文字 `{colors.on-dark}`，高度 `44px`，圆角 `{rounded.sm}`（`4px`）；聚焦态边框亮起 `1.5px solid {colors.cyan-primary}`。

### Structural Headers, Cards & Rails

**`section-header-twotone`** — 双色竖条章节头
- 左侧“上 `{colors.amber-primary}` + 下 `{colors.cyan-primary}`”双色细竖条，右侧排布 `{typography.display-section}` 粗体标题与下方 `{typography.micro-telemetry}` 微标。

**`card-hud-frame`** — HUD 边角括号媒体/内容卡
- 背景 `{colors.surface-indigo-glass}`，描边 `1px solid {colors.border-hairline}`，四角叠开放式直角括号与微小像素角点，圆角 `{rounded.none}`，内边距 `20px`。

**`card-list-row`** — 底轨展开列表行
- 背景 `{colors.surface-card-tint}`（悬停 `{colors.surface-card-hover}`），底边配 `1px` `{colors.border-track}`，悬停时左端展开 `33%` 宽、`3px` 高亮条，圆角 `{rounded.none}`。

**`card-modal-sdk`** — 深海蓝模态弹窗
- 背景 `{colors.surface-navy-modal}`，描边 `1px solid {colors.border-hairline}`，圆角 `{rounded.lg}`（`12px`），内边距 `28px`，阴影 `0 8px 24px rgba(0,0,0,0.35)`。

**`dock-capsule-vertical`** — 右缘竖向胶囊工具栏
- 背景 `{colors.surface-card-tint}`，描边 `1px solid {colors.border-hairline}`，圆角 `{rounded.full}`，挂接在右侧垂直参考线上，整齐收纳单色工具/社媒小图标。

### Indicators, Navigation & Footer

**`progress-bar-cyan`** + **`progress-track-hairline`** — 电光青细进度条
- `1px` `{colors.border-track}` 底轨叠 `3px` `{colors.cyan-primary}` 指示条，圆角 `{rounded.none}`，用于轮播与步骤进度。

**`rail-dash-amber`** — 左侧琥珀金章节指示短横
- 垂直排列 `5–6` 条短横，未激活态为短细白线，当前激活态横向伸长并点亮 `{colors.amber-primary}` 配尾端小像素点。

**`badge-index-cyan`** + **`badge-category-pill`** — 等宽索引标与分类微标
- 前者 `{colors.canvas-void}` 底配 `{colors.cyan-primary}` 等宽编号（`[NO.00]`）；后者 `{colors.surface-card-tint}` 配 `{colors.body-light}`、圆角 `{rounded.xs}`。

**`primary-nav`** — 琥珀金扫色固定顶栏
- 背景 `{colors.canvas-void}`（可微透 `0.88`），高度 `62px`，圆角 `{rounded.none}`。激活与悬停链接触发 `{colors.amber-primary}` 从左向右扫色及 `1px` 琥珀底线，右侧放置音频/工具键与登录按钮。

**`mobile-nav-drawer`** — 移动端深空抽屉
- 背景 `{colors.canvas-deep-space}`，文字 `{colors.on-dark}`，行间以 `1px solid {colors.border-hairline}` 分隔，激活项左侧亮起双色竖条与 `{colors.amber-primary}` 文字。

**`footer-section`** — 纯黑极简页脚
- 背景 `{colors.canvas-black}`，文字 `{colors.body-muted}`，内边距 `40px 32px`，圆角 `{rounded.none}`。

## Do's and Don'ts

### Do
- **严守内容解耦底线**：仅复用蓝黄高能配色、双色竖条、边角括号与平扫交互；目标产品的栏目、真实文案与图片题材完全由产品本身决定。
- **落实“电光青 = 结构数据、琥珀金 = 当前焦点/主行动”的清晰分工**：让冷暖双色各司其职，不要随意互换语义。
- **保持合理控件尺寸与清晰触控区**：吸取移动端过小字号的反面教训，按钮高度始终 `>= 42px`、正文 `>= 14px`，美观绝不以牺牲易用性为代价。
- **所有亮青、亮黄与亮灰扫色面上强制使用深黑字 `{colors.on-signal}`**：保证极端光照环境下的清晰可读性。
- **用平扫微动效替代冗长炫技动画**：`0.3s–0.5s` 的干脆扫色与底轨伸展最能体现现代科幻终端的高效感。

### Don't
- **严禁强行植入无关机甲/二次元剧情内容**：不要为普通产品、个人主页或文档站编造女武神档案、装甲参数、舰桥控制台或硬塞二次元角色立绘。
- **不要硬编码固定宽容器（如 `width: 1440px`）破坏响应式**：确保所有桌面与移动容器遵循流式栅格，杜绝窄屏横向溢出。
- **不要把高饱和电光青、琥珀金与紫粉辅色同时大面积铺屏**：主体 80% 以上必须保持深空墨蓝与暗钢灰。
- **不要给普通文本或列表套用过度强烈的霓虹外发光**：光感点到为止，避免文字边缘糊成一团。

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| ultrawide | `>= 1800px` | 主内容区上限 `1360px` 居中，保留左右边缘遥测轨与胶囊工具栏 |
| desktop | `1366px–1799px` | 默认桌面布局：`62px` 固定顶栏、完整双栏列表与 HUD 边角媒体框 |
| laptop | `1024px–1365px` | 栅格间距收紧至 `16px–20px`，左右边缘轨贴边收敛 |
| tablet | `768px–1023px` | 顶栏折叠为汉堡抽屉，隐藏左右边缘遥测轨，多栏收至 1–2 列 |
| mobile | `<= 767px` | 全宽流式单列排布（严禁沿用桌面固定宽触发横滚），顶栏 `56px` 展开 `{component.mobile-nav-drawer}`，`{typography.display-hero}` 缩至 `34px–40px`，区块间距由 `{spacing.section}`（96px）收紧至 `48px` |

### Touch Targets
- 所有主/次按钮高度保持 `42px–46px`，竖向类目方块 `48×48px`，输入框 `44px`，移动端抽屉条目高度 `>= 52px`，彻底避免过小触控热区。
- 扫色动画与列表底轨伸展态包裹在 `@media(any-hover:hover)` 内，移动端以干脆的点击态反馈替代。

### Collapsing Strategy
- **顶部导航 → 移动端深空抽屉**：`1024px` 以下收起横向链接，保留左上品牌标与右上菜单触发键，展开 `{component.mobile-nav-drawer}`。
- **左右边缘轨**：`1024px` 以下隐藏左缘章节短横与右缘胶囊工具栏，将社媒入口收纳入抽屉底部或页脚。
- **侧边类目方块轨**：窄屏下转为顶部横向可滚动的方块条，下方全宽展示对应详情内容。

### Image & Media Behavior
- 媒体视窗保持 `16:9` 几何比例与开放式边角括号，移动端适当精简外部像素点阵装饰以释放视宽。
- 低性能移动端可将 `blur(40px)` 玻璃按钮平滑降级为 `blur(10px)` + `rgba(20,30,45,0.85)` 半透底，保障对比度与流畅帧率。

## Iteration Guide

1. **内容优先，样式服务内容**：先确立真实页面信息结构，再套用本视觉系统。
2. **直接引用 Frontmatter 标准 Token**：在开发与设计评审中使用 `{colors.cyan-primary}`、`{colors.amber-primary}`、`{component.tab-wipe-active}`、`{component.card-hud-frame}`。
3. **编辑后执行校验**：运行 `npx @google/design.md lint DESIGN-honkai3rd.md`（或等价校验脚本），确保 0 断链引用、0 孤立 Token 与 WCAG AA 以上对比度。
4. **保持平扫状态独立成项**：为标签、图标块或按钮新增交互状态时，参照 `{component.tab-wipe-default}` / `{component.tab-wipe-active}` 显式定义 YAML 组件。
5. **维护蓝黄双主角比例**：确保电光青与琥珀金仅占视口 `5%–15%`，大面积空间保持深空沉静。

## Known Gaps

- **官方桌面端门户本身缺少完整窄屏断点**：实测中 `bh3.mihoyo.com/main` 与 `honkaiimpact3.hoyoverse.com` 的桌面路由在 `390px` 宽下仍保持固定宽横滚（移动端依赖独立跳转路由），本文档在 `Responsive Behavior` 中按现代标准补齐了流式单列折叠规范。
- **浅色日间模式未内置**：本规范为纯粹的深空暗色科幻界面，若业务需要亮白模式，建议独立派生高明度变量表。
- **定制展示字体未以 Webfont 加载**：实测官网英雄标题大量采用矢量/图片切图，本文档以开源 `Noto Sans SC` + `Inter` + `JetBrains Mono` 提供了完整可工程化的替代字排体系。
