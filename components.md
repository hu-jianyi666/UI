# 🧩 组件

UI 组件库与交互控件。共 **4** 条书签，另有 1 个来自引用帖的附加资源。

---

## 1. 暗色项目面板小组件细节（Michael Nowak）

- **资源链接**：无外部链接（帖子附 3 张设计图）
- **原帖**：[Michael Nowak @mnowakdesign](https://x.com/mnowakdesign/status/2136491673966514580)（2026-12-25 23:58 北京时间）
- **原文**：「A few small parts 🤌🏻」
- **技术栈**：视觉设计稿（未注明实现技术），适合用 CSS / Tailwind / SwiftUI 复刻
- **说明**：一组暗色项目管理面板的小组件细节，可作为组件样式参考：
  - 彩色描边的状态胶囊标签（Design 蓝、Delivery 绿、Ongoing 青），带轻微内发光；
  - 叠放的圆形头像组（Crew 成员），每个头像有不同的马卡龙底色；
  - 「Hours logged vs. budget」工时预算卡片：大号数字 + 细蓝色进度条 + 百分比说明；
  - 分段筛选器（All 10 / Fixed fee 8 / Retainer），选中项为深色胶囊；
  - 项目列表行：彩色字母图标 + 项目名 + 客户名；
  - 里程碑 / 日期筛选按钮（虚线描边的 Phase、Next milestone、日期），以及分段健康度进度条（绿 / 红 / 灰）。
- **调用方式**：把原帖图片交给 AI，说明「参考这张暗色面板的标签、头像组、进度卡片和筛选器样式」，即可复刻这些小组件。

---

## 2. 流体纹理充电进度条（Sean Galt）

- **资源链接**：无外部链接（帖子附视频）
- **原帖**：[Sean Galt @seanaiux](https://x.com/seanaiux/status/2136464744576163881)（2026-12-25 22:11 北京时间）
- **原文**：「You have never seen such a beautiful progress bar」
- **技术栈**：未注明（动效演示视频）
- **说明**：手机充电小组件样式的进度展示。黑色圆角卡片上显示电量百分比和剩余时间，底部是一条进度槽，里面填充流动的紫蓝色流体 / 烟雾纹理；随着电量从 8% → 45% → 100%，流体逐渐填满，充满后显示「Charged」。属于「进度条 + 流体材质」的组合。
- **调用方式**：可作为充电、下载、任务进度等场景的视觉参考；把原帖视频或截图交给 AI，描述「黑色卡片、底部流体纹理随进度填充」。

---

## 3. 玻璃搜索框展开为点单面板（Kites Motion / Sean Galt）

- **资源链接**：https://kitesmotion.com/a/glass-search-bar-that-opens-into-an-order-340662
- **原帖**：[Kites Motion @kitesmotion](https://x.com/kitesmotion/status/2136456446258852234)（2026-12-25 21:38 北京时间）
- **原文**：「Glass search bar that opens into an order by @seanaiux — Copy the prompt and build it with your AI agent」
- **技术栈**：React + Motion（原作）；提示词可改写为 SwiftUI、React Native 或 HTML/CSS
- **说明**：菜单搜索框展开成磨砂玻璃结果面板，边输入边过滤，选中菜品后出现数量步进器，最后收拢成一个小的订单胶囊。动效参数：弹簧 stiffness 280、damping 30，带模糊（Blur）。
- **调用方式**：在 Kites Motion 页面复制该动效的提示词（需免费注册账号），粘贴到 Claude Code、Cursor 或 Codex；提示词会附关键帧图，方便 Agent 对齐动效。
- **相关分类**：动效、材质（玻璃拟态）

---

## 4. Liquid Glass UI · 液态玻璃 React 组件库

- **资源链接**：https://liquidglass.onemorethink.dev/docs
- **原帖**：[贝吉塔Again™ @0xjackkk](https://x.com/0xjackkk/status/2129795644646928385)（2026-12-07 12:30 北京时间）
- **原文摘要**：Liquid Glass UI（帖中称最新 v3.1，MIT 开源），纯 WebGL2 渲染、不依赖 Three.js，提供约 20 个 React 组件：按钮靠近时液态磁吸融合、Tabs 切换带放大折射透镜、滑块和开关拖动时展开透明玻璃并弹性回弹；静止时不耗性能，支持 shadcn CLI 安装，也可单文件复制源码。
- **技术栈**：React、WebGL2（原生 TypeScript，无图形库）、shadcn CLI
- **说明**：Apple 风格液态玻璃组件库。文档列出的组件包括 Button、Action Button、Tabs、Tab Bar、Badge、Slide to Confirm、Card、Slider、Switch、Checkbox、Select、Button Group、Dropdown Menu、Popover、Menu、Search、Input、Dialog、Accordion、Toast、Date Reel、Sweep 等。所有玻璃表面共用一个 WebGL2 上下文，画布位于 DOM 后面；渲染循环只在弹簧运动时运行。不支持 WebGL2 时回退为普通 CSS 外观。官方要求原样复制文件，只通过 props 和 class 定制。
- **调用方式**：从文档复制组件文件到项目；或把文档链接和下面这段提示词一起交给 AI：
  > 「参考这套 Liquid Glass 设计系统，使用真实的玻璃折射、背景模糊、动态高光与细腻的交互动效，打造具有 Apple 原生美学、空间层次感和高级质感的现代 UI。」
- **相关分类**：材质（液态玻璃 / WebGL）

---

## 附加资源：Mose · 交互组件库（96 个组件）

- **资源链接**：https://mose.lol/
- **来源帖**：[Levi 卧云 @Leviwoyun](https://x.com/Leviwoyun/status/2136088233465561484)（被书签 5 引用，本身不是文件夹里的书签）
- **原文**：「挖到一个免费组件库……96 个组件，看中哪个直接点【复制 AI 提示词】就能带走」
- **说明**：可直接体验的交互组件库，覆盖从按钮反馈到整屏动效。可通过 MCP 接入项目（在 AI 工具的 MCP 设置中添加远程服务器，Streamable HTTP），或复制 AI 提示词使用。
