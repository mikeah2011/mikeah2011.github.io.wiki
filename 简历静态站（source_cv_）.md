# 简历静态站（source/cv/）

**本文引用的文件**

- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)
- [index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html)
- [resume.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html)
- [deck.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html)
- [cv-ui.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js)
- [export-resume-pdf.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh)
- [export-deck.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh)
- [export-og.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh)
- [sync-download-meta.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh)
- [stats.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh)
- [check-content-sync.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh)

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可维护性考量](#性能与可维护性考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：命名与产物矩阵](#附录命名与产物矩阵)

## 引言

`source/cv/` 是一个脱离 Hexo 模板渲染的独立简历静态站。站点通过 Hexo 配置中的 `skip_render: cv/**` 原样发布，因此它不需要执行 `hexo generate`；修改内容后直接提交即可上线。

该设计的核心目标是“一份内容、多处产出”：所有简历和简报正文集中在 `src/*.md`，PDF、PPTX、社交预览卡片、在线页面、分享入口都由脚本或前端从同一组源生成。这样做能减少手动复制带来的不一致，但代价是必须依靠检查脚本发现漏改。

线上地址与分享链接如下：

| 用途 | 链接 |
|---|---|
| 站点首页 | `https://mikeah2011.github.io/cv/` |
| 简中社交分享 | `https://mikeah2011.github.io/cv/share/zh-CN.html` |
| 繁中社交分享 | `https://mikeah2011.github.io/cv/share/zh-TW.html` |
| 英文社交分享 | `https://mikeah2011.github.io/cv/share/en.html` |
| 混合场合通用入口 | `https://mikeah2011.github.io/cv/` |
| 简历页 | `https://mikeah2011.github.io/cv/resume.html` |
| 简报页 | `https://mikeah2011.github.io/cv/deck.html` |

其中三个 `share/*.html` 只负责向社交平台提供对应语言的 `og` 标签和一段纯 JS 跳转；真人访客会被带到对应语言的主页，并继续保留到简历和下载行为。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 项目结构

`source/cv/` 不是普通文章，而是一个完整的前端站点：

```mermaid
graph TB
    A["source/cv/"] --> B["在线页面<br/>index.html / resume.html / deck.html"]
    A --> C["共享前端逻辑<br/>assets/cv-ui.js + cv-ui.css"]
    A --> D["内容源<br/>src/*.md"]
    A --> E["导出脚本<br/>export-resume-pdf.sh / export-deck.sh / export-og.sh"]
    A --> F["质量检查<br/>stats.sh / fix-pdf-text.sh / check-content-sync.sh"]
    A --> G["产物与元数据<br/>downloads/ / share/ / index.html FILES"]
```

**图表来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)

关键路径职责如下：

| 路径 | 职责 |
|---|---|
| `src/*.md` | 唯一事实来源；简历变体、简报 Marp、简报 Slidev、预览页都从这里读取 |
| `index.html` | 站点首页，展示身份、技能、统计、下载入口 |
| `resume.html` | 简历在线页，也作为 Chrome 打印 PDF 的输入源 |
| `deck.html` | 在线简报阅读页 |
| `view.html` | 按规则拼装 `src/*.md` 的预览页（文档中说明存在，但当前仓库快照未包含该文件） |
| `assets/cv-ui.js` | 语言切换、主题切换、localStorage 持久化、下载文件链接联动 |
| `export-*.sh` | 把 Markdown 和 HTML 转成 PDF、PPTX、社交图片、分享入口 |
| `sync-download-meta.sh` | 同步 `index.html` 中的页数、体积、更新时间描述 |
| `stats.sh` | 检测各变体、语系间的篇幅漂移 |
| `check-content-sync.sh` | 检查 `resume.html`/`deck.html` 与 `src/*.md` 中的日期区间是否一致 |
| `downloads/` | 导出的 PDF 与 PPTX 产物 |
| `share/` | 社交平台分语言入口 |

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 核心组件

### 内容源命名规则

`src/*.md` 使用统一命名模式：

```
<base>[.<修饰>][.<语系>].md
```

| 片段 | 含义 |
|---|---|
| `<base>` | 内容基名，例如 `resume`、`deck`、`deck.slidev` |
| `<修饰>` | 投递变体或格式修饰：`backend`、`lead`、`ai`、`light`、`slidev` |
| `<语系>` | `zh-CN`、`zh-TW`、`en`；简中不带语系后缀 |

具体组合如下：

| 文件 | 职责 |
|---|---|
| `resume.md` | 通用版简历简体中文源 |
| `resume.backend.*.md` | 纯后端简历变体 |
| `resume.lead.*.md` | Tech Lead 简历变体 |
| `resume.ai.*.md` | AI 工程简历变体 |
| `deck[.light][.<lang>].md` | Marp 简报源稿 |
| `deck.slidev[.<lang>].md` | 同一份简报的 Slidev 源稿 |
| `view.html` | 根据上述命名规则动态加载 `src/*.md` 的预览页 |

`view.html` 会按这个规则拼接文件名，因此切换语系时保持当前变体不变，切换变体时保持当前语系不变。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

### 在线地址与分享链接矩阵

| 对象 | 推荐链接 |
|---|---|
| 简中 | `https://mikeah2011.github.io/cv/share/zh-CN.html` |
| 繁中 | `https://mikeah2011.github.io/cv/share/zh-TW.html` |
| 英文 | `https://mikeah2011.github.io/cv/share/en.html` |
| 不确定或混合场合 | `https://mikeah2011.github.io/cv/` |
| 指定变体与语言 | `https://mikeah2011.github.io/cv/resume.html?v=backend&lang=en` |

`?v=` 支持 `backend`、`lead`、`ai`，省略时为通用版；`?lang=` 支持 `zh-CN`、`zh-TW`、`en`。

社交平台爬虫不执行 JS，只能读取 HTML 源码中的静态 `og` 标签，因此每个语言必须有独立的分享 URL，才能显示对应语言的预览图。LinkedIn 与 Facebook 会缓存抓取结果，修改卡片后需要分别在 Post Inspector 或 Sharing Debugger 中重新抓取。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

### 两份内容源的风险

站点有两条独立的内容副本：

1. `resume.html`、`deck.html` 内联的 i18n 字典，PDF 与线上页由它生成。
2. `src/*.md`，由预览页 `view.html` 读取。

两者没有生成关系，修改一处不会自动同步另一处。这是刻意保留的设计取舍：如果合并为单一内容源，就需要引入构建流程，而该项目坚持“无构建、纯静态、`skip_render` 直接发布”。

风险点包括：

- 文案改动需同时更新页面内联字典与 `src/*.md`。
- `stats.sh` 只看 `src/`，无法检测页面字典漂移。
- 履历日期只改 `src/*.md` 不改 `resume.html` 时，12 份 PDF 仍会成功导出，但内容是旧的。
- `check-content-sync.sh` 专门针对“日期区间”这一最危险、最常见、后果最严重的字段做一致性检查。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)

## 架构总览

```mermaid
flowchart TD
    Author["作者修改 src/*.md"] --> Preview["view.html 预览源文件"]
    Author --> Pages["HTML 页面内联字典与样式"]
    ExportResume["export-resume-pdf.sh"] --> LocalServer["本地 HTTP 服务器"]
    LocalServer --> ResumeHtml["resume.html"]
    ResumeHtml --> ChromePrint["Chrome headless 打印 PDF"]
    ChromePrint --> Downloads["downloads/ 简历 PDF"]
    FixText["fix-pdf-text.sh"] --> Downloads
    ExportDeck["export-deck.sh"] --> Marp["Marp CLI"]
    Marp --> DeckPdf["downloads/ 简报 PDF"]
    Marp --> DeckPptx["downloads/ 简报 PPTX"]
    ExportOg["export-og.sh"] --> OgImage["assets/og-cover.png × 4"]
    ExportOg --> SharePages["share/*.html × 3"]
    SyncMeta["sync-download-meta.sh"] --> IndexHtml["index.html 下载描述"]
    Stats["stats.sh"] --> DriftAlert["篇幅漂移告警"]
    CheckSync["check-content-sync.sh"] --> DateConsistency["日期区间一致性"]
```

**图表来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)
- [stats.sh:1-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L167)
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)

## 详细组件分析

### 导出流程一：简历 PDF

`export-resume-pdf.sh` 的目标是复现读者在浏览器中使用系统打印功能得到的结果，保证提交的 PDF 与真实访问者自行打印的结果一致。

#### 流程

```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant Script as "export-resume-pdf.sh"
    participant Server as "python3 http.server"
    participant Browser as "Chrome headless"
    participant Page as "resume.html"
    participant Output as "downloads/"

    Dev->>Script: 运行导出脚本
    Script->>Server: 启动本地 HTTP 服务
    Script->>Browser: 打开 resume.html?lang=&v=
    Browser->>Page: 加载页面与 CSS
    Page-->>Browser: 渲染简历
    Browser->>Output: 打印到 PDF
    Script->>Script: 检查输出是否为空
    Script->>Script: 调用 fix-pdf-text.sh
```

**图表来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)

#### 关键实现要点

- 默认变体为通用、`backend`、`lead`、`ai`；默认语系为 `zh-CN`、`zh-TW`、`en`。
- 若传入参数，则只导出指定变体。
- 使用本地 Python HTTP 服务器，而不是 `file://` 协议，因为 `file://` 无法加载 `.md` 源文件，会导致页面半渲染。
- Chrome 使用 `headless=new`，并为每次导出创建临时用户数据目录，避免 `localStorage` 状态污染。
- 超时保护默认为 40 秒，防止卡住的 Chrome 进程。
- 输出命名遵循现有约定：`简历_马成军[.<variant>][.<lang>].pdf`；简中不带语言后缀。
- 导出完成后自动运行 `fix-pdf-text.sh`，修复中文 PDF 文字抽取编码问题。

#### 为什么需要 fix-pdf-text.sh

Chrome 内嵌 PingFang 子集时，部分汉字的 `/ToUnicode` 映射可能指向康熙部首码位。视觉上看不出差异，但 ATS 用中文关键词检索时会失败，例如“马成军”可能被抽取为带康熙部首前缀的形式。

**章节来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)

### 导出流程二：简报 PDF 与 PPTX

`export-deck.sh` 从 `src/` 下的 Marp 源稿导出简报，每种源稿同时生成 PDF 和 PPTX。

#### 源稿与产物映射

| 源稿 | 输出后缀 | 说明 |
|---|---|---|
| `deck.md` | 无 | 简中 Marp 简报 |
| `deck.light.md` | `.light` | 浅色版简报 |
| `deck.zh-TW.md` | `.zh-TW` | 繁中 Marp 简报 |
| `deck.light.zh-TW.md` | `.zh-TW.light` | 繁中浅色简报 |
| `deck.en.md` | `.en` | 英文 Marp 简报 |
| `deck.light.en.md` | `.en.light` | 英文浅色简报 |

`deck.slidev.*.md` 仅用于阅读，不参与本脚本导出。

#### 流程

```mermaid
flowchart TD
    Start["选择源稿"] --> Validate{"源稿是否存在？"}
    Validate -->|否| Skip["跳过并计数失败"]
    Validate -->|是| LoopFmt["遍历 pdf 与 pptx 两种格式"]
    LoopFmt --> Marp["Marp CLI 导出"]
    Marp --> Result{"输出非空？"}
    Result -->|是| Success["记录成功"]
    Result -->|否| Fail["记录失败"]
    Success --> Next["下一个格式"]
    Fail --> Next
    Next --> Done["汇总结果"]
```

**图表来源**
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)

#### 关键实现要点

- 必须使用 `--html`，否则 Marp 会把内联 SVG 图标转义为字面文本。
- 使用 `--allow-local-files` 让 Marp 能从磁盘读取源文件。
- 可选过滤：只导出传入的文件名。
- 简报 PDF 的文字抽取编码问题不被修复，因为简报主要由人观看，修复成本过高。

**章节来源**
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)

### 导出流程三：社交卡片与分享入口

`export-og.sh` 生成两类产物：

1. 社交预览图片：双语主卡片与各语言单语卡片。
2. 分享入口页：`share/zh-CN.html`、`share/zh-TW.html`、`share/en.html`。

#### 流程图

```mermaid
flowchart TD
    Start["选择目标：bilingual / zh-CN / zh-TW / en"] --> Screenshot["Chrome 截图 assets/og-cover.html"]
    Screenshot --> SizeCheck{"尺寸是否为 1200×630？"}
    SizeCheck -->|否| Error["报错退出"]
    SizeCheck -->|是| GenerateShare["Node 脚本生成 share/*.html"]
    GenerateShare --> Forward["注入 to 参数转发逻辑"]
    Forward --> Done["完成"]
```

**图表来源**
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)

#### 关键实现要点

- 使用 Chrome headless 截图，使卡片配色和字体与站点保持一致。
- 通过 `--window-size=1200,630` 和 `--hide-scrollbars` 确保尺寸稳定。
- 使用 CSS `:target` 片段切换多语言卡片，无需 JS 执行。
- 分享入口页结构完全由 Node 脚本生成，避免手写三份后跑偏。
- 入口页使用 `noindex`，避免被搜索引擎当作重复内容收录。
- 跳转使用 JS `location.replace`，而非 meta refresh，避免某些爬虫跟随跳转后读取目标页的 `og` 标签。
- `to` 参数通过 JS 拼接到目标 URL，最多截取前 60 个字符，用于统计投递对象。

**章节来源**
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)

### 下载元数据同步

`sync-download-meta.sh` 把 `index.html` 中的下载描述与实际产物对齐：

- 页数：通过 macOS `mdls` 获取 Spotlight 索引的 PDF 页数。
- 体积：基于实际文件大小换算为 KB 或 MB。
- 更新时间：取 `src`、`downloads`、`resume.html`、`deck.html` 最后一次更改的 git 提交日期。

它同时处理两处描述：

1. `FILES` 表中的 `desc` 字段。
2. `<a>` 元素上的静态兜底 `data-cv-file-desc`。

#### 流程

```mermaid
flowchart TD
    Start["读取 index.html"] --> FindFiles["正则匹配 downloads/ 文件描述"]
    FindFiles --> Exists{"文件存在？"}
    Exists -->|否| Missing["记录缺失文件"]
    Exists -->|是| ReadMdls["mdls 读取页数"]
    ReadMdls --> UpdatePages["替换页数字段"]
    UpdatePages --> UpdateSize["替换体积字段"]
    UpdateSize --> GitDate["git log 取更新日期"]
    GitDate --> Compare{"是否需要写入？"}
    Compare -->|否| NoChange["报告一致"]
    Compare -->|是| Write["写入 index.html"]
    Missing --> Exit["退出码非零"]
```

**图表来源**
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)

**章节来源**
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)

### 质量检查

#### stats.sh：篇幅漂移告警

`stats.sh` 统计简历与简报源稿的字数，并对三类漂移发出警告：

| 检查项 | 阈值 | 含义 |
|---|---|---|
| 变体比同组中位数长 | 超过 20% | 可能多出一整段，或未随其他变体精简 |
| 简繁篇幅差 | 超过 3% | 可能有段落漏译或多出 |
| 英文/中文比值偏离中位数 | 超过 8 个百分点 | 某一版英文稿单独漂移 |
| Marp 与 Slidev 汉字数差 | 超过 3% | 两份简报源稿不同步 |

计数口径：

- 中日韩汉字按“字”计。
- 拉丁字母词按“词”计。
- 合计值表示页面上有多少内容，不代表英文版信息量更少。
- 简报源稿会剥离 front matter、代码块、`<style>`、`<script>`、HTML 标签和 Markdown 装饰符后再计数。

**章节来源**
- [stats.sh:1-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L167)

#### check-content-sync.sh：日期区间一致性

该脚本只检查日期区间，不做全文比对。原因是两份源的措辞本来就不同，全文比对会产生大量噪音，导致没人再关注检查结果。

它识别的模式包括：

- `20xx.xx – 20xx.xx`
- `20xx – 至今`
- `20xx.xx – Present`

检查范围：

- 简历：`resume.html` 与 `src/resume*.md`。
- 简报：`deck.html` 与 `src/deck*.md`。

**章节来源**
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)

### 前端页面角色

| 页面 | 角色 |
|---|---|
| `index.html` | 站点首页，承载社交 `og` 标签、结构化数据、统计面板、下载入口 |
| `resume.html` | 简历在线页，也是 PDF 导出输入源 |
| `deck.html` | 在线简报阅读页 |
| `view.html` | 预览 `src/*.md` 的动态页面（当前仓库快照未包含该文件） |

三个在线页面各自内联一份 i18n 字典，包括标题、描述、工具栏文案等。这些字典与 `src/*.md` 是独立副本，必须手动同步。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

### 语言与主题切换机制

`assets/cv-ui.js` 是所有 `/cv/` 页面共享的语言与主题控制器。

#### 初始化契约

页面需要提供：

- 自己的 i18n 字典，形如 `{ 'zh-CN': {...}, 'zh-TW': {...}, 'en': {...} }`。
- 挂载工具栏的元素，例如 `<div data-cv-toolbar></div>`。
- 可选的 `files` 资源映射，用于语言/主题变化时切换下载链接。

#### 优先级与持久化

```mermaid
flowchart TD
    UrlLang["URL ?lang="] --> Explicit{"显式 lang 有效？"}
    Explicit -->|是| UseUrl["使用 URL 语言"]
    Explicit -->|否| Local["读取 localStorage cv-lang"]
    Local --> Saved{"已保存且合法？"}
    Saved -->|是| UseLocal["使用本地存储语言"]
    Saved -->|否| Navigator["navigator.languages"]
    Navigator --> ZhHant{"繁体区域？"}
    ZhHant -->|是| UseTw["zh-TW"]
    ZhHant -->|否| UseZh["zh-CN"]
```

**图表来源**
- [cv-ui.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L200)

关键行为：

- `?lang=` 优先于 localStorage，且不持久化，避免覆盖访客自己的偏好。
- 主题顺序为 `light → dark → system`。
- 主题模式保存在 `cv-theme`，语言保存在 `cv-lang`。
- 当资源映射包含 `dark`/`light` 子键时，主题切换会改变下载链接。
- 语言切换会同步回 URL 的 `?lang=`。
- 非首页会自动显示返回首页按钮，并根据当前路径决定相对路径。

#### 文件链接联动

`options.files` 支持两种结构：

1. 按语言变化的扁平结构：`{ href, desc }`。
2. 按主题变化的嵌套结构：`{ dark: { href, desc }, light: { href, desc } }`。

这样同一个 `data-cv-file` 元素可以在语言或主题变化时切换到不同的下载文件和描述。

**章节来源**
- [cv-ui.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L200)

### site-stats-key 的安全注意事项

`cv-ui.js` 会从 URL 片段中捕获网站统计仪表盘密钥，并保存到 `localStorage` 中的 `site-stats-dashboard-key`。

支持的片段前缀：

- `#site-stats-key=<KEY>`
- `#cv-stats-key=<KEY>`

安全约束：

- 密钥长度必须在 32 到 128 之间。
- 只允许字母、数字、下划线、连字符。
- 捕获后会立即从浏览器历史中移除片段，避免泄露到历史记录。
- 只有拥有有效密钥的访客才会看到“网站统计”按钮。
- 密钥仅保存在当前浏览器的 `localStorage`，不上传到服务器。

隐私建议：

- 不要公开带有真实密钥的 URL。
- 不要在聊天记录、截图或公共日志中粘贴含密钥的地址。
- 如果怀疑密钥泄露，应更换 Worker 面板密钥。
- 清除浏览器 `localStorage` 可移除已保存的密钥。

**章节来源**
- [cv-ui.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L200)
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 依赖关系分析

```mermaid
graph LR
    Src["src/*.md"] --> View["view.html"]
    Src --> Stats["stats.sh"]
    Src --> CheckSync["check-content-sync.sh"]
    ResumeHtml["resume.html"] --> PdfExport["export-resume-pdf.sh"]
    ResumeHtml --> FixText["fix-pdf-text.sh"]
    DeckSrc["deck*.md"] --> DeckExport["export-deck.sh"]
    DeckExport --> Marp["@marp-team/marp-cli"]
    OgHtml["assets/og-cover.html"] --> OgExport["export-og.sh"]
    OgExport --> Share["share/*.html"]
    Downloads["downloads/*"] --> SyncMeta["sync-download-meta.sh"]
    SyncMeta --> IndexHtml["index.html"]
    CvUi["assets/cv-ui.js"] --> IndexHtml
    CvUi --> ResumeHtml
    CvUi --> DeckHtml["deck.html"]
```

**图表来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)
- [stats.sh:1-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L167)
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)

耦合特点：

- 内容与展示分离：`src/*.md` 是内容事实，HTML 页面负责呈现。
- 脚本驱动产物：PDF、PPTX、图片、分享页都不是手工维护。
- 前端共享状态：`cv-ui.js` 通过 `localStorage` 让多个页面共享语言和主题。
- 外部依赖明确：Chrome、Python、Marp、Node、macOS `mdls`、Git。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 性能与可维护性考量

### skip_render 的优势

- 不需要 Hexo 模板渲染，部署路径更短。
- 不需要安装 Hexo 也能编辑和预览。
- 可以直接把 `source/cv/` 当作一个独立静态站管理。
- 适合快速迭代简历内容，而不影响博客主站构建。

### skip_render 的限制

- 没有自动化的 Markdown 到 HTML 转换管线。
- 无法通过构建阶段集中验证全部文案。
- 容易形成“多处副本”，需要额外脚本校验。
- 社交媒体预览依赖预生成的静态 `og` 标签，不能运行时切换。

### 可维护性设计

- 能通过脚本生成的就不手写。
- 能通过阈值告警发现的就不靠记忆。
- 对高风险字段（日期区间）做专门检查。
- 对常见失败模式（PDF 过期、简报时间轴不同步、下载描述过时、中文 PDF 文字抽取损坏）都有对应工具。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 故障排查指南

| 现象 | 可能原因 | 处理步骤 |
|---|---|---|
| PDF 内容与预期不符 | 只改了 `src/*.md`，没改 `resume.html` 或 `deck.html` | 运行 `./check-content-sync.sh`，补齐两份源中的日期区间 |
| 下载描述页数或体积不对 | 重新导出后没运行同步脚本 | 运行 `./sync-download-meta.sh` |
| 简报图标变成字面文本 | Marp 导出缺少 `--html` | 使用 `./export-deck.sh`，不要手动改写命令 |
| 社交卡片语言错误 | 分享了错误的 `share/*.html`，或平台缓存旧版本 | 使用对应语言分享链接，并在 LinkedIn/Facebook 调试器中重新抓取 |
| 中文 PDF 无法被 ATS 搜索 | Chrome PingFang 子集映射异常 | 运行 `./export-resume-pdf.sh`，它会调用 `fix-pdf-text.sh` |
| 某变体篇幅明显偏长 | 漏删或漏精简 | 运行 `./stats.sh --check`，确认是否刻意为之 |
| 简繁内容不一致 | 翻译遗漏或多出段落 | 查看 `stats.sh` 的简繁差告警 |
| 英文比例与其他变体偏差大 | 英文稿单独变更 | 对比各变体的英文/中文比值 |
| 点击“网站统计”无按钮 | URL 中没有有效密钥，或 `localStorage` 未设置 | 使用 `#site-stats-key=<KEY>` 打开一次 |
| 统计密钥泄露 | URL 中包含密钥片段 | 更换 Worker 面板密钥，清除浏览器 `localStorage` |

**章节来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)
- [stats.sh:1-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L167)
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)
- [cv-ui.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L200)

## 结论

`source/cv/` 通过 `skip_render` 选择了极简部署路径：内容源、在线页面、导出脚本和质量检查共同构成一个轻量但自洽的简历系统。它的优势是部署简单、产出可控；它的代价是必须接受“两份内容源”的人工同步成本，并用脚本和阈值告警降低出错概率。

最佳实践是：

1. 只修改 `src/*.md` 作为事实来源。
2. 需要同步的页面内联 i18n 字典也要一起改。
3. 导出时按顺序运行 PDF、简报、社交卡片、元数据同步脚本。
4. 提交前运行 `stats.sh --check` 和 `check-content-sync.sh`。
5. 不公开含 `site-stats-key` 的 URL，不在公共渠道粘贴真实密钥。
6. 社交平台分享使用对应语言的 `share/*.html`，并在必要时刷新平台缓存。

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)

## 附录：命名与产物矩阵

### 简历 PDF

| 变体 | 简中 | 繁中 | 英文 |
|---|---|---|---|
| 通用 | ✓ | ✓ | ✓ |
| backend | ✓ | ✓ | ✓ |
| lead | ✓ | ✓ | ✓ |
| ai | ✓ | ✓ | ✓ |

总计：4 × 3 = 12 份 PDF。

### 简报产物

| 源稿 | PDF | PPTX |
|---|---:|---:|
| `deck.md` | ✓ | ✓ |
| `deck.light.md` | ✓ | ✓ |
| `deck.zh-TW.md` | ✓ | ✓ |
| `deck.light.zh-TW.md` | ✓ | ✓ |
| `deck.en.md` | ✓ | ✓ |
| `deck.light.en.md` | ✓ | ✓ |

总计：6 源稿 × 2 格式 = 12 份产物。

`deck.slidev.*.md` 不参与此导出，它们只作为另一种阅读格式的源稿。

### 社交卡片与分享入口

| 语言 | 卡片 | 分享入口 |
|---|---|---|
| 双语 | `assets/og-cover.png` | 主 URL |
| 简中 | `assets/og-cover.zh-CN.png` | `share/zh-CN.html` |
| 繁中 | `assets/og-cover.zh-TW.png` | `share/zh-TW.html` |
| 英文 | `assets/og-cover.en.png` | `share/en.html` |

**章节来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)