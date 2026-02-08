# React Status - #461

## 日期
2026年2月6日

## 主要内容

### 使用 AI 调试 React：它能替代资深开发者吗？
一个巧妙处理的话题，Nadia 以她的精彩文章而闻名。她构建了一个充满微妙错误的应用程序，让 Claude 来处理，然后……看着它失败："AI 能替代经验丰富的开发者进行调试吗？当然不能。"目前还不能。

- Nadia Makarevich

---

### Inngest 从 Next.js 迁移到 TanStack Start 的原因
详细介绍了从 Next.js 迁移到 TanStack Start 的过程，包括动机原因、迁移技术和经验教训。

- Jacob Heric

---

### 无需重建 OAuth 即可添加 GitHub、Slack 和 Google 集成
WorkOS Pipes 处理跨多个提供商的 OAuth 流程、令牌刷新和凭证存储。用户通过小组件连接，你的应用程序进行一次 API 调用以获取有效令牌。这是更快的方式来交付第三方集成。

- WorkOS [赞助商]

---

### Gatsby 获得支持 React 19 的新版本
尽管多年来一直有关于 Gatsby 是否"消亡"的讨论，但目前它非常活跃，既有新版本，估计有超过一百万个网站在使用。现在正式支持 React 19。

- Gatsby

---

### 简要

📊 State of JS 2025 调查结果已出炉。React 是领先的前端框架，但 SolidJS 在满意度方面排名第一。

💰 Vercel 推出了针对其项目（包括 Next.js 和 SWR）的漏洞赏金计划。

🎥 如果你对使用代理和 Remotion 构建视频的炒作感到不知所措，Remotion 现在有一个 5 分钟教程，将其简化为基础知识。

🤖 Remix 项目发布了用于 React Router 的代理技能。

---

### 文章

#### 破碎的心（或在一行代码中获得 100 倍加速）
一个 emoji 将仪表板拖入困境，将加载时间拖到十秒。查找它涉及穿越 React 红鲱鱼、性能时间线和二分查找。我们任何人都可能遇到的这类愚蠢错误。React 完全无辜。

- Allen Pike

---

#### React 的 `<ViewTransition>` 元素回顾
一个有用的对比，包含演示，将 React 的新 `<ViewTransition>` 组件（目前在 Canary 中）与"经典风格"的 `startViewTransition()` 进行比较。结论出人意料地模棱两可。

- Chris Coyier

---

### 为什么类对象可能对 React 编译器的记忆化不利
React 编译器自动进行大量记忆化，但在某些情况下类实例仍可能破坏自动优化。作者的经验法则："在 React 渲染路径中，优先使用数据优先模型而不是行为丰富的类实例。"

- ilDon

---

### 无需第二个数据库的实时仪表板
TimescaleDB 在实时 Postgres 数据上保持分析。无需管道，无同步延迟。扩展 Postgres。

- Tiger Data [赞助商]

---

### 使用 AI 代理制作更好的幻灯片（快速）
一个工作流程，使用代理、React 和 reveal.js 将演示幻灯片构建为网页。

- Sherveen Mashayekhi

---

### AI 在编写 React 方面表现如何（真的）？
- Addy Osmani

---

### 代码、工具和库

#### Logo Soup 问题：以及如何解决它
许多网站将公司标志作为社会证明的形式，但响应式地布置许多标志的大小和布局可能相当棘手。幸运的是，你现在可以使用 React Logo Soup 代替——这里有一个实时演示。

- Rostislav Melkumyan

---

#### DayFlow：React 的完整日历组件
一个功能丰富的日历，具有拖放、多个视图、无缝无限滚动和 Google 日历风格功能。

- DayFlow Contributors

---

#### Buttony：动画按钮库
这个专注于 React 的集合中有不少独特的动画，包括悬停、点击甚至不交互按钮时的效果（例如"旋转边框"和"闪光"）。

- Jhojan García

---

### 其他版本

- **React Grab 1.0** – 一种在浏览器中从组件选择上下文的工具，供代理编辑。
- **react-resizable-panels 4.6** – 可调整大小的面板组/布局的组件。[演示]
- **next-intl 4.8** – 现在具有提前编译功能，可实现更小的包和更多性能。
- **SWR 2.4** – 具有内置缓存、重新验证和请求去重的数据获取 Hook。
- **React Image Gallery 2.0** – 响应式、轮播式图像库组件。
- **react-native-nitro-sqlite 9.3** – React Native 的快速 SQLite 库。
- **react-fontawesome 3.2** – Font Awesome 的官方组件。
- **Babel 7.29.0** – Babel 7 系列的最终版本。
- **ESLint React 2.9**
- **React Aria 1.15**
- **Astro 5.17**

---

### 分类广告

🎆 通过 Amazon 开发者的工具，触达 2.5 亿+ Fire TV 用户。将 React Native 移动和 Web 应用移植到 Fire TV 从未如此简单。

🚀 Next.js 动手实践研讨会：学习调试水合错误、RSC、ISR 并监控 AI 代理和应用程序的性能。

---

### 生态系统的其他地方

⚔️ `shadcn/ui` 不够有趣？`warcraftcn/ui` 提供了基于 2002 年视频游戏魔兽争霸 III 的类似复制粘贴体验！看着它充实起来会很有趣，因为到目前为止只有三个组件。

Deno 团队已使 Deno Deploy 和 Deno Sandbox 全面可用。

Terence Eden 有一种使用 GitHub `gh` 工具获取对你的 GitHub 内容的所有反应的巧妙方法。

对一些最近的 Node 和 React 安全漏洞如何通过 AI 协助被发现进行了探索。

svelteesp32 是一个将 React、Svelte、Angular 或 Vue 前端转换为用于 ESP32 微控制器应用的 C++ 头文件的项目。

## 原始链接
[在网页上阅读](https://react.statuscode.com/issues/461)
