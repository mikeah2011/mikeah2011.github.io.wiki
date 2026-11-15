# 静态页面（about、link、message-board、404）

**本文引用的文件**

- [source/about/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md)
- [source/about/resume.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/resume.md)
- [source/link/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md)
- [source/message-board/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md)
- [source/404.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.html)
- [source/404.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md)
- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md)
- [scripts/sitemap-page-paths.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js)

## 目录
1. [引言](#引言)
2. [项目结构与定位](#项目结构与定位)
3. [type 属性的发布行为](#type-属性的发布行为)
4. [各静态页面的职责](#各静态页面的职责)
5. [与主题和 SEO 的关系](#与主题和-seo-的关系)
6. [新增静态页面模板](#新增静态页面模板)
7. [依赖关系与构建流程](#依赖关系与构建流程)
8. [常见问题排查](#常见问题排查)
9. [结论](#结论)

## 引言
本仓库使用 Hexo + Aurora 主题。`source/about/`、`source/link/`、`source/message-board/`、`source/404.*` 不是普通文章，而是“自定义静态页面”。它们不参与 Hexo 的 posts 分类体系，也不会出现在文章列表中；Aurora 的主题生成器会把它们当作独立页面渲染。

这些页面的核心差异在于 front-matter 中的 `type` 字段：它控制最终 URL 是站点根路径还是 `/page/<path>/`，同时影响 sitemap 等 SEO 工具能否正确识别路由。

## 项目结构与定位
```mermaid
graph TB
    source["source/ 源码目录"]
    about["about/<br/>个人介绍与旧链接"]
    link["link/<br/>友链申请与列表说明"]
    message_board["message-board/<br/>留言板说明"]
    four_zero_four["404.html<br/>404.md"]
    output["output/<br/>构建产物"]

    source --> about
    source --> link
    source --> message_board
    source --> four_zero_four
    about --> output
    link --> output
    message_board --> output
    four_zero_four --> output
```

**图表来源**
- [source/about/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L10)
- [source/link/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L10)
- [source/message-board/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L10)
- [source/404.html:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.html#L1-L23)
- [source/404.md:1-17](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md#L1-L17)

这四个位置共同承担以下职责：
- `source/about/index.md`：站点级“关于我”入口，导航栏写死指向 `/about`。
- `source/link/index.md`：友链页面的规则说明与申请方式。
- `source/message-board/index.md`：当前评论关闭时的留言替代说明。
- `source/404.html` 与 `source/404.md`：双重 404 页面，分别用于静态托管直接命中和主题内部路由。

**章节来源**
- [source/about/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L10)
- [source/link/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L10)
- [source/message-board/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L10)
- [source/404.html:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.html#L1-L23)
- [source/404.md:1-17](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md#L1-L17)

## type 属性的发布行为
Aurora 的 page generator 对自定义页面采用如下规则：

| front-matter | 发布结果 | 典型用途 |
|---|---|---|
| `type: about` | 站点根路径，例如 `/about/` | 导航栏固定入口、旧链接兼容页 |
| 其他值或未设置 `type` | `/page/<path>/`，例如 `/page/link/` | 常规静态页面 |

这意味着：
- `source/about/index.md` 必须保留 `type: about`，否则导航栏的 `/about` 会 404。
- `source/link/index.md` 的 `type: "link"` 不会让它的 URL 变成 `/link/`，而是 `/page/link/`。
- `source/message-board/index.md` 没有特殊 `type`，因此默认落在 `/page/message-board/`。
- `source/404.md` 使用 `type: "404"`，但同样遵循“非 about 则放在 `/page/` 下”的规则。

需要特别注意：`type` 的值本身并不决定页面标题或布局，只影响发布路径；真正承载内容的是 Markdown 正文。

**章节来源**
- [README.md:121-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L121-L145)
- [source/about/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L10)
- [source/link/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L10)
- [source/message-board/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L10)
- [source/404.md:1-17](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md#L1-L17)

## 各静态页面的职责

### about/index.md：个人介绍入口
这是站点的“关于我”主页面。front-matter 中明确设置了 `layout: page` 和 `type: about`，确保它被发布到 `/about/`。正文包含作者简介、博客技术栈、联系方式和版权说明。

该页的关键约束是：
- 不能删除 `type: about`。
- 不能把它移动到其它目录后仍期望 `/about/` 可用。
- 如需兼容旧链接，可参考 `about/resume.md` 的做法，用另一个 `type: about` 页面做跳转。

**章节来源**
- [source/about/index.md:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L40)

### about/resume.md：旧简历链接兼容页
这个文件也使用 `type: about`，目的不是展示完整简历，而是接住指向 `/about/resume.html` 的旧链接，并引导用户前往独立简历站。它体现了 `type` 的行为边界：`type` 只影响路径，不改变页面渲染逻辑。

**章节来源**
- [source/about/resume.md:1-27](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/resume.md#L1-L27)

### link/index.md：友链页面
该页承载友链申请规则、站点质量要求、提交格式示例，以及本站友链信息。front-matter 中设置了 `type: "link"`，所以实际 URL 是 `/page/link/`，而不是 `/link/`。

需要注意：
- 如果希望未来把友链页面放到 `/link/`，应改为 `type: about`，但这会与 Aurora 约定混用，需谨慎评估。
- 当前 `comments: false` 表示禁用评论功能，符合其“规则说明页”的定位。

**章节来源**
- [source/link/index.md:1-35](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L35)

### message-board/index.md：留言板说明
该页说明当前评论功能已关闭，并引导访客通过 GitHub Issue 或邮件联系作者。它没有设置特殊 `type`，因此发布为 `/page/message-board/`。

这页的典型维护场景包括：
- 评论功能恢复后，替换说明文本并启用评论。
- 修改外部沟通渠道（Issue 地址、邮箱）。
- 调整对友链申请的引用，避免与友链页互相误导。

**章节来源**
- [source/message-board/index.md:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L23)

### 404.html 与 404.md 的双重存在原因
| 文件 | 类型 | 作用 |
|---|---|---|
| `source/404.html` | 静态 HTML | 由 GitHub Pages 等静态托管服务优先匹配 `/404.html`，适合未进入 Hexo 构建流程的 404 请求 |
| `source/404.md` | Hexo 页面 | 被 Aurora 作为普通页面处理，front-matter 中声明 `type: "404"`，URL 位于 `/page/404/` |

两者内容基本一致：显示 404 提示并提供返回首页链接。保留两份是为了覆盖不同访问路径：
- 外部链接或 CDN 直接命中时，优先返回 `404.html`。
- 站点内部 SPA 路由或主题生成的 404 场景，可以使用 `404.md` 对应的页面。

**章节来源**
- [source/404.html:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.html#L1-L23)
- [source/404.md:1-17](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md#L1-L17)

## 与主题和 SEO 的关系

### Aurora 主题渲染
Aurora 会把 `layout: page` 的自定义页面交给主题渲染，而不是按文章处理。因此：
- 它们不会进入 posts 列表。
- 它们不会参与 Hexo 默认的 posts 分类。
- 它们的 URL 由 Aurora 的 page generator 决定。
- 导航栏中 “About” 指向 `/about`，所以只有 `about/index.md` 保留 `type: about` 才能稳定命中。

### sitemap 修正
`sites-map-page-paths.js` 在 `after_generate` 阶段检查 sitemap 中的 `<loc>`：
- 如果 URL 对应真实 HTML 产物，则保留。
- 如果找不到产物但能在 `/page/<path>/` 找到，则改写为 `/page/...`。
- 如果既不是 HTML 也没有对应产物，则剔除并告警。

这解决了 Aurora 把自定义页面发布到 `/page/` 下，而 sitemap 生成器仍使用源码路径的问题。

```mermaid
flowchart TD
    Start["开始：读取 sitemap.xml"] --> Extract["提取每个 <loc>"]
    Extract --> Normalize["规范化为构建产物路径"]
    Normalize --> IsHtml{"是否为 .html"}
    IsHtml -->|否| DropNonHtml["标记为非页面并剔除"]
    IsHtml -->|是| Exists{"是否存在对应产物"}
    Exists -->|是| Keep["保留原条目"]
    Exists -->|否| TryPage["尝试 /page/<path>/"]
    TryPage --> PageExists{"是否存在 /page/<path>/"}
    PageExists -->|是| Rewrite["改写为 /page/..."]
    PageExists -->|否| DropMissing["标记为无对应产物并剔除"]
    DropNonHtml --> End["输出修正后的 sitemap"]
    Keep --> End
    Rewrite --> End
    DropMissing --> End
```

**图表来源**
- [scripts/sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

### SEO 元数据
README 中说明，`seo-per-page-meta.js` 在 `after_generate` 阶段回填每个 HTML 的 canonical、og:title 等元信息，因为 Aurora 的 SPA 外壳默认共用一个静态布局，会导致大量页面共享首页的 SEO 元数据。

对于静态页面：
- 如果路由不在 SEO 脚本识别范围内，可能仍沿用默认 meta。
- 如果需要这些页面被搜索引擎准确索引，应确保其路由能被 SEO 脚本解析，或在 SEO 配置中显式纳入。

**章节来源**
- [README.md:121-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L121-L145)
- [scripts/sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 新增静态页面模板

### 适用场景
新增一个不需要分类、标签、文章列表展示的静态页面，例如隐私政策、使用条款、活动页、专题说明页等。

### 步骤模板

1. **确定页面用途**
   - 是否需要导航栏固定入口？如果是，优先考虑放在 `source/about/` 并使用 `type: about`。
   - 是否只是普通页面？建议放在 `source/<slug>/index.md`，保持 URL 清晰。

2. **创建文件**
   ```text
   source/<页面名称>/index.md
   ```
   例如：
   - `source/privacy/index.md`
   - `source/terms/index.md`
   - `source/project-x/index.md`

3. **填写 front-matter**
   推荐最小结构：
   ```yaml
   title: 页面标题
   date: 构建日期
   layout: page
   type: "<页面标识>"
   comments: false
   ```
   可选字段：
   - `description`：页面描述，可用于 SEO。
   - `tags`：仅用于前端展示，不影响 posts 分类。
   - `updated`：最后更新时间。

   关键规则：
   - 普通页面：`type` 可以是任意字符串，URL 为 `/page/<页面名称>/`。
   - 需要根路径：`type: about`，URL 为 `/about/`（注意不要滥用，避免与现有 About 冲突）。

4. **编写正文**
   - 正文是 Markdown。
   - 图片建议使用 `source/images/`，并通过绝对路径引用。
   - 避免在静态页面中使用文章特有的文章内嵌组件，除非确认主题支持。

5. **本地预览**
   - 使用 Hexo 本地服务器启动站点。
   - 访问 `/page/<页面名称>/` 验证普通页面。
   - 若使用 `type: about`，访问 `/about/` 验证。
   - 检查浏览器控制台是否有资源 404。
   - 检查 SEO 元数据是否正确回填。

6. **加入导航或入口**
   - 如果页面有长期入口，更新主题导航或站点首页链接。
   - 如果面向外部旧链接，考虑增加一个 `type: about` 的跳转页。

7. **提交前检查**
   - URL 是否符合预期。
   - 图片、外链、锚点是否正常。
   - sitemap 中是否出现新路由。
   - 404 页面是否仍正常。

### 文件命名约定
| 页面类型 | 推荐路径 | 推荐 type | 目标 URL |
|---|---|---|---|
| 个人介绍入口 | `source/about/index.md` | `about` | `/about/` |
| 普通静态页面 | `source/<slug>/index.md` | 任意字符串或不设置 | `/page/<slug>/` |
| 旧链接兼容页 | `source/about/<name>.md` | `about` | `/about/<name>/` |
| 404 主题页 | `source/404.md` | `404` | `/page/404/` |
| 404 静态兜底 | `source/404.html` | 不适用 | `/404.html` |

### 新增页面决策流程图
```mermaid
flowchart TD
    Start["新增静态页面"] --> DecideType{"是否需要 /about/ 根路径？"}
    DecideType -->|是| UseAbout["使用 type: about<br/>建议放在 about/ 目录"]
    DecideType -->|否| UseSlug["使用普通 slug<br/>type 可为任意值"]
    UseAbout --> CreateFile["创建 index.md 并填写 front-matter"]
    UseSlug --> CreateFile
    CreateFile --> Preview["本地预览 URL"]
    Preview --> CheckSitemap{"sitemap 是否包含新路由？"}
    CheckSitemap -->|是| Done["完成"]
    CheckSitemap -->|否| FixSitemap["检查 seo-per-page-meta 与 sitemap 配置"]
    FixSitemap --> Done
```

**章节来源**
- [source/about/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L10)
- [source/about/resume.md:1-27](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/resume.md#L1-L27)
- [source/link/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L10)
- [source/message-board/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L10)
- [README.md:121-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L121-L145)

## 依赖关系与构建流程

```mermaid
sequenceDiagram
    participant Author as "作者"
    participant Hexo as "Hexo 构建"
    participant Aurora as "Aurora 主题"
    participant Sitemap as "sitemap-page-paths"
    participant Seo as "seo-per-page-meta"
    participant Output as "output 产物"

    Author->>Hexo: 添加 or 修改静态页面
    Hexo->>Aurora: 渲染 layout: page 的自定义页面
    Aurora->>Output: 根据 type 发布 URL
    Note over Aurora,Output: type: about → /about/<path><br/>其他 → /page/<path>/
    Hexo->>Sitemap: after_generate 阶段修正 sitemap
    Sitemap->>Output: 校验 /page/<path>/ 是否存在
    Hexo->>Seo: after_generate 阶段回填 meta
    Seo->>Output: 修正 canonical、og:title 等
```

**图表来源**
- [scripts/sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [README.md:121-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L121-L145)

## 常见问题排查

| 现象 | 可能原因 | 处理方法 |
|---|---|---|
| 导航点击 “About” 出现 404 | `about/index.md` 缺少 `type: about` | 补上 front-matter，并确认文件仍在 `source/about/` |
| 访问 `/link/` 404 | 普通页面默认发布到 `/page/link/` | 访问 `/page/link/`，或改用 `type: about` 并接受根路径语义 |
| 访问 `/message-board/` 404 | 该页没有特殊 `type`，默认在 `/page/message-board/` | 访问 `/page/message-board/` |
| sitemap 中有旧路由但线上 404 | sitemap 生成器使用了源码路径 | 依赖 `sitemap-page-paths.js` 自动改写；如仍异常，检查 sitemap 配置 |
| 新页面 SEO 元数据不正确 | SEO 脚本未识别路由 | 检查 `seo-per-page-meta.js` 是否能解析该路由，必要时扩展配置 |
| 404 页面样式不一致 | 静态 `404.html` 与主题 `404.md` 两套实现 | 同步文案和返回链接，避免两个版本长期分歧 |

**章节来源**
- [source/about/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/about/index.md#L1-L10)
- [source/link/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/link/index.md#L1-L10)
- [source/message-board/index.md:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/message-board/index.md#L1-L10)
- [source/404.html:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.html#L1-L23)
- [source/404.md:1-17](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/404.md#L1-L17)
- [scripts/sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [README.md:121-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L121-L145)

## 结论
`about`、`link`、`message-board`、`404` 四个静态页面共同构成站点的基础导航与兜底体验。理解 `type: about` 的特殊性是关键：它是 Aurora 发布路径上的唯一例外，能把页面推到站点根目录。普通静态页面则统一落在 `/page/<path>/`，并通过 `sitemap-page-paths.js` 修正 sitemap，再通过 `seo-per-page-meta.js` 回填 SEO 元数据。

新增静态页面时，应优先明确：
1. 是否需要根路径；
2. 是否需要导航入口；
3. URL 是否符合 `/page/<slug>/` 的预期；
4. sitemap 与 SEO 脚本能否识别该路由。

只要遵守这些约定，静态页面就能稳定参与站点导航、SEO 与内容维护流程。