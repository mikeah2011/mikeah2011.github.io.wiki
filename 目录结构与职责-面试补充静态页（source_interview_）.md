# 面试补充静态页（source/interview/）

**本文引用的文件**

- [product-engineer.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html)
- [product-engineer-deck.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer-deck.html)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)

## Table of Contents
1. [简介](#简介)
2. [在项目中的位置与构建链路](#在项目中的位置与构建链路)
3. [两个页面的分工](#两个页面的分工)
4. [主题持久化与配色变量体系](#主题持久化与配色变量体系)
5. [阅读页详解：图形容器与打印导出](#阅读页详解图形容器与打印导出)
6. [简报页详解：翻页控制器](#简报页详解翻页控制器)
7. [内容口径：Maestro 材料与开源仓库的一致性](#内容口径maestro-材料与开源仓库的一致性)
8. [维护指南与常见陷阱](#维护指南与常见陷阱)
9. [结论](#结论)

## 简介

`source/interview/` 是本 Hexo 博客仓库中一组**独立于博客渲染管线**的静态子站点，用于存放求职面试的补充材料。目录下只有两个 HTML 文件：

| 文件 | 形态 | 用途 |
| --- | --- | --- |
| `product-engineer.html` | 单页可滚动长文 | 「Product Engineer 職缺補充說明」阅读文档，内嵌多张 SVG 架构/流程配图 |
| `product-engineer-deck.html` | 翻页式简报 | 同一主题的演示 deck，共 7 张 `.slide`，支持键盘/滚轮/触摸翻页 |

两页共享同一个主题偏好键，内容都围绕 **Maestro 多机器人程式碼審查收斂工具**这一开源项目展开，并直接链接到 `github.com/mikeah2011/maestro` 与其 Wiki。由于本目录此前完全未被 Wiki 覆盖，本页补齐其职责、结构、样式契约与内容口径约束。

需要特别强调的一点是：这两个页面**不是博客文章**。它们不经过 Hexo 的模板、分类、标签与搜索索引处理，因此其内部结构（CSS 自定义属性、SVG figure、PresentationController 等）完全自包含，修改时不受主题 `aurora` 影响，也不会被主题升级波及。

## 在项目中的位置与构建链路

### skip_render 的原样输出机制

[_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml) 的 `skip_render` 列表显式包含 `"interview/**"`，与 `"assets/**"`、`"cv/**"`、`"english/**"` 同属「原样发布、不经 Hexo 渲染」的一类资源。其配置注释即为设计意图说明：面试补充页原样输出，不经 Hexo 渲染。

```mermaid
flowchart TD
    Src["source/interview/*.html"] --> Skip{"命中 skip_render<br/>interview/** ?"}
    Skip -->|"是"| Copy["原样复制到 public/interview/"]
    Skip -->|"否"| Render["Hexo 渲染管线<br/>模板 + 分类 + 标签 + 搜索索引"]
    Copy --> Out["URL: /interview/product-engineer.html<br/>/interview/product-engineer-deck.html"]
    Render --> Sitemap["进入 sitemap.xml"]
    Copy -.->|"不在补录范围"| NoSitemap["默认不出现在 sitemap"]
```

**Diagram sources**
- [_config.yml:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L38-L45)

由此产生三条必须记住的行为事实：

1. **输出路径固定为 `/interview/`**。文件名即 URL 片段，两个 HTML 直接落到站点根下的 `interview/` 目录，不会被 `permalink: /post/:name/` 之类的规则改写。
2. **不进任何索引面**。没有 front-matter，就没有 title/date/tags/categories；Hexo 的分类页、标签页、归档页、站内搜索都不会出现这两页。页面标题只来自 HTML 内的 `<title>` 与 `<meta name="description">`。
3. **默认不进 sitemap**。仓库的补录脚本 [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js) 只针对 `cv/index.html`、`cv/resume.html`、`cv/deck.html` 三个 CV 静态页做补录，`interview/` 不在其处理清单内。因此除非另行扩展该脚本，面试页不会出现在 `sitemap.xml` / `baidusitemap.xml` 中——这是**有意为之**：面试材料属于点对点分享的链接，不需要搜索引擎收录。

**Section sources**
- [_config.yml:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L38-L45)
- [_config.yml:160-176](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L176)

## 两个页面的分工

两页主题相同但受众与使用场景不同，切勿混用或让内容漂移出同步范围。

| 维度 | `product-engineer.html`（阅读页） | `product-engineer-deck.html`（简报页） |
| --- | --- | --- |
| 布局模型 | 单列可滚动长文，`body` 最大宽度约 920px | 分页式 slide，`scroll-snap` 逐屏对齐 |
| 主要读者 | HR / 面试官自行阅读、打印带走 | 现场口头讲解、屏幕投影 |
| 图形 | 内嵌 SVG `figure`（圖 1 分層架構、圖 2 一輪的完整生命週期、圖 3 三層去重管道、圖 4 判斷規則、圖 5 停止判定鏈等） | 以 slide 为单位承载要点，图形按屏切分 |
| 交互 | `details` 折叠图形、右下角资源坞（浮动按钮组）、回到顶部、阅读进度环 | 键盘方向键 / 滚轮 / 触摸滑动翻页、顶部进度条 |
| 打印 | 有专门的 `@media print` 规则与 `.print-figures` 附录分页导出 | 面向屏幕演示，不承担打印交付 |
| 内容更新标记 | 头部 `meta` 行带「更新至 2026-11-15」时间戳 | 同主题对应版本 |

阅读页的开头三段以 `section-kicker` 标注为 `01 / Q2 / Q3`，对应 HR 提出的三题补充；每个 `section` 之间用 `border-top` 分隔，形成渐进式的三层论述：先讲 Maestro 做什么（合併重複、判斷該不該改、決定何時停），再讲一个真实定位到的缺陷，最后讲 AI 开发实务靠什么沉淀（仓库内规则档 + 小范围任务）。

**Section sources**
- [product-engineer.html:593-602](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L593-L602)
- [product-engineer.html:600-663](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L600-L663)

## 主题持久化与配色变量体系

### 共享的主题键

两页通过**同一个 localStorage 键** `product-engineer-theme` 实现跨页面、跨标签的一致观感。取值域为三种：

| 取值 | 语义 | 阅读页落地方式 |
| --- | --- | --- |
| `"system"` | 跟随操作系统 | 设置 `document.documentElement.dataset.themeMode = "system"`，由 CSS 媒体查询接管 |
| `"light"` | 强制浅色 | 设置 `data-theme="light"` |
| `"dark"` | 强制深色 | 设置 `data-theme="dark"` |

读取动作放在 `<head>` 内联脚本里、在样式表之前执行，目的是避免首屏闪白（FOUC）；整段包在 `try/catch` 中，当浏览器禁用存储时只在控制台告警而不中断渲染。

```mermaid
sequenceDiagram
    participant Browser as "浏览器"
    participant Head as "head 内联脚本"
    participant LS as "localStorage(product-engineer-theme)"
    participant Root as "documentElement"
    participant CSS as "CSS 变量层"

    Browser->>Head: 解析 head（早于首帧绘制）
    Head->>LS: getItem("product-engineer-theme")
    LS-->>Head: "light" / "dark" / "system" / null
    alt 值为 light 或 dark
        Head->>Root: dataset.theme = 值
    else 值为 system
        Head->>Root: dataset.themeMode = "system"
    end
    Root->>CSS: :root[data-theme="dark"] 生效
    CSS-->>Browser: 以正确配色绘制首帧
    Note over Head,LS: 读取异常时 console.warn 后继续，不阻断页面
```

**Diagram sources**
- [product-engineer.html:596-606](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L596-L606)

deck 页额外做了两件事来保证暗色可靠落地：一是 `:root[data-theme="dark"]` 显式覆盖变量，二是当用户未显式选择时用 `@media (prefers-color-scheme: dark)` 回退；同时监听 `storage` 事件，使另一个标签页里切换主题能即时同步过来（`storage` 事件天然只在同源的其他标签触发，因此不会出现自循环）。

### 内容变量集中在 CSS 自定义属性

两页都把视觉决策收敛到 CSS 变量，HTML 结构与 JS 逻辑不出现硬编码颜色。

阅读页的变量族：

| 变量组 | 代表项 | 作用 |
| --- | --- | --- |
| 文本与线条 | `--ink`、`--muted`、`--line` | 正文色、辅助色、分隔线 |
| 品牌色 | `--accent`、`--accent-dark`、`--warm` | 强调色、代码色、kicker 色（浅色下三者同为 `#0e7c86`） |
| 背景层次 | `--paper`、`--surface`、`--wash` | 页面底、卡片底、引用块底 |
| 图形专用 | `--dia-bg`、`--dia-node`、`--dia-key`、`--dia-edge-label`、`--dia-accent`、`--dia-line`、`--dia-ink` | SVG figure 内部的底色、节点、关键字块、连线标签、连线与文字 |
| 字号阶梯 | `--text-body`、`--text-heading`、`--text-support`、`--text-label` | 正文/标题/辅助/标签四级字号 |
| 资源坞局部别名 | `--dock-ink`、`--dock-surface`、`--dock-accent`… | 在 `.resource-dock` 内转发上层变量，便于组件独立复用 |

deck 页的变量族则围绕幻灯片场景命名：`--card`、`--card-soft`、`--slide-alt`、`--halo`、`--ring`、`--nav-*` 等，分别承担卡片底色、次级卡片、隔屏交替底色、光晕、聚焦环与导航控件配色。

> **关键维护约束**：改一处配色必须同时改**三处**——`:root`（浅色基线）、`:root[data-theme="dark"]`（显式深色）、以及 `@media (prefers-color-scheme: dark)` 中 `:root:not([data-theme="light"]):not([data-theme="dark"])` 的回退分支。三处变量清单必须逐项对齐，漏掉任一处就会出现「手动切深色正常、系统深色下某元素仍是浅色」这类难以复现的问题。此外 `@media print` 分支还会把上述变量整体重置为浅色值，以保证纸质输出一致。

**Section sources**
- [product-engineer.html:607-690](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L607-L690)
- [product-engineer.html:545-575](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L545-L575)

## 阅读页详解：图形容器与打印导出

### figure / dia-wrap 容器约定

所有配图统一采用如下结构，样式也只针对这组类名编写：

```
<figure class="figure">
  <figcaption><b>圖 N · 標題</b>　一句话说明读图要点。</figcaption>
  <div class="dia-wrap"> …inline SVG… </div>
</figure>
```

- `.figure` 负责外框：圆角边框 + `--dia-bg` 底色 + `overflow: hidden`。
- `figcaption`（或折叠形态下的 `summary`）负责标题条：`--wash` 底色、`--text-label` 字号、`em` 部分降为重述性的 muted 文字。
- `.dia-wrap` 负责内边距与居中，内部 `svg` 采用 `max-width: 100%` + `max-height: 1450px`，保证超长的分层架构图在小屏上不被裁切、在大屏上不至于失控撑高。

### details 可折叠形态

同一套样式同时服务 `<figure><figcaption>` 与 `<details class="figure"><summary>` 两种写法：`summary` 隐藏原生 marker，改用 `::before` 注入 `\25B8`（收起）与 `[open]` 状态下的 `\25BE`（展开）三角指示符，并在展开时补一条分隔线。这样长文档可以把次要细节图默认收起，降低首次阅读的纵向长度。

### @media print 与 .print-figures 分页导出

屏幕上正文里的 `.figure` 在打印时被 `display: none !important` 关掉，改由文档末尾的 `<section id="print-figures" class="print-figures" aria-hidden="true">`（标题「附錄 · 架構與流程圖」）统一承接：

| 规则 | 效果 |
| --- | --- |
| `.print-figures { display: none }`（屏幕） | 附录平时不可见，且 `aria-hidden="true"` 避免屏幕阅读器重复朗读 |
| `@media print` 下 `display: block !important; break-before: page` | 附录从新的一页开始 |
| `.print-figures .figure { break-inside: avoid; break-after: page }` | 每张图独占一页、不被跨页截断；最后一张 `break-after: auto` 避免尾部空白页 |
| `.dia-wrap > svg { max-height: 250mm }` | 适配 A4 纵向可用高度（配合 `@page { size: A4; margin: 9mm 10mm }`） |
| `.dia-wrap--scroll { overflow: visible }` | 屏幕上为超长图准备的横向滚动容器，在打印时放开以免裁切 |

同一份 `@media print` 块还会把正文字号压到 `8pt`、标题 `15.5pt`/`9.2pt`，将 `.prompt`、`.code`、`.steps` 全面缩排，并把资源坞降级为一行纯文字链接（隐藏所有图标、主题按钮、回到顶部与阅读进度环）。JS 侧通过 `document.getElementById("print-figures")` 拿到该附录节点，配合打印前后处理把正文中的图形搬入/还原。

**Section sources**
- [product-engineer.html:499-512](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L499-L512)
- [product-engineer.html:540-585](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L540-L585)
- [product-engineer.html:700-701](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L700-L701)
- [product-engineer.html:824-824](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L824-L824)

## 简报页详解：翻页控制器

`product-engineer-deck.html` 把同一批内容重组为 **7 张 `.slide`**，翻页体验由三部分协作实现：

```mermaid
flowchart TD
    Start(["deck 页加载"]) --> Snap["CSS scroll-snap<br/>逐屏对齐容器"]
    Start --> Obs["IntersectionObserver<br/>观察各 .slide 可见比例"]
    Obs --> Active["标记当前活动 slide<br/>驱动进场动画与高亮"]
    Start --> Ctrl["PresentationController"]
    KB["键盘 ← → / PageUp PageDown / Home End"] --> Ctrl
    WH["鼠标滚轮"] --> Ctrl
    TS["触摸滑动"] --> Ctrl
    Ctrl --> Scroll["scrollIntoView 目标 slide"]
    Scroll --> Snap
    Ctrl --> Bar["更新顶部进度条宽度"]
    Bar --> Calc["width = (当前序号+1) / slides.length<br/>7 张 → 首屏 1/7 ≈ 14.2857%"]
```

要点说明：

- **scroll-snap 负责落点**：即便用户惯性滚动很远，最终也会吸附到某一屏边界，避免出现半屏状态。
- **IntersectionObserver 负责状态**：只有真正进入视口的 slide 才激活其进场动效与导航高亮，远离视口的 slide 不参与渲染开销。
- **PresentationController 负责输入归一**：键盘、滚轮、触摸三类输入统一换算成「前进 / 后退 / 跳到第 N 屏」，再交给容器滚动。
- **进度条按 `slides.length` 计算**：分母取自实际 slide 数量而非硬编码常量，因此在 7 张的当前版本下，第一屏的进度宽度为 `1/7 = 14.2857%`。这一含义是「已到达第 1 屏 / 共 7 屏」，而不是「已阅读 0%」。

> 增删 slide 时无需改进度条逻辑，但需要同步检查依赖屏数的文案（例如「共 X 頁」之类表述）与 `--nav-*` 变量下的导航点数量。

**Section sources**
- [product-engineer-deck.html:1-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer-deck.html#L1-L120)

## 内容口径：Maestro 材料与开源仓库的一致性

这两页是**面试材料**，而材料所描述的项目 Maestro 已经开源。因此内容的唯一权威来源是仓库本身，任何本地美化都必须以「不与源码冲突」为前提。

### 必须存在的开源链接

阅读页头部与文末资源列表中均给出：

| 链接 | 呈现文案 |
| --- | --- |
| `https://github.com/mikeah2011/maestro` | 「Maestro 多機器人程式碼審查收斂工具」／「倉庫 · TypeScript + Bun · MIT」 |
| `https://github.com/mikeah2011/maestro/wiki` | 「原始碼與 Wiki 已開源」／「Repo Wiki · 78 頁」 |
| `…/wiki/系統架構` | 「系統架構」 |
| `…/wiki/問題處理管道-—-Dedup-三層去重管道` | 「三層去重管道」 |
| `…/wiki/核心循環引擎` | 「核心循環引擎」 |

这些链接同时也是**可核验性声明**：面试官点开即可对照，因此页面里的每一句技术断言都必须能在仓库中找到落点。

### 具体断言的源码行号 pin

对高风险断言，页面不使用泛泛描述，而是直接锚定到 blob 行号：

| 断言 | pin 位置 | 说明 |
| --- | --- | --- |
| 第三层去重「介面與單測都在，但還沒接上線」 | `Dedup.ts:88` | 主动标注能力边界，不夸大为已上线功能 |
| 指纹取自「附近程式碼」而非評論文字 | `ConvergenceMonitor.ts:173-186` | 作为缺陷叙述的前提注释被引用 |
| 调用点第四个参数名叫「附近程式碼」，实际传入的是评论文字 | `LoopOrchestrator.ts:616` | 缺陷的真实成因 |
| 三层按 `exact / fuzzy / llm` 分别计数，但对外事件只报加总 | `LoopOrchestrator.ts:335`（区间 329-336） | 解释为何「测试全绿但功能没生效」 |

三层去重本身的成本递增顺序也如实写明：第一层指纹完全相同（零成本）、第二层标题相似度阈值 `0.8`、第三层交给大模型判断且一轮最多问 10 次。

### 维护红线

- **不要把「每层各自上报数量」写成对外可见行为。** 源码事实是内部按 `exact/fuzzy/llm` 分层计数，而**对外发出的事件只携带加总值**。把内部计数当作外部可观测接口来描述，会与 `LoopOrchestrator.ts:335` 的实现直接矛盾。
- **不要删除诚实标注。** 「第三层还没接上线」这类限定语是材料的可信度来源；删掉它就把一个已知限制伪装成了已完成能力。
- **不要删除开源链接。** 一旦去掉仓库/Wiki 链接，行号 pin 便失去可跳转的上下文，整份材料的可核验性下降。
- **改动前先看仓库现状。** 若上游代码演进导致行号漂移，应同步更新 pin（含区间端点），必要时同步修订「更新至 YYYY-MM-DD」时间戳，保持两页一致。

**Section sources**
- [product-engineer.html:596-596](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L596-L596)
- [product-engineer.html:616-621](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L616-L621)
- [product-engineer.html:651-655](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L651-L655)
- [product-engineer.html:664-671](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L664-L671)

## 维护指南与常见陷阱

### 新增一个面试专题页的步骤

1. 在 `source/interview/` 下新建 HTML 文件；无需 front-matter，因为该目录整体被 `skip_render` 跳过。
2. 复制现有页面的 `<head>` 内联主题脚本，并**沿用键名 `product-engineer-theme`**（若确需独立主题域，请显式记录新键名，避免误以为会联动）。
3. 保持三处配色分支（`:root`、`:root[data-theme="dark"]`、`prefers-color-scheme` 回退）变量清单逐项一致。
4. 如需打印交付，遵循「正文 `figure` 屏幕显示、打印隐藏，附录 `.print-figures` 打印时逐图分页」的既有模式。
5. 确认部署后 URL 为 `/interview/<文件名>.html`。若确实希望被搜索引擎发现，需要显式扩展 [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js) 的补录清单——默认不加。

### 常见问题速查

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 页面被当成文章渲染 / 出现在分类页 | 文件放到了 `source/_posts/` 或 `skip_render` 被改动 | 放回 `source/interview/`，核对 `_config.yml` 中 `"interview/**"` 条目仍在 |
| 系统深色模式下部分区域仍是浅色 | 只改了 `:root[data-theme="dark"]`，漏了 `prefers-color-scheme` 回退分支 | 三处变量清单对齐 |
| 首屏闪一下才变深色 | 主题读取脚本被移到样式表之后或被异步化 | 恢复为 `<head>` 内同步内联脚本 |
| 打印时图形缺失或跨页断裂 | 删除/改坏了 `.print-figures` 的 `break-after: page` 与 `max-height: 250mm` | 还原附录分页规则 |
| 进度条比例不对 | 直接给宽度写死百分比而未走 `slides.length` | 改为按屏数计算，7 张时首屏应为 `1/7 ≈ 14.2857%` |
| 另一标签切主题本页不变 | deck 页缺少 `storage` 事件监听 | 补上跨标签同步逻辑 |
| 找不到 `/interview/` 的 SEO 收录 | 属于预期行为：既不在 Hexo 索引面，也不在 CV 补录脚本范围 | 如需收录，另行扩展脚本 |

**Section sources**
- [_config.yml:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L38-L45)
- [product-engineer.html:596-690](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L596-L690)
- [product-engineer.html:540-585](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/interview/product-engineer.html#L540-L585)

## 结论

`source/interview/` 是一个刻意「脱离博客体系」的两页微站：`skip_render` 让它原样输出到 `/interview/`，也因此绕开了模板、分类、标签、搜索索引与 sitemap 补录。两页各司其职——阅读页承担可精读、可打印的完整论证（含圖 1 分層架構、圖 3 三層去重管道等 SVG figure 与 `details` 折叠、`.print-figures` 分页导出），简报页承担现场讲述（7 张 `.slide`、`scroll-snap` + `IntersectionObserver` 驱动的 PresentationController、按屏数计算的进度条）。二者通过 `product-engineer-theme` 这一共享键实现主题联动，并通过 CSS 自定义属性把配色决策集中管理——代价是每次改色都要覆盖浅色、显式深色、媒体查询回退三处。

内容层面，这两页的价值恰恰来自其克制：所有技术断言都能回溯到 `github.com/mikeah2011/maestro` 的具体文件与行号，包括那些承认限制的标注（第三层去重尚未接上线、对外事件只报加总）。后续维护的第一原则是**跟随仓库事实**，而不是跟随表达上的便利。

[No sources needed since this section summarizes without analyzing specific files]