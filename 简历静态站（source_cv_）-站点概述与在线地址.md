# 站点概述与在线地址

**本文引用的文件**

- [source/cv/index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html)
- [source/cv/resume.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html)
- [source/cv/share/zh-CN.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-CN.html)
- [source/cv/share/zh-TW.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-TW.html)
- [source/cv/share/en.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/en.html)
- [source/cv/README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [source/assets/site-config.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/assets/site-config.js)
- [source/cv/assets/cv-ui.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js)
- [source/cv/assets/cv-stats.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js)

## 目录
1. [简介](#简介)
2. [项目结构与发布机制](#项目结构与发布机制)
3. [核心页面与在线地址](#核心页面与在线地址)
4. [社交分享与预览卡片](#社交分享与预览卡片)
5. [深链接与投递变体](#深链接与投递变体)
6. [统计密钥与隐私安全](#统计密钥与隐私安全)
7. [架构总览](#架构总览)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 简介
本仓库中的简历静态站位于 `source/cv`，部署后通过 GitHub Pages 以 https://mikeah2011.github.io/cv/ 公开访问。它不是普通 Hexo 文章，而是由 `skip_render: cv/**` 原样输出的纯静态 HTML；作者修改简历内容、语言或导出产物后，直接提交代码即可生效，无需执行 `hexo generate`。

该设计带来两个明确特性：
- **优势**：改完即提交，没有构建等待，也不依赖模板引擎。
- **限制**：无法使用 Hexo 的模板渲染能力（如动态变量、布局继承、文章生成器），所有内容必须是最终可直接发布的 HTML、CSS、JS 和脚本导出的 PDF / PPTX / OG 图片。

## 项目结构与发布机制
`source/cv` 下的主要结构如下：

```mermaid
graph TB
    CV["source/cv"] --> Index["index.html<br/>站点首页"]
    CV --> Resume["resume.html<br/>完整简历"]
    CV --> Deck["deck.html<br/>简报页"]
    CV --> Share["share/<br/>社交分享入口"]
    CV --> Assets["assets/<br/>样式、脚本、PDF、OG 图片"]
    CV --> Src["src/<br/>Markdown 源内容与导出工具"]
    CV --> Scripts["export-*.sh<br/>导出 PDF / PPTX / OG 卡片的脚本"]
```

**图示来源**
- [source/cv/README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)
- [source/cv/index.html:444-454](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L444-L454)

Hexo 配置中关键规则是：

| 配置项 | 值 | 作用 |
|---|---|---|
| `skip_render` | `"cv/**"` | 将 `source/cv` 下所有文件原样复制到输出目录，不经过 Hexo 模板渲染 |
| `url` | `https://mikeah2011.github.io` | 站点根地址，用于生成 canonical 等绝对链接 |
| `root` | `/` | 博客根路径；简历站通过 GitHub Pages 子路径 `/cv/` 暴露 |

**章节来源**
- [_config.yml:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L40)
- [_config.yml:41-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L41-L60)
- [source/cv/README.md:1-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L15)

## 核心页面与在线地址
### 主入口
- **站点首页**：https://mikeah2011.github.io/cv/
  - 默认展示简中信息，并包含面向搜索引擎的 JSON-LD 身份数据。
  - 提供三个简历投递变体的入口：后端、技术负责人、AI 工程。
  - 支持前端语言切换与主题切换。

### 简历正文
- **简历页**：https://mikeah2011.github.io/cv/resume.html
  - 可带 `?v=` 和 `?lang=` 参数选择投递版本和语言。
  - 作为“真实用户”的最终阅读页，而不是社交平台预览目标。

### 社交分享入口
每个语言都有独立的分享 URL，目的是让社交平台抓取到对应语言的 og 标签：

| 语言 | 分享链接 |
|---|---|
| 简体中文 | https://mikeah2011.github.io/cv/share/zh-CN.html |
| 繁体中文 | https://mikeah2011.github.io/cv/share/zh-TW.html |
| 英文 | https://mikeah2011.github.io/cv/share/en.html |
| 不确定场合 | https://mikeah2011.github.io/cv/ |

这些分享页非常轻量：它们只负责提供静态 og 标签，并在短时间内用 JavaScript 跳转到对应语言的首页。人类用户会进入实际页面，而不会执行 JS 的社交平台爬虫只会读取源码中的 og 标签。

**章节来源**
- [source/cv/index.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L25)
- [source/cv/resume.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L1-L25)
- [source/cv/share/zh-CN.html:1-65](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-CN.html#L1-L65)
- [source/cv/share/zh-TW.html:1-65](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-TW.html#L1-L65)
- [source/cv/share/en.html:1-70](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/en.html#L1-L70)
- [source/cv/README.md:8-28](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L8-L28)

## 社交分享与预览卡片
### 为什么每个语言必须独立 URL
社交平台（LinkedIn、Facebook、Twitter/X 等）在生成分享卡片时，通常只做两件事：
1. 向目标 URL 发起 HTTP 请求。
2. 解析返回 HTML 源码中的 `<meta property="og:*">` 标签。

它们**不会执行页面中的 JavaScript**。因此，如果只有一个 URL，并通过前端脚本根据浏览器语言或用户选择切换语言，社交平台抓到的永远是初始 HTML 中的那组 og 标签。

本项目的解决方式是：为每种语言准备一个独立分享 URL，每个 URL 内嵌对应的 og 标题、描述、语言和封面图。

| 分享 URL | 语言 | 封面图 |
|---|---|---|
| `/cv/share/zh-CN.html` | zh_CN | og-cover.zh-CN.png |
| `/cv/share/zh-TW.html` | zh_TW | og-cover.zh-TW.png |
| `/cv/share/en.html` | en_US | og-cover.en.png |
| `/cv/` | 默认简中 | og-cover.png |

### 为什么不用 meta refresh
分享页刻意避免使用 `meta refresh`，因为某些爬虫会跟随跳转，然后读取目标页面的 og 标签，导致预览卡片语言错误。改用 JavaScript 延迟跳转，可以让：
- **爬虫**：只读当前页的 og 标签，不执行 JS，也不会被重定向。
- **真人**：短暂停留后自动跳转到对应语言的简历首页。

### LinkedIn 与 Facebook 缓存刷新
这两个平台会缓存之前抓取的预览结果。即使你重新导出 og 图片或修改文案，旧缓存仍可能显示。

刷新步骤：
1. 打开 LinkedIn Post Inspector。
2. 打开 Facebook Sharing Debugger。
3. 输入新的分享 URL。
4. 点击 **Scrape Again**。

**章节来源**
- [source/cv/share/zh-CN.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-CN.html#L1-L25)
- [source/cv/share/zh-TW.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-TW.html#L1-L25)
- [source/cv/share/en.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/en.html#L1-L25)
- [source/cv/README.md:16-28](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L16-L28)

## 深链接与投递变体
### 深链接格式
简历页支持以下查询参数：

| 参数 | 可选值 | 说明 |
|---|---|---|
| `v` | `backend`、`lead`、`ai` | 投递变体：纯后端、技术负责人、AI 工程；省略则显示通用版 |
| `lang` | `zh-CN`、`zh-TW`、`en` | 语言：简体中文、繁体中文、英文 |
| `to` | 任意合法标记 | 投递对象标记，用于统计分析同一链路中的下载行为 |

示例：
- https://mikeah2011.github.io/cv/resume.html?v=backend&lang=zh-CN
- https://mikeah2011.github.io/cv/resume.html?v=lead&lang=en
- https://mikeah2011.github.io/cv/resume.html?v=ai&lang=en

### 站内跳转与 ?to 传递机制
`?to=` 的主要用途是追踪“从哪个投递对象进入，并最终下载了哪份简历”。其传递流程如下：

```mermaid
sequenceDiagram
    participant User as "求职者"
    participant Share as "分享入口页"
    participant CV as "简历首页"
    participant Resume as "简历页 resume.html"
    participant Stats as "统计脚本 cv-stats.js"

    User->>Share: 打开 share/zh-CN.html?to=acme
    Share->>CV: 跳转 index.html?lang=zh-CN&to=acme
    CV->>Resume: 点击变体链接 resume.html?v=backend&lang=zh-CN
    Resume->>Stats: 初始化统计模块
    Stats->>Stats: 读取 ?to=acme 并校验长度
    Stats->>Stats: 存入 sessionStorage 作为候选标记
    Resume->>Resume: 遍历站内链接，为同域内部链接追加 ?to=acme
    Resume-->>User: 用户点击下载 PDF/PPTX
    Resume->>Stats: 上报 download 事件，携带 to=acme
```

**图示来源**
- [source/cv/assets/cv-stats.js:14-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js#L14-L120)
- [source/cv/assets/cv-stats.js:121-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js#L121-L170)

关键点：
- `?to=` 会被裁剪并校验为最多 60 个字符的字母、数字、连字符和下划线。
- 有效标记先写入 `sessionStorage`，URL 本身作为显式来源。
- 无效标记会清空已存储的标记。
- 只对同源、HTTP/HTTPS 的内部链接追加标记；外链、mailto、tel、download 属性链接不追加。
- 分享入口页自身不会加载统计脚本，以避免把一次分享浏览重复计入浏览次数。

**章节来源**
- [source/cv/README.md:28-43](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L28-L43)
- [source/cv/assets/cv-stats.js:14-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js#L14-L120)
- [source/cv/assets/cv-stats.js:121-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js#L121-L170)

## 统计密钥与隐私安全
### site-stats-key 的作用
站点统计面板的访问密钥来自私有 Worker 服务，不能写进公开仓库。首次在自己的浏览器中打开：

https://mikeah2011.github.io/cv/#site-stats-key=<KEY>

页面会完成以下操作：
1. 从地址栏片段读取 `site-stats-key`。
2. 将其保存到当前浏览器的 `localStorage`。
3. 立即从地址栏清除该片段。
4. 在简历工具栏显示“网站统计”按钮。

其他没有配置密钥的访客不会看到该按钮，也看不到统计面板。

### 实现要点
- 密钥保存在 `localStorage`，属于当前浏览器环境。
- 清除地址栏片段是为了防止误复制、误粘贴到聊天窗口或邮件中。
- 多语言共享逻辑会同时识别 `#site-stats-key=` 与 `#cv-stats-key=` 两种片段前缀。
- 全局站点配置通过 `window.SiteConfig` 提供统计端点，默认值为 `https://stats.mikeah2011.workers.dev/h`。

```mermaid
flowchart TD
    Start["打开 #site-stats-key=<KEY>"] --> ReadHash["读取地址栏片段"]
    ReadHash --> Valid{"是否有效密钥?"}
    Valid -->|否| Stop["忽略片段，不显示统计按钮"]
    Valid -->|是| Save["保存到 localStorage"]
    Save --> ClearHash["从地址栏清除片段"]
    ClearHash --> ShowButton["显示网站统计按钮"]
    ShowButton --> End["正常浏览简历"]
```

**图示来源**
- [source/cv/README.md:44-56](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L44-L56)
- [source/cv/assets/cv-ui.js:78-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L78-L84)
- [source/assets/site-config.js:1-8](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/assets/site-config.js#L1-L8)

**章节来源**
- [source/cv/README.md:44-56](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L44-L56)
- [source/cv/assets/cv-ui.js:78-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L78-L84)
- [source/assets/site-config.js:1-8](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/assets/site-config.js#L1-L8)

## 架构总览
下图展示简历站与外部系统的关系：

```mermaid
graph TB
    Dev["开发者<br/>修改 source/cv/*"] --> Git["Git 仓库"]
    Git --> GHPages["GitHub Pages"]
    GHPages --> Site["https://mikeah2011.github.io/cv/"]

    Social["社交平台爬虫<br/>LinkedIn / Facebook / Twitter"] --> Site
    Social --> ShareCN["share/zh-CN.html"]
    Social --> ShareTW["share/zh-TW.html"]
    Social --> ShareEN["share/en.html"]

    JobSeeker["求职者"] --> Site
    JobSeeker --> Resume["resume.html<br/>带 v / lang / to 参数"]

    Site --> StatsWorker["统计 Worker<br/>stats.mikeah2011.workers.dev"]
```

**图示来源**
- [source/cv/index.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L25)
- [source/cv/share/zh-CN.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-CN.html#L1-L25)
- [source/cv/share/zh-TW.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-TW.html#L1-L25)
- [source/cv/share/en.html:1-25](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/en.html#L1-L25)
- [source/assets/site-config.js:1-8](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/assets/site-config.js#L1-L8)
- [source/cv/assets/cv-stats.js:1-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-stats.js#L1-L15)

## 常见问题排查
| 问题 | 原因 | 处理方法 |
|---|---|---|
| 社交平台预览卡片语言不对 | 使用了同一个 URL，但语言切换靠 JS 实现 | 改用对应语言的 share/zh-CN.html、share/zh-TW.html 或 share/en.html |
| 修改 og 图片后社交平台仍显示旧图 | LinkedIn/Facebook 缓存了抓取结果 | 到 Post Inspector / Sharing Debugger 点击 Scrape Again |
| 分享页没有跳转 | 浏览器禁用了 JavaScript | 点击分享页上的手动链接 |
| 统计面板没有“网站统计”按钮 | 未在本地首次打开过 `#site-stats-key=<KEY>` | 用自己浏览器访问该地址并完成一次设置 |
| 统计面板密钥泄露风险 | 密钥出现在地址栏或聊天记录中 | 不要分享含 `#site-stats-key=` 的链接；页面会自动清除片段 |
| 想发特定投递版本给候选人 | 需要指定 `?v=` | 使用 resume.html?v=backend|lead|ai&lang=zh-CN|zh-TW|en |
| 想追踪某公司投递链路 | 需要 `?to=` | 在分享入口加上 `?to=公司名称`，例如 `?to=acme` |
| 修改 Markdown 源后 PDF 未更新 | 需要运行导出脚本 | 执行 `./export-resume-pdf.sh`、`./export-deck.sh`、`./export-og.sh` |
| 不确定用哪个分享链接 | 混合场合 | 直接使用 https://mikeah2011.github.io/cv/ |

**章节来源**
- [source/cv/README.md:8-56](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L8-L56)
- [source/cv/share/zh-CN.html:1-65](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-CN.html#L1-L65)
- [source/cv/share/zh-TW.html:1-65](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/zh-TW.html#L1-L65)
- [source/cv/share/en.html:1-70](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/share/en.html#L1-L70)

## 结论
这个简历静态站的核心取舍很明确：放弃 Hexo 模板能力，换取“纯静态、无构建、改完即提交”的简单发布流程。代价是内容维护需要在 Markdown 源与最终 HTML 之间保持一致，并通过脚本检查差异。

对外呈现方面，它用三个独立分享 URL 解决社交平台不执行 JS 的限制；用 `resume.html?v=&lang=&to=` 深链接支持精准投递与链路追踪；用 `#site-stats-key=` 把统计面板密钥安全地交给本地浏览器，而不污染公开仓库。

对于日常使用，记住四句话即可：
1. 发布简历站不需要 `hexo generate`。
2. 发社交平台时用对应语言的 share/zh-CN.html、share/zh-TW.html、share/en.html。
3. 不确定场合直接用 https://mikeah2011.github.io/cv/。
4. 需要精确投递时使用 resume.html 的 `v`、`lang`、`to` 参数。