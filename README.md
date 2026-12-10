解压实验室 | 手势互动 MVP (Relax Lab MVP)

纯前端 AI 摄像头手势识别解压小游戏

这是一个基于浏览器摄像头的体感互动项目。玩家无需任何外设，只需对着屏幕挥手和捏合，即可实现“隔空切水果”与“捏合戳泡泡”。项目不仅实现了 60 秒倒计时、连击计分等基础玩法，还在底层深度优化了手势识别的稳定性（防误触与平滑追踪），并结合现代网页视觉，提供了柔和的粒子特效与解压音效，实现 PC 端的沉浸式互动体验。

🔗 在线预览 (Live Demo)

点击这里访问线上网页：[https://bc43121c.relax-lab-mvp.pages.dev]

📸 网页预览 (Screenshots)

（提示：这里放的图片链接，可以直接在 GitHub 的 Issue 里拖拽截图生成，或者用图床链接）

游戏主界面
[https://res.cloudinary.com/rpmeqfbg/image/upload/v1796882416/shouye.png]

手势交互实时识别
[https://res.cloudinary.com/rpmeqfbg/image/upload/v1796882543/relax-lab-calibration-editable_1.png]

🛠️ 技术栈 (Tech Stack)

本项目采用纯原生前端技术开发，未依赖任何第三方游戏引擎。

HTML5 / CSS3：构建游戏界面与校准页布局；使用柔和渐变与毛玻璃效果打造治愈系解压视觉。
原生 JavaScript：实现 60 秒倒计时、实时计分、连击判定以及核心游戏循环。
MediaPipe Hands：调用浏览器摄像头，实现手部 21 个关键点的实时追踪与动作识别。
Canvas 2D：绘制水果、泡泡及切割轨迹，并实现切中/戳破时的粒子爆裂与补间动画。
Cloudflare Pages：实现项目的自动化构建与全球 CDN 部署。

✨ 核心亮点 (Features)

1. 手势防误触调优：针对“捏合戳泡泡”，引入迟滞算法 (Hysteresis) 和 200ms 冷却时间，彻底解决手指在临界点抖动导致的“连点”Bug。
2. One Euro Filter 平滑追踪：所有手部关键点接入平滑算法，大幅减少摄像头识别带来的边缘抖动与光标漂移。
3. 解压感视听反馈：切中与戳破伴随清脆短音效、粒子飞散以及轻微屏幕缩放，强化即时正反馈。
4. 双输入调试模式：内置“鼠标测试模式”，无摄像头情况下依然可以通过鼠标模拟切/戳，方便开发者快速验证游戏逻辑。

📁 目录结构 (Project Structure)

├── index.html          主页面 HTML 结构与校准页面
├── src/
│   ├── app.js          游戏主循环、计分与状态管理
│   ├── camera.js       摄像头获取与 MediaPipe 手势识别逻辑
│   └── art.js          Canvas 绘制与粒子特效
├── design-assets/      游戏视觉与音频素材
│   ├── svg/            水果、泡泡等 SVG 矢量图形
│   └── wav/            切割与戳破的清脆音效
├── vendor/             第三方依赖库 (如 MediaPipe 模型文件)
└── README.md           项目说明文档
