# 📱 App / 设计风格库

完整应用界面、页面模板、设计系统、风格灵感库。共 **2** 条主分类书签（另附 1 条跨分类相关条目）。

---

## 1. Stringers · 452 套 App UI 设计风格库

- **资源链接**：https://stringers.io/styles/
- **GitHub**：https://github.com/komako-workshop/stringers
- **原帖**：[Levi 卧云 @Leviwoyun](https://x.com/Leviwoyun/status/2136301718984143132)（2026-12-25 11:23 北京时间）
- **原文摘要**：挖到一个免费开源的中文 UI 风格库，里面有 452 套 App 界面设计，复古拟物、暗黑仪表、插画风都有，看中哪个直接点【复制给 AI】。
- **技术栈**：设计规范文件 DESIGN.md；适用于 SwiftUI / React Native / Flutter；配合 Claude Code、Cursor、Codex 使用
- **说明**：中文 App UI 风格库。每套风格附一份 DESIGN.md（配色 Token、字体排版、圆角间距、组件写法）和 4 张参考界面，按「极简现代」「杂志排版」「暗黑仪表」等分组，分浅色 / 深色。
- **调用方式**：
  1. 打开 https://stringers.io/styles/ 浏览，选中风格后点【复制给 AI】，把内容发给编码 Agent；
  2. 或安装 Skill：`npx skills add komako-workshop/stringers`，然后对 Agent 说「用 stringers 给这个界面换一套不像 AI 生成的风格」。
- **备注**：帖子正文没有直接附链接，只引用了另一条帖子；资源地址是按「452 套 App 界面设计」检索确认的。引用帖讲的是 Mose 组件库，见 [components.md](./components.md)。

---

## 2. Stringers · 301 套 iOS App 界面风格 Skill

- **资源链接**：https://github.com/komako-workshop/stringers
- **风格库网页**：https://stringers.io/styles/
- **原帖**：[Komako @komako2026](https://x.com/komako2026/status/2128795192967020787)（2026-12-04 18:14 北京时间）
- **原文摘要**：整理了 301 套高颜值 iOS App 界面风格，做成免费开源 Skill。告诉 AI 你在做什么 App，它会挑出 10 套最搭的方案（浅色、深色都有）给你一个可视化页面挑选，选中后照着换掉整个界面，原有功能不动。免费、免登录，SwiftUI / Expo / React Native 都能用。
- **技术栈**：Agent Skill（Claude Code / Cursor）；SwiftUI / Expo / React Native
- **说明**：和第 1 条是同一个 Stringers 项目。发帖时是 301 套，现在风格库页面显示 452 套。仓库现在的定位是「面向 AI 编码 Agent 的独立移动 App 开源工具栈」，除 UI 风格外还有 60fps 动效、付费墙、ASO、宣传视频、上架预检等。MIT 协议。
- **调用方式**：
  - 安装：`npx skills add komako-workshop/stringers`（Claude Code 插件：`/plugin marketplace add komako-workshop/stringers` → `/plugin install stringer@stringers`）
  - 提示词示例：「Redesign this SwiftUI screen with stringers so it doesn't look AI-generated.」
  - 不装 Skill 也可以直接逛网页，点「复制给 AI」。
- **备注**：GitHub 链接在作者的首条回复里：https://x.com/komako2026/status/2134235216172785853

---

## 3.（相关）ScreenBench Studio · UI 设计系统

- **资源链接**：https://screenbench.dev/studio/ （动效区：https://screenbench.dev/studio/#appmotion）
- **原帖**：[朝朝 @DZhao63405](https://x.com/DZhao63405/status/2136409846438408436)
- **说明**：在线 UI 工作台，提供多屏 UI 设计系统（官网称 99 套，含移动端、网站、游戏 UI、手表、SaaS、数据大屏等）和 82 个 WebGL2 微动效，支持 MCP 与 AI 提示词，可一键复制给 Agent。本地运行：`npm i -g screenbench && screenbench serve --dir ./design`。
- **主分类**：动效，详见 [motion.md](./motion.md)。
