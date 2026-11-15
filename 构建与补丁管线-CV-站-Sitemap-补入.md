# CV 站 Sitemap 补入

**本文引用的文件**

- [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [README.md（CV 站）](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与行为特征](#性能与行为特征)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本项目的简历站点位于 `source/cv/`，并配置了 Hexo 的 `skip_render: cv/**`。这意味着该目录下的 HTML、资源文件和 PDF 等产物会原样发布，不经过 Hexo 模板渲染；它本质上是一个与主博客解耦的静态子站。

正因此，Hexo 的标准站点地图生成器不会把 `/cv/` 下页面当作普通文章或页面写入 `sitemap.xml` 与 `baidusitemap.xml`。`scripts/sitemap-cv.js` 在构建结束后的 `after_generate` 阶段介入，读取已经生成的站点地图，检查是否存在 `/cv/` URL，若不存在则追加简历站点的实际页面地址。这样既能复用现有站点地图格式，又避免复制 Hexo 插件内部逻辑。

## 项目结构定位
CV 站与补入脚本在整个仓库中的位置如下：

```mermaid
graph TB
    subgraph "站点源码"
        A["_config.yml<br/>定义 skip_render、sitemap、baidusitemap"]
        B["source/cv/<br/>简历静态站（独立于 Hexo 渲染）"]
    end

    subgraph "构建期脚本"
        C["scripts/sitemap-cv.js<br/>after_generate 钩子"]
    end

    subgraph "输出产物"
        D["public/sitemap.xml"]
        E["public/baidusitemap.xml"]
    end

    A --> C
    B --> D
    B --> E
    C --> D
    C --> E
```

**图示来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

**章节来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 核心组件
`sitemap-cv.js` 是一个 Hexo 过滤器脚本，负责在站点生成完成后修补两类站点地图：

| 组件 | 职责 | 关键行为 |
|---|---|---|
| `after_generate` 钩子 | 在 Hexo 完成所有生成任务后执行 | 读取已写出的站点地图，注入 `/cv/` 页面 |
| `cvPages` | 声明需要纳入站点地图的简历入口 | 包括首页、简历页和演示简报页 |
| `cvUrlEntries` | 根据源文件修改时间生成 `<url>` 片段 | 提供 `lastmod`，并为通用站点地图附加 `changefreq` 与 `priority` |
| `patch` | 对单个站点地图文件进行去重与安全修补 | 跳过未找到路由、已包含 `/cv/` 的情况 |
| sitemap 适配 | 处理通用站点地图路径列表 | 支持数组或单值配置 |
| baidu 适配 | 处理百度站点地图路径 | 不附加 `changefreq` 与 `priority` |

**章节来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 架构总览
下图展示从配置到产物的完整流程：

```mermaid
sequenceDiagram
    participant User as "开发者"
    participant Hexo as "Hexo 构建流程"
    participant Filter as "sitemap-cv.js"
    participant Route as "hexo.route"
    participant Output as "public/*"

    User->>Hexo: 运行 hexo generate
    Hexo->>Route: 生成博客内容、主题页面
    Note over Hexo: source/cv/** 被 skip_render<br/>直接复制到 public，不经模板渲染
    Hexo->>Output: 写出 sitemap.xml、baidusitemap.xml
    Hexo->>Filter: 触发 after_generate
    Filter->>Route: 读取已生成的站点地图流
    alt 未包含 /cv/
        Filter->>Filter: 读取 source/cv 源文件 mtime
        Filter->>Filter: 拼接 <url> 片段
        Filter->>Route: 重写站点地图字符串
        Filter->>Output: 保存补丁后的站点地图
    else 已包含 /cv/
        Filter-->>Hexo: 跳过修补
    end
```

**图示来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 详细组件分析

### CV 站的 skip_render 发布模式
`source/cv/` 通过 `_config.yml` 中的 `skip_render` 配置，让 Hexo 跳过对该目录的模板处理。CV 站由自身的 HTML、资源和导出脚本构成，改完后可直接提交并发布，无需重新运行 Hexo 生成。

这一设计带来两个重要结果：

1. **与主博客解耦**  
   主博客使用 Markdown 文章、分类、标签和主题模板；CV 站是纯静态资源，二者共用同一仓库，但发布路径和生成方式不同。
2. **不会被常规站点地图发现**  
   因为 CV 站不是由 Hexo 渲染管线产生的页面，标准站点地图生成器不会为其注册路由。

**章节来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)
- [README.md（CV 站）:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L10)

### 站点地图补入流程
`sitemap-cv.js` 的核心流程如下：

```mermaid
flowchart TD
    Start(["进入 after_generate"]) --> Base["计算站点根地址 base"]
    Base --> Pages["确定 CV 入口列表<br/>首页、resume.html、deck.html"]
    Pages --> FindSitemap["查找 sitemap.xml 或自定义路径"]
    FindSitemap --> ReadXml["读取已生成的站点地图"]
    ReadXml --> CheckCv{"是否已包含 /cv/"}
    CheckCv -->|是| Skip["跳过修补"]
    CheckCv -->|否| BuildUrls["按源文件 mtime 构建 URL 条目"]
    BuildUrls --> PatchSitemap["替换 </urlset> 并写入"]
    PatchSitemap --> ReadBaidu["读取 baidusitemap.xml"]
    ReadBaidu --> CheckBaidu{"是否已包含 /cv/"}
    CheckBaidu -->|是| End(["结束"])
    CheckBaidu -->|否| PatchBaidu["追加百度站点地图 URL 条目"]
    PatchBaidu --> End
```

**图示来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

**章节来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

### URL 去重与排序策略

#### 去重策略
脚本采用两层简单去重：

1. **运行时去重**  
   `patch` 函数先判断站点地图中是否已包含 `/cv/`。如果存在，则不再追加。这避免了重复构建或多次执行时产生重复 URL。
2. **集合内去重**  
   `cvPages` 是固定数组，没有重复项；每个元素对应一个确定的相对路径，因此不会产生相同 URL。

需要注意：该脚本不做“整条 URL 精确去重”，而是基于路径前缀快速判断。只要站点地图里已有任意一条 `/cv/` 相关 URL，就认为 CV 部分已经补入。

#### 排序策略
当前实现没有显式排序。URL 顺序取决于：

- 原始站点地图中已有的 `<urlset>` 顺序；
- 追加的 CV URL 始终放在 `</urlset>` 之前；
- CV 内部三个页面的顺序由 `cvPages` 数组决定：首页、简历页、演示简报页。

如果未来需要严格按字母序或重要性排序，应在追加前对 URL 列表排序，并在多处追加点统一处理。

**章节来源**
- [sitemap-cv.js:12-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L12-L44)

### 通用站点地图与百度站点地图的差异

| 维度 | 通用站点地图 | 百度站点地图 |
|---|---|---|
| 配置文件键 | `sitemap.path`，支持数组 | `baidusitemap.path` |
| 是否追加 `changefreq` | 是 | 否 |
| 是否追加 `priority` | 是 | 否 |
| 路径解析方式 | 取数组中第一个以 `.xml` 结尾的值，否则用默认 `sitemap.xml` | 直接使用配置中的 `path` |
| 已修补检测 | 检查是否包含 `/cv/` | 同样检查是否包含 `/cv/` |

这种差异来自两种站点地图规范的实际使用习惯：百度站点地图通常不需要 `changefreq` 与 `priority`，而通用站点地图常用于搜索引擎更精细的抓取提示。

**章节来源**
- [sitemap-cv.js:28-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L28-L44)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)

### 修改后的站点地图片段示例
以下示例用于说明脚本补丁后的最终形态，不代表仓库中的具体代码内容。

通用站点地图片段：

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  ...原有 URL...
  <url>
    <loc>https://mikeah2011.github.io/cv/</loc>
    <lastmod>2026-01-01</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://mikeah2011.github.io/cv/resume.html</loc>
    <lastmod>2026-01-01</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://mikeah2011.github.io/cv/deck.html</loc>
    <lastmod>2026-01-01</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
</urlset>
```

百度站点地图片段：

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  ...原有 URL...
  <url>
    <loc>https://mikeah2011.github.io/cv/</loc>
    <lastmod>2026-01-01</lastmod>
  </url>
  <url>
    <loc>https://mikeah2011.github.io/cv/resume.html</loc>
    <lastmod>2026-01-01</lastmod>
  </url>
  <url>
    <loc>https://mikeah2011.github.io/cv/deck.html</loc>
    <lastmod>2026-01-01</lastmod>
  </url>
</urlset>
```

其中 `lastmod` 取自对应源文件的修改时间，例如：

- `source/cv/index.html`
- `source/cv/resume.html`
- `source/cv/deck.html`

**章节来源**
- [sitemap-cv.js:12-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L12-L44)

### 错误处理与边界情况

| 场景 | 脚本行为 | 建议处理方式 |
|---|---|---|
| 目标站点地图路由不存在 | 跳过修补，不报错 | 检查是否安装了相应站点地图插件，以及构建是否成功 |
| 站点地图中没有 `/cv/` | 正常追加 | 确认 CV 源文件存在且路径正确 |
| 站点地图中已包含 `/cv/` | 跳过修补 | 可能是上次构建残留，可清理 `public/` 后重试 |
| CV 源文件缺失 | `fs.statSync` 抛出异常 | 确保 `index.html`、`resume.html`、`deck.html` 存在于 `source/cv/` |
| 站点地图 XML 结构异常 | 字符串替换可能失败 | 检查是否手动修改过 `</urlset>` 闭合标签 |
| 自定义 sitemap 路径不包含 `.xml` | 无法匹配路径 | 将 `sitemap.path` 改为以 `.xml` 结尾的路径 |

**章节来源**
- [sitemap-cv.js:18-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L18-L44)

## 依赖关系分析

```mermaid
graph LR
    Config["_config.yml<br/>skip_render、sitemap、baidusitemap"] --> Script["scripts/sitemap-cv.js"]
    Script --> HexoRoute["hexo.route<br/>读取与重写站点地图"]
    Script --> Filesystem["文件系统<br/>读取 source/cv 源文件 mtime"]
    Script --> OutputXml["public/sitemap.xml"]
    Script --> OutputBaidu["public/baidusitemap.xml"]
```

**图示来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

主要依赖包括：

- **Hexo 过滤机制**：通过 `hexo.extend.filter.register('after_generate', ...)` 接入构建生命周期。
- **hexo.route**：读取已生成的站点地图流，并用字符串替换重写。
- **Node.js 文件系统**：读取 CV 源文件的 `mtime`，作为 `lastmod`。
- **站点地图插件**：脚本本身不实现站点地图生成，只修补已有输出。

**章节来源**
- [sitemap-cv.js:1-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L1-L44)

## 性能与行为特征

- **时间复杂度**  
  对 CV 入口数量而言是常数级操作；对站点地图文本而言是线性扫描与一次字符串替换。
- **空间复杂度**  
  需要将整个站点地图读入内存后再重写，因此大型站点地图会增加单次构建的内存占用。
- **I/O 特征**  
  - 读取已生成的站点地图流；
  - 读取最多三个 CV 源文件元信息；
  - 仅在需要修补时重写站点地图。
- **幂等性**  
  由于存在 `/cv/` 前缀检测，重复执行不会无限追加 URL；但若首次构建缺少 CV 源文件，后续再添加文件后仍需重新构建。

优化建议：

1. 如果未来 CV 页面数量显著增长，应考虑按 URL 集合去重，而不是仅依赖 `/cv/` 前缀。
2. 如果站点地图非常大，可在修补前先用流式方式检测是否存在 `/cv/`，减少全量加载成本。
3. 可将 CV 页面来源改为从已生成产物目录扫描，而不是硬编码文件名，从而覆盖新增页面。

**章节来源**
- [sitemap-cv.js:12-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L12-L44)

## 故障排查指南

当 `/cv/` 未出现在搜索引擎收录时，可按以下步骤排查：

### 第一步：确认 CV 站确实可访问
- 打开 `https://mikeah2011.github.io/cv/`；
- 打开 `https://mikeah2011.github.io/cv/resume.html`；
- 打开 `https://mikeah2011.github.io/cv/deck.html`。

如果这些页面返回 404，问题不在站点地图，而在 CV 站发布过程。

**章节来源**
- [README.md（CV 站）:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L10)

### 第二步：确认 skip_render 配置
检查 `_config.yml` 是否仍包含：

```yaml
skip_render:
  - "cv/**"
```

如果移除该配置，CV 站可能被 Hexo 模板渲染，破坏其原本设计的静态行为。

**章节来源**
- [_config.yml:33-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L33-L46)

### 第三步：检查站点地图是否包含 /cv/
查看 `public/sitemap.xml` 和 `public/baidusitemap.xml` 是否包含 `/cv/`。如果没有，说明 `sitemap-cv.js` 没有成功修补。

可能原因：

- 未安装或禁用站点地图相关插件；
- 自定义 `sitemap.path` 不是 `.xml` 结尾；
- 构建过程中出现异常导致 `after_generate` 未执行；
- 上次构建时 CV 源文件缺失，之后新增但未重新构建。

**章节来源**
- [sitemap-cv.js:28-44](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L28-L44)
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)

### 第四步：验证 CV 源文件是否存在
脚本依赖以下文件存在：

- `source/cv/index.html`
- `source/cv/resume.html`
- `source/cv/deck.html`

任一缺失都会导致构建失败。

**章节来源**
- [sitemap-cv.js:16-27](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L16-L27)

### 第五步：清理并重新构建
推荐操作：

1. 删除 `public/` 目录；
2. 重新运行 `hexo generate`；
3. 检查 `public/sitemap.xml` 和 `public/baidusitemap.xml`；
4. 向搜索引擎重新提交站点地图。

### 第六步：区分搜索引擎缓存与站点地图
即使站点地图正确，搜索引擎也可能因缓存、抓取延迟或爬虫策略尚未收录 `/cv/`。此时应：

- 使用 Google Search Console 的 URL 检查工具；
- 使用百度搜索资源平台的抓取诊断；
- 检查 robots.txt 是否误屏蔽 `/cv/`。

**章节来源**
- [_config.yml:160-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L160-L200)

## 结论
`sitemap-cv.js` 以最小侵入方式解决了 `skip_render` 模式下 CV 站不被站点地图发现的问题。它复用 Hexo 已有站点地图输出，只在 `after_generate` 阶段追加必要的 `/cv/` URL，既保持了 CV 站与主博客的解耦，也降低了维护成本。

在实际使用中，应重点关注：

- CV 站保持静态发布，不要误删 `skip_render: cv/**`；
- 确保 `index.html`、`resume.html`、`deck.html` 始终存在；
- 构建失败或 CV 页面变更后重新生成站点；
- 搜索引擎未收录时优先检查站点地图与 robots 配置，再考虑爬虫缓存。