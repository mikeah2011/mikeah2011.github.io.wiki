# 博客文章目录（source/_posts/）

**本文引用的文件**

- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [scripts/patch-categories-chunk.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js)
- [scaffolds/post.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scaffolds/post.md)

## 目录
1. [引言](#引言)
2. [项目结构总览](#项目结构总览)
3. [分类目录规范](#分类目录规范)
4. [历史分类归并机制](#历史分类归并机制)
5. [URL Slug 映射规则](#url-slug-映射规则)
6. [新增技术文章操作清单](#新增技术文章操作清单)
7. [各分类篇数分布表](#各分类篇数分布表)
8. [构建与分类页脚本](#构建与分类页脚本)
9. [常见问题与排错](#常见问题与排错)
10. [结论](#结论)

## 引言
`source/_posts/` 是 Hexo 博客的正文内容根目录。该仓库采用“按主题领域划分分类目录”的组织方式，所有 Markdown 文章按所属技术方向放入对应子目录。配合 `_config.yml` 中的分类配置和 `scripts/patch-categories-chunk.js` 的后处理脚本，站点能够自动生成分类页、统计各分类文章数量，并把历史旧分类名合并到当前分类中。

## 项目结构总览
```mermaid
graph TB
    site["Hexo 站点"] --> source["source 目录"]
    source --> posts["source/_posts/<分类>/"]
    source --> images["source/images/"]
    source --> categories_page["source/categories/index.md"]
    config["_config.yml"] --> permalink["permalink: /post/:name/"]
    config --> category_map["category_map<br/>历史分类 → 当前 slug"]
    build_script["scripts/patch-categories-chunk.js"] --> public_js["public/static/js/categories.js"]
    build_script --> html_inject["向 HTML 注入分类脚本"]
```

**图表来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)

**章节来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)

## 分类目录规范
`source/_posts/` 下每个一级子目录代表一个技术分类。根据仓库现状，主要分类目录包括：

| 分类目录 | 含义 | 说明 |
|---|---|---|
| `ai` | AI、大模型、Agent、RAG | 目前规模较大的技术热点领域 |
| `architecture` | 系统架构与设计模式 | 微服务、DDD、CQRS、事件驱动等 |
| `database` | 数据库相关 | MySQL、PostgreSQL、Redis、MongoDB、索引优化等 |
| `devops` | DevOps 与运维 | Docker、Kubernetes、CI/CD、监控、SRE |
| `frontend` | 前端开发 | Vue、React、TypeScript、CSS、构建工具 |
| `go` | Go 语言与云原生 | Go 并发、微服务、云原生实践 |
| `macos` | macOS 开发与工具链 | Homebrew、终端、开发环境配置 |
| `misc` | 杂项 | 工具、效率、杂记等非核心工程主题 |
| `mobile` | 移动端开发 | iOS、Android、跨平台方案 |
| `mq` | 消息队列 | RabbitMQ、Kafka、Outbox 等 |
| `network` | 网络协议与安全基础 | TCP/IP、HTTP、DNS、负载均衡 |
| `php` | PHP 与 Laravel | 生态最庞大的分类之一 |
| `python` | Python | 数据处理、脚本、自动化 |
| `rust` | Rust 与系统编程 | Rust、WebAssembly |
| `security` | Web 安全 | OWASP、认证授权、加密 |
| `engineering` | 工程实践 | 代码质量、测试、文档、流程 |
| `elixir` | Elixir 与函数式编程 | Phoenix、OTP |

新增分类时，应遵循以下原则：

1. 使用英文小写目录名，例如新增 Java 分类时使用 `java`。
2. 在 `_config.yml` 的 `category_map` 中添加新分类映射。
3. 在 `scripts/patch-categories-chunk.js` 的 `CAT_META` 对象中添加图标、描述和颜色。
4. 将文章放在 `source/_posts/<新分类>/<标题>.md`。
5. 文章图片统一放在 `source/images/`，正文通过 `/images/<文件名>` 引用。

**章节来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)

## 历史分类归并机制
`_config.yml` 中的 `category_map` 承担分类别名与历史兼容职责。它把多个历史分类名指向同一个当前分类 slug。例如：

- `PHP`、`Laravel`、`frameworks`、`05_php/laravel`、`Laravel/PHP`、`PHP/Laravel` 都映射到 `php`。
- `AI`、`AI Agent`、`AI-Agent`、`AI/Agent`、`AI/ML`、`AI 工程化`、`AI/架构` 都映射到 `ai`。
- `Frontend` 映射到 `frontend`。
- `DevOps` 映射到 `devops`。
- `Architecture` 映射到 `architecture`。
- `Engineering` 映射到 `engineering`。
- `Misc` 映射到 `misc`。
- `Network` 映射到 `network`。
- `Kafka`、`MQ` 映射到 `mq`。
- `Rust` 映射到 `rust`。

这种设计的好处是：旧文章的 front-matter 分类字段不需要修改，也能被正确归入当前分类。

```mermaid
flowchart TD
    old_name["历史分类名<br/>如 PHP、AI、MQ"] --> map["category_map 映射"]
    map --> slug["当前分类 slug<br/>如 php、ai、mq"]
    slug --> url["生成 URL slug"]
    slug --> count["分类统计计数"]
    slug --> ui["分类页显示名称"]
```

**图表来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)

**章节来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)

## URL Slug 映射规则
站点永久链接格式为：

```
permalink: /post/:name/
```

这意味着文章最终 URL 由 `:name` 决定。对于 Hexo 而言，`:name` 通常来自文章的 front-matter 或文件名；结合默认配置 `new_post_name: :title.md`，新建文章时如果没有显式设置 front-matter `slug`，URL 通常会基于文章标题或文件名生成。

关键规则如下：

| 配置项 | 行为 |
|---|---|
| `permalink: /post/:name/` | 所有文章路径以 `/post/` 开头 |
| `new_post_name: :title.md` | scaffold 默认使用标题作为文件名 |
| `filename_case: 0` | 文件名大小写处理方式由 Hexo 默认策略控制 |
| `category_dir: categories` | 分类列表输出到 `source/categories` |

front-matter 中的 `category` 字段主要用于分类归属和统计，不一定直接决定 URL slug。如果希望 URL 完全可控，应在 front-matter 中显式设置 `slug`。

```mermaid
sequenceDiagram
    participant Author as "作者"
    participant Hexo as "Hexo 生成器"
    participant Config as "_config.yml"
    participant Post as "Markdown 文章"
    participant Site as "站点 URL"

    Author->>Post: 写入 title、date、tags、category
    Hexo->>Config: 读取 permalink
    Hexo->>Post: 解析 front-matter
    Hexo->>Site: 生成 /post/<slug>/
    Note over Hexo,Site: category 影响分类归属与统计<br/>slug 决定最终 URL
```

**图表来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scaffolds/post.md:1-5](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scaffolds/post.md#L1-L5)

**章节来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scaffolds/post.md:1-5](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scaffolds/post.md#L1-L5)

## 新增技术文章操作清单
新增一篇技术文章时，请按以下顺序操作：

1. **选择分类目录**  
   判断文章属于哪个技术领域，例如 `ai`、`php`、`database`、`devops`、`frontend` 等。

2. **使用 scaffold 生成文章骨架**  
   使用 Hexo 的 scaffold 功能生成 post 模板。模板位于 `scaffolds/post.md`，包含 `title`、`date`、`tags` 等字段。

3. **创建 Markdown 文件**  
   将生成的文章放入 `source/_posts/<分类>/<标题>.md`。建议文件名使用语义化的英文或拼音，避免特殊字符。

4. **填写 front-matter**  
   - `title`：文章标题  
   - `date`：发布日期  
   - `tags`：标签数组  
   - `category`：分类名。若使用历史分类名，会被 `category_map` 自动归并到当前 slug  
   - `slug`：可选，用于固定 URL slug

5. **保存图片**  
   将图片放入 `source/images/`。推荐按主题或专题建立子目录，例如 `source/images/<专题名>/<图片名>`。

6. **正文引用图片**  
   在 Markdown 正文中使用 `/images/<文件名>` 引用图片。注意不要写成相对路径，除非确认与 Hexo 资源路径一致。

7. **本地预览**  
   运行 Hexo 本地服务器，检查：
   - URL 是否为 `/post/<slug>/`
   - 分类是否正确显示
   - 图片是否能正常加载

8. **提交变更**  
   提交 Markdown、front-matter 和图片变更，并确认分类页能正确统计新增文章。

```mermaid
flowchart TD
    Start(["开始新增文章"]) --> Choose["选择分类目录"]
    Choose --> Scaffold["使用 scaffold 生成 post.md"]
    Scaffold --> Write["填写 front-matter"]
    Write --> Save["保存到 source/_posts/<分类>/<标题>.md"]
    Save --> Image["保存图片到 source/images/"]
    Image --> Reference["正文用 /images/<name> 引用"]
    Reference --> Preview["本地预览验证"]
    Preview --> Commit["提交变更"]
    Commit --> End(["完成"])
```

**图表来源**
- [scaffolds/post.md:1-5](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scaffolds/post.md#L1-L5)
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)

**章节来源**
- [scaffolds/post.md:1-5](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scaffolds/post.md#L1-L5)
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)

## 各分类篇数分布表
根据仓库 `source/_posts/` 的结构，当前可识别的分类目录及其大致规模如下：

| 分类目录 | 文章数量 | 规模等级 | 说明 |
|---|---:|---|---|
| `php` | 221 | 最大 | PHP 与 Laravel 生态内容最多 |
| `architecture` | 165 | 很大 | 架构与设计模式体系完整 |
| `devops` | 103 | 很大 | DevOps、容器、CI/CD 覆盖较全 |
| `ai` | 87 | 大 | AI、Agent、LLM 是当前热点 |
| `database` | 93 | 大 | 数据库主题内容丰富 |
| `frontend` | 77 | 大 | 前端框架与工具链 |
| `macos` | 36 | 中等 | macOS 开发与工具链 |
| `engineering` | 27 | 中等 | 工程实践类文章 |
| `misc` | 11 | 小 | 杂项与工具笔记 |
| `go` | 7 | 小 | Go 语言与云原生 |
| `mobile` | 6 | 小 | 移动端开发 |
| `network` | 5 | 小 | 网络协议与基础设施 |
| `rust` | 6 | 小 | Rust 与系统编程 |
| `security` | 5 | 小 | Web 安全主题 |
| `mq` | 3 | 小 | 消息队列专项 |
| `elixir` | 1 | 极小 | Elixir 与函数式编程 |
| `python` | 未列出 | 待确认 | 目录存在但仓库结构中未显示具体数量 |

说明：
- `php` 是历史最久、积累最多的分类。
- `architecture`、`devops`、`ai`、`database`、`frontend` 是目前技术栈的主要方向。
- `mq`、`security`、`network`、`mobile`、`elixir` 等属于专项或新兴领域。
- 贡献者应根据自身专长选择分类，避免把所有内容堆到热门分类。

**章节来源**
- [README 项目结构概览](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.)

## 构建与分类页脚本
`scripts/patch-categories-chunk.js` 是一个 Hexo 构建后的补丁脚本，负责：

1. 将分类元数据写入 `public/static/js/categories.js`。
2. 向 `public/` 下的 HTML 文件注入该脚本。
3. 将 `public/page/404.html` 复制到 `public/404.html`，供 GitHub Pages 使用。
4. 通过 `require.main === module` 保护，避免 Hexo 启动阶段把它当作插件加载。

该脚本中的分类元数据包含：
- 分类 slug
- 图标 emoji
- 分类描述
- 分类颜色

因此，新增分类时必须同时更新两处：
- `_config.yml` 的 `category_map`
- `scripts/patch-categories-chunk.js` 的 `CAT_META`

```mermaid
flowchart LR
    hexo_build["hexo generate"] --> patch_script["scripts/patch-categories-chunk.js"]
    patch_script --> write_js["写入 public/static/js/categories.js"]
    patch_script --> inject_html["注入 script 标签"]
    patch_script --> copy_404["复制 404.html 到根目录"]
    user_visit["访问 /categories"] --> fetch_api["获取 /api/categories.json"]
    fetch_api --> render_ui["渲染分类页与文章列表"]
```

**图表来源**
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)
- [scripts/patch-categories-chunk.js:201-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L201-L228)

**章节来源**
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)
- [scripts/patch-categories-chunk.js:201-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L201-L228)

## 常见问题与排错
| 问题 | 可能原因 | 处理方法 |
|---|---|---|
| 新分类不在分类页显示 | 只更新了 `_config.yml`，未更新脚本 | 同步更新 `scripts/patch-categories-chunk.js` 的 `CAT_META` |
| 历史文章分类不生效 | 未在 `category_map` 中添加别名 | 将历史分类名加入 `_config.yml` 的 `category_map` |
| 文章 URL 不符合预期 | 没有显式设置 `slug` | 在 front-matter 中设置 `slug` |
| 图片无法加载 | 使用了错误路径 | 使用 `/images/<文件名>` 引用 `source/images/` 中的图片 |
| 分类页报错或空白 | 构建后未执行补丁脚本 | 执行 `node scripts/patch-categories-chunk.js` |
| 分类统计数量不正确 | 分类 slug 与 front-matter 不一致 | 检查 `category_map`、front-matter `category` 和目录名 |
| 404 页面异常 | GitHub Pages 未找到根级 404 | 确保构建后脚本已复制 `404.html` |

**章节来源**
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [scripts/patch-categories-chunk.js:1-228](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L228)

## 结论
`source/_posts/` 的核心组织原则是：**目录即分类、front-matter 定归属、URL 由 slug 控制、历史分类通过映射兼容**。贡献者新增文章时，应优先选择合适的分类目录，保持 front-matter 简洁准确，并使用统一的图片路径。新增分类不是只改一处配置，而需要同步更新 `_config.yml` 和 `scripts/patch-categories-chunk.js`，否则分类页不会显示新的图标、描述和颜色。

当前内容规模以 `php`、`architecture`、`devops`、`ai`、`database`、`frontend` 为主力方向；`mq`、`security`、`network`、`mobile`、`elixir`、`go`、`rust` 等仍具备扩展空间。贡献者可根据自身技术栈补充这些领域的内容，使博客的知识结构更加均衡。