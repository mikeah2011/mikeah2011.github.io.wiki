# Aurora 主题修补脚本

**本文引用的文件**

- [scripts/postinstall-patch-aurora.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)
- [patches/hexo-plugin-aurora-categories.patch](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch)
- [scripts/patch-categories-chunk.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细补丁分析](#详细补丁分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与构建影响](#性能与构建影响)
8. [故障排查指南](#故障排查指南)
9. [版本兼容性注意事项](#版本兼容性注意事项)
10. [结论](#结论)

## 引言
`scripts/postinstall-patch-aurora.js` 是一个 Hexo 站点在安装依赖后执行的 Node.js 脚本。它直接读取并改写 `node_modules` 中已安装的第三方包源码，属于典型的“字符串级 monkey patch”：通过精确匹配目标源码片段，再替换为修正后的代码片段，从而修复上游 `hexo-plugin-aurora`、`hexo-theme-aurora` 以及 `hexo-generator-baidu-sitemap` 中的缺陷。

该脚本由 `package.json` 的 `postinstall` 钩子自动触发，因此每次执行 `npm ci` 或 `npm install` 时都会重新应用补丁。它还配合 `scripts/patch-categories-chunk.js` 在构建完成后向静态产物注入分类增强逻辑。

## 项目结构
本仓库中与 Aurora 修补相关的核心位置如下：

```mermaid
graph TB
  PKG["package.json<br/>定义 postinstall 钩子"] --> SCRIPT["scripts/postinstall-patch-aurora.js<br/>安装后修补 node_modules"]
  SCRIPT --> HEXO_PLUGIN["node_modules/hexo-plugin-aurora<br/>lib/generators/index.js<br/>lib/generators/site.js<br/>lib/helpers/mapper.js"]
  SCRIPT --> HEXO_THEME["node_modules/hexo-theme-aurora<br/>layout/index.ejs<br/>source/static/js/*.js"]
  SCRIPT --> BAIKU["node_modules/hexo-generator-baidu-sitemap<br/>baidusitemap.ejs"]
  BUILD["scripts/patch-categories-chunk.js<br/>构建后修补 public 产物"] --> PUBLIC["public/<br/>index.html 等 HTML 及 static/js/categories.js"]
```

**图表来源**
- [package.json:4-14](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L4-L14)
- [scripts/postinstall-patch-aurora.js:1-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L295)
- [scripts/patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

**章节来源**
- [package.json:4-14](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L4-L14)
- [scripts/postinstall-patch-aurora.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L20)
- [scripts/patch-categories-chunk.js:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L10)

## 核心组件
`postinstall-patch-aurora.js` 的核心职责可以归纳为三类：

| 类别 | 负责内容 | 关键行为 |
|---|---|---|
| 插件修补 | `hexo-plugin-aurora` | 添加默认 Categories 页、修复 slug 目录前缀、修复 SiteGenerator early return、优化搜索索引字段 |
| 主题修补 | `hexo-theme-aurora` | 重排导航菜单、修正 Vue Router 路由、修复 html lang、注入 OG 元信息、撤销 ES module bundle 的反向缓存查询串 |
| 生成器修补 | `hexo-generator-baidu-sitemap` | 修复百度 Sitemap 双斜杠路径问题 |

脚本以“存在性检查 + 特征字符串匹配 + 安全替换”的方式工作：若目标文件不存在，则跳过；若已经打过补丁，也尽量通过日志提示跳过；只有当匹配到已知上游模式时才写入磁盘。

**章节来源**
- [scripts/postinstall-patch-aurora.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L20)
- [scripts/postinstall-patch-aurora.js:21-199](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L199)
- [scripts/postinstall-patch-aurora.js:201-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L201-L295)

## 架构总览
下图展示一次典型安装和构建流程中，修补脚本如何介入第三方包和最终静态产物：

```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant NPM as "npm 安装器"
    participant Hook as "postinstall 钩子"
    participant Patch as "postinstall-patch-aurora.js"
    participant Plugin as "hexo-plugin-aurora"
    participant Theme as "hexo-theme-aurora"
    participant Baidu as "baidu-sitemap"
    participant Build as "hexo generate"
    participant PostBuild as "patch-categories-chunk.js"
    participant Public as "public 静态产物"

    Dev->>NPM: npm ci / npm install
    NPM->>Hook: 执行 scripts/postinstall-patch-aurora.js
    Hook->>Patch: 加载脚本
    Patch->>Plugin: 读写 generators/index.js / site.js / mapper.js
    Patch->>Theme: 读写 layout/index.ejs / source/static/js/*.js
    Patch->>Baidu: 重写 baidusitemap.ejs
    Patch-->>Dev: 输出各补丁是否跳过或成功
    Dev->>Build: hexo generate
    Build->>Public: 生成 index.html 等页面
    Dev->>PostBuild: node scripts/patch-categories-chunk.js
    PostBuild->>Public: 写入 categories.js 并注入 script 标签
```

**图表来源**
- [package.json:4-14](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L4-L14)
- [scripts/postinstall-patch-aurora.js:1-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L295)
- [scripts/patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

## 详细补丁分析

### 补丁 1：Categories 默认页缺失与页面路径硬编码
- **目标文件**：`node_modules/hexo-plugin-aurora/lib/generators/index.js`
- **上游缺陷**：`defaultPages` 不包含 `Categories`，导致 `/categories` 返回 404；同时页面路径使用 `page.toLocaleLowerCase()` 硬编码，不能正确跟随菜单配置。
- **匹配策略**：查找包含 `const defaultPages = ['Tags', 'Archives', 'Links']` 的行。
- **替换效果**：
  - 将 `Categories` 加入默认页面列表。
  - 将页面路径从固定小写改为优先取 `themeConfig.menu[page].path`，并去掉开头斜杠，否则回退到原行为。
- **升级后失效表现**：如果上游重构了 `defaultPages` 初始化方式，正则不再命中，控制台会输出 `Skip Patch 1: already patched`，但实际是“未找到匹配”，需要检查上游源码变化。

```mermaid
flowchart TD
  Start(["进入补丁 1"]) --> CheckFile["检查 generators/index.js 是否存在"]
  CheckFile --> Read["读取文件内容"]
  Read --> MatchDefault{"是否包含原始 defaultPages 行？"}
  MatchDefault -->|否| Skip1["输出 Skip Patch 1"]
  MatchDefault -->|是| ReplaceDefault["追加 Categories 到默认页"]
  ReplaceDefault --> MatchPath{"是否包含 path 模板行？"}
  MatchPath -->|否| Write1["写入修改后的文件"]
  MatchPath -->|是| ReplacePath["用 themeConfig.menu 推导 path"]
  ReplacePath --> Write1
  Write1 --> Done1(["完成补丁 1"])
```

**图表来源**
- [scripts/postinstall-patch-aurora.js:21-49](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L49)

**章节来源**
- [scripts/postinstall-patch-aurora.js:21-49](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L49)
- [patches/hexo-plugin-aurora-categories.patch:1-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch#L1-L11)

### 补丁 3：导航菜单重排与 Vue Router 路由修正
- **目标文件**：`node_modules/hexo-theme-aurora/source/static/js/*.js`
- **上游缺陷**：内置菜单顺序和字段不符合站点需求；Vue Router 中分类路由仍指向 `/category`。
- **匹配策略**：使用正则匹配一个固定的内置菜单对象常量，其中包含 `About`、`Archives`、`Tags`、`Links` 等键。
- **替换效果**：
  - 把菜单重排为 `Categories`、`Tags`、`Project`、`Archives`、`Contact`、`MessageBoard`、`About`。
  - 将 Vue Router 中 `name:"category"` 的路径从 `/category` 改为 `/categories`。
  - 对已部分打补丁的文件做兼容处理，包括仅更新路由、或统一 `/category` → `/categories`。
- **风险点**：该补丁强依赖菜单对象的完整字面量。如果 Aurora 主题重构了菜单结构，正则无法匹配，脚本只会输出 `menu pattern not found`。

```mermaid
flowchart TD
  ScanJS["扫描 source/static/js 下所有 .js 文件"] --> FindMenu{"是否匹配内置菜单正则？"}
  FindMenu -->|是| ReplaceMenu["替换为站点自定义菜单顺序"]
  ReplaceMenu --> FixRouter["修正 name: category 的路径为 /categories"]
  FixRouter --> WriteJS["写回 JS 文件"]
  FindMenu -->|否| PartialCheck{"是否已包含部分 Categories 字段？"}
  PartialCheck -->|是| RouterOnly["只更新 Vue Router 路径"]
  PartialCheck -->|否| Unknown["输出 menu pattern not found"]
  RouterOnly --> WriteJS
```

**图表来源**
- [scripts/postinstall-patch-aurora.js:51-99](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L51-L99)

**章节来源**
- [scripts/postinstall-patch-aurora.js:51-99](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L51-L99)

### 补丁 3b：为旧路由生成跳转页
- **目标文件**：`node_modules/hexo-plugin-aurora/lib/generators/index.js`
- **目的**：除了主分类路由改为 `/categories`，还要保留 `/category` 跳转到分类页的体验。
- **实现方式**：在 `site.pages.forEach` 之前插入一段 `pageData.push`，让生成器额外创建一个 `category/index.html` 占位页面。
- **幂等性**：通过判断注释 `// PATCHED: redirect /category` 避免重复注入。

**章节来源**
- [scripts/postinstall-patch-aurora.js:101-129](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L101-L129)

### 补丁 4：SiteGenerator 提前返回导致构建崩溃
- **目标文件**：`node_modules/hexo-plugin-aurora/lib/generators/site.js`
- **上游缺陷**：在抛出 `Aurora Plugin Error` 后存在 `return;`，使类或模块提前退出；此外直接访问 `themePack.version` 可能因 `themePack` 为空而崩溃。
- **替换效果**：
  - 移除错误抛出后的 `return;`，保证后续逻辑继续执行。
  - 给 `themePack.version` 加空值保护，默认使用 `"unknown"`。
- **重要性**：这是避免 Aurora 插件初始化失败后整站构建崩溃的关键补丁。

```mermaid
flowchart TD
  Entry(["进入 site.js 补丁"]) --> ReadSite["读取 site.js"]
  ReadSite --> RemoveReturn["移除 throwError 后的 return"]
  RemoveReturn --> GuardVersion["为 themePack.version 增加空值保护"]
  GuardVersion --> WriteSite["写回 site.js"]
  WriteSite --> Done4(["完成补丁 4"])
```

**图表来源**
- [scripts/postinstall-patch-aurora.js:131-150](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L131-L150)

**章节来源**
- [scripts/postinstall-patch-aurora.js:131-150](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L131-L150)

### 补丁 6：百度 Sitemap 双斜杠路径
- **目标文件**：`node_modules/hexo-generator-baidu-sitemap/baidusitemap.ejs`
- **上游缺陷**：拼接 `config.url`、根路径与文章路径时产生 `///` 双斜杠，导致搜索引擎收录异常。
- **修复方式**：脚本直接重写整个 EJS 模板，确保：
  - `baiduUrl` 末尾多余斜杠被清理后再补单斜杠。
  - `post.path` 去除开头斜杠后再拼接。
- **幂等性**：通过检测旧补丁特征字符串避免重复覆盖。

**章节来源**
- [scripts/postinstall-patch-aurora.js:152-176](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L152-L176)

### 补丁 5：搜索索引正文过大与标签分类不可搜
- **目标文件**：`node_modules/hexo-plugin-aurora/lib/helpers/mapper.js`
- **上游缺陷**：
  - 搜索索引包含截断后的正文，体积大且命中率低。
  - 索引字段中包含 `tags_index`、`categories_index`，但前端搜索逻辑不读取它们。
- **修复方式**：把 `content` 改为标题、扁平化标签、扁平化分类的组合，并以 `'Untitled'` 兜底保证非空。
- **兼容性**：同时支持上游原始写法与旧补丁截断版两种形态。

```mermaid
flowchart TD
  ReadMapper["读取 mapper.js"] --> CheckPatched{"是否已是新 content 字段？"}
  CheckPatched -->|是| Skip5a["输出 Skip Patch 5"]
  CheckPatched -->|否| KnownShape{"是否匹配已知 content 字段形状？"}
  KnownShape -->|否| Skip5b["输出 search mapper content field not in a known shape"]
  KnownShape -->|是| ReplaceContent["替换为标题+标签+分类"]
  ReplaceContent --> WriteMapper["写回 mapper.js"]
  WriteMapper --> Done5(["完成补丁 5"])
```

**图表来源**
- [scripts/postinstall-patch-aurora.js:178-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L178-L200)

**章节来源**
- [scripts/postinstall-patch-aurora.js:178-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L178-L200)

### 补丁 7：HTML lang=en 改为 zh-CN
- **目标文件**：`node_modules/hexo-theme-aurora/layout/index.ejs`
- **缺陷**：页面 `<html>` 语言标记为英文，不利于中文 SEO 与浏览器本地化。
- **修复**：将 `lang="en"` 替换为 `lang="zh-CN"`。

**章节来源**
- [scripts/postinstall-patch-aurora.js:202-213](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L202-L213)

### 补丁 8：注入 OG、Canonical 与 Google 站点验证
- **目标文件**：同上 `layout/index.ejs`
- **缺陷**：缺少 Open Graph、Twitter Card、canonical 与 Google 站点验证。
- **修复**：在 `<meta charset>` 之后注入站点元信息。
- **幂等性**：通过检测是否已包含 `og:title` 判断是否跳过。

**章节来源**
- [scripts/postinstall-patch-aurora.js:201-221](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L201-L221)

### 补丁 9：统计 JSON 缓存破坏
- **目标文件**：`node_modules/hexo-theme-aurora/source/static/js/*.js`
- **缺陷**：`/statistic.json` 可能被 CDN 长期缓存，导致统计数据不刷新。
- **修复**：在请求后附加 `?v=` + 当前时间戳。
- **注意**：这仅作用于 JSON 资源，不会造成 ES module 重复实例化。

**章节来源**
- [scripts/postinstall-patch-aurora.js:223-240](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L223-L240)

### 补丁 10：撤销 ES Module Bundle 反向缓存查询串
- **目标文件**：同上 `layout/index.ejs`
- **缺陷背景**：如果布局模板给入口 JS bundle 加上 `?v=Date.now()`，会使主 bundle 和懒加载 chunk 被视为不同 URL。由于 Vite 生成的 chunk 使用相对导入，浏览器会加载两份 Vue/router 实例，出现白屏、节点引用为 null 等 SPA 运行时错误。
- **修复**：删除形如 `120aa8f8.js?v=数字` 的查询串，保留文件名哈希带来的自然缓存失效能力。
- **幂等性**：仅当检测到该模式时替换，全新安装时通常是 no-op。

```mermaid
flowchart TD
  CheckLayout["读取 layout/index.ejs"] --> HasQuery{"是否包含带 ?v= 的主 bundle 引用？"}
  HasQuery -->|否| Skip10["输出 Skip Patch 10"]
  HasQuery -->|是| RemoveQuery["删除 120aa8f8.js 上的 ?v= 查询串"]
  RemoveQuery --> WriteLayout["写回 layout/index.ejs"]
  WriteLayout --> Done10(["完成补丁 10"])
```

**图表来源**
- [scripts/postinstall-patch-aurora.js:242-268](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L242-L268)

**章节来源**
- [scripts/postinstall-patch-aurora.js:242-268](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L242-L268)

### 补丁 2：slug 目录前缀导致 %2F 编码
- **目标文件**：`node_modules/hexo-plugin-aurora/lib/helpers/mapper.js`
- **上游缺陷**：当文章 slug 包含目录前缀（例如按分类组织）时，URL 中出现 `%2F`，链接不可点击或解析异常。
- **修复方式**：引入 `flatSlug`，当 `post.slug` 包含 `/` 时只取最后一段；随后用 `flatSlug` 替代原始 `post.slug` 作为路径 slug。
- **幂等性**：通过检测是否已存在 `flatSlug` 判断是否跳过。

**章节来源**
- [scripts/postinstall-patch-aurora.js:270-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L270-L295)

## 依赖关系分析

```mermaid
graph LR
  PKG["package.json"] --> SCRIPT["scripts/postinstall-patch-aurora.js"]
  SCRIPT --> P1["hexo-plugin-aurora<br/>generators/index.js"]
  SCRIPT --> P2["hexo-plugin-aurora<br/>generators/site.js"]
  SCRIPT --> P3["hexo-plugin-aurora<br/>helpers/mapper.js"]
  SCRIPT --> T1["hexo-theme-aurora<br/>layout/index.ejs"]
  SCRIPT --> T2["hexo-theme-aurora<br/>source/static/js/*.js"]
  SCRIPT --> B1["hexo-generator-baidu-sitemap<br/>baidusitemap.ejs"]
  BUILD["scripts/patch-categories-chunk.js"] --> OUT["public/index.html 等"]
```

**图表来源**
- [package.json:16-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L16-L36)
- [scripts/postinstall-patch-aurora.js:21-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L295)
- [scripts/patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

**章节来源**
- [package.json:16-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L16-L36)
- [scripts/postinstall-patch-aurora.js:21-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L295)

## 性能与构建影响

| 方面 | 影响说明 |
|---|---|
| 安装阶段 | `postinstall` 会同步读取和写入多个 `node_modules` 文件，整体开销很小，通常毫秒到几十毫秒。 |
| 构建阶段 | `hexo generate` 本身是主要耗时步骤；修补脚本不参与构建过程。 |
| 搜索索引体积 | 补丁 5 移除正文后，`search.json` 显著变小，减少页面加载时的初始 XHR 体积。 |
| CDN 缓存 | 补丁 9 为 `statistic.json` 加时间戳可绕过 CDN 缓存；补丁 10 撤销主 bundle 的查询串反而恢复浏览器对 Vite 内容哈希文件的正常缓存。 |
| 构建稳定性 | 补丁 4 防止上游插件初始化失败后提前返回导致的构建崩溃。 |

[本节为通用指导，不直接分析具体代码行]

## 故障排查指南

### 一、升级 Aurora 后补丁失效
常见现象与定位方法：

| 现象 | 可能原因 | 排查步骤 |
|---|---|---|
| `/categories` 返回 404 | 补丁 1 未匹配上游 `defaultPages` | 检查控制台是否输出 `Skip Patch 1`，然后查看 `node_modules/hexo-plugin-aurora/lib/generators/index.js` 中默认页初始化方式是否变化 |
| 导航中没有分类或分类路由错误 | 补丁 3 的正则未匹配菜单对象 | 查看控制台 `menu pattern not found`，确认主题 JS 中菜单字面量是否变更 |
| 分类路由仍为 `/category` | 仅更新了菜单但未更新 Vue Router，或旧补丁状态不一致 | 检查主题 JS 中是否仍存在 `name:"category",path:"/category"` |
| 构建时报 Aurora 插件错误 | 补丁 4 未生效，`themePack` 为空或 `return;` 仍存在 | 查看 `node_modules/hexo-plugin-aurora/lib/generators/site.js` |
| 百度 Sitemap 出现 `///` | 补丁 6 被上游覆盖 | 检查 `baidusitemap.ejs` 是否已被还原 |
| 首页白屏或文章页无法打开 | 补丁 10 未撤销 bundle 查询串 | 检查 `layout/index.ejs` 中是否仍有 `120aa8f8.js?v=...` |
| 搜索结果为空或正文过大 | 补丁 5 未匹配 mapper 中的 `content` 字段 | 查看控制台 `search mapper content field not in a known shape` |
| URL 中出现 `%2F` | 补丁 2 未匹配 `pathSlug` 模式 | 查看控制台 `ERROR: Could not find pathSlug pattern in mapper.js` |

### 二、恢复补丁的标准操作

1. **首选：重新安装依赖**
   ```bash
   rm -rf node_modules
   npm ci
   ```
   这会重新下载上游包并再次执行 `postinstall` 钩子。

2. **手动执行补丁脚本**
   ```bash
   node scripts/postinstall-patch-aurora.js
   ```
   适用于只想重新应用补丁而不重装依赖的场景。

3. **重建静态产物**
   ```bash
   hexo clean
   hexo generate
   node scripts/patch-categories-chunk.js
   ```
   `patch-categories-chunk.js` 会在 `public` 中写入 `static/js/categories.js`，并向所有 `index.html` 注入 `<script src="/static/js/categories.js"></script>`。

4. **校验关键文件**
   - `node_modules/hexo-plugin-aurora/lib/generators/index.js`：应包含 `Categories` 与路径修正。
   - `node_modules/hexo-plugin-aurora/lib/generators/site.js`：不应有 `throwError` 后的 `return;`。
   - `node_modules/hexo-plugin-aurora/lib/helpers/mapper.js`：应包含 `flatSlug` 与新 `content` 字段。
   - `node_modules/hexo-theme-aurora/layout/index.ejs`：应为 `lang="zh-CN"`，且不应带 `120aa8f8.js?v=...`。
   - `node_modules/hexo-generator-baidu-sitemap/baidusitemap.ejs`：不应拼接出 `///`。
   - `public/static/js/categories.js`：应存在且被注入到 HTML。

### 三、典型错误日志对照

| 控制台输出 | 含义 | 处理建议 |
|---|---|---|
| `Skip Patch 1: already patched` | 未找到原始 `defaultPages` 行 | 检查上游源码是否变化，必要时手工修复 |
| `Skip Patch 3 (xxx.js): menu pattern not found` | 主题菜单对象结构已变化 | 更新正则或改用更稳定的匹配策略 |
| `Skip Patch 3b: already patched` | 跳转页已注入 | 无需操作 |
| `Skip Patch 5: already patched` | mapper 已是新 content 字段 | 无需操作 |
| `Skip Patch 5: search mapper content field not in a known shape` | 上游 `content` 字段形状变化 | 更新已知形状匹配或手工修补 |
| `ERROR: Could not find pathSlug pattern in mapper.js` | slug 补丁的正则未匹配 | 检查 mapper 中 `pathSlug` 定义是否变化 |
| `Skip Patch 10: JS bundle cache-bust query not present` | 没有发现需撤销的查询串 | 通常表示已干净或未误加 |

**章节来源**
- [scripts/postinstall-patch-aurora.js:21-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L295)
- [scripts/patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

## 版本兼容性注意事项

| 项目 | 仓库中声明的版本 | 兼容性提醒 |
|---|---:|---|
| Hexo | `^8.1.2` | 脚本假设 Hexo 能正常运行 `hexo generate` 与 `hexo clean` |
| hexo-plugin-aurora | `^1.8.4` | 补丁基于其 `lib/generators/index.js`、`site.js`、`helpers/mapper.js` 的结构 |
| hexo-theme-aurora | `^2.5.3` | 补丁依赖 `layout/index.ejs` 与 `source/static/js/*.js` 的存在与大致结构 |
| hexo-generator-baidu-sitemap | `^0.1.9` | 补丁重写 `baidusitemap.ejs`，要求该包提供此模板文件 |

**重要原则**：
- 只要这些包的内部文件路径和关键字符串保持不变，补丁通常可以复用。
- 一旦上游重构源码（变量名、模板结构、ESM/CJS 布局变化），就需要重新审视脚本中的正则和字符串匹配。
- `package.json` 中使用 `^` 允许小版本升级，因此升级后必须检查控制台输出，而不是只看构建是否报错。

**章节来源**
- [package.json:16-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L16-L36)
- [scripts/postinstall-patch-aurora.js:21-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L21-L295)

## 结论
`scripts/postinstall-patch-aurora.js` 是该站点对抗 Aurora 生态上游缺陷的“最后一道防线”。它并不改变业务源码，而是针对已安装的第三方包进行最小范围的字符串级修补，涵盖分类页缺失、slug 编码、生成器崩溃、Sitemap 路径、SEO 元信息、CDN 缓存与 ES module 白屏等 10 余处问题。

在实际运维中，推荐始终通过 `npm ci` 或手动执行脚本恢复补丁，并在每次升级 `hexo-plugin-aurora`、`hexo-theme-aurora` 或 `hexo-generator-baidu-sitemap` 后检查控制台输出与关键文件。若上游源码发生结构性变化，则需要扩展或重写对应补丁的匹配逻辑，以保持自动化修补的安全性和可维护性。