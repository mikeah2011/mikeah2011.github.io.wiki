# Sitemap 路径一致性校验

**本文引用的文件**

- [sitemap-page-paths.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js)
- [sitemap-cv.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心职责与触发时机](#核心职责与触发时机)
4. [工作原理](#工作原理)
5. [架构总览](#架构总览)
6. [详细处理流程](#详细处理流程)
7. [告警日志格式](#告警日志格式)
8. [典型问题与修复步骤](#典型问题与修复步骤)
9. [误报排除场景](#误报排除场景)
10. [依赖关系分析](#依赖关系分析)
11. [性能与健壮性](#性能与健壮性)
12. [故障排查清单](#故障排查清单)
13. [结论](#结论)

## 引言
`sitemap-page-paths.js` 是一个在 Hexo 构建后执行的站点质量检查脚本。它的主要任务是：

- 在 `after_generate` 钩子中，优先级为 20。
- 解析生成的 `sitemap.xml` 和百度 `baidusitemap.xml`。
- 逐条取出 `<loc>` 中的 URL，将其映射到 Hexo 路由系统中的实际产物路径。
- 检查对应产物是否存在、是否为 HTML 页面。
- 对自定义页面（由 Aurora 主题 generator 输出到 `/page/`）自动修正 sitemap 中的 URL。
- 剔除不是页面或没有产物的 URL，并输出告警日志。

该脚本的核心价值是防止“sitemap 中有链接但线上已 404”的静默失效问题。之前 tag generator 竞态导致大量 URL 无法被发现，正是因为缺少这类校验；该脚本把此类问题从“构建成功但线上 404”转变为“构建时可见的警告”。

## 项目结构定位
该脚本位于 `scripts/` 目录，属于 Hexo 站点根下的自定义脚本集合。它与另一个 sitemap 相关脚本 `sitemap-cv.js` 配合工作：前者负责简历站点 CV 页面的 sitemap 补充，后者负责统一校验和修正 sitemap 中的 URL。

```mermaid
graph TB
  Root["Hexo 站点根"] --> Scripts["scripts/"]
  Scripts --> ScriptCV["sitemap-cv.js"]
  Scripts --> ScriptCheck["sitemap-page-paths.js"]
  Config["_config.yml"] --> SiteConfig["站点配置<br/>url / sitemap / baidusitemap / skip_render"]
  ScriptCV --> Check["sitemap-page-paths.js"]
  Check --> Routes["Hexo 路由系统<br/>this.route"]
  Check --> Log["Hexo 日志<br/>this.log"]
```

**图表来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)
- [_config.yml:35-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L35-L60)
- [_config.yml:148-190](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L148-L190)

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [_config.yml:35-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L35-L60)
- [_config.yml:148-190](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L148-L190)

## 核心职责与触发时机
| 维度 | 说明 |
|---|---|
| 钩子类型 | `after_generate` |
| 执行优先级 | 20 |
| 输入 | 已生成的 sitemap XML、百度 sitemap XML、Hexo 路由表 |
| 输出 | 修正后的 sitemap、构建日志告警 |
| 主要行为 | URL 映射 → 产物存在性检查 → 非页面剔除 → 自定义页前缀修正 → 日志记录 |
| 关键限制 | 只保留 `.html` 产物；非 HTML 资源被剔除 |

优先级 20 的设计很重要：它必须晚于 `sitemap-cv.js`（默认优先级 10），否则简历站点的 `/cv/` 条目还未写入 sitemap，就会被本脚本当作无效 URL 剔除。

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)

## 工作原理
脚本的工作可以分为四个阶段：

1. **准备阶段**  
   - 读取站点基础 URL，去掉末尾斜杠。
   - 获取 Hexo 路由对象和日志对象。
   - 确定要处理的 sitemap 路径数组。

2. **URL 到路由路径转换**  
   - 从 `<loc>` 中提取完整 URL。
   - 去掉站点 base URL。
   - 尝试解码 URI 编码。
   - 按 Hexo 的 `pretty_urls` 约定转换为产物路径：空路径变成 `index.html`，以 `/` 结尾补 `index.html`，无扩展名当成目录补 `index.html`，已有扩展名直接作为产物路径。

3. **有效性判定**  
   - 如果不是 `.html`，视为非页面，加入待剔除列表。
   - 如果路由中存在该产物路径，保留原条目。
   - 如果不存在，尝试加 `/page/` 前缀；命中则改写 URL。
   - 两者都未命中，标记为无效 URL。

4. **结果写回与日志输出**  
   - 如果有修改，写回 sitemap 路由内容。
   - 记录改写的自定义页数量。
   - 记录剔除的无效 URL 数量和具体条目。

```mermaid
flowchart TD
  Start["进入 after_generate 钩子"] --> Base["计算站点基址"]
  Base --> LoadSitemaps["加载 sitemap.xml 与 baidusitemap.xml"]
  LoadSitemaps --> ParseUrl["解析每个 <loc>"]
  ParseUrl --> ToRoute["转换为产物路由路径"]
  ToRoute --> IsHtml{"是否为 .html？"}
  IsHtml -->|否| Drop["加入待剔除列表"]
  IsHtml -->|是| Exists{"路由中是否存在？"}
  Exists -->|是| Keep["保留原条目"]
  Exists -->|否| TryPage["尝试 page/ 前缀"]
  TryPage --> PageExists{"page/ 下是否存在？"}
  PageExists -->|是| Rewrite["改写为 /page/ 前缀 URL"]
  PageExists -->|否| Drop
  Drop --> Log["输出告警日志"]
  Rewrite --> Write["写回 sitemap"]
  Keep --> Next["继续下一条"]
  Write --> Next
  Log --> Next
  Next --> End["完成"]
```

**图表来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 架构总览
从 Hexo 构建生命周期看，该脚本处于构建后期，依赖 sitemap 生成器已经产出 XML，同时依赖 Hexo 路由系统已经注册所有可访问的静态产物。

```mermaid
sequenceDiagram
    participant Generator as "Sitemap 生成器"
    participant CVScript as "sitemap-cv.js"
    participant Checker as "sitemap-page-paths.js"
    participant Route as "Hexo 路由系统"
    participant Log as "Hexo 日志"

    Generator->>Route: "注册 sitemap.xml 流"
    CVScript->>Route: "追加 /cv/ 相关 URL"
    Checker->>Route: "读取 sitemap.xml"
    Checker->>Checker: "逐条解析 <loc>"
    Checker->>Route: "查询产物路径"
    alt 产物存在
        Checker->>Route: "保留原 URL"
    else 需要 /page/ 前缀
        Checker->>Route: "确认 page/ 路径"
        Checker->>Route: "重写 URL"
    else 无效 URL
        Checker->>Log: "输出告警日志"
    end
```

**图表来源**
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)

## 详细处理流程

### URL 到产物路径映射规则
脚本通过一个内部函数把 sitemap 中的 `<loc>` 转换成 Hexo 产物路径。其规则如下：

| 原始形式 | 转换结果 | 原因 |
|---|---|---|
| 空路径 | `index.html` | 首页 |
| 以 `/` 结尾的路径 | `path/index.html` | 目录形式 |
| 无扩展名的路径 | `path/index.html` | Hexo pretty_urls 约定 |
| 带扩展名的路径 | 保持原路径 | 直接匹配产物 |

URI 编码会先尝试解码；解码失败时保留原值，交给后续产物存在性判断。

### 自定义页面修正逻辑
Aurora 主题的 page generator 会把部分自定义页发布到 `/page/` 前缀下，而 sitemap 生成器可能仍使用源码相对路径。脚本发现这种情况时，会自动把 URL 改写为 `/page/` 前缀形式。

常见被修正的页面包括：

| 源码位置 | 预期 sitemap URL | 修正后 URL |
|---|---|---|
| `source/link/index.md` | `/link/` | `/page/link/` |
| `source/message-board/index.md` | `/message-board/` | `/page/message-board/` |
| `source/about/` | `/about/` | `/page/about/` |

### 非页面剔除逻辑
脚本明确只保留 `.html` 产物。因此以下情况会被剔除：

| 类型 | 示例 | 处理方式 |
|---|---|---|
| JSON 资源 | `manifest.json` | 剔除并告警 |
| CSS 资源 | `css/*.css` | 剔除并告警 |
| JS 资源 | `js/*.js` | 剔除并告警 |
| 图片资源 | `images/*` | 剔除并告警 |
| 非 HTML 静态文件 | 任意不带 `.html` 扩展名 | 剔除并告警 |

这些资源通常不应出现在 sitemap 中，因为它们不是可导航页面。

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 告警日志格式
脚本使用 Hexo 日志对象的 `info` 和 `warn` 方法输出两类信息：

### 改写告警
当有 URL 被改写为 `/page/` 前缀时，输出：

```
[sitemap] sitemap.xml：N 条自定义页 URL 改写到 /page/ 前缀
```

其中 N 是改写条目数。

### 剔除告警
当有 URL 被剔除时，先输出汇总行：

```
[sitemap] sitemap.xml：剔除 N 条无效 URL
```

然后逐行输出被剔除的具体 URL 及原因：

```
  - https://example.com/xxx（不是页面）
  - https://example.com/yyy（无对应产物）
```

### 多文件支持
脚本会同时处理 sitemap 和百度 sitemap，因此日志中会分别出现两个文件名：

| 文件 | 用途 |
|---|---|
| `sitemap.xml` | Google 等搜索引擎使用的标准 sitemap |
| `baidusitemap.xml` | 百度 sitemap |

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 典型问题与修复步骤

### 问题一：文章被删除但 sitemap 未更新
**现象**  
sitemap 中包含某个旧文章的 URL，但该文章已从 `source/_posts/` 删除，`public/` 中没有对应产物。

**诊断**  
查看构建日志中是否出现“无对应产物”告警，并确认该 URL 不在任何当前文章、标签、分类或手动维护的 sitemap 中。

**修复步骤**
1. 确认文章确实不再需要。
2. 清理标签、分类、归档中对该文章的引用。
3. 重新构建，观察告警是否消失。
4. 若仍有残留，检查是否有第三方插件或手动 sitemap 片段仍包含该 URL。

### 问题二：skip_render 页面遗漏
**现象**  
某些页面被配置为跳过渲染，但仍希望作为静态资源发布，却被 sitemap 脚本当作非页面剔除。

**诊断**  
查看 `_config.yml` 中 `skip_render` 配置，以及日志中“不是页面”告警。

**修复步骤**
1. 如果页面确实不需要被搜索引擎收录，可以接受剔除。
2. 如果需要收录，应确保最终产物是 `.html`。
3. 如果页面是纯静态资源，不应放在 sitemap 中，而是由业务代码通过其他方式暴露。

**章节来源**
- [_config.yml:35-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L35-L60)
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

### 问题三：permalink 变更导致死链
**现象**  
修改了文章的 permalink 或 slug，但 sitemap 仍指向旧 URL。

**诊断**  
对比 sitemap 中的 URL 与当前文章配置的 permalink。

**修复步骤**
1. 检查 Hexo 是否重新生成了新的 sitemap。
2. 确认没有缓存的 sitemap 被部署。
3. 如果使用了外部 sitemap 管理逻辑，同步更新 permalink 引用。
4. 重新构建并验证新 URL 可访问。

### 问题四：自定义页面 URL 缺少 `/page/` 前缀
**现象**  
sitemap 中列出 `/link/`、`/message-board/`，但实际内容在 `/page/link/`、`/page/message-board/`。

**诊断**  
查看日志中是否出现“改写到 /page/ 前缀”的信息。

**修复步骤**
1. 无需手动修改 sitemap，脚本会自动修正。
2. 如果修正后仍 404，检查 Aurora 主题 generator 是否正确注册了该类自定义页。
3. 确认最终产物路径与 sitemap 中修正后的 URL 一致。

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 误报排除场景

### robots 屏蔽页面
sitemap 中出现被 robots.txt 屏蔽的 URL，并不一定代表错误。robots 控制爬虫抓取，sitemap 控制站点结构声明。两者语义不同。

如果某 URL 被 robots 屏蔽但仍希望出现在 sitemap 中，应确认：
- 该 URL 确实是有效页面。
- 该 URL 确实存在于 Hexo 路由系统中。
- 剔除告警来自“无对应产物”，而不是“不是页面”。

### 静态资源不应出现在 sitemap
`manifest.json`、`css/`、`js/` 等资源被 sitemap 生成器误收进 sitemap，是因为它们被当成 page 处理。脚本会主动剔除这些非 HTML 产物，这是预期行为，不是误报。

如果业务确实需要把这些资源纳入 SEO 索引范围，应重新设计资源暴露方式，而不是绕过脚本的非页面检查。

### 简历站点和英语学习站点
`cv/**` 和 `english/**` 被配置为 `skip_render`，由其他工具或静态复制机制输出。如果这些资源被 sitemap 生成器当作普通 page 收录，脚本会剔除它们。这通常是正确行为，因为它们是静态资源而非 Hexo 渲染页面。

**章节来源**
- [_config.yml:35-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L35-L60)
- [_config.yml:148-190](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L148-L190)
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 依赖关系分析

### 运行时依赖
| 依赖 | 作用 |
|---|---|
| `stream/consumers.text` | 将 sitemap XML 流读取为字符串 |
| `hexo.extend.filter` | 注册 `after_generate` 钩子 |
| `this.config.url` | 站点基础 URL |
| `this.route` | 查询和替换 sitemap 路由内容 |
| `this.log` | 输出 info 和 warn 日志 |
| `this.config.sitemap` | 标准 sitemap 路径配置 |
| `this.config.baidusitemap` | 百度 sitemap 路径配置 |

### 与 sitemap-cv.js 的协作
`sitemap-cv.js` 在优先级 10 的 `after_generate` 钩子中向 sitemap 追加简历站点 URL。`sitemap-page-paths.js` 在优先级 20 的 `after_generate` 钩子中再对这些 URL 做一致性校验。

```mermaid
graph LR
  CV["sitemap-cv.js<br/>优先级 10"] --> Input["sitemap.xml"]
  Input --> Check["sitemap-page-paths.js<br/>优先级 20"]
  Check --> Output["修正后的 sitemap.xml"]
```

**图表来源**
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

### 配置文件依赖
| 配置项 | 默认值或作用 | 影响 |
|---|---|---|
| `sitemap.path` | `sitemap.xml` | 决定标准 sitemap 文件名 |
| `baidusitemap.path` | `baidusitemap.xml` | 决定百度 sitemap 文件名 |
| `skip_render` | 包含 `assets/**`、`cv/**`、`english/**` 等 | 影响哪些文件不经 Hexo 渲染 |
| `robotstxt.disallow` | 包含 `/api/`、`/static/` | 控制爬虫禁止访问路径 |

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)
- [sitemap-cv.js:11-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-cv.js#L11-L24)
- [_config.yml:35-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L35-L60)
- [_config.yml:148-190](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L148-L190)

## 性能与健壮性
- **时间复杂度**：对每个 sitemap 中的 `<url>` 块进行一次正则匹配和一次路由查询，整体为 O(n)。
- **空间复杂度**：主要消耗在读取整个 sitemap XML 字符串和构造输出字符串，为 O(m)，m 为 XML 文件大小。
- **I/O 特点**：通过 Hexo 路由流读取 sitemap，避免额外磁盘 I/O；修改后直接写回路由内存表。
- **健壮性设计**：
  - URI 解码失败时不崩溃，继续按原值判断。
  - 多个 sitemap 路径配置时，只处理以 `.xml` 结尾的文件。
  - 如果没有匹配的 sitemap，不会报错。
  - 只有发生改写或剔除时才写回 sitemap，减少不必要的覆盖。

潜在优化点：
- 如果 sitemap 非常大，可以考虑流式解析，但当前实现更简单且不易出错。
- 可对重复 URL 去重，减少重复路由查询。
- 可将路由查询结果缓存，避免相同路径多次查找。

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 故障排查清单

| 症状 | 可能原因 | 排查动作 | 修复方向 |
|---|---|---|---|
| 构建日志出现“不是页面” | sitemap 包含了 JSON、CSS、JS 等非 HTML 资源 | 搜索日志中的具体 URL | 从 sitemap 中移除这些资源，或调整 sitemap 生成逻辑 |
| 构建日志出现“无对应产物” | 文章被删、permalink 变更、sitemap 未更新 | 核对 URL 是否存在于当前文章和路由 | 更新 sitemap、修正 permalink 或删除残留 |
| 自定义页 404 | sitemap 缺少 `/page/` 前缀 | 查看是否出现“改写到 /page/ 前缀” | 依赖脚本自动修正；若仍失败，检查主题 generator |
| sitemap 中完全没有 CV 条目 | sitemap-cv.js 执行顺序异常 | 检查脚本优先级和构建日志 | 确保 sitemap-cv.js 在 sitemap-page-paths.js 之前执行 |
| 构建成功但线上仍有 404 | 部署了旧 sitemap | 检查线上 sitemap 时间戳 | 清理缓存并重新部署 |
| robots 屏蔽页面被误判 | robots 与 sitemap 语义混淆 | 确认 URL 是否确实存在 | 如确需收录，确保产物存在；如不需收录，可忽略 |

**章节来源**
- [sitemap-page-paths.js:1-109](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/sitemap-page-paths.js#L1-L109)

## 结论
`sitemap-page-paths.js` 是一个轻量但关键的构建期安全网。它不关心文章内容本身，而是站在“URL 是否能被访问”的角度，把 sitemap 和 Hexo 路由产物做一致性校验。

它对三类问题特别敏感：
1. 文章被删除但 sitemap 未更新。
2. 自定义页面遗漏 `/page/` 前缀。
3. permalink 变更后 sitemap 仍指向旧地址。

对于非 HTML 资源，它的剔除策略是保守且合理的：sitemap 应该描述可导航页面，而不是站点所有静态文件。

在团队协作中，建议：
- 每次删除文章后，检查构建日志中是否有 sitemap 相关告警。
- 每次修改 permalink 后，重新构建并验证 sitemap。
- 不要把静态资源放进 sitemap。
- 不要绕过脚本的非页面检查，除非确实理解其后果。

这样可以把“线上 404 直到用户反馈”的问题，提前到“构建阶段就能看见”的阶段。