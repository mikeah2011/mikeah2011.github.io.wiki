# 构建脚本（scripts/）

**本文引用的文件**

- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)
- [postinstall-patch-aurora.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js)
- [patch-categories-chunk.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js)
- [restore-hexo-generators.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js)
- [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)
- [seo-per-page-meta.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js)
- [generate-sbs-pages.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js)

## 目录

1. [引言](#引言)
2. [项目结构与职责分类](#项目结构与职责分类)
3. [生命周期与执行时机](#生命周期与执行时机)
4. [核心脚本详解](#核心脚本详解)
5. [依赖与产物关系图](#依赖与产物关系图)
6. [性能与可维护性考量](#性能与可维护性考量)
7. [故障排查指南](#故障排查指南)
8. [结论](#结论)

## 引言

`scripts/` 目录是 Hexo 站点 Aurora 主题站点的构建期增强层。它没有 fork 上游 `hexo-plugin-aurora` 或 `hexo-theme-aurora`，而是通过 **npm postinstall 补丁 + Hexo 过滤器钩子 + 构建后文件改写** 的方式，把站点所需的分类导航、Sitemap 补全、SEO 元信息回填和英语词汇页生成能力接入到现有构建流程中。

本文按职责对以下脚本进行分类说明：

| 脚本 | 主要职责 | 关键输出 |
|---|---|---|
| `postinstall-patch-aurora.js` | 安装依赖后修补 Aurora 插件与主题的缺陷 | 修改 `node_modules/` 下的 Aurora 源码 |
| `patch-categories-chunk.js` | 为分类聚合页面注入前端渲染逻辑 | `public/static/js/categories.js` 及所有 `index.html` |
| `restore-hexo-generators.js` | 恢复被 Aurora 删除的 tag / category generator | 让 Hexo 正常生成 `/tags/`、`/categories/` |
| `sitemap-cv.js` | 把 CV 相关页面补入 sitemap 和百度 sitemap | 内存中的 sitemap XML 内容 |
| `seo-per-page-meta.js` | 给每个 HTML 写入独立标题、描述、canonical、Open Graph | 重写后的 HTML 流 |
| `sitemap-page-paths.js` | 校验 sitemap URL 与实际产物一致性 | 构建警告 |
| `generate-sbs-pages.js` | 从外部 YAML 生成英语 Side-by-Side 词汇页 | `source/english/side-by-side-1/lesson-*` |

注意：仓库当前 `package.json` 只显式注册了 `postinstall` 和 `build`；`before_generate`、`after_generate` 由脚本自身通过 `hexo.extend.filter.register` 注册，而 `sitemap-page-paths.js` 在当前仓库中未被任何脚本引用，属于待接入的安全网。

**章节来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [README.md:86-90](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L86-L90)
- [README.md:116-129](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L116-L129)

## 项目结构与职责分类

`scripts/` 内的脚本可按执行阶段划分为三类：

```mermaid
flowchart TD
    A["npm install"] --> B["postinstall<br/>postinstall-patch-aurora.js"]
    B --> C["hexo generate"]
    C --> D["before_generate<br/>restore-hexo-generators.js"]
    C --> E["Hexo 生成 public/ 产物"]
    E --> F["after_generate<br/>sitemap-cv.js"]
    F --> G["after_generate<br/>seo-per-page-meta.js"]
    G --> H["after_generate<br/>sitemap-page-paths.js"]
    C --> I["构建完成<br/>patch-categories-chunk.js"]
```

**图表来源**
- [package.json:5-12](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L5-L12)
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

### 第一类：依赖安装期补丁

- **脚本**：`postinstall-patch-aurora.js`
- **触发时机**：`npm install` / `npm ci` 结束后自动执行
- **作用域**：`node_modules/hexo-plugin-aurora/` 与 `node_modules/hexo-theme-aurora/`
- **设计策略**：不 fork 上游，而是在每次安装依赖后重新打补丁。这样可以兼容上游版本升级，同时避免把主题源码长期留在版本库中失去审查。

### 第二类：Hexo 构建期过滤器

- **脚本**：`restore-hexo-generators.js`、`sitemap-cv.js`、`seo-per-page-meta.js`、`sitemap-page-paths.js`
- **触发时机**：由脚本在 `before_generate` 或 `after_generate` 钩子上注册
- **作用域**：Hexo 内部对象 `hexo`、`hexo.config`、`hexo.source_dir`、`hexo.route`、`hexo.extend.generator.store`
- **特点**：直接操作已生成的 HTML/Sitemap 流，而不是修改模板。

### 第三类：构建后文件改写

- **脚本**：`patch-categories-chunk.js`
- **触发时机**：`npm run build` 或 `npm run build:full` 末尾
- **作用域**：`public/` 静态输出目录
- **目的**：在不改动 Aurora 主 JS bundle 的前提下，追加分类页面的前端渲染逻辑。

### 第四类：独立资源生成器

- **脚本**：`generate-sbs-pages.js`
- **触发时机**：未绑定 npm script，需手动运行
- **作用域**：`source/english/side-by-side-1/` 与外部 YAML 数据源
- **用途**：根据词汇表生成英语单词学习页，属于内容生成工具，不参与常规站点构建。

**章节来源**
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

## 生命周期与执行时机

### npm 生命周期

| 生命周期 | 绑定的脚本 | 行为 |
|---|---|---|
| `postinstall` | `node scripts/postinstall-patch-aurora.js` | 修补 Aurora 插件与主题 |
| `build` | `hexo generate && node scripts/patch-categories-chunk.js` | 先构建，再注入分类脚本 |
| `build:full` | 同 `build`，但使用更大内存并启用增量构建 | 适合本地完整重建 |

**章节来源**
- [package.json:5-12](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L5-L12)

### Hexo 过滤器生命周期

```mermaid
sequenceDiagram
    participant Hook as "Hexo 钩子系统"
    participant Restore as "restore-hexo-generators.js"
    participant Build as "Hexo 生成器"
    participant SitemapCv as "sitemap-cv.js"
    participant SeoMeta as "seo-per-page-meta.js"
    
    Hook->>Restore: before_generate
    Restore->>Hook: register tag/category generator
    Hook->>Build: _runGenerators()
    Build-->>Hook: 生成 public/ 产物
    Hook->>SitemapCv: after_generate
    SitemapCv->>Hook: 写入 /cv/ 到 sitemap
    Hook->>SeoMeta: after_generate (优先级 15)
    SeoMeta->>Hook: 重写每个 HTML 的 meta
```

**图表来源**
- [restore-hexo-generators.js:35-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L35-L67)
- [sitemap-cv.js:9-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L9-L44)
- [seo-per-page-meta.js:27-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L27-L181)

### 钩子注册位置对比

| 脚本 | 钩子 | 优先级 | 是否已绑定 npm |
|---|---|---:|---:|
| `restore-hexo-generators.js` | `before_generate` | 默认 | 否，需在 Hexo 启动时加载 |
| `sitemap-cv.js` | `after_generate` | 默认 | 否，需在 Hexo 启动时加载 |
| `seo-per-page-meta.js` | `after_generate` | `15` | 否，需在 Hexo 启动时加载 |
| `sitemap-page-paths.js` | `after_generate` | 未在文档中显示 | 否，当前未被引用 |

**章节来源**
- [restore-hexo-generators.js:35-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L35-L67)
- [sitemap-cv.js:9-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L9-L44)
- [seo-per-page-meta.js:27-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L27-L181)

## 核心脚本详解

### postinstall-patch-aurora.js：Aurora 补丁

该脚本在 `npm install` 后执行，目标不是提供新功能，而是修复上游 Aurora 插件和主题中的若干问题。其核心补丁包括：

1. 在 Aurora 的 `defaultPages` 中加入 `Categories`，解决 `/categories` 返回 404。
2. 修正页面路径生成逻辑，不再硬编码 `toLowerCase()`，改为读取菜单配置。
3. 调整主题 JavaScript 中的菜单顺序，加入 `Categories`、`Project`、`Contact`、`MessageBoard` 等项。
4. 将旧路由 `/category` 重定向到 `/categories`。
5. 修复 `SiteGenerator` 中的早期返回和 `themePack.version` 访问。
6. 修复百度 sitemap 的双斜杠问题。
7. 把搜索索引正文替换为“标题 + 标签 + 分类”，显著缩小搜索索引体积。
8. 把布局模板的 `lang="en"` 改为 `lang="zh-CN"`。

```mermaid
flowchart TD
    Start["npm install 完成"] --> CheckNodeModules["检查 node_modules 是否存在"]
    CheckNodeModules --> PatchIndex["修补 hexo-plugin-aurora/index.js"]
    CheckNodeModules --> PatchThemeJs["修补 hexo-theme-aurora 菜单 JS"]
    CheckNodeModules --> PatchSite["修补 site.js 的 SiteGenerator"]
    CheckNodeModules --> PatchBaidu["修补 baidusitemap.ejs"]
    CheckNodeModules --> PatchSearchMapper["修补搜索 mapper.js"]
    CheckNodeModules --> PatchLayout["修补 index.ejs 的 lang 属性"]
    PatchIndex --> Done["补丁完成"]
    PatchThemeJs --> Done
    PatchSite --> Done
    PatchBaidu --> Done
    PatchSearchMapper --> Done
    PatchLayout --> Done
```

**图表来源**
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

#### 关键交互

- **输入**：`node_modules/hexo-plugin-aurora/`、`node_modules/hexo-theme-aurora/`
- **输出**：原地改写这些模块的 JS/EJS 文件
- **幂等性**：多数补丁通过字符串匹配判断是否已打过补丁，避免重复覆盖
- **风险点**：如果上游包结构变化，正则匹配可能失败，导致补丁跳过

**章节来源**
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### patch-categories-chunk.js：分类聚合注入

该脚本在 `hexo generate` 完成后运行，负责把分类聚合页面的交互逻辑注入到站点中。它的策略是：

1. 生成独立的 `public/static/js/categories.js`，包含分类图标、颜色、描述、折叠展开、分页列表等前端逻辑。
2. 递归扫描 `public/` 下所有 `index.html`。
3. 在每个 HTML 的 `</body>` 前注入 `<script src="/static/js/categories.js"></script>`。
4. 跳过 `public/cv/` 等静态目录，避免污染非 Aurora SPA 页面。

```mermaid
flowchart TD
    A["构建完成"] --> B["写入 categories.js"]
    B --> C["递归查找 public/ 下的 index.html"]
    C --> D{"是否包含 categories.js？"}
    D -->|否| E["注入 script 标签"]
    D -->|是| F["跳过"]
    E --> G["统计注入数量"]
    F --> G
    G --> H["结束"]
```

**图表来源**
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

#### 关键交互

- **输入**：`public/` 下的 HTML 产物
- **输出**：`public/static/js/categories.js` 及被注入的 HTML
- **运行时依赖**：`/api/categories.json`、`/api/categories/{slug}.json`
- **路由处理**：客户端将 `/category` 重定向到 `/categories`

**章节来源**
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

### restore-hexo-generators.js：Generator 恢复

Aurora 会删除 Hexo 默认的 `page`、`archive`、`category`、`tag`、`links` generator，假定这些路由由前端 API 渲染。但本仓库同时安装了 `hexo-generator-tag` 和 `hexo-generator-category`，插件加载顺序不稳定，可能导致两个 generator 都失效，从而产生大量 404。

该脚本在 `before_generate` 钩子中重新注册 `tag` 和 `category` generator，并：

- 跳过已经存在的同名 generator，避免重复注册。
- 捕获 `require` 异常，防止依赖缺失导致整个构建崩溃。
- 为 generator 配置提供兜底默认值。
- 保留 Aurora 对 `page`、`links`、`archive` 的删除策略。

```mermaid
flowchart TD
    A["before_generate 钩子"] --> B["遍历 RESTORE 列表"]
    B --> C{"是否已有同名 generator？"}
    C -->|是| D["跳过"]
    C -->|否| E["require 对应 generator 包"]
    E --> F{"require 成功？"}
    F -->|否| G["记录警告并跳过"]
    F -->|是| H["提供默认配置"]
    H --> I["注册 generator"]
    G --> J["继续下一个"]
    D --> J
    I --> J
```

**图表来源**
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

**章节来源**
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

### sitemap-cv.js：CV Sitemap 补入

`/cv/` 相关页面使用 `skip_render` 绕过 Hexo 模板引擎，因此不会进入普通 sitemap 生成器的收录范围。该脚本在 `after_generate` 钩子中直接读取已生成的 sitemap XML 流，并把 CV 页面条目插入到 `</urlset>` 之前。

它同时处理两类 sitemap：

| 类型 | 配置来源 | 是否带 changefreq/priority |
|---|---|---:|
| 标准 sitemap | `hexo.config.sitemap.path` | 是 |
| 百度 sitemap | `hexo.config.baidusitemap.path` | 否 |

```mermaid
flowchart TD
    A["after_generate"] --> B["读取 hexo.config.url"]
    B --> C["枚举 cv 页面"]
    C --> D["读取源文件 lastmod"]
    D --> E["查找 .xml 路由"]
    E --> F{"是否已包含 /cv/？"}
    F -->|是| G["跳过"]
    F -->|否| H["拼接 <url> 条目"]
    H --> I["替换 </urlset>"]
    I --> J["写回 hexo.route"]
```

**图表来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

**章节来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

### seo-per-page-meta.js：SEO 元信息回填

该脚本解决 Aurora SPA 的一个严重 SEO 问题：所有页面共用同一个静态布局外壳，导致数千个文章页共享相同的 canonical、og:title、description，甚至缺少 `<title>`。

脚本在 `after_generate` 钩子中以优先级 `15` 执行，对每个 `.html` 路由执行以下逻辑：

1. 建立“路由键 → 页面元信息”映射，来源包括 `posts`、`tags`、`categories`、`pages`。
2. 计算绝对 canonical URL，并对中文路径进行 `encodeURI`。
3. 对每个 HTML 注入或替换：
   - `<title>`
   - `<meta name="description">`
   - `<link rel="canonical">`
   - `<meta property="og:*">`
   - `<meta name="twitter:*">`
   - 文章发布时间与修改时间
4. 对于无法匹配具体内容的分页入口，至少保证 canonical 自指。

```mermaid
flowchart TD
    A["after_generate"] --> B["收集 posts/tags/categories/pages"]
    B --> C["构建 routeKey → meta 映射"]
    C --> D["遍历 hexo.route.list()"]
    D --> E{"是否以 .html 结尾？"}
    E -->|否| D
    E -->|是| F["读取 HTML 流"]
    F --> G{"是否包含 <head>？"}
    G -->|否| D
    G -->|H| H["计算 canonical"]
    H --> I{"是否有匹配 meta 条目？"}
    I -->|是| J["写入 title/description/og/twitter/article"]
    I -->|否| K["仅修正 canonical"]
    J --> L["写回 hexo.route"]
    K --> L
```

**图表来源**
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

**章节来源**
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

### sitemap-page-paths.js：Sitemap 一致性校验

该脚本是 sitemap URL 与实际产物的安全网。它会在 `after_generate` 阶段检查 sitemap 中每条 URL 是否能在 `public/` 中找到对应文件。虽然当前 `package.json` 中没有显式调用它，但 README 明确指出它是这类问题的安全网。

典型保护场景：

- Generator 产出 404。
- Aurora 删除了某个 generator。
- 自定义页面路径与 sitemap 不一致。
- 中文路径编码差异导致爬虫抓取失败。

**章节来源**
- [README.md:86-90](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L86-L90)
- [README.md:116-129](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L116-L129)

### generate-sbs-pages.js：英语页生成

该脚本从外部仓库的 YAML 文件中读取英语词汇课程数据，并为每个 lesson 生成一个独立的 `source/english/side-by-side-1/lesson-NN/index.html`。

核心功能：

- 解析 `/Users/michael/.../_data/side_by_side_1.yml`。
- 区分“核心词汇”和“专有名词”。
- 生成带有音频播放按钮、课程导航、进度条的静态页面。
- 复用站点样式和脚本资源。

```mermaid
flowchart TD
    A["读取 YAML"] --> B{"lessons 是否为空？"}
    B -->|是| C["输出警告并退出"]
    B -->|否| D["遍历 lessons"]
    D --> E["划分核心词汇与专有名词"]
    E --> F["生成 lesson 目录"]
    F --> G["渲染表格与导航"]
    G --> H["写入 index.html"]
```

**图表来源**
- [generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

**章节来源**
- [generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

## 依赖与产物关系图

```mermaid
graph TB
    subgraph "npm 依赖"
        NP["package.json"]
        HA["hexo-plugin-aurora"]
        HT["hexo-theme-aurora"]
        GT["hexo-generator-tag"]
        GC["hexo-generator-category"]
        SS["hexo-generator-sitemap"]
        BS["hexo-generator-baidu-sitemap"]
    end
    
    subgraph "scripts/"
        P1["postinstall-patch-aurora.js"]
        P2["patch-categories-chunk.js"]
        R["restore-hexo-generators.js"]
        S1["sitemap-cv.js"]
        S2["seo-per-page-meta.js"]
        SP["sitemap-page-paths.js"]
        G1["generate-sbs-pages.js"]
    end
    
    subgraph "文件系统"
        NM["node_modules/"]
        PUB["public/"]
        SRC["source/"]
        CV["source/cv/"]
    end
    
    NP --> P1
    P1 --> NM
    NP --> R
    NP --> S1
    NP --> S2
    NP --> SP
    R --> GT
    R --> GC
    S1 --> SS
    S1 --> BS
    P2 --> PUB
    S2 --> PUB
    G1 --> SRC
    CV --> S1
```

**图表来源**
- [package.json:13-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L13-L37)
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)
- [generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

## 性能与可维护性考量

### 为什么选择补丁而非 fork

Aurora 补丁脚本明确采用“每次安装依赖后重新打补丁”的策略，原因如下：

- 上游变更更容易追踪：补丁逻辑在仓库内可见，可 review。
- 降低维护成本：不需要维护一个完整的主题分支。
- 避免把主题源码混入版本库：减少 diff 噪音和合并冲突。
- 支持上游版本升级：只要补丁匹配规则仍有效，即可继续工作。

代价是：

- 每次 `npm install` 都会执行补丁逻辑。
- 上游包结构变化需要更新正则表达式。
- 补丁日志必须关注，否则可能静默跳过。

### 构建开销评估

`restore-hexo-generators.js` 的注释明确指出，补回 tag/category generator 的代价约为：

- 增加约 2 秒构建时间
- 增加约 2623 个文件
- 增加约 9MB 磁盘占用
- 换回 2537 个 URL 从 404 变为 200

### SEO 元信息回填的范围

`seo-per-page-meta.js` 遍历所有 `.html` 路由，对每个 HTML 执行流式读取和替换。这意味着：

- 站点越大，遍历次数越多。
- 压缩后的 HTML 会影响正则匹配形态。
- 无法匹配内容的路由也会获得 canonical 修正，避免错误指向首页。

**章节来源**
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

## 故障排查指南

### 1. npm postinstall 未执行或补丁未生效

**现象**

- `/categories` 返回 404。
- 导航菜单缺少分类。
- 搜索索引仍然包含正文。
- 百度 sitemap 出现双斜杠。

**排查步骤**

1. 确认使用的是 `npm install` 或 `npm ci`，而不是直接复制 `node_modules/`。
2. 查看 `npm install` 输出中是否出现 `Patched:` 或 `Skip Patch N:` 日志。
3. 检查 `node_modules/hexo-plugin-aurora/lib/generators/index.js` 是否仍包含原始字符串。
4. 检查 `node_modules/hexo-theme-aurora/source/static/js/` 下的 JS 文件是否已被改写。
5. 若上游包升级，可能需要更新 `postinstall-patch-aurora.js` 中的正则匹配。

**常见根因**

- 正则匹配不到上游代码形状。
- `node_modules/` 被缓存或预装。
- 使用了全局 Node 环境，依赖安装路径不同。

**章节来源**
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### 2. before_generate 钩子未触发

**现象**

- `/tags/` 和 `/categories/` 同时只有极少页面。
- 构建退出码为 0，但 sitemap 中包含大量 404。
- 构建结果在不同机器上不一致。

**排查步骤**

1. 确认 `restore-hexo-generators.js` 被 Hexo 作为插件加载。
2. 检查 Hexo 配置中是否禁用了 `before_generate`。
3. 查看构建日志中是否有 `[restore-generators]` 的 warn/debug 输出。
4. 确认 `hexo-generator-tag` 和 `hexo-generator-category` 存在于依赖中。

**常见根因**

- 脚本未被 Hexo 发现。
- 插件加载顺序早于 Aurora 删除 generator。
- 依赖包被意外移除。

**章节来源**
- [restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

### 3. after_generate 钩子未触发

**现象**

- sitemap 中没有 `/cv/` 页面。
- 所有文章的 canonical 都指向首页。
- og:title、description 全站一致。
- 无法定位 sitemap 中哪些 URL 实际不存在。

**排查步骤**

1. 确认 `sitemap-cv.js`、`seo-per-page-meta.js`、`sitemap-page-paths.js` 已被 Hexo 加载。
2. 检查 `hexo.config.sitemap.path` 与 `hexo.config.baidusitemap.path`。
3. 查看构建日志中 `[seo]` 或 sitemap 相关输出。
4. 临时关闭其他 `after_generate` 过滤器，观察是否被提前中断。

**常见根因**

- 脚本未注册为 Hexo 插件。
- 另一个过滤器抛出异常，阻止后续过滤器执行。
- sitemap 配置为空或格式不符合预期。

**章节来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)
- [seo-per-page-meta.js:1-181](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/seo-per-page-meta.js#L1-L181)

### 4. public 下产物缺失

**现象**

- `public/static/js/categories.js` 不存在。
- `public/index.html` 没有被注入分类脚本。
- 分类页面无法渲染。

**排查步骤**

1. 先执行 `hexo generate`，再执行 `node scripts/patch-categories-chunk.js`。
2. 检查 `public/` 是否在 `.gitignore` 中被忽略，确保部署时包含。
3. 检查 `public/cv/` 是否被脚本显式跳过。
4. 检查浏览器控制台是否出现 `/api/categories.json` 请求失败。

**常见根因**

- 只执行了 `hexo generate`，忘记追加 `patch-categories-chunk.js`。
- 使用了 `build:local` 但未加 `&& node scripts/patch-categories-chunk.js`。
- 部署环境清除了 `public/`，但没有重新构建。

**章节来源**
- [patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)
- [package.json:5-12](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L5-L12)

### 5. 正则匹配失败

**现象**

- 补丁脚本输出 `Skip Patch N`。
- Aurora 菜单未更新。
- 搜索索引内容未改变。
- 百度 sitemap 仍含双斜杠。

**排查步骤**

1. 打开对应 `node_modules` 文件，确认目标字符串仍存在。
2. 检查上游包版本是否与补丁假设一致。
3. 查看脚本输出的变量名或匹配片段。
4. 必要时在补丁脚本中添加更明确的诊断日志。

**常见根因**

- 上游 minified JS 变量名变化。
- 上游重构了正则匹配的目标字符串。
- 补丁被部分应用，导致后续匹配条件不再成立。

**章节来源**
- [postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### 6. 英语页未生成

**现象**

- `source/english/side-by-side-1/lesson-*` 目录为空。
- 终端输出 `Skip Side by Side page generation`。

**排查步骤**

1. 确认外部 YAML 路径存在且可读。
2. 检查 YAML 中 `lessons` 数组是否为空。
3. 检查脚本是否具备写入 `source/english/` 的权限。
4. 确认生成的 `index.html` 不会被 `.gitignore` 排除。

**章节来源**
- [generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

## 结论

`scripts/` 是一个围绕 Aurora 主题构建的轻量级补丁层。它通过四个层次解决问题：

1. **安装期**：用 `postinstall` 修补上游 Aurora 插件和主题。
2. **构建前**：恢复被 Aurora 删除的 tag/category generator，避免 404。
3. **构建后**：补全 CV sitemap、回填每页 SEO 元信息、注入分类前端脚本。
4. **独立生成**：按需生成英语词汇页。

这套方案的核心思想是：**不 fork上游，而是用最小侵入的方式在构建边界上补齐缺失能力**。它的优势是可审计、可回归、可与上游版本并行演进；它的风险在于正则匹配脆弱、钩子注册容易遗漏、以及 `node_modules/` 与 `public/` 的产物状态容易被误删。

在实际维护中，建议始终遵循以下原则：

- 新增补丁优先放在 `scripts/`，不要直接改 `node_modules/`。
- 新增 Hexo 钩子必须确认能被加载，并在日志中有可观测输出。
- 所有 `public/` 产物必须由构建命令再生成一次，不要手工维护。
- 对上游包的匹配规则要附带版本号注释，便于升级时定位。