# 每页 SEO Meta 回填

**本文引用的文件**

- [scripts/seo-per-page-meta.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)

## 目录
1. [简介](#简介)
2. [项目结构中的位置](#项目结构中的位置)
3. [核心组件分析](#核心组件分析)
4. [架构总览](#架构总览)
5. [详细处理流程](#详细处理流程)
6. [依赖关系分析](#依赖关系分析)
7. [性能影响](#性能影响)
8. [故障排查](#故障排查)
9. [结论](#结论)

## 简介
`scripts/seo-per-page-meta.js` 是一个 Hexo `after_generate` 阶段的构建期脚本，负责遍历最终输出目录 `public/**` 下的所有 HTML 路由，为每个页面回填属于它自己的搜索引擎与社交平台预览元数据。其核心目标包括：

- 回填 `<title>` 与 `<meta name="description">`。
- 将所有页面的 canonical 链接改为自指 URL，避免首页被误判为权威地址。
- 回填 Open Graph 标签（`og:title`、`og:description`、`og:image`、`og:type`、`og:url`）和 Twitter Card 相关标签。
- 对文章回填 `article:published_time` 与 `article:modified_time`。
- 通过 `skip_render` 配置区分主站内容与原样输出的独立子站，并在排查时注意这类页面可能不受模板引擎直接控制。

该脚本运行在优先级 `15` 的 `after_generate` 钩子上，这意味着它在所有生成器完成之后执行，此时 `hexo.route.list()` 已经暴露了最终 HTML 路由集合。

**章节来源**
- [scripts/seo-per-page-meta.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L30)
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)

## 项目结构中的位置
该脚本位于仓库根目录下的 `scripts/` 目录，是站点构建逻辑的一部分，而不是主题模板或运行时前端代码。它与以下文件协作：

| 文件 | 角色 |
|---|---|
| `scripts/seo-per-page-meta.js` | 按路由回填每页 SEO meta 的核心实现 |
| `_config.yml` | 定义站点基础信息、`skip_render` 白名单、robots.txt 规则等 |
| `source/cv/README.md` | 说明简历子站使用 `skip_render` 原样输出 |
| `scripts/sitemap-cv.js` | 补充 `skip_render` 页面到 sitemap，说明为何需要额外处理 |

```mermaid
graph TB
    Config["站点配置<br/>_config.yml"] --> Script["SEO 回填脚本<br/>scripts/seo-per-page-meta.js"]
    Script --> Routes["Hexo 路由表<br/>hexo.route.list()"]
    Script --> Public["最终产物 public/**"]
    Script --> SkipRender["skip_render 白名单<br/>cv/english/interview/assets"]
```

**图示来源**
- [scripts/seo-per-page-meta.js:38-75](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L75)
- [_config.yml:41-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L41-L46)

**章节来源**
- [scripts/seo-per-page-meta.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L30)
- [_config.yml:41-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L41-L46)
- [source/cv/README.md:5-6](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L5-L6)
- [scripts/sitemap-cv.js:8-9](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L8-L9)

## 核心组件分析

### 过滤器注册与执行时机
脚本通过 `hexo.extend.filter.register('after_generate', ...)` 注册异步处理器，并传入优先级 `15`。`after_generate` 是所有生成器完成后的阶段，适合操作最终生成的 HTML；而 `after_render:html` 阶段更早，常用于压缩 HTML，因此脚本注释明确指出这里拿到的已经是压缩后的 HTML，正则匹配必须按压缩形态工作。

```mermaid
flowchart TD
    Start(["构建开始"]) --> Generate["生成器执行<br/>posts/tags/categories/pages"]
    Generate --> Compress["HTML 压缩<br/>after_render:html"]
    Compress --> AfterGenerate["after_generate 阶段<br/>优先级 15"]
    AfterGenerate --> SeoScript["seo-per-page-meta.js 执行"]
    SeoScript --> End(["写入 public/**"])
```

**图示来源**
- [scripts/seo-per-page-meta.js:18-27](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L18-L27)
- [scripts/seo-per-page-meta.js:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L45)

**章节来源**
- [scripts/seo-per-page-meta.js:18-27](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L18-L27)
- [scripts/seo-per-page-meta.js:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L45)

### 路由键映射
脚本内部维护一个 `routeKey` 函数，把页面路径统一为 Hexo 路由键：

- 去除前导斜杠与尾随斜杠。
- 空路径映射为 `index.html`。
- 不以 `.html` 结尾的路径补上 `/index.html`。

随后脚本用 `meta` 这个 `Map` 把“路由键 → 页面元数据”缓存起来，避免重复计算。

| 输入类型 | 路由键行为 | 用途 |
|---|---|---|
| 文章 | `post.path` | 取标题、描述、封面、发布时间 |
| 标签 | `tag.path` | 生成“标签：名称 + 数量”描述 |
| 分类 | `cat.path` | 生成“分类：名称 + 数量”描述 |
| 自定义页 | `page.path` 与 `page/${path}` | 兼容 Aurora SPA 发布到 `/page/` 的行为 |

**章节来源**
- [scripts/seo-per-page-meta.js:38-75](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L75)

### 描述文本提取策略
`toDesc` 函数从多个候选源中选择描述：

1. 优先使用 `page.description`。
2. 其次使用 `page.excerpt`。
3. 最后截取 `page.content` 的前 4000 字符。
4. 对所有候选执行去标签、转义实体清理、空白规范化与截断。
5. 最大长度限制为 `DESC_MAX = 155`，超出则截断并追加省略号。
6. 如果所有候选都为空，回退到站点级 `hexo.config.description`。

这种策略保证大多数文章都有可读描述，但不会过长影响搜索引擎摘要展示。

**章节来源**
- [scripts/seo-per-page-meta.js:47-65](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L47-L65)

### Canonical 自指策略
canonical 的处理有两个层次：

1. **有对应元数据的页面**：canonical 指向当前路由的绝对 URL。
2. **没有对应元数据的页面**：仍然改写 canonical 为自指，但不回填 title、description、OG 等完整元数据。

这样做的意义是：即使某个路由无法匹配具体文章内容，也不能继续把权威地址留给首页。否则搜索引擎会把该路由视为首页副本，导致内容合并、索引丢失。

此外，脚本还会同步更新 `og:url`，使其与 canonical 保持一致。

**章节来源**
- [scripts/seo-per-page-meta.js:146-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L146-L181)

### OG 标签与社交平台预览
Open Graph 标签直接影响社交平台分享时的预览效果：

| 标签 | 作用 |
|---|---|
| `og:title` | 分享标题 |
| `og:description` | 分享描述 |
| `og:image` | 分享缩略图 |
| `og:type` | 内容类型，如 `article` |
| `og:url` | 规范 URL |
| `twitter:title` / `twitter:description` | Twitter Card 兼容 |

如果没有这些标签，社交平台抓取器通常只能看到默认站点标题或缺少图片与描述的空白预览。脚本为文章使用 `article` 类型，并优先取 `post.cover`，其次取 `post.photos[0]`。

**章节来源**
- [scripts/seo-per-page-meta.js:155-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L155-L170)

### robots.txt 与 `/api/`、`/static/`
`_config.yml` 中通过 robotstxt 插件声明：

- 允许根路径 `/`。
- 禁止抓取 `/api/` 与 `/static/`。
- 同时提供 `sitemap.xml` 与 `baidusitemap.xml` 的位置。

这与 per-page meta 的关系是：

- per-page meta 主要作用于最终 HTML 的语义与社交预览。
- robots.txt 控制爬虫是否允许访问某些路径。
- `/api/` 通常是 JSON 接口，不应作为普通网页索引。
- `/static/` 通常是静态资源目录，也不应被当作可索引页面。

```mermaid
flowchart TD
    Crawler["搜索引擎或社交平台爬虫"] --> Robots["robots.txt<br/>禁止 /api/ 与 /static/"]
    Crawler --> Html["HTML 页面"]
    Html --> Canonical["canonical 自指"]
    Html --> Og["OG 标签决定预览"]
    Robots --> Api["/api/ 不被抓取"]
    Robots --> Static["/static/ 不被抓取"]
```

**图示来源**
- [_config.yml:172-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L172-L181)
- [scripts/seo-per-page-meta.js:146-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L146-L170)

**章节来源**
- [_config.yml:172-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L172-L181)
- [scripts/seo-per-page-meta.js:146-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L146-L170)

## 架构总览

```mermaid
sequenceDiagram
    participant Hexo as "Hexo 构建系统"
    participant Filter as "after_generate 过滤器"
    participant Route as "路由表 hexo.route"
    participant Seo as "SEO 回填脚本"
    participant Output as "public/** HTML"

    Hexo->>Filter: 触发 after_generate
    Filter->>Seo: 调用优先级 15 的处理器
    Seo->>Route: 列出所有 .html 路由
    loop 遍历每个 HTML
        Seo->>Route: 读取路由流
        Route-->>Seo: HTML 文本
        Seo->>Seo: 解析路由键与元数据
        Seo->>Output: 写回修改后的 HTML
    end
    Seo-->>Filter: 记录已处理页面数
```

**图示来源**
- [scripts/seo-per-page-meta.js:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L45)
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)

## 详细处理流程

### 元数据构建阶段
脚本首先从 `hexo.locals` 中获取 posts、tags、categories、pages，并为每个类型构建元数据条目。

```mermaid
flowchart TD
    Locals["hexo.locals"] --> Posts["posts"]
    Locals --> Tags["tags"]
    Locals --> Categories["categories"]
    Locals --> Pages["pages"]
    Posts --> MetaMap["meta Map"]
    Tags --> MetaMap
    Categories --> MetaMap
    Pages --> MetaMap
```

**图示来源**
- [scripts/seo-per-page-meta.js:67-103](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L67-L103)

**章节来源**
- [scripts/seo-per-page-meta.js:67-103](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L67-L103)

### HTML 改写阶段
对每个以 `.html` 结尾的路由：

1. 读取流式 HTML。
2. 若没有 `<head>`，跳过该路由。
3. 计算当前路由的绝对 URL。
4. 始终改写 canonical 与 og:url。
5. 如果能找到对应元数据条目，回填 title、description、OG、Twitter、文章时间。
6. 如果找不到条目，只回填站点级 title 并仅修正 canonical。
7. 将修改后的 HTML 重新写回路由。

```mermaid
flowchart TD
    Start(["遍历路由"]) --> CheckHtml{"路径以 .html 结尾？"}
    CheckHtml -->|否| Next["跳过"]
    CheckHtml -->|是| Read["读取 HTML 流"]
    Read --> HasHead{"包含 <head>？"}
    HasHead -->|否| Next
    HasHead -->|是| SelfUrl["计算自指 URL"]
    SelfUrl --> EntryFound{"找到对应元数据？"}
    EntryFound -->|是| FillMeta["回填 title/description/OG/Twitter/时间"]
    EntryFound -->|否| CanonicalOnly["仅回填站点标题与 canonical"]
    FillMeta --> Write["写回路由"]
    CanonicalOnly --> Write
    Write --> Next
    Next --> End(["结束"])
```

**图示来源**
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)

**章节来源**
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)

## 依赖关系分析

### 外部依赖
脚本仅使用 Node.js 标准库中的 `stream/consumers.text` 将流读成字符串，没有引入第三方包。这降低了构建依赖风险。

### 内部依赖
- 依赖 Hexo API：`hexo.extend.filter`、`hexo.log`、`hexo.config`、`hexo.locals`、`hexo.route`。
- 依赖 `_config.yml` 中的站点 URL、标题、描述、skip_render 策略。
- 与主题模板间接耦合：脚本假设 HTML 中存在 `<head>`、`<title>`、`<meta name="description">`、`<link rel="canonical">`、OG/Twitter 标签等结构。

```mermaid
graph LR
    NodeStream["Node.js stream/consumers"] --> Script
    HexoApi["Hexo API"] --> Script
    Config["_config.yml"] --> Script
    TemplateAssumptions["主题 HTML 结构假设"] --> Script
```

**图示来源**
- [scripts/seo-per-page-meta.js:1-3](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L3)
- [scripts/seo-per-page-meta.js:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L45)
- [_config.yml:172-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L172-L181)

**章节来源**
- [scripts/seo-per-page-meta.js:1-3](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L3)
- [_config.yml:172-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L172-L181)

## 性能影响

### 时间复杂度
- 路由遍历：O(R)，R 为最终 HTML 路由数量。
- 每个路由至少一次流读取和一次字符串扫描。
- 正则替换次数取决于 HTML 中已有的 meta 标签数量，通常很小。
- 整体时间复杂度近似 O(R × H)，H 为单页 HTML 大小。

### 空间复杂度
- `meta` Map 存储所有文章的元数据，规模与文章、标签、分类、自定义页数量线性相关。
- 每个路由在内存中暂存整段 HTML，峰值与最大单页大小成正比。

### 实际影响
- 对于小型站点，影响可以忽略。
- 对于大型站点（例如文档站点或博客站点拥有大量文章），需要考虑：
  - 单个 HTML 体积过大时会增加内存占用。
  - 压缩后的 HTML 虽然更小，但仍需完整加载到内存。
  - 如果未来引入分页列表页或超大聚合页，建议评估是否需要流式分块处理。

**章节来源**
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)

## 故障排查

### 问题一：per-page meta 未生效

#### 检查 1：确认过滤器优先级
脚本注册的优先级是 `15`。如果其他 `after_generate` 过滤器覆盖了 `hexo.route.set` 的结果，可能导致回填被覆盖。排查时应：

- 检查是否还有其他 `after_generate` 过滤器修改 HTML。
- 必要时调整优先级顺序，确保 SEO 回填是较晚执行的步骤。

**章节来源**
- [scripts/seo-per-page-meta.js:38-45](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L38-L45)

#### 检查 2：HTML 结构变更导致选择器失效
脚本基于正则匹配现有标签，例如：

- `<head>`
- `<title>`
- `<meta name="description">`
- `<link rel="canonical">`
- `<meta property="og:title">`
- `<meta property="og:description">`
- `<meta property="og:image">`
- `<meta property="og:type">`
- `<meta property="og:url">`
- `<meta name="twitter:title">`
- `<meta name="twitter:description">`

如果主题模板删除了 `<head>`、改变了属性名、大小写、换行或属性顺序，正则可能匹配失败。排查时应：

- 查看最终 `public/**` 下的 HTML 源码。
- 确认是否存在上述标签。
- 如果主题模板发生变化，需要同步验证脚本的正则是否仍能匹配压缩后的 HTML。

**章节来源**
- [scripts/seo-per-page-meta.js:146-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L146-L170)

#### 检查 3：`skip_render` 页面遗漏
`_config.yml` 中配置的 `skip_render` 目录包括：

- `assets/**`
- `cv/**`
- `english/**`
- `interview/**`

这些目录的内容绕过 Hexo 模板渲染，直接原样输出。因此：

- 它们可能没有由主题模板生成的标准 meta 标签。
- 它们的 canonical 可能一开始就错误指向首页。
- 脚本仍会尝试改写 canonical，但如果 HTML 中没有 `<head>`，脚本会直接跳过该路由。
- 对于简历子站等独立静态页，应确保其自身 HTML 中包含 `<head>` 与 canonical。

**章节来源**
- [_config.yml:41-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L41-L46)
- [source/cv/README.md:5-6](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L5-L6)
- [scripts/seo-per-page-meta.js:140-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L140-L145)

### 问题二：canonical 仍指向首页

可能原因：

1. 页面没有 canonical 标签，但也没有 `<head>`，导致脚本跳过。
2. 主题模板动态生成 canonical，且格式与正则不匹配。
3. 其他 `after_generate` 过滤器在 SEO 回填之后再次覆盖路由。

修复建议：

- 确保页面存在 `<head>`。
- 检查 canonical 的 HTML 格式是否与脚本正则一致。
- 确认 SEO 回填不是最后一个修改 HTML 的步骤。

**章节来源**
- [scripts/seo-per-page-meta.js:140-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L140-L181)

### 问题三：社交平台预览无标题或无图片

可能原因：

1. OG 标签被主题模板移除或未生成。
2. 文章缺少封面，且 `post.photos` 为空。
3. OG 图片路径不可公开访问。
4. 社交平台缓存了旧版页面。

修复建议：

- 检查 `og:title`、`og:description`、`og:image` 是否出现在最终 HTML。
- 为文章设置封面或首图。
- 验证 OG 图片 URL 可直接访问。
- 使用平台提供的预览调试工具刷新缓存。

**章节来源**
- [scripts/seo-per-page-meta.js:155-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L155-L170)

## 回填前后对比

由于本文件要求不提供具体代码内容，下面以结构化方式说明典型变化。

### 回填前常见状态
- 多个文章共享同一个 canonical，可能指向首页。
- `<title>` 缺失或由客户端 JavaScript 设置，静态抓取器看不到。
- `<meta name="description">` 缺失或为站点级默认值。
- OG 标签缺失或为站点级默认值。
- 社交平台分享时显示通用标题、无图片或无描述。

### 回填后预期状态
- 每个文章的 canonical 指向自身 URL。
- `<title>` 包含文章标题与站点标题。
- `<meta name="description">` 包含文章摘要。
- `og:title`、`og:description`、`og:image`、`og:type`、`og:url` 与文章内容一致。
- 社交平台分享预览显示正确标题、描述和图片。

### 对比维度表

| 维度 | 回填前 | 回填后 |
|---|---|---|
| canonical | 可能全部指向首页 | 每个页面自指 |
| title | 可能缺失或客户端设置 | 服务端可见 |
| description | 可能缺失 | 来自 description/excerpt/content |
| OG 标题 | 可能缺失或站点级 | 文章级标题 |
| OG 描述 | 可能缺失或站点级 | 文章级描述 |
| OG 图片 | 可能缺失 | 优先封面或首图 |
| 社交平台预览 | 可能空白或不准确 | 更准确 |

[本节为概念性对比说明，不直接分析具体代码片段，因此不附加章节来源]

## 结论
`scripts/seo-per-page-meta.js` 是解决 SPA 站点 SEO 元数据缺失的关键构建期补丁。它通过 `after_generate` 阶段直接操作最终 HTML，弥补了主题模板无法为每个路由生成独立元数据的缺陷。其核心价值在于：

- 让 canonical 回归语义正确的自指链接，避免首页被误判为权威地址。
- 让搜索引擎抓取器看到标题与描述。
- 让社交平台预览获得有意义的标题、描述和图片。
- 在不侵入主题模板的前提下，把 SEO 逻辑保留在版本库中，便于审查与维护。

长期维护建议：

- 每次主题模板改动后，验证 `<head>`、canonical、OG、Twitter 标签是否仍存在。
- 新增 `skip_render` 子站时，检查其 HTML 是否包含必要结构。
- 关注 robots.txt 与 per-page meta 的配合，避免把不应索引的路径混入 SEO 优化范围。
- 对超大规模站点评估内存与 I/O 压力，必要时考虑分批处理或增量构建支持。

**章节来源**
- [scripts/seo-per-page-meta.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L30)
- [scripts/seo-per-page-meta.js:133-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L133-L181)
- [_config.yml:41-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L41-L46)
- [_config.yml:172-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L172-L181)