# Game UI Design Systems (`DESIGN.md` + Interactive Showcases)

一套提炼自 8 款高辨识度游戏官方网页与界面美学的 **通用 UI 设计系统规范库（`DESIGN.md`）**，并附带 8 个零依赖、单文件可离线/在线预览的 **交互式风格示范网页**。

- **在线总览画廊（GitHub Pages）**：https://lizzv439.github.io/game-ui-design-systems/
- **仓库地址**：https://github.com/lizzv439/game-ui-design-systems

> **核心定位（内容完全解耦）**：所有 `DESIGN-*.md` 仅抽象**色彩令牌（YAML Frontmatter）、多轨排印、圆角与几何微件、景深层级、响应式断点与通用组件原语**，不绑定任何游戏题材或虚构世界观，可直接喂给 AI 编程/设计助手（Claude / Gemini / Cursor / Antigravity / Lovable / v0 等），快速为你的真实产品（官网、控制台、工具站、作品集、笔记应用等）套用统一高级的视觉风格。

---

## 主题索引一览

| 风格主题 | 视觉气质与核心色彩 | 设计规范（喂给 AI） | 在线示例预览 |
|---|---|---|---|
| **明日方舟风格主题** | 工业机能极简 · 暗色单色画布 × 信号青 `#18d1ff` / 警示黄 `#ffd200` · `0px` 锐角 | [DESIGN-arknights.md](./designs/DESIGN-arknights.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-arknights.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/arknights-style-showcase.html) |
| **蔚蓝档案风格主题** | 晴空 Flat 2.0 · 晴空白 × 秩序蔚蓝 `#128afa` × 确认黄 `#ffe800` · `-12°` 外斜内正 | [DESIGN-bluearchive.md](./designs/DESIGN-bluearchive.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-bluearchive.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/bluearchive-style-showcase.html) |
| **三角洲行动风格主题** | 夜视战术 HUD · 哑光枪灰 `#272e33` × 荧光翡翠绿 `#0ff796` × 战术橙 `#ff6c00` | [DESIGN-deltaforce.md](./designs/DESIGN-deltaforce.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-deltaforce.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/deltaforce-style-showcase.html) |
| **明日方舟：终末地风格主题** | 高明度新工业极简 · 实验室纯白 `#ffffff` × 碳黑 `#191919` × 工程黄 `#ffd800` | [DESIGN-endfield.md](./designs/DESIGN-endfield.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-endfield.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/endfield-style-showcase.html) |
| **原神风格主题** | 现代古典双极性 · 羊皮纸 `#ece5d8` × 暮光蓝灰 `#3b4354` × 香槟金 `#d3bc8e` | [DESIGN-genshin.md](./designs/DESIGN-genshin.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-genshin.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/genshin-style-showcase.html) |
| **崩坏3风格主题** | 深空科幻 HUD · 暗蓝黑 × 信号青 `#37e7ff` × 琥珀 `#ffa827` × 亮灰平扫反转 | [DESIGN-honkai3rd.md](./designs/DESIGN-honkai3rd.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-honkai3rd.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/honkai3rd-style-showcase.html) |
| **崩坏：星穹铁道风格主题** | 装饰艺术太空歌剧 · 黑曜墨蓝 × 香槟黄铜金 × 象牙白 · `0 / 15px` 对角圆角 | [DESIGN-starrail.md](./designs/DESIGN-starrail.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-starrail.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/starrail-style-showcase.html) |
| **星塔旅人风格主题** | 清新赛璐璐 × 手账波普 · 冰白蓝图 × 深靛青 `#2e3a63` × 松石青 `#1bc7c9` | [DESIGN-stellasora.md](./designs/DESIGN-stellasora.md) ([Raw](https://raw.githubusercontent.com/lizzv439/game-ui-design-systems/main/designs/DESIGN-stellasora.md)) | [在线预览](https://lizzv439.github.io/game-ui-design-systems/showcases/stellasora-style-showcase.html) |

---

## 如何配合 AI 进行创作

1. **直接引用对应规范文件**：将 `designs/DESIGN-xxx.md` 拖入对话上下文，或在提示词中引用其 GitHub Raw 链接：
   ```text
   请严格遵循 DESIGN-endfield.md 中的色彩令牌、字体排印、圆角纪律与组件样式，
   为我的【个人技术博客 / AI 工具控制台 / SaaS 落地页】编写前端页面。
   仅复用其中的视觉与交互风格，内容结构完全服务于我的产品本身。
   ```
2. **先看示例页选定风格**：打开根目录的 `index.html`（或开启 GitHub Pages 后直接访问在线预览页），逐个体验 8 套主题的真实色彩对比度、微几何动效与 `:root` CSS Token，再挑选最契合你产品调性的一套交给 AI。
3. **一键复制 CSS / JSON Tokens**：每个示范网页右上角均内置 **导出 Token** 弹窗，可直接一键复制完整 `:root` CSS Custom Properties 到现有项目中。

---

## 目录结构

```text
.
├── README.md                              # 仓库说明与 AI 使用指南
├── index.html                             # 8 套主题可视化总览入口页（适配 GitHub Pages）
├── designs/                               # 8 份结构化 DESIGN.md 视觉设计规范（含 YAML Frontmatter）
│   ├── DESIGN-arknights.md
│   ├── DESIGN-bluearchive.md
│   ├── DESIGN-deltaforce.md
│   ├── DESIGN-endfield.md
│   ├── DESIGN-genshin.md
│   ├── DESIGN-honkai3rd.md
│   ├── DESIGN-starrail.md
│   └── DESIGN-stellasora.md
└── showcases/                             # 8 个单文件、零依赖交互式风格示范网页
    ├── arknights-style-showcase.html
    ├── bluearchive-style-showcase.html
    ├── deltaforce-style-showcase.html
    ├── endfield-style-showcase.html
    ├── genshin-style-showcase.html
    ├── honkai3rd-style-showcase.html
    ├── starrail-style-showcase.html
    └── stellasora-style-showcase.html
```

---

## 免责声明与致谢

- 本仓库的 8 套交互式风格示范网页、导航总览页与仓库整理发布均由 **Antigravity** 协助完成。
- 本仓库所有 `DESIGN-*.md` 与示例网页仅用于 UI/UX 设计风格研究、通用前端组件教学与 AI 辅助界面设计参考，不包含任何游戏的原始美术图片、图标、商业字体文件或剧情资产。
