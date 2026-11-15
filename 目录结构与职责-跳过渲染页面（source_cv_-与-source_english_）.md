# 跳过渲染页面（source/cv/ 与 source/english/）

**本文引用的文件**

- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [scripts/sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)
- [source/cv/README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心机制：skip_render](#核心机制skip_render)
4. [CV 站点分析](#cv-站点分析)
5. [英语学习站点分析](#英语学习站点分析)
6. [sitemap-cv.js 的补录逻辑](#sitemap-cvjs-的补录逻辑)
7. [两者对比](#两者对比)
8. [依赖关系图](#依赖关系图)
9. [维护指南](#维护指南)
10. [常见问题排查](#常见问题排查)
11. [结论](#结论)

## 引言

这个仓库的主站是一个基于 Hexo 的技术博客，但 `source/cv/` 和 `source/english/` 是两个独立于主站文章体系的静态子站点。它们通过 `_config.yml` 中的 `skip_render` 配置绕过 Hexo 的模板、分类、标签、搜索索引等生成流程，以“原样发布”的方式进入最终产物。

这意味着：

- CV 站点是一套简历静态应用。
- 英语站点是一组英语学习页。
- 它们不参与 Hexo 的常规内容组织体系。
- 它们仍可通过导航链接与主站关联。
- 修改后不需要运行 `hexo generate`，但产出的 HTML/CSS/JS/PDF 必须可被 GitHub Pages 托管。

## 项目结构

从根目录看，主要结构如下：

```mermaid
graph TB
    Root["仓库根目录"]
    Config["_config.yml"]
    Scripts["scripts/"]
    Source["source/"]
    Public["public/"]
    Output["output/"]

    Root --> Config
    Root --> Scripts
    Root --> Source
    Root --> Public
    Root --> Output

    Source --> Posts["_posts/（Hexo 文章）"]
    Source --> CV["cv/（简历静态站）"]
    Source --> English["english/（英语学习页）"]
    Source --> Assets["assets/（共享资源）"]
    Source --> ThemePages["about/、link/、categories/、tags/ 等主题页面"]

    Scripts --> SitemapCV["sitemap-cv.js"]
    Scripts --> OtherScripts["其他构建脚本"]

    Public --> Sitemap["sitemap.xml / baidusitemap.xml"]
```

**图表来源**
- [_config.yml:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L60)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

**章节来源**
- [_config.yml:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L60)

## 核心机制：skip_render

`_config.yml` 中定义了 `skip_render`，用于告诉 Hexo 某些文件或目录不要经过渲染引擎处理，而是直接复制到输出目录。当前相关条目包括：

| 路径模式 | 作用 |
|---|---|
| `assets/**` | 站点共享脚本，供博客、简历和英语工具共同加载 |
| `README.md` | 说明文档不参与站点内容 |
| `cv/**` | 简历站点，不经 Hexo 模板渲染 |
| `english/**` | 英语学习静态页，不经 Hexo 模板渲染 |
| `interview/**` | 面试补充页，同样原样输出 |

关键点在于：

- `skip_render` 是路径级别的白名单。
- 匹配的文件不会进入 Hexo 的文章模型。
- 它们不会被分类、打标签、纳入搜索索引。
- 它们只是作为静态资源被复制进 `public/`。
- 对于 GitHub Pages，只要 `public/` 中的文件能被 Web 服务器按 URL 访问即可。

需要注意：`skip_render` 只影响“是否渲染”，并不保证这些页面会自动出现在 sitemap、RSS、分类归档或搜索结果中。因此 CV 站点需要额外脚本把 `/cv/` 路由补进 sitemap。

**章节来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)

## CV 站点分析

### 定位

`source/cv/` 是一个独立的简历静态应用，线上地址为 `https://mikeah2011.github.io/cv/`。它不是普通 Markdown 文章，而是一套由多个 HTML 页面组成的前端应用。

根据仓库结构和文档，其关键入口包括：

| 页面 | 用途 |
|---|---|
| `index.html` | 简历主页 |
| `resume.html` | 详细简历页 |
| `deck.html` | 演示简报页 |
| `share/` | 面向社交平台的分享入口，提供不同语言的预览卡片 |
| `src/*.md` | 简历和简报的内容源 |
| `assets/` | 站点 UI 脚本等资源 |
| `downloads/` | 导出的 PDF 等下载产物 |

### 为什么不走 Hexo 渲染

CV 站点选择 `skip_render` 的原因是它是一个“无构建、纯静态、直接发布”的站点。它有自己的导出脚本，负责把一份内容源转换成多份简历 PDF、演示文稿、社交卡片和 HTML 页面。如果交给 Hexo 渲染，反而会增加不必要的模板转换、主题注入和内容索引。

### 内容生产流程

CV 站点的维护者需要手动运行导出脚本，而不是依赖 `hexo generate`：

```mermaid
flowchart TD
    Start(["修改 src/*.md"]) --> ExportResume["导出简历 PDF"]
    Start --> ExportDeck["导出简报 PDF/PPTX"]
    Start --> ExportOG["导出社交卡片与 share/ 入口"]
    Start --> SyncMeta["同步下载描述信息"]

    ExportResume --> CheckPDF["检查 PDF 文本编码"]
    ExportDeck --> Stats["统计篇幅差异"]
    ExportOG --> Publish["提交到仓库"]
    SyncMeta --> Publish

    CheckPDF --> Publish
    Stats --> Publish
```

**图表来源**
- [source/cv/README.md:57-95](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L57-L95)

### 重要注意事项

- 改文案时，既要更新 `src/*.md`，也要更新 HTML 页面内联的国际化字典。
- 两个内容副本之间没有自动同步；仓库提供了检查脚本降低遗漏风险。
- 社交平台爬虫通常只看 HTML 源码中的 Open Graph 标签，因此每个语言入口都要有正确的预览图。
- LinkedIn 和 Facebook 会缓存抓取结果，修改卡片后需要在对应平台重新抓取。

**章节来源**
- [source/cv/README.md:1-56](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L56)
- [source/cv/README.md:57-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L57-L134)

## 英语学习站点分析

### 定位

`source/english/` 是英语学习相关的静态页面集合，也不参与 Hexo 的文章体系。它包含以下子模块：

| 路径 | 用途 |
|---|---|
| `phonetics/` | 语音学习页，含音频和结构化数据 |
| `side-by-side-1/` | 并列式英语学习课程，包含多个 lesson 页面 |
| `translate/` | 翻译练习页 |
| `words/` | 单词学习页 |

### 特点

- 所有页面都是静态 HTML，配合自己的 CSS、JS 和音频资源。
- 不需要主题模板、分类、标签或搜索索引。
- 适合通过主站导航链接跳转，但不出现在 Hexo 的文章列表中。
- 更适合长期稳定存在的工具型页面，而不是频繁变更的博客文章。

### 与主站的关系

英语站点不是主站的子页面，也不是某个分类下的文章。它更像是主站提供的附加工具：用户通过主站导航进入 `english/`，然后在内部通过相对链接浏览课程。

```mermaid
graph LR
    MainSite["主站 Hexo 文章<br/>_posts/"]
    Nav["主站导航"]
    English["english/ 英语学习站"]
    Phonetics["phonetics/"]
    SideBySide["side-by-side-1/"]
    Translate["translate/"]
    Words["words/"]

    MainSite --> Nav
    Nav --> English
    English --> Phonetics
    English --> SideBySide
    English --> Translate
    English --> Words
```

**图表来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)

**章节来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)

## sitemap-cv.js 的补录逻辑

### 背景

Hexo 的 sitemap 插件会扫描已生成的页面，但 `skip_render` 匹配的目录不会被视为正常页面。因此，即使 `cv/index.html`、`cv/resume.html`、`cv/deck.html` 已经存在于 `public/`，它们也可能不出现在 `sitemap.xml` 和 `baidusitemap.xml` 中。

`sites/cv.js` 通过注册 `after_generate` 钩子，在 Hexo 完成生成后再修补这两个 sitemap 文件。

### 处理步骤

```mermaid
sequenceDiagram
    participant Hexo as "Hexo 生成阶段"
    participant Plugin as "sitemap 插件"
    participant Script as "sitemap-cv.js"
    participant FS as "文件系统"
    participant Routes as "Hexo 路由表"

    Hexo->>Plugin: 生成 sitemap.xml
    Hexo->>Plugin: 生成 baidusitemap.xml
    Plugin-->>Hexo: 写入 URL 列表
    Hexo->>Script: 触发 after_generate
    Script->>FS: 读取 cv/index.html、resume.html、deck.html
    Script->>FS: 获取最后修改时间
    Script->>Routes: 获取已生成的 XML 流
    Script->>Script: 判断是否已包含 /cv/
    Script->>Routes: 重写 XML，追加 /cv/ 条目
    Script-->>Hexo: 完成修补
```

**图表来源**
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

### 行为细节

| 行为 | 说明 |
|---|---|
| 目标页面 | `cv/`、`cv/resume.html`、`cv/deck.html` |
| 基础地址 | 从 `hexo.config.url` 推导，去掉末尾斜杠 |
| 最后修改时间 | 来自对应源文件的 `mtime`，取日期部分 |
| 普通 sitemap | 添加 `changefreq` 和 `priority` |
| 百度 sitemap | 不添加 `changefreq` 和 `priority` |
| 幂等性 | 如果 XML 已包含 `/cv/`，则不再重复插入 |
| 失败保护 | 找不到 XML 路由时直接跳过，不中断生成 |

### 为什么这样设计

脚本注释明确指出：`hexo-generator-sitemap` 和 `hexo-generator-baidu-sitemap` 都会丢弃匹配 `skip_render` 的页面。与其复制这两个插件内部的模板逻辑，不如在生成完成后修补已写好的 XML，这种方式更简单也更脆弱点更少。

**章节来源**
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 两者对比

| 维度 | CV 站点 | 英语学习站点 |
|---|---|---|
| 根路径 | `/cv/` | `/english/` |
| 主要入口 | `index.html`、`resume.html`、`deck.html` | `phonetics/`、`side-by-side-1/`、`translate/`、`words/` |
| 内容形态 | 简历应用 + 多语言变体 + 导出 PDF | 英语学习工具页 + 音频资源 |
| 是否需要 `hexo generate` | 否 | 否 |
| 是否参与分类 | 否 | 否 |
| 是否参与标签 | 否 | 否 |
| 是否参与搜索索引 | 否 | 否 |
| 是否加入 sitemap | CV 通过 `sitemap-cv.js` 补录；英语站未自动补录 | 默认不自动加入 sitemap |
| 与主站关系 | 通过导航链接访问 | 通过导航链接访问 |
| 构建方式 | 自有导出脚本 | 静态页面，无需构建 |
| 维护重点 | 内容源、HTML 字典、PDF、社交卡片、GitHub Pages 产物 | HTML/CSS/JS/音频可用性 |

### 共同点

1. 都使用 `skip_render` 绕过 Hexo 渲染。
2. 都不属于 `_posts/` 文章体系。
3. 都不会被分类器或标签生成器处理。
4. 都需要通过主站导航与外部用户建立连接。
5. 修改后都应确保 `public/` 中的最终文件正确可用。

### 关键差异

CV 站点有一个明确的 sitemap 补录机制；英语站点目前没有类似的自动补录逻辑。如果希望搜索引擎发现英语站点的页面，应优先考虑把常用入口加入主站导航，或在未来扩展 `sitemap-cv.js` 的职责范围。

**章节来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 依赖关系图

```mermaid
graph TB
    Config["_config.yml<br/>skip_render: cv/**, english/**"]
    Hexo["Hexo 生成流程"]
    Public["public/ 输出目录"]
    CV["source/cv/<br/>静态简历站"]
    English["source/english/<br/>静态英语站"]
    SitemapPlugin["hexo-generator-sitemap"]
    BaiduSitemap["hexo-generator-baidu-sitemap"]
    SitemapCV["scripts/sitemap-cv.js"]

    Config --> Hexo
    CV --> Public
    English --> Public
    Hexo --> SitemapPlugin
    Hexo --> BaiduSitemap
    SitemapPlugin --> Public
    BaiduSitemap --> Public
    Hexo --> SitemapCV
    SitemapCV --> Public
```

**图表来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [_config.yml:24-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L24-L42)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 维护指南

### 修改 CV 站点时

1. 编辑 `source/cv/src/*.md` 中的内容源。
2. 同时更新 HTML 页面中的国际化字典，避免文案不一致。
3. 运行导出脚本生成简历 PDF、演示文稿和社交卡片。
4. 运行检查脚本确认 PDF 文本、篇幅差异和元信息一致。
5. 提交产物，让 GitHub Pages 部署 `public/`。
6. 不要误以为 `hexo generate` 能替代导出脚本。

### 修改英语学习站点时

1. 直接编辑 `source/english/` 下的 HTML、CSS、JS 或音频文件。
2. 不需要运行 `hexo generate`。
3. 确保页面内的相对链接仍然有效。
4. 如果希望搜索引擎收录，请考虑把常用入口加入主站导航。
5. 如需加入 sitemap，可扩展 `sitemap-cv.js`，但要注意保持现有职责边界清晰。

### 关于 GitHub Pages

无论是否运行 `hexo generate`，最终托管的是 `public/` 目录。CV 和英语站点的 HTML 必须满足以下条件：

- 路径与期望的 URL 一致。
- 引用的静态资源路径正确。
- 不包含只有本地开发环境才有的绝对路径。
- PDF、音频和图片能够被浏览器请求。

**章节来源**
- [source/cv/README.md:57-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L57-L134)

## 常见问题排查

| 现象 | 可能原因 | 处理方法 |
|---|---|---|
| `/cv/resume.html` 不在 sitemap 中 | 未成功执行 `after_generate`，或 XML 已被污染 | 检查 `sitemap-cv.js` 是否正常加载；查看 `public/sitemap.xml` 是否包含 `/cv/` |
| 社交卡片图片不更新 | 社交平台缓存了旧抓取结果 | 使用 LinkedIn Post Inspector 或 Facebook Sharing Debugger 重新抓取 |
| 英文简历与中文简历内容不一致 | 多语言内容源和 HTML 字典未同步更新 | 对照 README 中的映射规则，分别更新各语系内容 |
| PDF 页数或体积描述错误 | 导出脚本未运行或元信息未同步 | 运行导出脚本和同步元信息脚本 |
| 英语站点页面无法访问 | 产物未被部署到 GitHub Pages | 检查 `public/english/` 是否存在对应 HTML |
| 英语站点未出现在 sitemap | 没有自动补录逻辑 | 将入口加入主站导航，或扩展 sitemap 补录脚本 |

**章节来源**
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [source/cv/README.md:1-56](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L56)

## 结论

`source/cv/` 和 `source/english/` 是两个有意绕过 Hexo 渲染引擎的独立静态站点。它们的共同目标是保持页面结构的简单性和稳定性：简历站专注内容导出和多语言展示，英语站专注学习工具页面的直接托管。

对维护者来说，最重要的约定是：

- 不要把这些目录当成普通 Hexo 文章。
- 不要期望它们自动进入分类、标签、搜索或 sitemap。
- CV 站点的 sitemap 由 `sitemap-cv.js` 在 `after_generate` 阶段补录。
- 英语站点目前没有同样的自动补录逻辑。
- 修改后不一定需要 `hexo generate`，但必须确保 GitHub Pages 托管的最终产物可用。

这种设计牺牲了部分内容管理的自动化，换来了更清晰的边界和更可控的发布流程。只要维护者遵循各自目录的文档和脚本，就能避免“看起来没问题，实际产物已过期”的问题。