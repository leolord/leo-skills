# Frontend Focus - #727

## 日期
2026年2月4日

## 主要内容

### 不要急于转向单列布局
Ahmad 认为我们太早就转向单列布局了。利用 CSS Grid 和 Container Queries，我们可以创建更智能的断点、流畅的过渡以及中间视图，充分利用可用的空间。

- Ahmad Shadeed

---

### SurveyJS：适用于 React、Angular 和 Vue 的 JSON 驱动表单构建器
停止硬编码表单。SurveyJS 让你使用拖放式 UI，以 JSON 格式设计复杂的表单和调查问卷，连接任何后端，并完全自定义行为和 UI。可扩展，非常适合数据密集型应用。

- SurveyJS [赞助商]

---

### 解决 "Shrinkwrap"：一种新的实验技术
Roman 解决了一个 CSS 问题——这个问题曾经被认为是"不可能的"。那就是收缩包含自动换行内容的元素。他的解决方案结合了锚点定位和滚动驱动动画，并认为这可以作为一个未来的原生功能。这是一个优秀的讲解文章，包含大量交互式示例。

- Roman Komarov

---

### 轻松创建 VS Code 主题：构建扩展
多年来我们最受欢迎的前端作者之一，使用现代工具完成了创建自己的 VS Code 主题的任务，并分享了经验。他使用 Shiki 原型制作调色板，然后将主题包装在一个最小扩展中，以便在调整范围时实时预览更改。

- Zell Liew

---

### 简要

🗓️ Rachel Andrew 总结了过去一个月的 Web 平台更新，包括锚点定位和导航 API 达到基线状态。

🪐 热门内容站点框架 Astro 5.17 现已发布，引入了分区 Cookie、新的图像优化升级等功能。

📋 Let's Encrypt 现已提供短期（六天）和 IP 地址证书。

🧭 这是 Safari Technology Preview 236 的发布说明——它为 `img` 元素的 `sizes` 属性添加了数学函数支持。

✨ François Beaufort 分享了 Chrome 145 中 WebGPU 的新功能。

---

### 文章、观点和教程

#### 使用 CSS 锚点定位建立连接
一篇很好的教程，解释了锚点定位所释放的力量。Roland 指出它"感觉像布局感知的 CSS"，并且"特别适用于关系比严格位置更重要的 UI 模式"。这里有一个 CodePen 演示来展示可能性。

- Roland Franke

---

#### 使用零 JavaScript 实现性能优化的视频嵌入
"如果我告诉你，你可以仅在用户交互时延迟加载视频，不需要任何 JavaScript，即使在首屏，仅使用原生 HTML 和 CSS 呢？"

- Stefan Bauer

---

#### Clerk Skills：了解当前身份验证模式的 AI 代理
运行 `npx skills add clerk/skills` 来教授 Cursor、Copilot 或 Claude Code 当前的 Clerk 模式，包括登录流程和 B2B 身份验证。

- Clerk [赞助商]

---

#### 在 Chrome DevTools 中限制单个网络请求
这里介绍了一个新的开发者工具（在 Chrome 145+ 中），可以限制或阻止特定的网络请求。这种细粒度控制（在请求条件选项卡中找到）将有助于改进调试/测试，特别是缓慢加载的依赖项。

- Gasperowicz 和 Pfaffe (Chrome 开发者)

---

#### 新的 `<geolocation>` 元素简介
目前仅支持 Chrome，但 Manuel 带我们快速了解了这个有前景的新 HTML 元素。

- Manuel Matuzovic

---

#### Nice Select
一些有趣的实验，将可自定义的 `select` 元素推向了极致。观看附加的视频，了解可能的功能——目前的支持有限，但这确实是一个很好的思路！

- Adam Argyle

---

#### 相同内容如何总是有多个不同版本
一个有趣的可访问性观点，审视了相同内容通常可以产生的差异。这里的视觉效果确实有助于说明问题。

- Diana Khalipina

---

#### Combobox vs Multiselect vs Listbox：如何选择
查看它们有何不同，各自的作用是什么，以及如何选择合适的。

- Vitaly Friedman

---

#### 使用 GSAP、Three.js、Astro 和 Barba.js 构建滚动显示的 WebGL 画廊
这是一个引人注目的视觉图像显示效果，你可以在这里看到演示。

- Chakib Mazouni

---

#### AI 如何重新定义我们查找内容的方式
- Alex Edwards

---

#### 使用 Astro 构建简单的 RSS 聚合器
- Raymond Camden

---

#### 将 CSS 裁剪引入 React Native
- Kamil Paradowski

---

### 工具、代码和资源

#### Sweetfont：按"氛围"查找字体
一个有趣的基于浏览器的工具，可以根据各种特征（如"俏皮"、"响亮"、"华丽"、"厚重"等）在 Google Fonts（目前有超过 1900 种选择）中显示可用选项。调整你想要的。

- Peter Cooper

---

#### 无需后端复杂性的实时分析
TimescaleDB 在实时操作数据上运行分析，无需第二个数据库。无需管道，无延迟，无漂移。

- Tiger Data [赞助商]

---

#### EaseMaster：可视化并生成缓动动画代码的工具
包括三次贝塞尔曲线编辑器和弹簧物理引擎，支持导出 CSS 过渡、Tailwind、Framer Motion 和 GSAP。

- Satish Kumar

---

#### minimal-pwa：渐进式 Web 应用的最小文件和配置集
创建 PWA 的最小化起点，包含 manifest.json 和 service worker 代码，以在支持的浏览器上触发安装。

- Chris McCormick

---

#### WarGames 终端字体：由电影《战争游戏》中的文本终端显示器制成的字体
一种基于 1980 年代热门电影中终端会话的复古字体。作者在注意到电影文本终端显示器中存在"足够的信息"后创建了此字体。

- Michael Walden

---

### 最后

#### Flexboxle：每日 Flexbox 谜题
这是一个有趣的 Wordle 风格谜题，你需要输入正确的 CSS Flexbox 属性值来达到目标输出。这是练习（或教学）Flexbox 概念并更好理解其中思维模型的好方法。

- Flexboxle

---

Ipx.

## 原始链接
[在网页上阅读](https://frontendfoc.us/issues/727)
