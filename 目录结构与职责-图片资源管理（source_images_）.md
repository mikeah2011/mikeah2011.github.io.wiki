# 图片资源管理（source/images/）

**本文引用的文件**

- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md)
- [lint-posts.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心规范](#核心规范)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可维护性](#性能与可维护性)
8. [常见错误与修复](#常见错误与修复)
9. [子目录用途划分](#子目录用途划分)
10. [结论](#结论)

## 引言
本规范统一说明 `source/images/` 作为全站正文图片资源的唯一存放位置，并规定所有 Markdown 正文中的图片必须通过站点根路径 `/images/<name>` 引用。该规范由本地 Git pre-commit 钩子与 GitHub Actions 的 `lint-posts.yml` 共同保障：两者使用相同规则扫描 `source/_posts/*.md`，拒绝本地绝对路径、父级逃逸路径和编辑器资源目录，从而避免提交后出现图片 404。

## 项目结构
项目的正文 Markdown 位于 `source/_posts/`，所有正文图片应集中放在 `source/images/` 下。CI 在 push 或 pull_request 到 `main` 时，仅对受影响的 `source/_posts/**` 与 `.github/workflows/lint-posts.yml` 触发图片引用检查；pre-commit 钩子在 `git commit` 前执行，用于更早拦截问题。

```mermaid
graph TB
    A["开发者<br/>编辑 source/_posts/*.md"] --> B[".githooks/pre-commit<br/>本地校验"]
    B --> C{"是否通过？"}
    C -->|否| D["阻止提交"]
    C -->|是| E["Git 推送"]
    E --> F[".github/workflows/lint-posts.yml<br/>CI 校验"]
    F --> G{"是否通过？"}
    G -->|否| H["PR 失败 / 构建失败"]
    G -->|是| I["允许合并与发布"]
    A --> J["source/images/<name><br/>统一图片资源库"]
    K["Markdown 正文<br/>/images/<name>"] --> J
```

**图表来源**
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [README.md:58-61](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L58-L61)
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 核心规范
1. **唯一资源目录**  
   所有正文图片必须放入 `source/images/` 或其子目录。不要将图片放在 Markdown 同级的临时目录、编辑器生成的 `.assets` 目录或其他任意位置。

2. **统一引用格式**  
   Markdown 中只允许使用以站点根开始的绝对路径 `/images/<name>`，例如：
   - 正确：`![描述](/images/example.png)`
   - 正确：`<img src="/images/example.svg" alt="...">`

3. **禁止三类路径**  
   - 本地绝对路径，如 `/Users/...`、`/home/...`、`file:///...`
   - 父级逃逸路径，如 `../images/...`、`./images/...`、`foo/../images/...`
   - 编辑器资源目录，如 `*.assets/...`

4. **文件名建议**  
   - 使用英文小写、连字符或下划线，避免空格和中文文件名。
   - 优先使用语义化名称，例如 `/images/mq-flow-diagram.png`，而不是 `/images/123.png`。

5. **一致性要求**  
   pre-commit 钩子与 CI Lint 的规则完全一致。本地通过不代表一定通过，但本地不通过则必定无法提交；反之，若跳过本地钩子直接推送，CI 仍可拦截。

**章节来源**
- [lint-posts.yml:18-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L18-L54)

## 架构总览
图片引用校验由两层组成：

- **本地层**：`.githooks/pre-commit`，通过 `git config core.hooksPath .githooks` 启用，在提交前扫描暂存区的 `source/_posts/**/*.md`。
- **远程层**：`.github/workflows/lint-posts.yml`，在 `main` 分支的 push 或 PR 中扫描仓库中的 `source/_posts/**/*.md`。

```mermaid
flowchart TD
    Start(["开始"]) --> LocalHook["本地 pre-commit 钩子"]
    LocalHook --> ScanLocal["扫描暂存区 Markdown"]
    ScanLocal --> CheckLocal{"发现违规路径？"}
    CheckLocal -->|是| BlockLocal["阻止提交"]
    CheckLocal -->|否| Push["推送代码"]
    Push --> CICheck["GitHub Actions 运行 lint-posts.yml"]
    CICheck --> ScanCI["扫描 source/_posts 下全部 Markdown"]
    ScanCI --> CheckCI{"发现违规路径？"}
    CheckCI -->|是| FailCI["CI 任务失败"]
    CheckCI -->|否| Pass["校验通过"]
```

**图表来源**
- [README.md:58-61](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L58-L61)
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 详细组件分析

### 本地 pre-commit 钩子
- 钩子目录：`.githooks/`
- 安装方式：通过 `git config core.hooksPath .githooks` 指向项目根下的 `.githooks`。
- 作用范围：本地开发阶段，应在几秒内完成，避免影响提交体验。
- 目标文件：暂存区中的 `source/_posts/**/*.md`。
- 行为：发现图片引用包含本地绝对路径、父级逃逸路径或编辑器资源目录时，应阻止提交并提示修复方法。

虽然当前仓库中 `.githooks/` 为空，但 README 已明确约定使用 `.githooks/pre-commit`，并与 CI 保持一致。未来实现时应遵循以下逻辑：

```mermaid
flowchart TD
    Entry(["pre-commit 入口"]) --> FindStaged["查找暂存的 source/_posts/*.md"]
    FindStaged --> Extract["提取 Markdown 中的图片 URL"]
    Extract --> Validate["校验是否匹配三类拒绝模式"]
    Validate -->|匹配| Reject["输出错误信息并返回非零状态"]
    Validate -->|未匹配| Next["继续后续钩子或直接通过"]
```

**图表来源**
- [README.md:58-61](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L58-L61)
- [lint-posts.yml:18-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L18-L54)

**章节来源**
- [README.md:58-61](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L58-L61)

### CI Lint 工作流
`.github/workflows/lint-posts.yml` 定义了名为 `Lint posts` 的工作流，其关键设计如下：

| 维度 | 行为 |
|---|---|
| 触发条件 | `push` 与 `pull_request` 到 `main`，且路径包含 `source/_posts/**` 或 `.github/workflows/lint-posts.yml` |
| 运行环境 | `ubuntu-latest` |
| 检查任务 | `check-image-refs` |
| 扫描范围 | `source/_posts` 下所有 `.md` 文件 |
| 匹配规则 | 匹配 Markdown 图片语法 `![](...)` 和 HTML `<img src="...">` |
| 拒绝模式 | 本地绝对路径、父级逃逸路径、编辑器资源目录 |
| 失败行为 | 写入 GitHub Actions 错误标记，最终退出非零状态 |

```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant GH as "GitHub"
    participant Workflow as "lint-posts.yml"
    participant Runner as "Ubuntu Runner"
    participant Scanner as "Shell 校验脚本"

    Dev->>GH: "推送或创建 PR"
    GH->>Workflow: "触发事件"
    Workflow->>Runner: "启动 check-image-refs 任务"
    Runner->>Scanner: "遍历 source/_posts/*.md"
    Scanner->>Scanner: "提取图片 URL"
    Scanner->>Scanner: "判断是否为绝对路径/父级逃逸/编辑器资源"
    Scanner-->>Runner: "记录错误或通过"
    Runner-->>Workflow: "返回退出码"
    Workflow-->>GH: "显示检查结果"
```

**图表来源**
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

**章节来源**
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 依赖关系分析
图片引用校验链依赖以下要素：

- Markdown 正文中的图片语法
- 统一的图片资源目录 `source/images/`
- 预提交钩子配置 `.githooks/`
- CI 工作流 `.github/workflows/lint-posts.yml`
- Git 钩子路径设置 `core.hooksPath`

```mermaid
graph LR
    MD["Markdown 正文"] --> Ref["图片引用<br/>/images/<name>"]
    Ref --> Image["source/images/<name>"]
    MD --> Hook[".githooks/pre-commit"]
    Hook --> Rule["拒绝绝对路径/父级逃逸/编辑器资源"]
    MD --> CI[".github/workflows/lint-posts.yml"]
    CI --> Rule
```

**图表来源**
- [lint-posts.yml:18-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L18-L54)

**章节来源**
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 性能与可维护性
- **预提交钩子应保持轻量**：只扫描暂存文件，避免全量扫描整个仓库。
- **CI 作为兜底**：即使开发者绕过本地钩子，CI 仍能防止坏图片进入 `main`。
- **规则稳定**：拒绝模式应长期保持不变，减少团队迁移成本。
- **命名可检索**：使用语义化文件名，便于搜索、审计和清理废弃图片。
- **文档先行**：新成员入职时应先阅读本规范，再添加图片。

[本节为通用指导，不直接分析具体文件]

## 常见错误与修复

### 错误一：使用编辑器生成的本地绝对路径
- **典型形式**：`file:///Users/用户名/Pictures/xxx.png`
- **原因**：从桌面或文件管理器粘贴图片链接，编辑器自动生成本地路径。
- **修复方法**：
  1. 把图片复制到 `source/images/`。
  2. 将引用改为 `/images/xxx.png`。
  3. 重新提交。

**章节来源**
- [lint-posts.yml:28-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L28-L36)

### 错误二：使用父级逃逸路径
- **典型形式**：`../images/xxx.png`、`./images/xxx.png`
- **原因**：按相对路径引用，依赖 Markdown 所在目录与图片目录之间的固定层级。
- **风险**：文章移动、重构或部署后容易 404。
- **修复方法**：统一改为 `/images/xxx.png`。

**章节来源**
- [lint-posts.yml:34-38](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L34-L38)

### 错误三：引用编辑器资源目录
- **典型形式**：`xxx.assets/yyy.png`
- **原因**：某些 Markdown 编辑器会把图片拷贝到同名 `.assets` 目录。
- **风险**：这些目录不属于站点发布资源，通常会丢失或被忽略。
- **修复方法**：把图片移动到 `source/images/`，并将引用改为 `/images/xxx.png`。

**章节来源**
- [lint-posts.yml:38-42](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L38-L42)

### 错误四：本地通过但 CI 失败
- **可能原因**：
  - 未安装或启用 `.githooks/pre-commit`
  - 使用了 `git commit --no-verify` 跳过钩子
  - 本地规则与 CI 规则不一致
- **修复方法**：
  1. 确认已执行 `git config core.hooksPath .githooks`。
  2. 手动运行本地校验脚本或重新提交。
  3. 确保本地规则与 `.github/workflows/lint-posts.yml` 的拒绝模式一致。

**章节来源**
- [README.md:58-61](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L58-L61)
- [lint-posts.yml:1-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L1-L54)

## 子目录用途划分
`source/images/` 下应按内容类型组织子目录，避免大量图片堆积在根目录。

| 子目录 | 用途 | 示例 |
|---|---|---|
| `content/` | 嵌入正文内容的图片，例如流程图、架构图、截图等 | `/images/content/redis-cluster.png` |
| `covers/` | 文章封面图，通常被主题或摘要系统读取 | `/images/covers/post-cover.png` |
| `diagrams/` | 独立绘制的架构图、时序图、拓扑图等示意图 | `/images/diagrams/api-flow.svg` |
| `prompts/` | 与 AI 提示词相关的参考图片，例如提示词模板、界面截图 | `/images/prompts/system-prompt-example.png` |
| `redis-interview/` | Redis 面试题相关专用图片，避免与其他技术栈图片混淆 | `/images/redis-interview/cluster-snapshot.png` |
| `.tmp-svg/` | 构建或转换过程中的临时 SVG，不应直接作为正文引用 | 内部处理用，不对外暴露 |

建议：
- 新增目录前先评估是否已有合适分类。
- 同一主题的图片尽量归入同一子目录，便于归档和清理。
- 正文引用仍统一使用 `/images/<category>/<name>`，保持前端路由简洁。

**章节来源**
- [lint-posts.yml:18-54](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/.github/workflows/lint-posts.yml#L18-L54)

## 结论
通过强制使用 `source/images/` 和 `/images/<name>` 引用，配合 pre-commit 钩子与 CI Lint 的双重校验，项目可以显著降低图片路径不一致、本地路径泄漏、编辑器资源目录污染以及发布后 404 的风险。所有贡献者都应遵守本规范：先放图，再改引用；先本地验证，再提交；先理解规则，再提交。

[本节为总结性内容，不直接分析具体文件]