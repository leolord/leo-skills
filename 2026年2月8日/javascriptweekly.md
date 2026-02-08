# JavaScript Weekly - #771

## 日期
2026年2月3日

## 主要内容

### 四大重量级更新发布
本周 JavaScript 生态系统的四大支柱都发布了重要更新，你很可能至少在使用其中一个：

- **Gatsby v5.16** 证明了 Gatsby（曾经在 React 世界与 Next.js 并驾齐驱）并"没有消亡"。主要功能是支持 React 19。

- **Babel 7 刚刚发布了最终版本**。"经过多年的开发，Babel 8 终于准备好了"，至少是以候选发布版本的形式。

- **Rspress 2.0** 是由 Rust 驱动但面向 JavaScript 的高性能静态站点生成器的主要版本。

- **Lodash 4.17.23** 听起来很小，但这是一个"安全重置"，针对仍然广泛使用的实用工具库，旨在为更长的未来奠定基础。

---

### Only Fools Write Tests
现代工程团队如 Notion、Dropbox、Wiz 和 LaunchDarkly 使用 Meticulous 来维护涵盖 Web 应用所有边缘情况的 E2E UI 测试。

- Meticulous [赞助商]

---

### OpenClaw：失控的 AI 助手
一个新的开源 TypeScript 项目度过了疯狂的一周：在 GitHub 上获得 15 万星，人们成群结队地购买 Mac Mini 来运行它，两次更名（最初叫 Clawdbot），以及代理自主使用的项目生态系统（例如整个社交网络）。这是 TypeScript 处于 AI 繁荣中心的又一个例子。

- Peter Steinberger

---

### 简要

- 流行的 JSBin 协作 JavaScript 粘贴板几天内下线，Remy Sharp 分享了发生的事情。

- 🔒 OpenJS Foundation 分享了年度报告，涵盖了其在保护 JS 生态系统方面的努力。

- Angular 正在更改组件的默认变更检测策略。

- Astro 和 Svelte 都分享了月度更新，介绍新功能。

---

### 发布

- **Node.js v25.6.0 (Current)** – `async_hooks` 现在可以跳过 `Promise` hooks 以减少开销。此外，URL 解析现在支持 Unicode 17。

- **jQuery UI 1.14.2** – 这个传统的 UI 库在一多年后首次更新，现在与 jQuery 4.0 兼容。

- **Bun v1.3.8** – 介绍原生 Markdown 解析。

- **Astro 5.17**、**ESLint 10.0.0-rc2**、**tRPC v11.9.0**、**Lexical 0.40.0**、**Reka UI 2.8**（前身为 Radix Vue）

---

### 文章和视频

#### 不要在 JavaScript 中解析数字
为什么要使用适当的区域感知 API 来解析数字，而可以手动创建一个由字符串分割、分隔符交换和隐式类型转换组成的迷宫，这些转换在边缘情况下会静默失败？

- Remy Porter (The Daily WTF)

---

#### Node.js 16 到 25 逐版本基准测试
各个领域的性能提升令人印象深刻（尤其是 Node 25），而其他领域的提升则较为温和。

- RepoFlow

---

#### B2B 企业准备度实用清单
衡量在吸引企业客户方面的身份验证、管理员 UX、安全性、监控和架构方面的差距。

- Descope [赞助商]

---

#### JavaScript 中的显式资源管理
你可以使用 `using` 进行确定性清理，在范围退出时调用 `Symbol.dispose`/`asyncDispose`，而无需 `try`/`finally`。这是流、观察者、锁和类似 API 中泄漏和遗忘拆卸的小修复。

- Matt Smith

---

#### C# 和 TypeScript 的历史，与 Anders Hejlsberg 一起
GitHub 采访了 C# 和 TypeScript 的创造者，谈论他的职业生涯、最初创建 TypeScript 的原因、一些微软内部政治，以及 TypeScript 编译器正在进行的 Go 移植。有完整采访的视频，以及书面形式的七个学习要点。

- GitHub

---

### 代码和工具

#### Heat.js 5.0：灵活的热图渲染解决方案
生成自定义交互式热图（想想 GitHub 贡献图），或将热图渲染为线条和柱状图。该网站充满了可以欣赏的演示。

- William Troup

---

#### 构建 MCP 服务器？不要自己构建身份验证
WorkOS AuthKit 处理 OAuth 2.1 流程，因此你的 MCP 服务器只需验证令牌。控制 AI 代理访问哪些工具。

- WorkOS [赞助商]

---

#### Croner 10.0：Cron 风格的触发器和评估
使用 cron 语法在任何 cron 计划上触发函数。它还可以评估 cron 表达式，为你提供即将到来的时间列表。v10.0 带来了完整的 OCPS（开放 Cron 模式规范）1.4 合规性以及更多调度选项。

- Hexagon

---

#### DayFlow：React 的完整日历组件
一个仅 React 的功能丰富的日历组件，具有拖放、多个视图以及所有常用的 GCal 风格丰富功能。其无限滚动功能很巧妙。

- DayFlow Contributors

---

#### Tsonic：TypeScript 到 C# 的转译器
这个想法是创建在 .NET 上运行的本机可执行文件。我没有测试过，因为我不在该生态系统中，但这确实是一个有趣的想法。

- Jeswin

---

### 其他版本

- **EmbedPDF 2.4** – 框架无关的 JavaScript PDF 查看器。[演示]
- **JavaScriptKit v0.40** – 通过 WASM 与 JS 交互的 Swift 框架。
- **StackBlur.js 3.0** – 长期的高斯模糊库；现在使用 ESM。
- **Knip 5.83** – 查找并修复未使用的文件、依赖项和导出。
- **jsPDF 4.1** – 直接在 JavaScript 中生成 PDF。[演示]
- **qrcode.vue 3.8** – 生成二维码的 Vue.js 组件。
- **focus-trap 8.0** – 将焦点限制在 DOM 节点内。[演示]

---

### 生态系统的其他地方

一些其他有趣的消息：

- GitHub 正在探索解决低质量贡献问题的方案，这可能包括完全禁用 PR 或至少将其限制为协作者的选项。有意见？加入讨论。

- 如何在 Chrome 中限制单个网络请求，而不是全局限制。非常适合测试依赖项加载非常慢时会发生什么。

- 🤖 OpenAI 发布了其代理编码 Codex 应用的桌面版本。目前仅限 macOS，尽管有人使用 Codex 将其移植到 Linux.. 😂

- ⚠️ 如果你使用流行的 Notepad++ 编辑器的 Windows 用户，你可能需要仔细检查你的安装，因为该项目在 2025 年遭受了疑似国家支持的劫持。

- svelteesp32 是一个将 Svelte、React、Angular 或 Vue 前端嵌入 ESP32 微控制器应用中的有趣项目。

## 原始链接
[在网页上阅读](https://javascriptweekly.com/issues/771)
