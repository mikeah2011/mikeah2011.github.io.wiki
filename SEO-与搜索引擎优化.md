# SEO 与搜索引擎优化

**本文引用的文件**

- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [_config.aurora.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml)
- [scripts/seo-per-page-meta.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js)
- [scripts/sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)

## 目录
1. [引言](#引言)
2. [项目结构中的 SEO 相关位置](#项目结构中的-seo-相关位置)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与构建特性](#性能与构建特性)
8. [常见问题排查](#常见问题排查)
9. [验证清单](#验证清单)
10. [结论](#结论)

## 引言
本专项文档聚焦该 Hexo 站点的搜索引擎优化实现，覆盖以下关键主题：
- 文章永久链接格式 `/post/:name/` 与 canonical 自指策略。
- `sitemap.xml`、`baidusitemap.xml` 的生成配置，以及 `/cv/` 简历页面如何被补入两个站点地图。
- `seo-per-page-meta.js` 在 `after_generate` 阶段为每页回填 `<title>`、`description`、`canonical`、`og:title`、`og:description`、`og:image` 等元数据。
- `robots.txt` 允许首页、禁止 `/api/` 与 `/static/` 的规则。
- Atom/RSS 订阅生成与社交平台抓取行为的差异。
- 使用 Google Search Console、百度搜索资源平台及社交平台分享预览进行验证的方法。
- 常见 SEO 问题的诊断步骤。

## 项目结构中的 SEO 相关位置
SEO 配置主要分布在三类位置：
- 站点根配置 `_config.yml`：定义 URL、permalink、站点地图、订阅、robots 规则。
- 主题配置 `_config.aurora.yml`：定义菜单、语言、社交信息、注入脚本等，影响导航和外部可见入口。
- 构建期脚本 `scripts/seo-per-page-meta.js`、`scripts/sitemap-cv.js`：在生成完成后修补 HTML 元数据和站点地图。
- 包定义 `package.json`：声明 Hexo、Aurora 主题、站点地图、订阅、robots 等插件。

```mermaid
graph TB
    Config["站点配置<br/>_config.yml"] --> SitemapGen["站点地图生成器<br/>hexo-generator-sitemap"]
    Config --> BaiduSitemapGen["百度站点地图生成器<br/>hexo-generator-baidu-sitemap"]
    Config --> FeedGen["订阅生成器<br/>hexo-generator-feed"]
    Config --> RobotsGen["robots 生成器<br/>hexo-generator-robotstxt"]

    ThemeConfig["主题配置<br/>_config.aurora.yml"] --> Menu["菜单与外链<br/>包括 /cv/ 入口"]

    SeoMeta["SEO 元数据修补脚本<br/>seo-per-page-meta.js"] --> HtmlOutput["最终 HTML 产物"]
    CvSitemap["简历站点地图补丁<br/>sitemap-cv.js"] --> SitemapXml["sitemap.xml"]
    CvSitemap --> BaiduSitemapXml["baidusitemap.xml"]

    Package["包依赖<br/>package.json"] --> SitemapGen
    Package --> BaiduSitemapGen
    Package --> FeedGen
    Package --> RobotsGen
    Package --> ThemeConfig
```

**图表来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [_config.aurora.yml:1-490](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L490)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [_config.aurora.yml:1-490](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L490)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 核心组件
- **站点 URL 与 permalink**：站点基础地址为 `https://mikeah2011.github.io`，文章永久链接格式为 `/post/:name/`，并关闭尾随 `index.html`。
- **站点地图**：标准站点地图输出到 `sitemap.xml`，启用分类与标签；百度站点地图输出到 `baidusitemap.xml`。
- **robots 规则**：允许根路径 `/`，禁止 `/api/` 与 `/static/`，并在 robots 中列出两个站点地图地址。
- **订阅**：同时生成 Atom (`atom.xml`) 与 RSS2 (`rss.xml`)，限制最近 20 条，内容包含正文。
- **SEO 元数据修补**：在构建后扫描所有 `.html` 路由，写入标题、描述、canonical、Open Graph、Twitter Card、文章发布时间等。
- **简历站点地图补丁**：因为 `/cv/` 被 `skip_render` 跳过渲染，需要额外脚本把简历相关页面补入站点地图。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 架构总览
下图展示从配置到最终产物的 SEO 构建流程：

```mermaid
flowchart TD
    Start["开始构建"] --> ReadConfig["读取 _config.yml<br/>URL、permalink、sitemap、feed、robotstxt"]
    ReadConfig --> GeneratePages["Hexo 生成页面"]
    GeneratePages --> GenerateSitemaps["生成 sitemap.xml<br/>baidusitemap.xml"]
    GeneratePages --> GenerateFeed["生成 atom.xml<br/>rss.xml"]
    GeneratePages --> GenerateRobots["生成 robots.txt"]
    GenerateSitemaps --> PatchCv["sitemap-cv.js 补入 /cv/ 页面"]
    GeneratePages --> PatchMeta["seo-per-page-meta.js 修补每页元数据"]
    PatchCv --> FinalHtml["最终静态产物"]
    PatchMeta --> FinalHtml
    GenerateFeed --> FinalHtml
    GenerateRobots --> FinalHtml
```

**图表来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 详细组件分析

### 永久链接与 canonical 自指策略
站点将文章永久链接设置为 `/post/:name/`，这使文章 URL 具有稳定、可读且语义明确的地址。配合 canonical 自指策略，每个页面的 `<link rel="canonical">` 指向自身完整 URL，而不是全部指向首页。

该策略解决的核心问题是：如果大量文章都声明 canonical 指向首页，搜索引擎会把这些文章视为首页副本，可能导致文章 URL 被合并或忽略，只保留首页。`seo-per-page-meta.js` 通过正则替换已存在的 canonical 标签，确保每篇文章、分类、标签、自定义页面都拥有自己的权威地址。

需要注意：
- 中文分类和标签的路由键可能未编码，而 canonical 必须使用编码后的 URL，因此脚本对相对路径执行了编码。
- 对于没有独立元数据的分页或聚合入口，脚本至少保证 canonical 自指，避免继续“错误地”归属首页。
- Open Graph 的 `og:url` 也同步修正为当前页面地址，保证社交平台分享时不会误判权威地址。

```mermaid
flowchart TD
    Page["某个页面路由"] --> ComputeSelfUrl["计算绝对 URL<br/>base + 编码后的路由"]
    ComputeSelfUrl --> ReplaceCanonical["替换 canonical 标签"]
    ReplaceCanonical --> ReplaceOgUrl["替换 og:url 标签"]
    ReplaceOgUrl --> HasEntry{"是否找到页面元数据？"}
    HasEntry -->|是| WriteTitle["写入 title、description、og:title、og:description"]
    WriteTitle --> MaybeImage{"是否有封面图片？"}
    MaybeImage -->|有| WriteImage["写入 og:image"]
    MaybeImage -->|无| SkipImage["不写入图片"]
    HasEntry -->|否| CanonicalOnly["仅修正 canonical"]
```

**图表来源**
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

### sitemap.xml 与 baidusitemap.xml 生成配置
站点使用 Hexo 插件生成两类站点地图：
- `sitemap.xml`：由 `hexo-generator-sitemap` 生成，路径为 `sitemap.xml`，开启分类与标签。
- `baidusitemap.xml`：由 `hexo-generator-baidu-sitemap` 生成，路径为 `baidusitemap.xml`，站点地址为 `https://mikeah2011.github.io`。

这两个文件会出现在最终静态站点根目录下，并被 `robots.txt` 引用，便于搜索引擎发现可索引页面。

```mermaid
flowchart TD
    Config["_config.yml<br/>sitemap / baidusitemap"] --> HexoSitemap["hexo-generator-sitemap"]
    Config --> HexoBaiduSitemap["hexo-generator-baidu-sitemap"]
    HexoSitemap --> SitemapXml["sitemap.xml"]
    HexoBaiduSitemap --> BaiduSitemapXml["baidusitemap.xml"]
    Robots["robots.txt"] --> SitemapXml
    Robots --> BaiduSitemapXml
```

**图表来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

### /cv/ 路由如何通过 sitemap-cv.js 补入
`/cv/` 目录下的简历页面（`index.html`、`resume.html`、`deck.html`）被配置为 `skip_render`，即跳过 Hexo 模板渲染，原样复制到输出目录。由于站点地图生成器会跳过 `skip_render` 匹配的页面，这些简历页面默认不会进入 `sitemap.xml` 和 `baidusitemap.xml`。

`sitemap-cv.js` 在 `after_generate` 钩子中执行以下步骤：
1. 读取 `hexo.config.url` 作为站点基址。
2. 遍历 `/cv/index.html`、`/cv/resume.html`、`/cv/deck.html` 三个源文件。
3. 读取源文件的修改时间作为 `lastmod`。
4. 生成 `<url>` 条目，并为标准站点地图追加 `changefreq` 与 `priority`。
5. 检查已有 XML 是否已经包含 `/cv/`，避免重复补丁。
6. 分别修补 `sitemap.xml` 和 `baidusitemap.xml`。

```mermaid
sequenceDiagram
    participant Build as "Hexo 构建"
    participant SitemapGen as "站点地图生成器"
    participant CvPatch as "sitemap-cv.js"
    participant Output as "最终站点地图"

    Build->>SitemapGen: 生成 sitemap.xml、baidusitemap.xml
    Note over SitemapGen: skip_render 的 /cv/ 页面不会被加入
    Build->>CvPatch: after_generate 钩子
    CvPatch->>CvPatch: 读取 cv 源文件与修改时间
    CvPatch->>Output: 插入 /cv/ 的 url 条目
    CvPatch-->>Build: 完成站点地图补丁
```

**图表来源**
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)

**章节来源**
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)

### seo-per-page-meta.js 的 per-page 元数据回填
`seo-per-page-meta.js` 是一个构建后修补脚本，负责解决 Aurora 主题 SPA 外壳下全站共用默认 meta 的问题。其核心行为如下：

| 目标 | 行为 |
|---|---|
| `<title>` | 若不存在则插入；文章页使用“文章标题 | 站点标题”，聚合页和未知路由使用站点标题。 |
| `description` | 优先取页面 description，其次 excerpt，再截取内容前若干字符并清理 HTML 与实体。 |
| `canonical` | 始终替换为当前页面的绝对 URL。 |
| `og:url` | 始终替换为当前页面的绝对 URL。 |
| `og:title` | 与 `<title>` 一致。 |
| `og:description` | 与 description 一致。 |
| `og:type` | 文章类页面标记为 article。 |
| `og:image` | 若有封面或首图则写入。 |
| `twitter:title`、`twitter:description` | 与标题和描述一致。 |
| `article:published_time`、`article:modified_time` | 若有发布日期或更新时间则写入。 |

脚本还维护一个路由键映射，用于匹配文章、标签、分类和自定义页面。路由键会规范化为首尾斜杠、补齐 `index.html`，从而兼容 Hexo 内部路由表示。

```mermaid
flowchart TD
    Hook["after_generate 钩子"] --> LoadLocals["加载站点 locals<br/>posts/tags/categories/pages"]
    LoadLocals --> BuildMeta["构建路由键到元数据的映射"]
    BuildMeta --> ListRoutes["遍历 hexo.route.list()"]
    ListRoutes --> ReadHtml["读取 .html 流"]
    ReadHtml --> CheckHead{"是否存在 head 标签？"}
    CheckHead -->|否| NextRoute["跳过该路由"]
    CheckHead -->|是| ComputeSelf["计算 self URL"]
    ComputeSelf --> ReplaceCanonical["替换 canonical 与 og:url"]
    ReplaceCanonical --> LookupMeta{"是否匹配已知页面？"}
    LookupMeta -->|是| FillMeta["填充 title、description、OG、Twitter、文章时间"]
    LookupMeta -->|否| MinimalMeta["仅设置 title 与 canonical"]
    FillMeta --> SetRoute["写回 hexo.route"]
    MinimalMeta --> SetRoute
    SetRoute --> NextRoute
```

**图表来源**
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

**章节来源**
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

### robots.txt 规则
robots 配置位于 `_config.yml`，由 `hexo-generator-robotstxt` 生成。规则含义如下：

| 规则类型 | 值 | 含义 |
|---|---|---|
| 用户代理 | `*` | 对所有爬虫生效。 |
| allow | `/` | 允许抓取站点根路径，即首页。 |
| disallow | `/api/` | 禁止抓取 API 目录。 |
| disallow | `/static/` | 禁止抓取静态资源目录。 |
| sitemap | `https://mikeah2011.github.io/sitemap.xml` | 告诉搜索引擎标准站点地图位置。 |
| sitemap | `https://mikeah2011.github.io/baidusitemap.xml` | 告诉搜索引擎百度站点地图位置。 |

该配置确保搜索引擎可以访问首页和内容页面，同时排除内部接口和静态资源目录。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

### Atom/RSS 订阅与社交平台抓取差异
订阅方面，站点同时启用 Atom 和 RSS2，路径分别为 `atom.xml` 与 `rss.xml`，每条订阅最多包含 20 条内容，并包含正文。

社交平台抓取与搜索引擎抓取存在明显差异：
- 搜索引擎初次抓取可能直接读取 HTML，此时 `<title>`、`description`、`canonical`、Open Graph 等服务端元数据非常重要。
- 社交平台分享预览通常也会抓取 URL 并解析 OG/Twitter 标签；如果页面缺少服务端标题和描述，预览可能为空或显示默认站点信息。
- 如果页面依赖客户端 JavaScript 动态设置标题或 OG 标签，那么不执行 JS 的爬虫可能看到不完整信息。这也是 `seo-per-page-meta.js` 选择在 `after_generate` 阶段直接修补 HTML 的原因。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

## 依赖关系分析
站点 SEO 相关依赖集中在 `package.json`：

```mermaid
graph LR
    Hexo["hexo"] --> GeneratorIndex["hexo-generator-index"]
    Hexo --> GeneratorCategory["hexo-generator-category"]
    Hexo --> GeneratorTag["hexo-generator-tag"]
    Hexo --> GeneratorArchive["hexo-generator-archive"]
    Hexo --> RendererEjs["hexo-renderer-ejs"]
    Hexo --> RendererMarked["hexo-renderer-marked"]
    Hexo --> RendererStylus["hexo-renderer-stylus"]
    Hexo --> Server["hexo-server"]
    Hexo --> Wordcount["hexo-wordcount"]
    Hexo --> Yaml["hexo-yam"]
    Hexo --> PluginAurora["hexo-plugin-aurora"]

    Hexo --> GeneratorSitemap["hexo-generator-sitemap"]
    Hexo --> GeneratorBaiduSitemap["hexo-generator-baidu-sitemap"]
    Hexo --> GeneratorFeed["hexo-generator-feed"]
    Hexo --> GeneratorRobotstxt["hexo-generator-robotstxt"]
    Hexo --> FilterNofollow["hexo-filter-nofollow"]
```

**图表来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 性能与构建特性
- `seo-per-page-meta.js` 在 `after_generate` 阶段运行，此时 HTML 压缩已经完成。脚本注释明确指出，HTML 压缩挂在 `after_render:html`，早于 `after_generate`，因此脚本按压缩形态匹配属性。
- 脚本逐路由读取 `.html` 流并写回，对大型站点会产生较多 I/O 和字符串替换开销，但这是换取 SEO 正确性的必要代价。
- 简历站点地图补丁仅在 `sitemap.xml` 和 `baidusitemap.xml` 尚未包含 `/cv/` 时执行，避免重复补丁。
- 站点同时启用分类、标签、归档、索引生成器和 Aurora 主题，整体产物规模较大，SEO 修补脚本需要在构建流水线中可靠运行。

**章节来源**
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 常见问题排查

### canonical 全部指向首页
**现象**：多个文章页面在浏览器开发者工具或源码查看器中显示 `<link rel="canonical">` 指向首页。

**原因**：
- 主题模板中的 canonical 未根据页面动态生成。
- `seo-per-page-meta.js` 未被执行，或执行时机晚于 HTML 压缩导致匹配失败。
- 页面路由不在 Hexo 生成的 `.html` 列表中。

**排查步骤**：
1. 确认 `_config.yml` 中 permalink 为 `/post/:name/`。
2. 检查 `scripts/seo-per-page-meta.js` 是否在构建后执行。
3. 查看任意文章页源码，确认 `<head>` 中存在当前文章的 canonical URL。
4. 对比文章 URL 与 canonical URL 是否一致。
5. 如果使用了缓存或 CDN，请清除缓存后再检查。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

### html lang="en" 与语言不一致
**现象**：页面语言标签为英文，但站点内容和语言配置为中文。

**原因**：
- 主题或模板硬编码了 `lang="en"`。
- 站点级语言配置为 `zh-CN`，但模板未使用配置。
- 多语言站点未正确区分不同语言的 canonical 和 OG 标签。

**排查步骤**：
1. 检查 `_config.yml` 中 `language` 是否为 `zh-CN`。
2. 检查 Aurora 主题配置 `_config.aurora.yml` 中的 `site.language`。
3. 搜索模板中的 `lang=` 或 `html lang`，确认是否被硬编码。
4. 检查多语言页面是否各自设置了正确的 `hreflang`、canonical 和 OG 标签。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [_config.aurora.yml:1-490](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L490)

### sitemap URL 与产物不一致
**现象**：robots 或站点地图引用了错误的 URL，或 `/cv/` 页面未出现在站点地图中。

**原因**：
- 部署域名与 `_config.yml` 中 `url` 不一致。
- `skip_render` 跳过了某些页面，导致它们不进入默认站点地图。
- 站点地图补丁脚本未执行或未成功写入。

**排查步骤**：
1. 检查 `_config.yml` 中 `url` 是否为 `https://mikeah2011.github.io`。
2. 检查 `robots.txt` 中的 sitemap 地址是否与部署域名一致。
3. 检查 `sitemap.xml` 是否包含 `/cv/index.html`、`/cv/resume.html`、`/cv/deck.html`。
4. 检查 `baidusitemap.xml` 是否同样包含 `/cv/` 页面。
5. 重新执行构建并查看日志中是否有 SEO 修补输出。

**章节来源**
- [_config.yml:1-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L234)
- [scripts/sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

### 社交媒体分享预览空白或标题不正确
**现象**：复制链接到微信、微博、知乎等平台时，分享预览没有标题、描述或封面图片。

**原因**：
- 页面缺少服务端 `<title>`、`description`、`og:title`、`og:description`、`og:image`。
- 社交平台爬虫无法执行 JavaScript，看不到客户端动态设置的元数据。
- 封面图片地址无效或不可跨域访问。

**排查步骤**：
1. 查看页面源码，确认 `<head>` 中有完整的 OG 和 Twitter 标签。
2. 使用各平台的分享调试工具检查预览。
3. 确认 `og:image` 指向有效的 HTTPS 图片地址。
4. 检查 `seo-per-page-meta.js` 是否正确提取了文章封面。
5. 如图片来自第三方 CDN，确认其支持跨域访问。

**章节来源**
- [scripts/seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

## 验证清单

### Google Search Console
- 添加站点属性并验证所有权。
- 提交 `sitemap.xml`。
- 使用“网址检查”功能抽查文章 URL，确认：
  - 页面可索引。
  - canonical 指向自身。
  - 标题和描述符合预期。
  - 移动端可用性与富媒体结果正常。

### 百度搜索资源平台
- 添加站点并验证。
- 提交 `sitemap.xml` 和 `baidusitemap.xml`。
- 使用“资源提交”或“抓虫检测”抽查文章 URL。
- 重点检查 `/cv/` 页面是否被收录。

### 社交平台分享预览测试
- 在微信、微博、知乎、掘金等平台粘贴文章链接。
- 检查预览标题、描述、封面图片。
- 如预览异常，优先检查服务端 OG 标签是否齐全。

### 通用技术检查
- 使用浏览器开发者工具的“网络”面板抓取页面源码。
- 检查 `<title>`、`<meta name="description">`、`<link rel="canonical">`。
- 检查 `<meta property="og:*">` 和 `<meta name="twitter:*">`。
- 检查 `robots.txt` 是否允许首页并禁止 `/api/`、`/static/`。
- 检查 `sitemap.xml` 和 `baidusitemap.xml` 是否包含期望页面。

## 结论
该站点的 SEO 方案以 Hexo 构建系统为基础，结合 Aurora 主题、站点地图生成器、订阅生成器和 robots 生成器，并通过两个自定义脚本弥补主题和构建过程中的缺口：
- `seo-per-page-meta.js` 解决 SPA 外壳导致的 canonical 全部指向首页、标题缺失、OG 标签不完整等问题。
- `sitemap-cv.js` 解决 `skip_render` 页面不被站点地图收录的问题。
- `_config.yml` 统一了 permalink、站点地图、订阅、robots 和百度站点地图的配置。

要维持长期 SEO 健康，应确保：
- permalink 与 canonical 保持一致。
- 所有可索引页面都有独立标题和描述。
- 站点地图与实际产物一致。
- 社交平台分享预览经过实际测试。
- 部署域名、robots 规则和 CDN 缓存不会掩盖 SEO 问题。