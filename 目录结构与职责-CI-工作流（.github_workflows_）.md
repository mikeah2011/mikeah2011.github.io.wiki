# CI 工作流（.github/workflows/）

**本文引用的文件**

- [.github/workflows/pages.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml)
- [.github/workflows/lint-posts.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)
- [scripts/postinstall-patch-aurora.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js)
- [.githooks/pre-commit](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细流程分析](#详细流程分析)
6. [依赖与耦合分析](#依赖与耦合分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本仓库的持续集成与部署质量保障由 `.github/workflows/` 下的两个 GitHub Actions 工作流承担：

- `pages.yml`：在推送到 `main` 分支时构建 Hexo 站点，并上传到 GitHub Pages。
- `lint-posts.yml`：对 `source/_posts/**.md` 中的图片引用执行 Lint，拒绝本地绝对路径、父级逃逸路径和编辑器资源目录。

此外，`.githooks/pre-commit` 提供了本地 Git 预提交钩子，用于在代码进入版本库之前拦截同样的问题，使本地开发体验与 CI 保持一致。

## 项目结构
本次文档聚焦以下文件：

| 文件 | 职责 |
|---|---|
| `.github/workflows/pages.yml` | Pages 构建与部署流水线 |
| `.github/workflows/lint-posts.yml` | 文章图片引用 Lint 任务 |
| `package.json` | Node 脚本入口、Hexo 依赖与构建命令 |
| `scripts/postinstall-patch-aurora.js` | 安装后自动修补 Aurora 主题与插件 |
| `.githooks/pre-commit` | 本地 pre-commit 钩子，与 CI 规则对齐 |

```mermaid
graph TB
    A["代码推送或手动触发"] --> B[".github/workflows/pages.yml"]
    A --> C[".github/workflows/lint-posts.yml"]
    D["本地 Git 操作"] --> E[".githooks/pre-commit"]
    B --> F["Node 24 + npm ci"]
    F --> G["postinstall 补丁"]
    G --> H["hexo generate"]
    H --> I["upload-pages-artifact"]
    I --> J["GitHub Pages 部署"]
    C --> K["扫描 source/_posts/*.md"]
    K --> L{"图片引用是否合规"}
    L -->|否| M["Lint 失败"]
    L -->|是| N["Lint 通过"]
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

## 核心组件

### Pages 构建与部署流水线
`pages.yml` 定义了名为 `Pages` 的工作流，主要包含两个作业：

| 阶段 | 行为 |
|---|---|
| 触发条件 | 向 `main` 分支推送；忽略笔记、README、许可证、编辑器配置等无关路径；也支持手动触发 |
| 权限 | 读取仓库内容、写入 Pages、签发 OIDC token |
| 并发控制 | 使用 `pages` 组，不取消正在运行的构建 |
| 构建作业 | 使用 Ubuntu 环境、Node 24、npm ci、手动运行 postinstall 补丁、执行构建、上传 `public` 作为 Pages artifact |
| 部署作业 | 需要构建成功，部署到 `github-pages` 环境 |

关键设计点：

- **Node 24 环境**：通过 `actions/setup-node@v6` 固定为 `24`，并启用 npm 缓存。
- **依赖安装**：使用 `npm ci`，保证可重复安装。
- **postinstall 补丁未自动执行**：工作流显式调用 `node scripts/postinstall-patch-aurora.js`，而不是只跑 `npm ci`。这是因为该项目的 `postinstall` 脚本会直接修改 `node_modules` 下的第三方包文件，CI 中建议显式运行以便日志清晰可控。
- **构建命令**：`npm run build` 对应 `hexo generate && node scripts/patch-categories-chunk.js`。
- **部署产物**：`./public` 被上传为 GitHub Pages artifact。
- **部署目标**：`actions/deploy-pages@v5` 将 artifact 发布到 GitHub Pages。

```mermaid
sequenceDiagram
    participant GH as "GitHub"
    participant WF as "pages.yml"
    participant RUN as "Ubuntu Runner"
    participant NODE as "Node 24"
    participant HEXO as "Hexo 构建"
    participant ART as "Pages Artifact"
    participant DEP as "GitHub Pages"

    GH->>WF: 推送 main 分支
    WF->>RUN: 启动 ubuntu-latest
    RUN->>NODE: setup-node v6, node-version 24
    RUN->>NODE: npm ci
    RUN->>RUN: 执行 postinstall 补丁
    RUN->>HEXO: npm run build
    HEXO-->>RUN: 生成 public
    RUN->>ART: upload-pages-artifact ./public
    WF->>DEP: deploy-pages github-pages
    DEP-->>GH: 返回页面 URL
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

### 文章图片引用 Lint 任务
`lint-posts.yml` 的任务名称为 `check-image-refs`，其目标是防止 Markdown 文章中引入不可移植的图片路径。

触发范围：

- `push`：仅当 `source/_posts/**` 或工作流本身变化时触发。
- `pull_request`：对拉取请求中受影响的相同路径进行检查。

检查逻辑摘要：

1. 检出仓库。
2. 递归查找 `source/_posts` 下所有 `.md` 文件。
3. 提取行内图片语法 `![](url)` 与 HTML `<img src="...">`。
4. 对每个 URL 进行三类拒绝判断：
   - 本地绝对路径：以 `/Users/`、`/home/` 或 `file://` 开头。
   - 父级逃逸路径：包含 `../*`。
   - 编辑器资源目录：路径中包含 `*.assets/*`。
5. 若发现违规，输出带文件与行号的错误信息，并退出非零状态码。
6. 若未发现违规，输出通过提示。

```mermaid
flowchart TD
    Start(["开始 Lint"]) --> FindFiles["查找 source/_posts 下的 .md 文件"]
    FindFiles --> ScanImages["扫描图片引用语法"]
    ScanImages --> ExtractURLs["提取 URL"]
    ExtractURLs --> CheckAbsolute{"是否本地绝对路径？"}
    CheckAbsolute -->|是| MarkBadAbs["标记为本地绝对路径"]
    CheckAbsolute -->|否| CheckEscape{"是否父级逃逸路径？"}
    CheckEscape -->|是| MarkBadEscape["标记为父级逃逸路径"]
    CheckEscape -->|否| CheckAssets{"是否编辑器资源目录？"}
    CheckAssets -->|是| MarkBadAssets["标记为编辑器资源"]
    CheckAssets -->|否| NextFile["下一个 URL"]
    MarkBadAbs --> CollectErrors["收集错误"]
    MarkBadEscape --> CollectErrors
    MarkBadAssets --> CollectErrors
    CollectErrors --> HasError{"是否存在错误？"}
    HasError -->|是| Fail["Lint 失败"]
    HasError -->|否| Pass["Lint 通过"]
    NextFile --> ExtractURLs
```

**图示来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

### 本地 pre-commit 钩子
`.githooks/pre-commit` 的设计意图是让开发者在 `git commit` 之前就遇到与 CI 相同的图片引用校验，从而减少 CI 失败带来的等待成本。

它与 CI 的对应关系如下：

| 检查项 | CI (`lint-posts.yml`) | 本地钩子 (`.githooks/pre-commit`) |
|---|---|---|
| 扫描范围 | `source/_posts/**/*.md` | `git diff --cached` 中新增或修改的 `source/_posts/*.md` |
| 图片语法 | `![](url)` 与 `<img src="...">` | 完全一致 |
| 本地绝对路径 | `/Users/*`、`/home/*`、`file://*` | 完全一致 |
| 父级逃逸路径 | `../*`、`*/../*` | 完全一致 |
| 编辑器资源 | `*.assets/*` | 完全一致 |
| 失败行为 | 任务失败 | 阻止提交 |

差异说明：

- CI 扫描整个 `source/_posts`，适合全量回归。
- 本地钩子只扫描暂存区变更，适合快速反馈。
- 如果误报发生，可通过 `git add -p` 选择性地暂存部分更改，跳过包含问题图片引用的片段，然后再提交。

```mermaid
flowchart TD
    Dev["开发者修改文章"] --> Stage["git add 暂存"]
    Stage --> Hook[".githooks/pre-commit 运行"]
    Hook --> Diff["读取暂存区变更"]
    Diff --> Filter{"是否涉及 source/_posts/*.md？"}
    Filter -->|否| Allow["允许提交"]
    Filter -->|是| Scan["扫描图片引用"]
    Scan --> Validate{"是否全部合规？"}
    Validate -->|是| Allow
    Validate -->|否| Block["阻止提交"]
    Block --> Fix["修复图片路径或 git add -p 跳过误报"]
    Fix --> Stage
```

**图示来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

## 架构总览

```mermaid
graph TB
    subgraph "开发机"
        GIT["Git 工作区"]
        PRE["pre-commit 钩子"]
    end

    subgraph "GitHub Actions"
        LINT["lint-posts.yml"]
        PAGES["pages.yml"]
    end

    subgraph "构建产物"
        PUBLIC["public/"]
        ART["GitHub Pages Artifact"]
    end

    subgraph "托管层"
        GH_PAGES["GitHub Pages"]
    end

    GIT --> PRE
    PRE --> GIT
    GIT --> LINT
    GIT --> PAGES
    PAGES --> PUBLIC
    PUBLIC --> ART
    ART --> GH_PAGES
    LINT --> LINT
```

**图示来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

## 详细流程分析

### pages.yml 构建流程

#### 1. 触发与权限
- 仅在 `main` 分支推送时触发，但忽略笔记、文档、编辑器配置等不影响站点的文件。
- 同时支持 `workflow_dispatch` 手动触发，便于测试构建流程。
- 授予 `contents: read`、`pages: write`、`id-token: write`，满足 Pages 构建与部署要求。

#### 2. 并发策略
- `concurrency.group: pages` 确保同一组任务不会相互覆盖。
- `cancel-in-progress: false` 表示已有构建不会被取消，避免频繁 push 导致已排队构建丢失。

#### 3. Node 环境与依赖
- 使用 `actions/setup-node@v6` 安装 Node 24。
- 使用 `cache: 'npm'` 复用 npm 依赖缓存。
- 使用 `npm ci` 进行确定性依赖安装。

#### 4. Postinstall 补丁
项目 `package.json` 定义了 `postinstall` 脚本，会执行 `scripts/postinstall-patch-aurora.js`。该脚本会：

- 修补 `hexo-plugin-aurora` 的默认页面列表。
- 修正分类菜单与路由路径。
- 修复 SiteGenerator 早期返回导致的导出问题。
- 修复百度 Sitemap 双斜杠问题。
- 调整搜索索引字段，避免把整篇文章正文塞入索引。
- 修正布局模板语言属性。

由于该补丁会直接修改 `node_modules` 中的第三方包，工作流显式执行一次 `node scripts/postinstall-patch-aurora.js`，以确保构建前主题行为符合预期。

#### 5. Hexo 构建
`npm run build` 等价于：

```text
hexo generate && node scripts/patch-categories-chunk.js
```

构建完成后输出位于 `public`。

#### 6. 上传与部署
- `actions/upload-pages-artifact@v5` 将 `./public` 打包为 Pages artifact。
- `deploy` 作业依赖 `build` 成功。
- `actions/deploy-pages@v5` 将 artifact 部署到 `github-pages` 环境。

注意：当前工作流定义的是 GitHub Pages 部署流程，并未直接配置 Fastly CDN。Fastly CDN 通常由外部域名解析、CNAME 或 Cloudflare/Fastly 控制台管理；如果项目使用 Fastly，它应位于 GitHub Pages 前端，而不是由本工作流直接驱动。

```mermaid
sequenceDiagram
    participant DEV as "开发者"
    participant MAIN as "main 分支"
    participant ACTIONS as "GitHub Actions"
    participant BUILD as "构建作业"
    participant DEPLOY as "部署作业"

    DEV->>MAIN: 推送代码
    MAIN->>ACTIONS: 触发 pages.yml
    ACTIONS->>BUILD: 安装 Node 24、npm ci、补丁、构建
    BUILD->>BUILD: 生成 public
    BUILD->>DEPLOY: 上传 Pages artifact
    DEPLOY->>DEPLOY: 部署到 GitHub Pages
```

**图示来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### lint-posts.yml 图片引用检查流程

#### 检查目标
该任务不是通用 Lint，而是专门针对“文章图片引用”的质量门禁，目的是：

- 防止作者直接把本地绝对路径写进 Markdown。
- 防止使用 `../` 逃逸到仓库根目录。
- 防止把编辑器生成的 `.assets` 目录随文章一起提交。

#### 匹配规则
| 模式 | 含义 | 处理 |
|---|---|---|
| `/Users/*` | macOS 本地绝对路径 | 拒绝 |
| `/home/*` | Linux/容器本地绝对路径 | 拒绝 |
| `file://*` | 本地文件协议 | 拒绝 |
| `../*` | 向上逃逸 | 拒绝 |
| `*.assets/*` | 编辑器资源目录 | 拒绝 |

#### 正确做法
应将图片放入仓库的可托管位置，例如 `source/images/`，并在文章中引用相对或站点路径，例如 `/images/<name>`。

```mermaid
flowchart TD
    MD["Markdown 文章"] --> IMG["图片引用"]
    IMG --> RULES["规则检查"]
    RULES --> OK["使用 /images/<name>"]
    RULES --> BAD_ABS["拒绝本地绝对路径"]
    RULES --> BAD_ESCAPE["拒绝父级逃逸路径"]
    RULES --> BAD_ASSETS["拒绝 *.assets 资源"]
```

**图示来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

### 本地 pre-commit 与 CI 的一致性
本地钩子与 CI 的规则高度一致，区别在于作用域：

- 本地钩子只在 `git commit` 前检查暂存区的变更。
- CI 会在每次推送或拉取请求中对 `source/_posts/**` 进行完整扫描。

这种设计的好处是：

- 大多数问题在本地就能被发现。
- CI 作为最终防线，防止绕过本地环境的提交。
- 两者共享相同的正则表达式与拒绝规则，降低维护成本。

**章节来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 依赖与耦合分析

```mermaid
graph LR
    PKG["package.json"] --> SCRIPT["scripts/postinstall-patch-aurora.js"]
    PKG --> HEXO["hexo generate"]
    WORKFLOW_P["pages.yml"] --> PKG
    WORKFLOW_P --> SCRIPT
    WORKFLOW_L["lint-posts.yml"] --> POSTS["source/_posts/*.md"]
    HOOK["pre-commit"] --> POSTS
```

**图示来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 关键依赖关系

| 组件 | 依赖 | 说明 |
|---|---|---|
| `pages.yml` | Node 24、npm、Hexo、Aurora 主题与插件 | 负责站点构建与 Pages 部署 |
| `lint-posts.yml` | shell、grep、sed、find | 纯文本规则检查，无 Node 依赖 |
| `postinstall-patch-aurora.js` | Node.js、文件系统 API | 修改 `node_modules` 中的第三方包 |
| `pre-commit` | Git、shell | 本地阻断提交 |

### 潜在耦合风险
- `postinstall-patch-aurora.js` 强依赖 Aurora 主题与插件的内部文件路径和字符串匹配。上游升级可能导致补丁失效。
- `pages.yml` 没有依赖 `npm install` 的 `postinstall` 生命周期，而是显式执行补丁脚本，因此必须保持两者同步。
- `lint-posts.yml` 与 `pre-commit` 都使用相似的 shell 命令，若未来要扩展规则，应同时更新两处，避免不一致。

**章节来源**
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

## 性能考虑

### Node 与 npm 缓存
- `setup-node` 启用 npm 缓存可以显著减少依赖安装时间。
- `npm ci` 比 `npm install` 更快且更确定，适合 CI。

### Hexo 构建内存
- `package.json` 中的本地构建脚本启用了较大的 Node 堆内存上限，说明 Hexo 构建可能消耗较多内存。
- CI 中未显式设置 `NODE_OPTIONS`，如果构建内存不足，可考虑在 `pages.yml` 中显式增加 `--max-old-space-size`。

### Lint 任务性能
- `lint-posts.yml` 使用 shell 工具链扫描 Markdown，开销较低。
- 如果文章数量增长很快，可考虑只扫描变更文件，但这会降低对历史问题的检测强度。

[本节为通用性能建议，不直接分析具体代码行]

## 故障排查指南

### 常见问题一：CI 内存不足
**现象**  
`hexo generate` 在 CI 中崩溃、进程被终止，或出现 Node heap out of memory。

**原因**  
Hexo 构建大量 Markdown 与主题渲染时可能占用较大内存；CI runner 的默认 Node 堆大小可能不够。

**解决方案**
- 在 `pages.yml` 的构建步骤前显式设置环境变量，例如：
  ```yaml
  env:
    NODE_OPTIONS: "--max-old-space-size=4096"
  ```
- 或者直接使用项目中已有的本地构建脚本语义，改为显式执行带内存参数的构建命令。
- 如果仍不足，可将 `4096` 提升到 `8192`，并观察 GitHub Actions runner 规格是否足够。

**章节来源**
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

### 常见问题二：Node 版本不匹配
**现象**  
本地 Node 版本与 CI 不同，导致原生模块编译失败、npm 行为不一致，或 Hexo 构建报错。

**原因**  
`pages.yml` 固定使用 Node 24，而本地可能使用其他版本。

**解决方案**
- 使用 `nvm`、`fnm` 或类似工具切换到 Node 24。
- 在项目根目录添加 `.nvmrc` 或 `.node-version`，统一团队版本。
- 在本地也运行 `node scripts/postinstall-patch-aurora.js`，验证补丁是否与当前 Node 兼容。

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)

### 常见问题三：postinstall 补丁未执行
**现象**  
构建时报 Aurora 主题相关错误，例如分类页面 404、菜单缺失、SiteGenerator 异常、百度 Sitemap 双斜杠或搜索索引过大。

**原因**  
`pages.yml` 没有依赖 `npm ci` 的 `postinstall` 生命周期来自动执行补丁，而是显式调用 `node scripts/postinstall-patch-aurora.js`。如果该步骤被跳过或失败，补丁就不会生效。

**解决方案**
- 确认 `pages.yml` 中存在执行补丁的步骤。
- 在本地复现时，先运行：
  ```bash
  npm ci
  node scripts/postinstall-patch-aurora.js
  npm run build
  ```
- 如果补丁日志显示 `Skip Patch X: already patched`，说明补丁已经应用过；如果显示 `not found` 或匹配失败，可能是上游主题或插件版本发生变化，需要更新补丁脚本。
- 如果升级了 `hexo-theme-aurora` 或 `hexo-plugin-aurora`，务必重新审查 `scripts/postinstall-patch-aurora.js` 中的字符串匹配是否仍然有效。

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [scripts/postinstall-patch-aurora.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/postinstall-patch-aurora.js#L1-L200)

### 常见问题四：pre-commit 钩子未安装
**现象**  
本地可以提交包含本地绝对路径或编辑器资源的图片，但 CI 失败。

**原因**  
`.githooks/pre-commit` 只是钩子脚本，并不会自动安装到 `.git/hooks/pre-commit`。

**解决方案**
- 如果使用 husky，按项目现有方式安装。
- 如果手动安装，可执行：
  ```bash
  cp .githooks/pre-commit .git/hooks/pre-commit
  chmod +x .git/hooks/pre-commit
  ```
- 验证钩子是否生效：
  ```bash
  git commit --no-verify  # 临时绕过
  git commit              # 正常触发
  ```

**章节来源**
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 常见问题五：图片引用 Lint 误报
**现象**  
某些图片路径看起来合法，但仍被 Lint 拒绝。

**原因**  
- 路径中包含 `..`，即使最终能解析到仓库内，也被视为不安全。
- 路径来自编辑器自动插入的资源目录，如 `xxx.assets/`。
- 路径是本地绝对路径，例如复制粘贴自本地文件管理器。

**解决方案**
- 将图片移动到 `source/images/`，并使用 `/images/<name>` 引用。
- 如果只需要提交部分变更，使用交互式暂存：
  ```bash
  git add -p
  ```
  在交互界面中选择保留合规部分，跳过包含问题图片引用的片段。
- 如果确实需要绕过，可使用：
  ```bash
  git commit --no-verify
  ```
  但不推荐长期依赖此方式，因为 CI 仍会检查。

**章节来源**
- [.github/workflows/lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)
- [.githooks/pre-commit:1-46](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.githooks/pre-commit#L1-L46)

### 常见问题六：Fastly CDN 相关问题
**现象**  
GitHub Pages 构建成功，但自定义域名或 CDN 访问异常。

**原因**  
当前 `pages.yml` 只负责构建并部署到 GitHub Pages，不包含 Fastly 配置。Fastly 通常通过 DNS、CNAME、源站地址或缓存规则管理。

**解决方案**
- 确认 GitHub Pages 已成功部署并可公开访问。
- 在 Fastly 控制台核对源站是否指向正确的 GitHub Pages 域名。
- 检查 DNS 记录是否正确解析到 Fastly。
- 如果需要刷新缓存，可在 Fastly 控制台主动 purge。

**章节来源**
- [.github/workflows/pages.yml:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/pages.yml#L1-L66)

## 结论
本仓库的 CI 体系由两条主线组成：

1. **构建与部署线**：`pages.yml` 在 Node 24 环境下执行 `npm ci`、Aurora 主题补丁、Hexo 构建，并将 `public` 部署到 GitHub Pages。
2. **质量门禁线**：`lint-posts.yml` 与 `.githooks/pre-commit` 共同拦截不可移植的图片引用，包括本地绝对路径、父级逃逸路径和编辑器资源目录。

最佳实践是：

- 始终使用 Node 24 进行本地开发与调试。
- 图片统一放在 `source/images/`，并通过 `/images/<name>` 引用。
- 提交前让 `pre-commit` 钩子生效，尽早发现问题。
- 如果升级 Aurora 主题或插件，优先检查 `scripts/postinstall-patch-aurora.js` 是否仍能正确匹配。
- 如果构建内存不足，显式设置 `NODE_OPTIONS` 并监控 CI 资源使用情况。