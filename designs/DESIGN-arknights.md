---
version: alpha
name: Arknights-style-design-system
description: |
  A content-agnostic, dark-industrial tactical UI design system distilled from the visual language of Arknights and its companion web ecosystem. Built on Swiss International Typographic Style and Digital Brutalism, it combines razor-sharp `0px` geometry, exposed `1px` structural gridlines, extreme multi-scale typography (condensed/wide uppercase geometric Latin paired with crisp CJK sans-serif), and a dark-native monochrome canvas (`#000000`, `#1b1b1b`, `#292929`) punctuated by one restrained high-contrast signal accent — typically electric cyan (`#18d1ff`), with optional warning yellow (`#ffd200`), amber (`#ff7e00`), or editorial crimson (`#b01f2e`), plus optional inverted white (`#ffffff`) or cool slate-blue (`#cfdbe0`) light surfaces. Depth comes from high-contrast tonal blocking, halftone dot matrices, subtle frosted glass, left accent bars, corner-notch triangles, and diagonal hatch lines rather than soft shadows or pill chrome. This document specifies visual and interaction styling ONLY; it never dictates page subject matter, copywriting persona, illustration genre, or fixed section counts.

colors:
  primary: "#18d1ff"
  primary-active: "#19d1ff"
  primary-hover: "#7ee5ff"
  primary-deep: "#0098dc"
  primary-bright: "#00b0ff"
  primary-tint: "rgba(24,209,255,0.25)"
  on-primary: "#000000"
  canvas-black: "#000000"
  canvas-dark: "#1b1b1b"
  surface-dark-alt: "#202020"
  surface-dark-cool: "#14191d"
  surface-dark-panel: "#292929"
  surface-footer: "#252726"
  surface-muted-action: "#585858"
  surface-glass-dark: "rgba(10,10,10,0.9)"
  watermark-dark: "#242424"
  canvas-light: "#ffffff"
  canvas-cool-light: "#cfdbe0"
  surface-cool-icon: "#e2e4e8"
  on-dark: "#ffffff"
  ink: "#121212"
  body-dark: "#d2d2d2"
  body-muted: "#ababab"
  caption-dark: "#9e9e9e"
  meta-dark: "#8a8a8a"
  hairline-dark: "rgba(255,255,255,0.3)"
  hairline-strong: "rgba(255,255,255,0.5)"
  border-subtle: "#333333"
  track-dark: "#5a5a5a"
  accent-yellow: "#ffd200"
  accent-amber: "#ff7e00"
  accent-crimson: "#b01f2e"
  accent-violet: "#a356ff"
  error: "#f96f68"
  warning: "#f5a623"
  success: "#48d2a0"

typography:
  watermark-xl:
    fontFamily: Oswald-Medium
    fontSize: 112px
    fontWeight: 500
    lineHeight: 0.95
    letterSpacing: -0.05em
  display-hero:
    fontFamily: Novecentosanswide-UltraBold
    fontSize: 88px
    fontWeight: 800
    lineHeight: 0.85
    letterSpacing: 0.02em
  index-counter:
    fontFamily: Novecentosanswide-DemiBold
    fontSize: 80px
    fontWeight: 600
    lineHeight: 0.65
    letterSpacing: 0
  display-lg:
    fontFamily: SourceHanSansSC-Bold
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0.02em
  display-en:
    fontFamily: Novecentosanswide-Bold
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: 0.04em
  heading-lg:
    fontFamily: SourceHanSansSC-Bold
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.02em
  heading-md:
    fontFamily: SourceHanSansSC-Bold
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: 1.5px
  heading-sm:
    fontFamily: Novecentosanswide-Bold
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  nav-primary:
    fontFamily: Oswald-Medium
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: 0.04em
  nav-sub:
    fontFamily: SourceHanSansSC-Medium
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.05em
  body-strong:
    fontFamily: SourceHanSansSC-Bold
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: 1px
  body-md:
    fontFamily: SourceHanSansSC-Regular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  body-sm:
    fontFamily: SourceHanSansSC-Regular
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  mono-md:
    fontFamily: Bender-Regular
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0.05em
  mono-sm:
    fontFamily: Bender-Bold
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 1px
  button-lg:
    fontFamily: SourceHanSansSC-Bold
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.05em
  button-sm:
    fontFamily: SourceHanSansSC-Medium
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0.02em
  micro-label:
    fontFamily: Novecentosanswide-Medium
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.14em
  serif-editorial:
    fontFamily: SourceHanSerifCN-Heavy
    fontSize: 32px
    fontWeight: 900
    lineHeight: 1.2
    letterSpacing: 0.06em
  caption-sm:
    fontFamily: SourceHanSansSC-Regular
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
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
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 24px
    height: 48px
  button-secondary:
    backgroundColor: "{colors.surface-muted-action}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.none}"
    padding: 12px 24px
    height: 48px
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.none}"
    padding: 10px 20px
    height: 40px
  button-compact:
    backgroundColor: "{colors.surface-dark-cool}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
    height: 44px
  button-editorial-accent:
    backgroundColor: "{colors.accent-crimson}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.sm}"
    padding: 10px 24px
    height: 44px
  button-utility-pill:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.full}"
    padding: 8px 20px
    height: 36px
  tab-default:
    backgroundColor: "transparent"
    textColor: "{colors.body-muted}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 8px 16px
    height: 40px
  tab-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 8px 16px
    height: 40px
  segment-toggle:
    backgroundColor: "transparent"
    textColor: "{colors.body-muted}"
    typography: "{typography.mono-sm}"
    rounded: "{rounded.none}"
    padding: 8px 12px
  segment-toggle-active:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.on-dark}"
    typography: "{typography.mono-sm}"
    rounded: "{rounded.none}"
    padding: 8px 12px
  text-input:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 10px 14px
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 10px 14px
    height: 44px
  list-row:
    backgroundColor: "transparent"
    textColor: "{colors.body-dark}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    padding: 16px 0px
  panel-dark:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.body-muted}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  panel-glass:
    backgroundColor: "{colors.surface-glass-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  panel-light-drawer:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  media-card:
    backgroundColor: "{colors.surface-dark-panel}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 0px
  media-card-active:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 0px
  display-list-item:
    backgroundColor: "transparent"
    textColor: "{colors.body-muted}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
    padding: 12px 0px
  progress-track:
    backgroundColor: "{colors.track-dark}"
    rounded: "{rounded.none}"
    height: 6px
  progress-fill:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.none}"
    height: 6px
  floating-tag:
    backgroundColor: "{colors.surface-glass-dark}"
    textColor: "{colors.caption-dark}"
    typography: "{typography.mono-sm}"
    rounded: "{rounded.xs}"
    padding: 6px 12px
  section-counter:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.index-counter}"
    rounded: "{rounded.none}"
    padding: 0px
  badge-warning:
    backgroundColor: "{colors.accent-yellow}"
    textColor: "{colors.on-primary}"
    typography: "{typography.mono-sm}"
    rounded: "{rounded.none}"
    padding: 4px 10px
  badge-priority:
    backgroundColor: "{colors.accent-amber}"
    textColor: "{colors.on-primary}"
    typography: "{typography.micro-label}"
    rounded: "{rounded.none}"
    padding: 2px 8px
  primary-nav:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    height: 72px
  mobile-nav-drawer:
    backgroundColor: "{colors.canvas-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-primary}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  footer-section:
    backgroundColor: "{colors.surface-footer}"
    textColor: "{colors.body-muted}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 48px 32px
---

## Overview

这是一套提炼自《明日方舟》及其延伸网页生态的**通用工业机能风 UI 设计系统（Dark-Industrial & Tactical Minimalism）**。它的核心美学源自**瑞士国际主义平面设计（Swiss International Typographic Style）**、**数字粗野主义（Digital Brutalism）**与**高精度仪器界面**的交叉点：通过极度克制的冷灰暗底、裸露的 `1px` 网格细线、零圆角锐利切块、大尺度几何字排以及单点高对比信号色，构建出理性、克制、精密且富有先锋平面张力的数字体验。

> **重要范围声明（内容完全解耦）：** 本规范**仅定义视觉语言、排版层级、几何形态与通用组件样式**，**绝不干预或规定目标产品的内容题材、信息架构、文案口吻或配图类型**。无论用于个人主页、技术文档、AI 产品介绍、SaaS 控制台还是作品集，都应严格按照产品自身的信息结构来组织页面，切勿照搬原作的特定概念、角色设定、固定章节模板或虚构世界观文案。

在表面策略上，这套系统以**暗色工业平面作为原生媒介**（`{colors.canvas-black}` / `{colors.canvas-dark}`），并支持按产品定位切换到两种同源的次级表面模式：高对比**纯白档案抽屉/阅读面**（`{colors.canvas-light}`，常与 `{colors.accent-crimson}` 搭配）或清冷**冰灰蓝网格画布**（`{colors.canvas-cool-light}`，配纯白 `1px` 框线）。无论哪种底面，系统都拒绝泛滥的柔和阴影、大圆角卡片与廉价发光效果，而是靠**色块黑白/高亮反色、左侧粗色条、角落实心三角缺口、斜纹与半调网点纹理**建立干脆利落的视觉层次。

**核心特征（Key Characteristics）：**
- **锐利 `0px` 主导的几何语法**：按钮、标签页、卡片、输入框、进度条与网格框一律以 `{rounded.none}`（`0px`）为主；仅紧凑按钮/阅读按钮允许 `{rounded.sm}`（`4px`），极少数独立工具控件可破格采用 `{rounded.full}`（`9999px`）胶囊形成反差。
- **暗色原生基底 + 单点高穿透信号色**：80% 以上画面由纯黑与冷灰沉淀，每个视图只选用 1 个主信号色——默认为电光青 `{colors.primary}`（`#18d1ff`），按语义或子风格可替换为警示黄 `{colors.accent-yellow}`（`#ffd200`）或档案深红 `{colors.accent-crimson}`（`#b01f2e`）。
- **极端尺度与多轨字排**：窄高/宽体全大写几何西文（`Oswald`、`Novecento Sans Wide`）充当建筑骨架，工业代码体（`Bender`）承载日期/编号/指标，中性无衬线中文（`Source Han Sans`）保证正文高可读性，大号衬线体（`Source Han Serif`）仅在极少数史诗/封面标题中制造反差。
- **裸露的结构基础设施（Exposed Chrome）**：不刻意隐藏界面边界，而是把 `1px` `{colors.hairline-dark}` 分割线、角落定位点、斜杠符号（`/`、`//`）和章节编号转化为装饰本身。
- **极简内容承载，拒绝形式喧宾夺主**：所有装饰纹理（网点、水印、细线）明度差严格压低，确保用户的真实内容（文本、代码、图表、产品图或摄影）始终处于绝对主角位置。

## Colors

> **风格提取来源：** 综合提取自 `ak.hypergryph.com`（暗色主站与账号 SDK）、`monster-siren.hypergryph.com`（黑白极简音频界面）、`comic.hypergryph.com`（深红/纯白档案阅读面）、`arknights.global`（冰灰蓝浅底网格站）及通用硬核工业界面规范，已剥离所有游戏/平台专属色彩，仅保留可复用的通用语义色板。

### Brand & Accent
- **Primary Cyan（主信号青）** (`{colors.primary}` — `#18d1ff`)：系统默认的第一视觉焦点。用于主 CTA 背景、激活态标签实心填充、关键指标高亮、进度条填充、左侧强调色条与选中态角落三角标。
- **Active Nav Cyan（导航高亮青）** (`{colors.primary-active}` — `#19d1ff`)：导航栏或抽屉菜单中当前激活项的文字色。
- **Cyan Hover（浅青悬停态）** (`{colors.primary-hover}` — `#7ee5ff`)：精细图标或次级青色控件悬停时的轻度提亮色。
- **Deep Brand Blue（沉稳交互蓝）** (`{colors.primary-deep}` — `#0098dc`)：适合表单链接、弹窗主按钮等高密度交互场景，视觉刺激度低于荧光青。
- **Bright Info Blue（信息高亮蓝）** (`{colors.primary-bright}` — `#00b0ff`)：信息类图标悬停态、数据节点或辅助强调链接色。
- **Cyan Tint（青色半透底）** (`{colors.primary-tint}` — `rgba(24,209,255,0.25)`)：分段切换器与选中区域的低干扰半透明铺底。
- **On Primary Ink（高亮底纯黑字）** (`{colors.on-primary}` — `#000000`)：所有高明度信号色块（`{colors.primary}`、`{colors.accent-yellow}`、`{colors.accent-amber}`）上的文字与图标色，确保极高可读性（`#000000` 于 `#18d1ff` 对比度约 11.8:1）。

### Surface
- **Canvas Black（纯黑底幕）** (`{colors.canvas-black}` — `#000000`)：页面最深基底、高反差黑盒面板、输入框底色、移动端导航抽屉与纯黑页脚。
- **Canvas Dark（工业铅灰主画布）** (`{colors.canvas-dark}` — `#1b1b1b`)：暗色页面的默认大面积内容底色，比纯黑柔和，且能与 `{colors.watermark-dark}` 背景水印拉开细腻明度差。
- **Dark Alt Surface（次级深灰画布）** (`{colors.surface-dark-alt}` — `#202020`)：移动端或相邻章节交替时的微提亮深灰底面。
- **Cool Steel Surface（冷钢面板）** (`{colors.surface-dark-cool}` — `#14191d`)：带有微弱蓝绿工业冷调的深色按钮与工具条背景。
- **Neutral Dark Panel（中性深灰块）** (`{colors.surface-dark-panel}` — `#292929`)：卡片默认容器、弹出层面板与未选中项基底。
- **Footer Charcoal（炭灰页脚面）** (`{colors.surface-footer}` — `#252726`)：独立页脚区域的深炭灰底面，视觉上自然收束页面。
- **Muted Steel Action（中灰功能按钮底）** (`{colors.surface-muted-action}` — `#585858`)：次级返回/展开/中立操作按钮与低对比横线。
- **Glass Dark（高不透明黑玻璃）** (`{colors.surface-glass-dark}` — `rgba(10,10,10,0.9)`)：悬浮于图片、图表或动态背景之上的条形信息栏与标签，配合 `backdrop-filter: blur(8px)` 使用。
- **Watermark Dark（背景结构水印灰）** (`{colors.watermark-dark}` — `#242424`)：仅比 `{colors.canvas-dark}` 高约 3% 明度，用于铺底巨型装饰字母，营造体量感而不干扰阅读。
- **Canvas Light（纯白反转面）** (`{colors.canvas-light}` — `#ffffff`)：长文阅读抽屉、侧边目录或高反差黑白翻转区域（可叠极淡斜纹）。
- **Cool Light Canvas（冰灰蓝浅底）** (`{colors.canvas-cool-light}` — `#cfdbe0`)：可选的浅色主画布模式，搭配纯白 `1px` 网格线与纯黑文字/色块，呈现清冷理性的科技感。
- **Cool Light Icon（冷银白图标色）** (`{colors.surface-cool-icon}` — `#e2e4e8`)：极简暗色界面中的线稿图标、波形或辅助矢量图形色。

### Text & Borders
- **On Dark（主白字/高亮框）** (`{colors.on-dark}` — `#ffffff`)：暗底主标题、激活卡片描边、浅色导航项与浅底上的纯白 HUD 线。
- **Ink（浅底墨黑）** (`{colors.ink}` — `#121212`)：`{colors.canvas-light}` 与 `{colors.canvas-cool-light}` 上的主正文与标题色。
- **Body Dark（主列表浅灰）** (`{colors.body-dark}` — `#d2d2d2`)：列表标题与常规高亮正文，比纯白耐看，适合长时间阅读。
- **Body Muted（辅助说明灰）** (`{colors.body-muted}` — `#ababab`)：正文段落、未选中标签、次要说明文字与滚动条底轨。
- **Caption Dark（微标灰）** (`{colors.caption-dark}` — `#9e9e9e`)：标签说明、悬浮标注与元数据。
- **Meta Dark（低权重脚注灰）** (`{colors.meta-dark}` — `#8a8a8a`)：版权声明、时间戳等低优先级脚注（在 `#1b1b1b` 上对比度约 5.1:1）。
- **Hairline Dark（结构细线）** (`{colors.hairline-dark}` — `rgba(255,255,255,0.3)`)：贯穿页面的 `1px` 网格参考线、列表底部分隔线与抽屉分割线。
- **Hairline Strong（强结构细线）** (`{colors.hairline-strong}` — `rgba(255,255,255,0.5)`)：高清晰度分割线、线框按钮描边与窄屏参考线。
- **Border Subtle（暗框边线）** (`{colors.border-subtle}` — `#333333`)：深色卡片与输入框的默认 `1px` 边界。
- **Track Dark（进度底轨灰）** (`{colors.track-dark}` — `#5a5a5a`)：线性或分段进度条的未完成轨道色。

### Optional Accents & Semantic
以下色彩用于替代主青色实现子主题分化，或承担明确的语义反馈——**避免在同一屏幕内无序混用**：
- **Warning Yellow（工业警示黄）** (`{colors.accent-yellow}` — `#ffd200`)：高关注度提示角标、状态警告条或工业风替代主强调色，强制配 `{colors.on-primary}` 黑字。
- **Priority Amber（高优琥珀橙）** (`{colors.accent-amber}` — `#ff7e00`)：最高优先级标签、重点高亮徽章或关键状态跃迁指示。
- **Editorial Crimson（档案深红）** (`{colors.accent-crimson}` — `#b01f2e`)：偏内容阅读/出版物风格的替代主强调色，与 `{colors.canvas-light}` 白底和 `{colors.canvas-black}` 黑底均具备极强平面张力。
- **Secondary Violet（次级分级紫）** (`{colors.accent-violet}` — `#a356ff`)：多级分类、数据维度或标签色阶中的辅助色。
- **Error（错误/危险红）** (`{colors.error}` — `#f96f68`)：表单校验失败、删除警告与系统异常提示。
- **Warning（提醒琥珀）** (`{colors.warning}` — `#f5a623`)：温和的系统注意与非阻塞警告状态。
- **Success（正常/成功青绿）** (`{colors.success}` — `#48d2a0`)：操作完成、在线状态与健康指标。

## Typography

### Font Family
系统采用**“几何骨架西文 + 代码数据体 + 中性黑体正文 + 偶发高对比衬线”**的多轨字体策略：
- **Novecento Sans Wide**（`Medium` / `DemiBold` / `Bold` / `UltraBold`）：宽体全大写几何无衬线体，用于品牌主标题、超大章节编号与高辨识度英文副标。宽扁规整的比例天然带有精密仪器铭牌质感。
- **Oswald**（`Medium` / `DemiBold`）：窄高压缩无衬线体，用于极节省横向空间的顶部导航、紧凑标题栏与背景巨型字母水印。
- **Bender**（`Regular` / `Bold`）：带硬朗机械折角的伪等宽无衬线体，专门呈现数字计数、时间戳（`2026 // 12 / 01`）、进度刻度、索引符号与按钮英文副标。
- **Source Han Sans SC / Noto Sans SC**（`Regular` / `Medium` / `Bold`）：所有中文标题、正文段落、表单与功能按钮的统一基底。字形方正克制，零装饰圆角，保证密集信息下的清晰可读。
- **Source Han Serif CN（思源宋体）**（`Heavy` / `Regular`）：仅在极少数封面标题或专题引言中谨慎登场，利用“人文衬线 × 冰冷无衬线”的反差拉升高级感。

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.watermark-xl}` | 112px | 500 | 0.95 | -0.05em | 低对比背景巨型装饰水印字母（`{colors.watermark-dark}`） |
| `{typography.display-hero}` | 88px | 800 | 0.85 | 0.02em | 首屏超大英文/品牌主展示标题 |
| `{typography.index-counter}` | 80px | 600 | 0.65 | 0 | 边缘大号两位序号指示器（`01`、`02`、`03`） |
| `{typography.display-lg}` | 56px | 700 | 1.15 | 0.02em | 页面级中文大标题、核心专题名称 |
| `{typography.display-en}` | 48px | 700 | 1.05 | 0.04em | 章节级全大写英文主标题 |
| `{typography.heading-lg}` | 36px | 700 | 1.25 | 0.02em | 一级区块标题、交互式大字列表项 |
| `{typography.serif-editorial}` | 32px | 900 | 1.2 | 0.06em | 封面专题或引言的克制衬线大标题 |
| `{typography.heading-md}` | 28px | 700 | 1.35 | 1.5px | 二级区块标题、精选卡片大标题 |
| `{typography.heading-sm}` | 20px | 700 | 1.2 | 0.05em | 卡片英文副标题、小节标题 |
| `{typography.nav-primary}` | 20px | 500 | 1.1 | 0.04em | 顶部导航主标签（全大写紧凑排布） |
| `{typography.button-lg}` | 18px | 700 | 1.2 | 0.05em | 主/次 CTA 按钮文字 |
| `{typography.body-strong}` | 18px | 700 | 1.45 | 1px | 列表标题、筛选标签与强调句 |
| `{typography.body-md}` | 16px | 400 | 1.6 | 0 | 标准正文段落、说明文档与抽屉阅读内容 |
| `{typography.mono-md}` | 16px | 400 | 1.25 | 0.05em | 计数指标、时间轴、编号前缀（如 `// 01 / 04`） |
| `{typography.body-sm}` | 14px | 400 | 1.5 | 0 | 卡片摘要、次要说明与表单提示 |
| `{typography.button-sm}` | 14px | 500 | 1.3 | 0.02em | 紧凑按钮、辅助工具条操作文案 |
| `{typography.nav-sub}` | 13px | 500 | 1.2 | 0.05em | 导航栏双行模式中的中文辅助标签 |
| `{typography.mono-sm}` | 13px | 700 | 1.2 | 1px | 日期格式、微标签、状态码与按钮英文副标 |
| `{typography.micro-label}` | 12px | 500 | 1.2 | 0.14em | 全大写宽字距微标、线框按钮与分类角标 |
| `{typography.caption-sm}` | 12px | 400 | 1.5 | 0 | 页脚注释、图片说明与最低权重辅助文案 |

### Principles
1. **极端尺度对比**：将展示数字/英文字体放大到 `48px–112px` 并压紧行高（`0.65–1.05`），使其成为页面构图的几何块；同时把辅助元数据压缩到 `12px–13px` 并拉宽字距（`0.14em`），让版面呈现精密的建筑秩序。
2. **克制的双语或主副叠排**：导航、按钮与标题可选用“主语义 + 全大写紧凑副标”的上下或左右搭配，并用 `/`、`//` 等简洁符号分隔元数据（如 `2026 // 12 / 01`、`01 / 04`），但**所有文字内容必须服务于目标产品本身，禁止堆砌无意义的虚构乱码或角色扮演术语**。
3. **正文可读性优先**：无论背景与装饰多硬核，正文 `{typography.body-md}` 始终保持 `16px` / `1.6` 行高、单栏建议 `520px–680px` 舒适读宽，确保长文不累眼。

### Note on Font Substitutes
商业字体（`Novecento Sans Wide`、`Bender`）在通用 Web 项目中可直接替换为以下免费开源 Google Fonts 组合，完整保留风格神韵：
- **`Novecento Sans Wide` 替代**：**Montserrat (600 / 700 / 800)** 或 **Space Grotesk (600 / 700)**，开启全大写与 `0.06em–0.12em` 宽字距。
- **`Bender` 替代**：**Chakra Petch (400 / 600 / 700)**（45° 机械切角最接近 `Bender`）或 **JetBrains Mono**（偏技术/代码类产品）。
- **`Oswald`**：直接使用 Google Fonts 开源版本 **Oswald (500 / 600)**。
- **中文与衬线**：直接使用 **Noto Sans SC**（正文/标题）与 **Noto Serif SC**（可选封面衬线）。

## Layout

### Spacing System
- **基准单位**：`8px` 节奏体系（辅以 `4px` / `12px` 精细微调）。
- **间距 Token**：`{spacing.xxs}` (4px) · `{spacing.xs}` (8px) · `{spacing.sm}` (12px) · `{spacing.md}` (16px) · `{spacing.lg}` (24px) · `{spacing.xl}` (32px) · `{spacing.xxl}` (48px) · `{spacing.section}` (96px)。
- **可选视口缩放模式**：常规响应式网页推荐使用标准 `px/rem` 流式栅格（`max-width: 1280px–1440px`）；仅在做强视觉展示型全屏单页时，才可选用 `1920×1080` 等比缩放公式（`1rem = min(vw / 120, vh / 67.5)`）保持海报级固定比例。

### Grid & Container
- **内容驱动，不锁定固定页面结构**：页面的栏目数量、滚屏方式（自由滚动 vs 整屏切换）与分栏比例完全由目标产品的内容决定。本设计系统只提供通用的网格秩序法则：
  - **外框与辅助线系统**：可在页面顶栏下方、主内容区左右边界或区块之间引入贯穿的 `1px` `{colors.hairline-dark}` 细线，在网格交点处可点缀 `4px–6px` 空心或实心定位方块。
  - **12 列现代主义栅格**：桌面端主内容区最大宽 `1280px–1440px`（`24px` 槽宽），常用不对称比例（如 `4:8`、`5:7` 或左侧目录 + 右侧展示区）打破平庸的居中对称。
  - **可选边缘索引轨**：长页面可在右侧保留一条窄幅固定或粘性索引轨，放置极简数字序号 `{component.section-counter}` 或进度锚点，不喧宾夺主。
  - **浅层级交互架构**：多维内容（如产品特性切换、标签筛选、详情预览）优先通过同屏互斥面板或抽屉完成，尽量将操作深度控制在 2–3 层以内，减少生硬的整页跳转。

### Whitespace Philosophy
留白是一种**冷静的结构负空间**：允许主视觉区或正文周围留出充裕的深灰/纯黑空间，而将标题、标签、索引号、操作按钮精准吸附到网格边界与细线交点上。避免把圆润小卡片毫无对齐逻辑地散落在页面中央。

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — 零落差平面 | 无边框、无阴影，直接贴合画布 | 主内容区、全宽色块章节、背景水印、边到边媒体网格 |
| 1 — `1px` 结构细线 | `1px solid {colors.hairline-dark}` / `{colors.border-subtle}` | 全局参考线、列表行分隔、线框按钮、输入框与卡片边界 |
| 2 — 材质与局部磨砂 | `backdrop-filter: blur(8px)` + `{colors.surface-glass-dark}` | 浮于图像或画布上的信息条、悬浮标注与顶部渐变导航栏 |
| 3 — 硬朗对比与局部压暗 | 实心色块翻转、左侧 `4px` 强调条、边缘暗角渐变或克制深投影 `0 12px 16px rgba(0,0,0,0.45)` | 激活卡片、悬浮菜单、图上文字可读性渐变遮罩 |
| 4 — 轻量空间动效（可选） | 卡片微幅 3D 倾斜、图层视差、水平位移（`translateX`） | 仅用于重点展示卡片或交互反馈，不应对普通阅读文本滥用 |

系统极少依赖弥散的“浮空卡片阴影”，层级主要通过**明度对比（纯黑压深灰、亮青压纯黑、纯白反黑底）**与**边界线框**直观区分。

### Decorative Depth
以下装饰质感均应保持极低干扰度（透明度或明度差克制），按需选用 1–2 种即可，切忌堆满全屏：
- **半调网点（Halftone Dots）**：局部边缘铺设极淡的点阵纹理，为扁平暗面增加印刷与工业质感。
- **巨型低对比背景水印**：用 `{colors.watermark-dark}` 在 `{colors.canvas-dark}` 背景上置入超大英文关键词，丰富大面积暗底的构图层次。
- **渐隐遮罩（Mask Fade）**：当图片与文字栏相邻时，使用 `mask-image: linear-gradient(90deg, transparent, #fff 20%)` 让图像边缘自然融入暗底。
- **细密斜纹（Diagonal Hatch）**：在侧边抽屉、窄幅装饰带或空状态占位区域铺设 45° 极细平行斜线。

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | 绝对默认：主/次按钮、筛选标签、信息卡片、列表、进度条、输入框、导航栏与网格容器 |
| `{rounded.xs}` | 2px | 极小型悬浮标签与微型符号框 |
| `{rounded.sm}` | 4px | 紧凑功能按钮列或偏阅读场景的主按钮（微倒角以柔和密集排列） |
| `{rounded.md}` | 6px | 紧凑按钮内部的微型图标容器 |
| `{rounded.lg}` | 20px | 独立登录/系统通用模态框（刻意与主页面锐角区分，用于轻量弹层） |
| `{rounded.full}` | 9999px | 极少数独立工具控件（如独立搜索输入框或单个顶部快捷胶囊） |

核心法则：**95% 的界面元素保持 `0px` 直角**，只在极个别功能位利用 `4px` 或 `9999px` 制造克制的形态识别差异。

### Geometric Micro-Motifs
以下是构成该风格辨识度的通用微几何元件（纯图形，不绑定任何行业或游戏题材）：
- **右上角实心三角切角（Corner-Notch Triangle）**：激活态卡片右上角用纯 CSS 画出 `12px–16px` 的 `{colors.primary}` 等腰直角三角形，替代传统的圆点或厚重发光边框。
- **左侧垂直强调色条**：信息面板、引用块或激活切换项左侧附 `3px–4px` 实心 `{colors.primary}`（或 `{colors.accent-crimson}`）竖条。
- **45° 斜杠与虚线刻度**：使用 `skewX(45deg)` 细斜杠、`/` 分隔符或 `repeating-linear-gradient` 等距虚线作为小节分割。
- **十字与空心方框准星**：在结构细线交汇处放置 `4px–6px` 空心方框或极细 `+` 号，强化精密制图感。

### Media & Visual Framing
- 本设计系统**不限定配图类型**——产品截图、代码终端、数据可视化、建筑/硬件摄影、抽象几何图形或纯排版均可完美适配。
- 图片与视频容器默认采用 `{rounded.none}`（`0px`），保持干净的 `16:9`、`4:3` 或 `1:1` 几何比例；高密度图集推荐无间距或 `2px–8px` 极窄间距排列，底部可配高对比纯黑窄字幕条。

## Components

> 所有组件均为完全通用的 UI 原语，可直接用于任意 Web 产品或应用。

### Buttons

**`button-primary`** — 主战术高亮按钮
- 背景 `{colors.primary}`，文字 `{colors.on-primary}`，字体 `{typography.button-lg}`，内边距 `12px 24px`，高度 `48px`，圆角 `{rounded.none}`。
- 用于页面最核心的行动召唤；右侧可配简洁箭头或小号 `{typography.mono-sm}` 副标。

**`button-secondary`** — 中性钢灰次级按钮
- 背景 `{colors.surface-muted-action}`，文字 `{colors.on-dark}`，字体 `{typography.button-lg}`，内边距 `12px 24px`，高度 `48px`，圆角 `{rounded.none}`。
- 用于返回、查看更多、取消等次级但明确的交互入口。

**`button-outline`** — 锐角线框按钮
- 背景透明，描边 `1px solid {colors.hairline-strong}`，文字 `{colors.on-dark}`，字体 `{typography.micro-label}`，内边距 `10px 20px`，高度 `40px`，圆角 `{rounded.none}`。
- 悬停或激活时采用高对比黑白反色填充（背景翻为 `{colors.on-dark}`、文字翻为 `{colors.ink}`）。

**`button-compact`** — 紧凑微倒角按钮
- 背景 `{colors.surface-dark-cool}`，描边 `1px solid {colors.border-subtle}`，文字 `{colors.on-dark}`，字体 `{typography.button-sm}`，内边距 `8px 16px`，高度 `44px`，圆角 `{rounded.sm}`（`4px`），内部图标盒可用 `{rounded.md}`（`6px`）。
- 用于多入口操作栏、外链按钮组或工具列。

**`button-editorial-accent`** — 档案深红主题按钮（可选子风格）
- 背景 `{colors.accent-crimson}`，文字 `{colors.on-dark}`，字体 `{typography.button-lg}`，内边距 `10px 24px`，高度 `44px`，圆角 `{rounded.sm}`（`4px`）。
- 适合以文章、作品集或阅读为主的页面作为主 CTA。

**`button-utility-pill`** — 独立工具胶囊（极少量使用）
- 背景 `{colors.canvas-black}`，描边 `1px solid {colors.hairline-strong}`，文字 `{colors.on-dark}`，字体 `{typography.micro-label}`，内边距 `8px 20px`，高度 `36px`，圆角 `{rounded.full}`。
- 仅用于全局搜索框或单个独立快捷工具入口，与主体锐角界面形成清晰区分。

### Navigation & Selection Controls

**`tab-default`** + **`tab-active`** — 锐角反色标签组
- 默认态透明底、文字 `{colors.body-muted}`、字体 `{typography.body-strong}`、高度 `40px`、圆角 `{rounded.none}`。
- 激活态直接翻转为实心 `{colors.primary}` 背景 + `{colors.on-primary}` 纯黑粗体字，干脆利落，不使用圆角药丸或模糊发光条。

**`segment-toggle`** + **`segment-toggle-active`** — 侧边状态切换器
- 字体 `{typography.mono-sm}`，圆角 `{rounded.none}`，内边距 `8px 12px`。
- 默认态透明底、文字 `{colors.body-muted}`、左侧 `3px` 暗灰竖条；激活态切换为 `{colors.primary-tint}` 半透底、文字 `{colors.on-dark}`、左侧 `3px solid {colors.primary}` 亮青色条。

**`text-input`** + **`text-input-focused`** — 锐角文本输入框
- 默认态背景 `{colors.canvas-black}`，文字 `{colors.on-dark}`，描边 `1px solid {colors.border-subtle}`，字体 `{typography.body-md}`，内边距 `10px 14px`，高度 `44px`，圆角 `{rounded.none}`。
- 聚焦态切换为 `2px solid {colors.primary}` 锐利描边（无漫反射外光晕）。

### Cards, Lists & Panels

**`list-row`** — 细线列表条目
- 透明底，文字 `{colors.body-dark}`，字体 `{typography.body-strong}`，内边距 `16px 0`，底边 `1px solid {colors.hairline-dark}`，圆角 `{rounded.none}`。
- 适合文章列表、更新日志、功能清单：上方或左侧排布 `{colors.primary}` 分类标签与 `{typography.mono-sm}` 日期/编号，主体排布加粗标题。

**`panel-dark`** — 纯黑信息盒
- 背景 `{colors.canvas-black}`，文字 `{colors.body-muted}`，字体 `{typography.body-md}`，内边距 `{spacing.lg}`（`24px`），圆角 `{rounded.none}`，左侧附 `3px–4px solid {colors.primary}` 强调边条。
- 用于核心简介、代码说明框或重点摘要模块。

**`panel-glass`** — 高不透明磨砂信息条
- 背景 `{colors.surface-glass-dark}` 叠加 `backdrop-filter: blur(8px)`，文字 `{colors.on-dark}`，字体 `{typography.body-sm}`，内边距 `12px 16px`，圆角 `{rounded.none}`。
- 用于浮于媒体或动态背景之上的紧凑状态栏、播放器条或元数据栏。

**`panel-light-drawer`** — 浅色反转抽屉面板
- 背景 `{colors.canvas-light}`（可选极淡斜纹背景），文字 `{colors.ink}`，字体 `{typography.body-md}`，内边距 `32px 24px`，圆角 `{rounded.none}`，边缘带 `4px` 粗强调色条（`{colors.primary}` 或 `{colors.accent-crimson}`）。
- 适合侧滑目录、文档阅读抽屉或高对比详情预览。

**`media-card`** + **`media-card-active`** — 锐角媒体/展示卡片
- 默认态背景 `{colors.surface-dark-panel}`，文字 `{colors.on-dark}`，字体 `{typography.body-sm}`，无圆角 `{rounded.none}`，内边距 `0px`（图片全出血，底部可叠加暗色标题条）。
- 激活态背景沉至 `{colors.canvas-black}`，外加 `2px–4px solid {colors.on-dark}` 粗白描边，并在右上角显示 `{colors.primary}` 实心三角切角标记。

**`display-list-item`** — 交互式大字目录项
- 透明底，默认文字 `{colors.body-muted}`，字体 `{typography.heading-lg}`，内边距 `12px 0`，圆角 `{rounded.none}`。
- 悬停或激活时文字变为 `{colors.on-dark}` 并平滑右移 `16px–24px`（`translateX`），可选配 `{typography.heading-sm}` 副标。

### Indicators & Badges

**`progress-track`** + **`progress-fill`** — 锐角线性/分段进度条
- 底轨 `{colors.track-dark}`，填充 `{colors.primary}`，高度 `6px`，圆角 `{rounded.none}`。支持单条拖拽或等分多段式状态指示。

**`floating-tag`** — 精密标注标签
- 背景 `{colors.surface-glass-dark}`，文字 `{colors.caption-dark}`，字体 `{typography.mono-sm}`，内边距 `6px 12px`，圆角 `{rounded.xs}`（`2px`），可选左侧 `1px` 细框斜杠徽标，用于图片批注或架构图热点。

**`section-counter`** — 章节序号指示器
- 透明底，超大数字使用 `{typography.index-counter}` 与 `{colors.primary}`，下方可紧贴 `{typography.mono-md}` 分式进度（如 `// 01 / 04`）与 `{typography.micro-label}` 章节名称。

**`badge-warning`** — 高对比工业警示角标
- 背景 `{colors.accent-yellow}`，文字 `{colors.on-primary}`，字体 `{typography.mono-sm}`，内边距 `4px 10px`，圆角 `{rounded.none}`，用于“NEW / BETA / 重要通知”等高优先级微标。

**`badge-priority`** — 高优分级窄标
- 背景 `{colors.accent-amber}`，文字 `{colors.on-primary}`，字体 `{typography.micro-label}`，内边距 `2px 8px`，圆角 `{rounded.none}`，用于重点推荐、核心标签或关键等级区分。

### Navigation & Footer

**`primary-nav`** — 顶部导航栏
- 背景 `{colors.canvas-black}`（或透明叠顶部深黑渐变 `linear-gradient(180deg, rgba(0,0,0,0.8), transparent)`），文字 `{colors.on-dark}`，高度 `72px`，圆角 `{rounded.none}`，底边可配 `1px solid {colors.hairline-dark}`。
- 左侧放置品牌标识，中段排布全大写紧凑导航项 `{typography.nav-primary}`（可选下方叠 `{typography.nav-sub}` 中文副标，激活态使用 `{colors.primary-active}`），右侧放置工具图标或主题/语言切换。

**`mobile-nav-drawer`** — 移动端全屏暗色抽屉
- 背景 `{colors.canvas-black}`，内边距 `32px 24px`，圆角 `{rounded.none}`。导航条目高度 `>= 56px`，以 `1px solid {colors.hairline-dark}` 分割，底部保留简洁工具链接行。

**`footer-section`** — 炭灰结构页脚
- 背景 `{colors.surface-footer}`（或 `{colors.canvas-black}`），文字 `{colors.body-muted}`（次要元信息用 `{colors.meta-dark}`），字体 `{typography.caption-sm}`，内边距 `48px 32px`，圆角 `{rounded.none}`。链接项使用 `{colors.on-dark}` 并以 `1px` 竖线分隔，上下区域用 `1px solid {colors.surface-muted-action}` 横线切分。

## Do's and Don'ts

### Do
- **严格区分“设计风格”与“业务内容”**：仅复用本规范的色彩、字体、网格、锐角与组件形态；页面结构、文案语气与视觉素材必须 100% 贴合目标产品自身的真实内容。
- **坚持暗色低噪基底 + 单一主信号色**：每个页面确定一个核心信号色（默认 `{colors.primary}`），让 80% 以上的区域保持冷峻黑白灰，用高对比反差而非五颜六色来引导视线。
- **优先使用 `0px` 锐角与结构细线**：用 `{rounded.none}`、`1px` `{colors.hairline-dark}`、左侧粗色条与角落实心三角缺口打造鲜明辨识度。
- **落实清晰的多轨字排对比**：大号全大写几何英文字母 + 等宽/代码数字 + 干净的无衬线中文正文，利用字号、字重和字距拉开层次。
- **善用克制的平面质感**：适度使用半调网点、低对比背景水印、斜纹填充或黑白单色底图，增强高级感而不破坏文字可读性。
- **保持干脆利落的动效节奏**：交互反馈优先采用硬边色块翻转、快速位移（`150ms–300ms` 强缓出）与同屏平滑切换，避免拖泥带水的弹跳动效。

### Don't
- **严禁强行植入无关题材或角色扮演内容**：不要把无关的个人主页、工具或产品改造成“干员档案”“军事基地”“二次元立绘展示”，也不要臆造“PRTS / 博士 / 指挥官”等与目标产品无关的设定和文案。
- **不要为了模仿特定官网而锁死 6 章节全屏轮播或强行堆砌多余模块**：如果产品只需要一个清晰的滚动长页或文档布局，就使用常规滚动与标准栅格。
- **不要大面积使用中大圆角（`8px–16px`）或胶囊主按钮**：柔和圆润会立刻消解工业粗野主义的冷峻气质。
- **不要给卡片加模糊的彩色霓虹外发光或厚重漫反射阴影**：用清晰边界与明度切块替代廉价“赛博发光”。
- **不要使用可爱圆体、手写体或高饱和糖果渐变**：保持中性、理性、建筑化的排印秩序。
- **不要在亮青或亮黄底色上放置白字**：高明度信号色块上必须强制使用 `{colors.on-primary}`（`#000000`）以保障对比度。

## Responsive Behavior

### Breakpoints

| Name | Width / Condition | Key Changes |
|---|---|---|
| ultrawide | `>= 1600px` | 内容容器上限 `1440px` 或全宽栅格展开；保留外缘 `1px` 结构线与可选右侧索引轨 |
| desktop | `1280px–1599px` | 默认桌面布局：横向双行/紧凑导航、多列网格（3–4 列）、完整侧边装饰与大号展示字 |
| laptop / tablet-landscape | `1024px–1279px` | 栅格槽宽收紧至 `16px–20px`，4 列媒体网格收至 3 列，展示字号小幅下调 |
| tablet-portrait | `768px–1023px` | 顶部导航切换为汉堡抽屉，多栏不对称布局转为上下或 2 列堆叠，隐藏大面积背景水印 |
| mobile | `<= 767px`（含 `@media(orientation:portrait)`） | 单列流式排布，边缘索引轨收窄或转为竖排 `writing-mode: vertical-rl`，`{typography.display-hero}` 缩至 `36px–48px`，区块间距从 `{spacing.section}`（96px）收紧至 `48px` |

### Touch Targets
- 所有主/次按钮高度维持 `44px–48px`（`{component.button-primary}`、`{component.button-secondary}`、`{component.button-compact}`），输入框高度 `44px`，移动端抽屉导航行高 `>= 56px`，满足 WCAG 移动端触控标准。
- 精细悬停效果（如 `{component.display-list-item}` 位移、`{component.button-outline}` 反色）须包裹在 `@media(any-hover:hover)` 内，防止触屏端产生粘滞悬停。

### Collapsing Strategy
- **顶部导航**：`768px` 以下收拢为右上角三道杠图标 + `{component.mobile-nav-drawer}` 全屏黑底抽屉。
- **不对称双栏**：桌面端的“左文字 + 右展示”或“左列表 + 右预览”在平板/移动端折叠为单列纵向堆叠，优先保证核心标题与内容首屏可见。
- **辅助结构线与装饰**：窄屏保留最外层极简细线与关键强调色条，适当弱化或隐藏巨型水印与复杂斜纹以释放屏幕空间。
- **页脚**：`720px` 以下从多栏横向排布切换为纵向居中或左对齐堆叠，隐藏同行链接间的 `1px` 竖向分隔符。

### Image & Media Behavior
- 媒体卡片与展示图保持清晰几何比例（`16:9`、`4:3` 或 `1:1`），移动端只减少列数而不强行拉伸变形。
- 图上叠字区域在移动端适当加深底部黑色渐晕，保证小屏强光环境下的阅读对比度。

## Iteration Guide

1. **先定内容与信息架构，再套用本视觉系统**：不要让视觉装饰反向绑架页面栏目；任何组件只应为真实内容服务。
2. **直接引用标准 Token**：开发与设计评审中直接使用 `{colors.primary}`、`{component.button-primary}`、`{rounded.none}`、`{typography.body-md}`，避免模糊表述。
3. **修改后运行一致性检查**：执行 `npx @google/design.md lint DESIGN-arknights.md`（或等价校验脚本），确保无 `broken-ref`、`orphaned-tokens` 与低对比度告警。
4. **状态变体显式建项**：新增组件状态（如 `-disabled`、`-active`、`-light`）时独立写入 YAML `components` 列表，避免埋在散文里。
5. **严格控制单页强调色数量**：除语义反馈色（`{colors.error}` / `{colors.warning}` / `{colors.success}`）外，同一页面默认只启用 `{colors.primary}`（或按主题切换为 `{colors.accent-crimson}` / `{colors.accent-yellow}`），保持高冷克制的整体调性。
6. **优先组合现有原语**：新增界面模块前，先尝试用“`0px` 面板 + `1px` 细线 + 左侧强调条 + 双轨字排”组合实现，尽量不随意增加新圆角、新阴影或新亮色。

## Known Gaps

- **高密度后台数据表格与复杂表单**：本规范覆盖了通用输入框、标签、列表与抽屉，但未展开多级联动表单、树形控件与密集金融/BI 数据表的细粒度样式。
- **浅色冰灰蓝主题的完整反转组件表**：文档已提供 `{colors.canvas-cool-light}`、纯白 `{colors.canvas-light}` 与 `{colors.ink}` 等浅色表面 Token，但多数组件条目默认以暗色画布编写，全面构建浅色站点时需对应反转卡片与描边极性。
- **精细动效曲线与无障碍降级规范**：文档明确了干脆利落的动效原则，但尚未为每个组件量化具体 cubic-bezier 曲线与 `prefers-reduced-motion` 静态降级细节。
- **字体文件授权边界**：`Novecento Sans Wide` 与 `Bender` 为商业授权字体，生产环境请严格使用开源替代栈（`Montserrat` / `Space Grotesk` + `Chakra Petch` + `Oswald` + `Noto Sans SC`）或购买正式商用授权。
