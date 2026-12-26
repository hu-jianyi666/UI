# ✨ 动效

动画、转场、微交互、开屏动效。共 **2** 条书签。

---

## 1. ScreenBench · App 动效（Obsidian 钛金卡 / AI Spark 开屏）

- **资源链接**：https://screenbench.dev/studio/#appmotion
- **工作台首页**：https://screenbench.dev/studio/
- **原帖**：[朝朝 @DZhao63405](https://x.com/DZhao63405/status/2136409846438408436)（2026-12-25 18:32 北京时间）
- **原文摘要**：受够了 AI 做的塑料感动效，ScreenBench 新增了一些 App 动效：
  - **Obsidian**：极简白底 + WebGL2 实时拉丝钛金卡。长按指纹沿边框熔金蓄能，360° 翻转激光刻号，Apple Card 级别的开卡仪式感。
  - **AI Spark**：深黑熔岩星穹 + 折射玻璃泡剥离 + 52 枚弹簧贴纸喷发，可直接给 AI 创作类 App 当开屏，不用自己写几百行 Shader。
  - 一键复制进 Agent 使用。
- **技术栈**：WebGL2、Shader、物理弹簧动效；ScreenBench MCP / CLI
- **说明**：ScreenBench 是在线 UI 工作台，包含多屏 UI 设计系统和 82 个 WebGL2 微动效。这条帖子介绍的是新增的 App 级动效，适合开卡、开屏等仪式感场景。
- **调用方式**：打开 https://screenbench.dev/studio/#appmotion 预览，复制对应动效给 Agent；本地运行：`npm i -g screenbench && screenbench serve --dir ./design`。
- **相关分类**：App / 设计系统、材质（钛金、玻璃、Shader）

---

## 2. 「破碎重构的心」前端开屏画面（香脆小圆）

- **资源链接**：无外部链接（帖子附 2 段视频：横屏版 + 展开纯享版）
- **原帖**：[香脆小圆 @lilin6981](https://x.com/lilin6981/status/2129554933305491867)（2026-12-06 20:33 北京时间）
- **原文摘要**：「破碎重构的心」很花哨的前端开屏画面，做了冲破束缚的意象，背景是底层提示词，宝石和内核代表情感关系，电脑尺寸也好看，附一个展开纯享版。
- **技术栈**：未注明（前端开屏动画作品）
- **说明**：紫白色调的梦幻开屏动画。低多边形碎片组成的外壳破碎飞散，露出中心的多面体宝石 / 水晶心；背景叠加星盘、几何线和类似提示词的文字标注，带光晕和星点。整体偏游戏化、仪式感强，适合作为开屏、加载页或品牌视觉的灵感。
- **调用方式**：作为视觉灵感参考；可把原帖视频或截图交给 AI，描述「紫白低多边形碎片破碎、露出水晶核心、背景星盘与文字标注」。
- **相关分类**：材质（光晕、粒子、低多边形）

---

## 相关条目（主分类在其他文件）

- **玻璃搜索框展开为点单面板**：搜索框 → 结果面板 → 订单胶囊的弹簧转场（stiffness 280 / damping 30）。见 [components.md](./components.md)
- **流体纹理充电进度条**：流体随进度填充的进度动效。见 [components.md](./components.md)
- **Liquid Glass UI**：液态融合、折射透镜、弹性回弹等组件交互。见 [components.md](./components.md)
- **Motion、Magic UI、Emil Kowalski Skills**：动效库与动效规范 Skill。见 [ai-skills.md](./ai-skills.md)
- **Scroll World**：滚动驱动的 3D 运镜网页 Skill。见 [ai-skills.md](./ai-skills.md)
