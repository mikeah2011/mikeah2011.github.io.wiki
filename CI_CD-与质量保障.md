# CI/CD 与质量保障

**本文引用的文件**

- [.github/workflows/pages.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml)
- [.github/workflows/lint-posts.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml)
- [.githooks/pre-commit](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [scripts/postinstall-patch-aurora.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js)
- [scripts/patch-categories-chunk.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能优化](#性能优化)
8. [故障排查清单](#故障排查清单)
9. [结论](#结论)

## 简介
本文档面向本 Hexo 站点仓库的持续集成、持续部署与内容质量保障流程，重点说明以下方面：
- GitHub Actions 中 `pages.yml` 的构建与部署流水线。
- `lint-posts.yml` 的图片引用校验规则。
- `.githooks/pre-commit` 的本地暂存区扫描逻辑。
- 关闭预压缩带来的构建性能收益。
- 内存不足时的 Node.js 参数设置。
- `db.json` 过大时的清理策略。
- 常见构建失败与 Lint 拦截问题的排查步骤。

## 项目结构
与本次文档相关的代码和配置主要分布在以下位置：
- `.github/workflows/`：GitHub Actions 工作流。
- `.githooks/`：Git 钩子脚本。
- `scripts/`：安装后补丁与构建后修补脚本。
- `_config.yml`：Hexo 站点配置，包含压缩开关。
- `package.json`：npm 脚本与依赖声明。

```mermaid
graph TB
    subgraph "CI 工作流"
        A[".github/workflows/pages.yml"]
        B[".github/workflows/lint-posts.yml"]
    end
    subgraph "本地质量门禁"
        C[".githooks/pre-commit"]
    end
    subgraph "构建与主题修补"
        D["package.json"]
        E["scripts/postinstall-patch-aurora.js"]
        F["scripts/patch-categories-chunk.js"]
        G["_config.yml"]
    end
    A --> D
    A --> E
    D --> F
    D --> G
    B --> C
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [scripts/postinstall-patch-aurora.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L20)
- [scripts/patch-categories-chunk.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L20)
- [_config.yml:201-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L201-L234)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [_config.yml:201-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L201-L234)

## 核心组件
本项目的质量保障由三层组成：
1. **本地 Git 钩子**：在提交前快速拦截有问题的图片引用。
2. **文章 Lint 工作流**：对 `source/_posts` 下的 Markdown 进行更严格的图片路径检查。
3. **Pages 构建与部署工作流**：在 main 分支 push 时构建静态站点并部署到 GitHub Pages。

这三层共同保证：
- 编辑器生成的临时资源不会被提交。
- 不会引入本机绝对路径或父级逃逸路径。
- 构建产物可稳定部署。

**章节来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

## 架构总览
Pages 构建与部署是一个两阶段流水线：先构建，再部署；两者通过 `needs` 和 artifact 关联。

```mermaid
sequenceDiagram
    participant GH as "GitHub"
    participant WF as "pages.yml 工作流"
    participant Build as "构建任务"
    participant Deploy as "部署任务"
    participant Pages as "GitHub Pages"

    GH->>WF: "向 main 推送代码"
    WF->>Build: "触发 build 任务"
    Build->>Build: "检出代码"
    Build->>Build: "安装 Node.js 24"
    Build->>Build: "执行 npm ci"
    Build->>Build: "运行 postinstall 补丁"
    Build->>Build: "执行 npm run build"
    Build-->>WF: "上传 public 为 pages artifact"
    WF->>Deploy: "build 成功后触发 deploy"
    Deploy->>Pages: "部署 pages artifact"
    Pages-->>GH: "返回页面 URL"
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

## 详细组件分析

### Pages 构建与部署流水线
`pages.yml` 定义了一个名为 `Pages` 的工作流，主要职责是：
- 监听 `main` 分支 push。
- 忽略不相关的文档和模板变更。
- 使用 Ubuntu Runner 和 Node.js 24。
- 使用 `npm ci` 安装依赖。
- 执行安装后补丁。
- 执行构建。
- 上传 `./public` 作为 Pages artifact。
- 将 artifact 部署到 GitHub Pages。

关键设计点：
- `concurrency.group: pages` 且 `cancel-in-progress: false`，表示同一 group 内的重复构建不会取消正在进行的构建，适合 Pages 发布场景。
- `permissions` 明确授予 `contents: read`、`pages: write`、`id-token: write`。
- `deploy` 任务依赖 `build` 任务，并通过 `environment: github-pages` 启用官方 Pages 部署。

```mermaid
flowchart TD
    Start(["main 分支 push"]) --> Filter{"是否忽略的文件？"}
    Filter -->|是| Skip["跳过构建"]
    Filter -->|否| Checkout["检出代码"]
    Checkout --> SetupNode["安装 Node.js 24"]
    SetupNode --> NpmCi["npm ci 安装依赖"]
    NpmCi --> PatchAurora["执行 postinstall 补丁"]
    PatchAurora --> Build["npm run build"]
    Build --> Upload["上传 ./public"]
    Upload --> Deploy["部署到 GitHub Pages"]
    Deploy --> End(["完成"])
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

### 图片引用 Lint 规则
`lint-posts.yml` 针对 `source/_posts/**` 和自身工作流文件触发，核心任务是 `check-image-refs`，其目标是防止三类问题进入仓库：

| 类型 | 匹配模式 | 原因 | 建议修复 |
|---|---|---|---|
| 绝对本地路径 | `/Users/*`、`/home/*`、`file://*` | 仅在作者本机有效，CI 无法访问 | 把图片放到 `source/images/`，使用相对或站点根路径 |
| 父级逃逸路径 | `../*`、`*/../*` | 可能指向站点外部路径 | 改为站点内受控路径 |
| 编辑器资源 | `*.assets/*` | Typora 等编辑器自动生成的附属资源 | 删除临时资源，只保留迁移后的图片 |

该工作流会遍历所有 Markdown，提取 `![](url)` 和 `<img src="...">` 中的链接，并对每条链接执行上述三类检查。只要发现任一坏链接，就输出带文件和行号的错误，并退出非零状态。

```mermaid
flowchart TD
    Start(["Lint 开始"]) --> FindFiles["查找 source/_posts 下的 .md 文件"]
    FindFiles --> ScanLines["逐行扫描图片语法"]
    ScanLines --> ExtractUrls["提取 ![]() 和 <img src> 中的 URL"]
    ExtractUrls --> CheckLocal{"是否为绝对本地路径？"}
    CheckLocal -->|是| ReportLocal["报告绝对本地路径错误"]
    CheckLocal -->|否| CheckEscape{"是否包含父级逃逸？"}
    CheckEscape -->|是| ReportEscape["报告父级逃逸路径错误"]
    CheckEscape -->|否| CheckEditor{"是否为 *.assets 编辑器资源？"}
    CheckEditor -->|是| ReportEditor["报告编辑器资源路径错误"]
    CheckEditor -->|否| Next["继续下一条"]
    ReportLocal --> Collect["收集错误"]
    ReportEscape --> Collect
    ReportEditor --> Collect
    Next --> More{"还有链接吗？"}
    Collect --> More
    More -->|是| ExtractUrls
    More -->|否| Result{"是否有错误？"}
    Result -->|是| Fail["工作流失败"]
    Result -->|否| Pass["Lint 通过"]
```

**图示来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

### 本地 pre-commit 钩子
`.githooks/pre-commit` 的目标是在提交前拦截有问题的图片引用，避免开发者先把坏链接提交到仓库，再由 CI 发现。

它的工作方式：
1. 获取当前暂存区中被添加、修改或复制的 `source/_posts/` 下 `.md` 文件。
2. 如果没有相关 Markdown，直接放行。
3. 对每个文件扫描图片语法。
4. 提取 URL 并判断三类坏路径。
5. 如果存在坏链接，打印提示并退出非零状态，阻止提交。
6. 否则清理临时文件并放行。

与 CI 保持一致的好处：
- 开发者在本地就能得到反馈，减少无效 push。
- CI 日志更少被相同问题污染。
- 本地与 CI 的规则同源，降低“本地通过但 CI 失败”的心智负担。

```mermaid
flowchart TD
    HookStart["pre-commit 钩子执行"] --> GetStaged["读取暂存区变更文件"]
    GetStaged --> HasMarkdown{"是否存在 source/_posts/*.md？"}
    HasMarkdown -->|否| Allow["允许提交"]
    HasMarkdown -->|是| ScanPost["扫描每篇文章的图片引用"]
    ScanPost --> Classify["分类检测：绝对路径 / 父级逃逸 / 编辑器资源"]
    Classify --> BadFound{"是否发现坏链接？"}
    BadFound -->|是| Block["拒绝提交并提示修复"]
    BadFound -->|否| Clean["清理临时文件"]
    Clean --> Allow
```

**图示来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

**章节来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 安装后补丁：Aurora 主题修复
`scripts/postinstall-patch-aurora.js` 在 `npm install` 后运行，用于修复第三方 Aurora 插件和主题的行为。其主要修复包括：
- 将 `Categories` 加入默认页面生成列表。
- 修正分类页面的路径处理。
- 调整前端菜单顺序，加入分类、开源、联系、留言板等菜单项。
- 将旧路由 `/category` 重定向到 `/categories`。
- 修复 SiteGenerator 的早期返回和版本字段访问。
- 修复百度 Sitemap 的双斜杠问题。
- 缩小搜索索引内容，从正文改为标题、标签、分类拼接文本。
- 将布局 HTML 的 lang 属性从 `en` 改为 `zh-CN`。

这个补丁是构建链路的重要前置步骤，因为 CI 的 `npm ci` 会重新安装依赖，必须再次应用补丁。

**章节来源**
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)
- [scripts/postinstall-patch-aurora.js:201-295](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L201-L295)

### 构建后补丁：分类页面增强
`scripts/patch-categories-chunk.js` 在 `hexo generate` 之后运行，负责：
- 写入一个独立的 `categories.js` 到 `public/static/js/`。
- 遍历 `public` 下的 `index.html`，注入该脚本。
- 在客户端动态加载分类数据并渲染分类详情页。
- 处理旧 `/category` 路由跳转到 `/categories`。
- 跳过简历站点等不需要 SPA 行为的目录。

该脚本属于构建后修补，避免直接修改 Hexo 生成的最小化主 JS 包，降低升级风险。

**章节来源**
- [scripts/patch-categories-chunk.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/patch-categories-chunk.js#L1-L200)

## 依赖关系分析
下图展示工作流、脚本与配置文件之间的依赖关系。

```mermaid
graph LR
    PAGES[".github/workflows/pages.yml"] --> PKG["package.json"]
    PAGES --> PATCH_AURORA["scripts/postinstall-patch-aurora.js"]
    PKG --> BUILD["npm run build"]
    BUILD --> HEXO["hexo generate"]
    BUILD --> PATCH_CATEGORIES["scripts/patch-categories-chunk.js"]
    PKG --> CONFIG["_config.yml"]
    LINT[".github/workflows/lint-posts.yml"] --> POSTS["source/_posts/**/*.md"]
    PRECOMMIT[".githooks/pre-commit"] --> POSTS
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [_config.yml:201-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L201-L234)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 性能优化

### 关闭预压缩的收益
根据 `_config.yml` 中的注释，关闭 hexo-yam 的 gzip、brotli 和 zstd 预压缩带来两个主要收益：
- 构建时间从约 160 秒降至约 110 秒。
- 产物数量从 24689 个减少到 8527 个。

原因是：
- GitHub Pages 前面的 Fastly 会做实时压缩。
- 预压缩会为大量静态 JSON 文件重复执行最高档压缩。
- 关闭后，压缩计算不再占用构建阶段 CPU。
- 峰值内存仅下降约 10%，说明内存瓶颈主要来自堆外 I/O，而不是压缩本身。

注意：
- 如果未来改用自建 Nginx 或 Cloudflare 并开启预压缩静态服务，才应重新打开这些选项。

**章节来源**
- [_config.yml:201-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L201-L234)

### 2GB 内存机器 OOM 的 Node.js 内存设置
当机器内存只有 2GB 时，构建 Hexo 站点容易触发 Node.js 堆溢出。`package.json` 提供了本地构建脚本：
- `build:local`：增量构建，设置 `NODE_OPTIONS='--max-old-space-size=4096'`。
- `build:full`：完整构建，同样设置较大堆大小。

建议：
- 在 2GB 内存机器上优先使用 `build:local`。
- 若仍出现 OOM，可在命令前追加更大的堆大小，例如 `--max-old-space-size=4096` 或更高。
- CI 环境通常具备更大内存，但若未来更换 runner，也应评估是否需要同步增大 Node.js 堆上限。

**章节来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

### db.json 超过 400MB 的清理策略
当 Hexo 的数据库文件 `db.json` 超过 400MB 时，会影响本地开发体验和本地构建速度。推荐清理策略：
1. 停止 Hexo server。
2. 备份重要数据（如有需要）。
3. 删除 `db.json`，让 Hexo 重建索引。
4. 重新执行 `npm run clean` 或 `npm run build`。
5. 如果构建仍然很慢，确认是否启用了不必要的预压缩或缓存失效。

补充建议：
- 不要频繁手动编辑 `db.json`。
- 定期清理 `node_modules` 后再 `npm ci`，确保依赖一致。
- 大型站点建议在 CI 上做完整构建验证，避免本地缓存误导性能判断。

[本节为通用维护建议，未直接分析具体文件]

## 故障排查清单

### GitHub Actions 构建失败
常见问题及修复：

| 现象 | 可能原因 | 修复步骤 |
|---|---|---|
| 依赖安装失败 | `package-lock.json` 与实际依赖不一致 | 在本地执行 `npm ci`，确认无报错后提交更新后的 lock 文件 |
| 主题构建异常 | Aurora 插件或主题版本变化导致补丁失效 | 检查 `scripts/postinstall-patch-aurora.js` 是否能正确匹配目标文件 |
| 分类页面 404 | 分类路由或默认页面生成逻辑未生效 | 检查补丁是否添加了 `Categories`，并确认 `/categories` 路径 |
| Pages 部署失败 | 缺少 Pages 权限或 artifact 路径不正确 | 确认 `actions/upload-pages-artifact@v5` 的路径是 `./public` |
| 部署后页面 URL 为空 | `deploy` 任务没有正确输出 `page_url` | 检查 `actions/deploy-pages@v5` 的使用和环境配置 |

参考文件：
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### pre-commit 拦截提交
常见问题及修复：

| 现象 | 可能原因 | 修复步骤 |
|---|---|---|
| 提交被拒绝并提示绝对本地路径 | Markdown 引用了 `/Users/...`、`/home/...` 或 `file://` | 把图片移到 `source/images/`，使用站点内路径 |
| 提示父级逃逸路径 | 引用中包含 `../` | 改为站点内受控路径，避免逃逸 `source` |
| 提示编辑器资源 | 引用了 `*.assets/*` | 删除编辑器临时资源，只保留迁移后的图片 |
| 想跳过检查 | 使用了 `git commit --no-verify` | 不建议绕过，应先修复图片引用 |

参考文件：
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 图片引用校验失败
常见问题及修复：

| 现象 | 可能原因 | 修复步骤 |
|---|---|---|
| CI 报绝对本地路径 | 图片路径来自本地文件系统 | 迁移到 `source/images/`，使用相对路径或 `/images/...` |
| CI 报父级逃逸路径 | Markdown 中使用 `../../` | 改为站点内路径 |
| CI 报编辑器资源 | Typora 等编辑器自动生成 `post.assets` | 删除临时资源，或将图片迁移到站点资源目录 |
| 本地通过但 CI 失败 | 本地 Git hook 未启用或未安装 | 安装 `.githooks/pre-commit`，或在 CI 侧单独运行 lint 规则 |

参考文件：
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 构建缓慢或内存不足
常见问题及修复：

| 现象 | 可能原因 | 修复步骤 |
|---|---|---|
| 构建时间很长 | 启用了高开销的预压缩 | 保持 gzip、brotli、zstd 关闭，除非后端支持预压缩 |
| 2GB 机器 OOM | Node.js 堆太小 | 使用 `build:local`，或增加 `--max-old-space-size` |
| 大站点构建慢 | `db.json` 过大 | 清理 `db.json`，必要时配合 `hexo clean` |
| CI 比本地慢很多 | CI 无本地缓存或依赖不同 | 确认 CI 使用 `npm ci` 和 Node 24，并检查依赖锁文件 |

参考文件：
- [_config.yml:201-234](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L201-L234)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

## 结论
本项目的 CI/CD 与质量保障体系围绕三个层次展开：
- 本地 `pre-commit` 提供即时反馈。
- CI 的 `lint-posts.yml` 保证文章内容规范。
- `pages.yml` 保证 main 分支的代码可以稳定构建并部署到 GitHub Pages。

同时，项目通过关闭预压缩、按需扩大 Node.js 堆内存、谨慎处理 Aurora 主题补丁和分类页面增强脚本，在大规模 Hexo 站点上实现了较稳定的构建体验。对于长期维护，建议：
- 始终使用 `npm ci` 而非 `npm install`。
- 图片统一放在站点资源目录，不使用编辑器临时路径。
- 在本地先修复 Lint 问题，再提交。
- 关注第三方主题和插件版本升级，及时同步补丁脚本。