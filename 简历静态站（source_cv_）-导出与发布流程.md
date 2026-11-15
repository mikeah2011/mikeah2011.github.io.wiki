# 导出与发布流程

**本文引用的文件**

- [export-resume-pdf.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh)
- [export-deck.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh)
- [export-og.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh)
- [sync-download-meta.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh)
- [og-cover.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/og-cover.html)
- [index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与体积权衡](#性能与体积权衡)
8. [故障排查](#故障排查)
9. [结论](#结论)

## 简介
本指南面向需要重新生成并同步简历站“简历 PDF、简报产物、社交预览卡片及分享入口页”的维护者。整个流程由四个 Bash 脚本组成，分别负责：

| 步骤 | 脚本 | 输入 | 输出 | 关键工具 |
|---|---|---|---|---|
| 1 | `export-resume-pdf.sh` | `resume.html`（URL 参数驱动） | `downloads/简历_马成军[.<variant>][.<lang>].pdf` × 12 | Chrome headless、Python 本地 HTTP 服务器 |
| 2 | `export-deck.sh` | `src/deck*.md`（Marp 源稿） | `downloads/简历简报_马成军[.<lang>][.light].{pdf,pptx}` × 12 | Marp CLI（默认通过 `npx @marp-team/marp-cli@4.5.0`） |
| 3 | `export-og.sh` | `assets/og-cover.html` | `assets/og-cover.png`、`assets/og-cover.<lang>.png`、`share/<lang>.html` | Chrome headless、Node.js、macOS `sips` |
| 4 | `sync-download-meta.sh` | `downloads/` 真实文件 + `index.html` | 更新 `index.html` 中 FILES 表、静态兜底描述与页脚更新日期 | Node.js、macOS `mdls`、Git |

所有脚本都支持选择性导出：传入参数即可只处理部分变体或语系，而不是每次都重建全部产物。

## 项目结构
CV 子站相关代码集中在 `source/cv/`，其中与导出流程直接相关的资源如下：

```mermaid
graph TB
    A["source/cv/"] --> B["export-resume-pdf.sh"]
    A --> C["export-deck.sh"]
    A --> D["export-og.sh"]
    A --> E["sync-download-meta.sh"]
    A --> F["resume.html"]
    A --> G["deck.html"]
    A --> H["assets/og-cover.html"]
    A --> I["downloads/"]
    A --> J["share/"]
    A --> K["index.html"]
```

**图表来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)
- [og-cover.html:1-151](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/og-cover.html#L1-L151)

**章节来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)

## 核心组件
四个脚本按顺序构成一条可重复的构建流水线：

1. **生成简历 PDF**：用 Chrome headless 打印 URL 参数驱动的 `resume.html`，覆盖四种简历变体 × 三种语系。
2. **修复中文文字抽取**：自动调用 `fix-pdf-text.sh`，修正因 PingFang 子集导致的中文 ATS 关键词不可检索问题。
3. **生成简报产物**：用 Marp 将六份源稿转为 PDF 与 PPTX；此阶段刻意不执行中文文本修复。
4. **生成社交预览卡片**：用 Chrome headless 截取四版 og-cover HTML，再用 Node 生成三个语言分享入口页。
5. **同步元数据**：扫描 `downloads/` 的真实页数与文件大小，回写 `index.html` 中的 FILES 表、静态兜底描述和页脚更新时间。

推荐完整运行顺序：

```bash
./export-resume-pdf.sh && ./export-deck.sh && ./export-og.sh && ./sync-download-meta.sh
```

如果只需要局部更新，可以按需选择参数，例如：

```bash
./export-resume-pdf.sh lead ai
./export-deck.sh deck.md
./export-og.sh en
./sync-download-meta.sh --check
```

**章节来源**
- [export-resume-pdf.sh:12-22](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L12-L22)
- [export-deck.sh:4-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L4-L15)
- [export-og.sh:4-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L4-L18)
- [sync-download-meta.sh:4-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L4-L15)

## 架构总览

```mermaid
sequenceDiagram
    participant Dev as "维护者"
    participant Resume as "export-resume-pdf.sh"
    participant Chrome as "Chrome headless"
    participant Web as "Python HTTP 服务器"
    participant Fix as "fix-pdf-text.sh"
    participant Deck as "export-deck.sh"
    participant Marp as "Marp CLI"
    participant OG as "export-og.sh"
    participant Meta as "sync-download-meta.sh"
    participant Index as "index.html"

    Dev->>Resume: 运行导出
    Resume->>Web: 启动本地服务
    Resume->>Chrome: 打印 resume.html（多变体×多语系）
    Chrome-->>Resume: 生成 downloads/*.pdf
    Resume->>Fix: 修复中文 PDF 文字编码
    Dev->>Deck: 运行简报导出
    Deck->>Marp: 转换 PDF + PPTX
    Marp-->>Deck: 产出简历简报产物
    Dev->>OG: 运行社交卡片导出
    OG->>Chrome: 截图 og-cover.html
    OG->>Index: 生成 share/<lang>.html
    Dev->>Meta: 同步元数据
    Meta->>Index: 更新 FILES、静态描述、更新日期
```

**图表来源**
- [export-resume-pdf.sh:24-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L84)
- [export-deck.sh:35-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L35-L73)
- [export-og.sh:31-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L157)
- [sync-download-meta.sh:18-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L18-L126)

## 详细组件分析

### 一、简历 PDF 导出：`export-resume-pdf.sh`

#### 功能概述
该脚本模拟读者在站点页面上使用的“浏览器打印”流程，确保导出的 PDF 与用户自行导出一致。它通过 Python 启动本地 HTTP 服务器加载 `resume.html`，再让 Chrome headless 以打印模式导出 PDF。

#### 输出矩阵
| 变体 | 说明 |
|---|---|
| 空字符串 | 纯后端版 |
| `backend` | 纯后端版 |
| `lead` | 技术负责人版 |
| `ai` | AI 工程版 |

| 语系 | 文件名后缀 |
|---|---|
| `zh-CN` | 无语言后缀 |
| `zh-TW` | `.zh-TW` |
| `en` | `.en` |

因此默认产生 4 × 3 = 12 个 PDF，命名形如：

- `downloads/简历_马成军.pdf`
- `downloads/简历_马成军.backend.pdf`
- `downloads/简历_马成军.lead.pdf`
- `downloads/简历_马成军.ai.pdf`
- `downloads/简历_马成军.zh-TW.pdf`
- `downloads/简历_马成军.en.pdf`
- 以及各变体的繁体与英文版本。

#### 关键实现要点

| 行为 | 实现方式 |
|---|---|
| 可选 Chrome 路径 | 优先使用 `$CHROME`，否则使用 macOS Google Chrome 默认路径 |
| 可选端口 | 默认 `8931`，可通过 `$PORT` 覆盖 |
| 超时控制 | 每个 Chrome 进程最多等待 `TIMEOUT_SECS`（默认 40 秒） |
| 隔离渲染 | 每个 PDF 使用临时 `--user-data-dir`，避免 localStorage 污染 |
| URL 参数 | 通过 `?lang=` 与 `?v=` 切换语系与变体 |
| 失败统计 | 记录成功数与失败数，并以退出码反映是否有失败 |
| 中文修复 | 末尾自动调用 `./fix-pdf-text.sh` |

```mermaid
flowchart TD
    Start(["开始"]) --> Init["初始化 CHROME / PORT / BASE / OUT_DIR"]
    Init --> ValidateChrome{"Chrome 可执行？"}
    ValidateChrome -->|否| ErrorChrome["报错并退出"]
    ValidateChrome -->|是| Serve["启动 Python 本地 HTTP 服务器"]
    Serve --> WaitServer["轮询端口就绪"]
    WaitServer --> Variants["读取命令行变体参数"]
    Variants --> LoopV["遍历变体"]
    LoopV --> LoopLang["遍历 zh-CN / zh-TW / en"]
    LoopLang --> BuildURL["拼接 lang= 与 v= 查询参数"]
    BuildURL --> ChromePrint["Chrome headless 打印到 PDF"]
    ChromePrint --> Timeout{"超时或结束？"}
    Timeout -->|是| Cleanup["清理临时用户目录"]
    Cleanup --> CheckFile{"PDF 非空？"}
    CheckFile -->|是| Success["计数成功"]
    CheckFile -->|否| Fail["计数失败"]
    Success --> Next["下一个语系/变体"]
    Fail --> Next
    Next --> Done["完成循环"]
    Done --> FixText["调用 fix-pdf-text.sh"]
    FixText --> Exit["返回退出码"]
```

**图表来源**
- [export-resume-pdf.sh:24-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L84)

#### 为什么必须用本地 HTTP 服务器
注释明确指出：`file://` URL 无法加载 Markdown 源文件，会导致页面半渲染。通过 Python 提供的 `http.server` 暴露 `resume.html`，Chrome 才能拿到完整的渲染内容。

#### 中文 PDF 文字抽取修复
脚本末尾无条件调用 `fix-pdf-text.sh`。原因是 Chrome 内嵌 PingFang 字体子集时，会把部分汉字映射到康熙部首码位；视觉上正常，但 ATS 系统抽取中文关键词时会失败。修复后的 PDF 适合机器阅读与简历筛选。

**章节来源**
- [export-resume-pdf.sh:1-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L1-L84)

### 二、简报导出：`export-deck.sh`

#### 功能概述
该脚本从 `src/` 下的 Marp 源稿导出 PDF 与 PPTX。默认源稿共六份：

| 源文件 | 输出后缀 |
|---|---|
| `deck.md` | 空 |
| `deck.light.md` | `.light` |
| `deck.zh-TW.md` | `.zh-TW` |
| `deck.light.zh-TW.md` | `.zh-TW.light` |
| `deck.en.md` | `.en` |
| `deck.light.en.md` | `.en.light` |

每份源稿都会生成 PDF 与 PPTX，合计 6 × 2 = 12 份产物。

#### 为什么必须加 `--html`
脚本注释强调：`--html` 是必需参数，不是可选优化。简报中内联了 `<svg>` 图标，而 Marp CLI 默认会转义原始 HTML。如果不传 `--html`，图标不会显示为图形，而是渲染成字面标记；这看起来像“渲染不稳定”，实际上是确定性错误。

#### 关键实现要点

| 行为 | 实现方式 |
|---|---|
| Marp 命令 | 默认走 `npx --yes @marp-team/marp-cli@4.5.0`，可通过 `$MARP` 覆盖 |
| 允许本地文件 | 使用 `--allow-local-files` 让 Chrome 读取磁盘上的源文件 |
| 过滤源稿 | 传入文件名后只处理匹配项，找不到则报错退出 |
| 产物校验 | 检查命令返回值与输出文件大小 |
| 不修复中文文本 | 明确跳过 PDF 文字修复 |

```mermaid
flowchart TD
    Start(["开始"]) --> ParseArgs["解析源文件过滤参数"]
    ParseArgs --> Filter["过滤 SOURCES 数组"]
    Filter --> CheckFilter{"是否找到匹配源？"}
    CheckFilter -->|否| ErrorNoMatch["报错 no matching source"]
    CheckFilter -->|是| LoopSrc["遍历源文件"]
    LoopSrc --> CheckFile{"源文件存在？"}
    CheckFile -->|否| Skip["标记失败并继续"]
    CheckFile -->|是| LoopFmt["遍历 pdf 与 pptx"]
    LoopFmt --> RunMarp["执行 Marp 导出"]
    RunMarp --> CheckOut{"输出非空？"}
    CheckOut -->|是| CountOk["计数成功"]
    CheckOut -->|否| CountFail["计数失败"]
    CountOk --> More{"还有格式或源文件？"}
    CountFail --> More
    More --> EndDone["汇总结果"]
    EndDone --> Exit["退出"]
```

**图表来源**
- [export-deck.sh:35-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L35-L73)

#### 为什么刻意不修复简报 PDF 的文字编码
脚本注释给出明确理由：简报是给人类阅读的，不需要 ATS 关键词检索；而修复会带来 70%–80% 的体积代价。因此，与简历 PDF 不同，简报 PDF 保留较紧凑的体积，不做中文文本映射修复。

**章节来源**
- [export-deck.sh:1-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L1-L73)

### 三、社交预览与分享入口：`export-og.sh`

#### 功能概述
该脚本完成两件事：

1. 用 Chrome headless 截取 `assets/og-cover.html`，生成：
   - `assets/og-cover.png`：双语版，用于 `/cv/`、`resume.html`、`deck.html` 等主 URL。
   - `assets/og-cover.zh-CN.png`、`assets/og-cover.zh-TW.png`、`assets/og-cover.en.png`：单语版。
2. 用 Node.js 生成 `share/zh-CN.html`、`share/zh-TW.html`、`share/en.html` 三个分享入口页。

#### 为什么需要分语言分享页
社交平台爬虫通常不执行 JavaScript，抓取的是 HTML 源码中的静态 Open Graph 标签。一个 URL 只能声明一张预览图，而站点的语言切换是由前端实现的，爬虫看不到。因此必须为每个语言提供独立 URL，才能让不同语言的受众看到对应语言的卡片。

#### 截图尺寸校验
脚本严格校验每张截图的像素尺寸为 `1200×630`，否则会立即报错退出。校验依赖 macOS 的 `sips` 工具。

#### 分享入口页生成逻辑
Node 脚本使用单一数据表生成三个 HTML 文件，保证结构完全一致，避免手写三份后出现文案不一致的问题。每个页面：

- 设置对应的 `htmlLang`、`ogLocale`、标题、描述与图片 alt。
- 指向对应语言的 og 图片。
- 使用 JS 跳转而非 meta refresh，因为爬虫不会执行 JS，从而保持抓取到的 og 标签稳定。
- 保留 `?to=` 分享标记，最多取前 60 个字符并做 URL 编码，使下游统计能识别来源。
- 添加 `noindex`，因为这三个页面是重复内容，真正应被收录的是 canonical 指向的主页。

```mermaid
flowchart TD
    Start(["开始"]) --> Targets["解析目标：bilingual / zh-CN / zh-TW / en"]
    Targets --> Screenshot["Chrome 截图 1200×630"]
    Screenshot --> SizeCheck{"尺寸是否为 1200×630？"}
    SizeCheck -->|否| SizeError["报错并退出"]
    SizeCheck -->|是| GenerateHTML["Node 生成 share/<lang>.html"]
    GenerateHTML --> CopyData["复用 index.html i18n 文案数据"]
    CopyData --> Redirect["注入 ?to= 分享标记跳转逻辑"]
    Redirect --> Output["写入 share/<lang>.html"]
    Output --> Done(["完成"])
```

**图表来源**
- [export-og.sh:31-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L157)

#### 预览卡片源文件
`assets/og-cover.html` 在一个文件中定义四个语言版本，通过 CSS `:target` 根据 URL 片段显示对应区块。这样做避免了 JS 时序问题，确保 headless 截图首屏即定妆。

**章节来源**
- [export-og.sh:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L1-L157)
- [og-cover.html:1-151](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/og-cover.html#L1-L151)

### 四、下载元数据同步：`sync-download-meta.sh`

#### 功能概述
该脚本扫描 `downloads/` 下真实存在的 PDF/PPTX，把它们的页数与文件大小写回 `index.html`，包括两处位置：

1. `FILES` 表中每个下载的 `desc` 字段。
2. 每个下载链接上的 `data-cv-file-desc` 静态兜底描述。

同时，它会尝试更新页脚的“更新于”时间戳。

#### 页数来源
脚本使用 macOS 的 `mdls` 读取 Spotlight 索引的 `kMDItemNumberOfPages`。如果 Spotlight 尚未索引某个文件，返回值是 `(null)`，脚本不会猜测，而是保留原值。

#### 日期来源
页脚更新日期来自 Git：最后一次修改简历内容或产物的提交日期。脚本显式排除 `src`、`downloads`、`resume.html`、`deck.html`，因此 clone 仓库时的 mtime 不会影响结果。

#### 两种同步目标

| 目标 | 正则匹配逻辑 | 说明 |
|---|---|---|
| `FILES` 表 | 匹配 `href:"downloads/...","desc":"..."` | 驱动 JS 渲染的描述 |
| 静态兜底描述 | 匹配 `data-cv-file-desc>...` | JS 未运行前仍可见的兜底文案 |

```mermaid
flowchart TD
    Start(["开始"]) --> ReadHtml["读取 index.html"]
    ReadHtml --> ScanFiles["遍历 href 指向的 downloads 文件"]
    ScanFiles --> Missing{"文件存在？"}
    Missing -->|否| ReportMissing["记录缺失文件"]
    Missing -->|是| GetPages["mdls 读取页数"]
    GetPages --> UpdateDesc["更新页数与体积描述"]
    UpdateDesc --> StaticDesc["同样更新 data-cv-file-desc 静态兜底描述"]
    StaticDesc --> UpdateDate["计算 Git 最后内容日期"]
    UpdateDate --> ApplyDate["更新页脚 datetime 与文本"]
    ApplyDate --> Mode{"--check 模式？"}
    Mode -->|是| DryRun["报告差异但不写入"]
    Mode -->|否| WriteBack["写回 index.html"]
    DryRun --> ExitCode{"有差异则退出码非零"}
    WriteBack --> Done(["完成"])
```

**图表来源**
- [sync-download-meta.sh:18-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L18-L126)

#### 校验模式
传入 `--check` 时不写入文件，仅报告差异并返回非零退出码，适合放入提交前检查或 CI。

**章节来源**
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)
- [index.html:446-510](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L446-L510)
- [index.html:643-744](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L643-L744)

## 依赖关系分析

```mermaid
graph LR
    A["export-resume-pdf.sh"] --> B["fix-pdf-text.sh"]
    A --> C["Chrome"]
    A --> D["Python http.server"]
    E["export-deck.sh"] --> F["Marp CLI"]
    F --> G["Chrome（内部渲染）"]
    H["export-og.sh"] --> C
    H --> I["Node.js"]
    H --> J["sips"]
    K["sync-download-meta.sh"] --> L["index.html"]
    K --> M["mdls"]
    K --> N["git"]
```

**图表来源**
- [export-resume-pdf.sh:24-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L84)
- [export-deck.sh:35-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L35-L73)
- [export-og.sh:31-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L157)
- [sync-download-meta.sh:18-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L18-L126)

### 组件耦合与边界
- `export-resume-pdf.sh` 与 `fix-pdf-text.sh` 强耦合：每次导出简历 PDF 都必须修复中文文本。
- `export-deck.sh` 与 Marp CLI 解耦：通过 `$MARP` 环境变量可替换为全局安装的 Marp。
- `export-og.sh` 对 macOS 工具链有隐式依赖：`sips` 用于尺寸校验，`node` 用于生成分享页。
- `sync-download-meta.sh` 对 macOS Spotlight 有隐式依赖：`mdls` 不可用时不会降级估算页数。
- 四个脚本共同维护 `index.html` 中的描述信息，形成单向依赖：脚本 → `index.html`，而不是反向。

**章节来源**
- [export-resume-pdf.sh:24-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L84)
- [export-deck.sh:35-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L35-L73)
- [export-og.sh:31-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L157)
- [sync-download-meta.sh:18-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L18-L126)

## 性能与体积权衡

| 场景 | 策略 | 原因 |
|---|---|---|
| 简历 PDF | 修复中文文本映射 | ATS 系统需要可检索中文关键词 |
| 简报 PDF | 不修复中文文本 | 人阅读为主，修复会带来 70%–80% 体积代价 |
| 简报产物 | 同时生成 PDF 与 PPTX | 适配不同演示软件生态 |
| 社交卡片 | 固定 1200×630 | 符合主流平台大图像预览规范 |
| 分享入口页 | 用 JS 跳转而非 meta refresh | 防止爬虫跟随跳转后读到目标页 og 标签 |
| 下载描述 | 从真实文件反推 | 避免手工维护导致页数或体积过期 |

**章节来源**
- [export-deck.sh:55-73](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L55-L73)
- [export-og.sh:31-84](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L84)
- [sync-download-meta.sh:4-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L4-L15)

## 故障排查

### Chrome 路径错误
**现象**：脚本报错找不到 Chrome。  
**原因**：`$CHROME` 未设置且默认路径不存在。  
**处理**：
- 指定 Chrome 绝对路径：`CHROME=/path/to/chrome ./export-resume-pdf.sh`
- 或在 macOS 上确认 Google Chrome 位于默认路径。

**章节来源**
- [export-resume-pdf.sh:24-31](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L31)
- [export-og.sh:31-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L31-L37)

### 端口占用
**现象**：本地 HTTP 服务器启动失败或 `resume.html` 无法访问。  
**处理**：使用 `$PORT` 切换到空闲端口，例如：`PORT=8932 ./export-resume-pdf.sh`。

**章节来源**
- [export-resume-pdf.sh:24-31](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L24-L31)

### 简历 PDF 为空或超时
**现象**：输出文件为空，或脚本报失败。  
**可能原因**：
- `resume.html` 依赖的网络资源加载过慢。
- Chrome 渲染超时（默认 40 秒）。
- 本地 HTTP 服务器没有就绪。

**处理**：
- 增大 `TIMEOUT_SECS`。
- 手动访问 `http://localhost:<PORT>/resume.html` 验证页面是否能完整渲染。
- 检查网络资源或离线化依赖。

**章节来源**
- [export-resume-pdf.sh:33-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-resume-pdf.sh#L33-L67)

### 简报图标变成文字
**现象**：简报里内联 SVG 图标显示为原始标记而不是图形。  
**原因**：忘记给 Marp 传 `--html`。  
**处理**：不要移除 `--html`；这是强制参数，不是可选优化。

**章节来源**
- [export-deck.sh:8-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L8-L15)

### Marp 找不到
**现象**：脚本在执行 Marp 时报错。  
**处理**：通过 `$MARP` 覆盖命令，例如：`MARP=marp ./export-deck.sh`。

**章节来源**
- [export-deck.sh:24-28](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-deck.sh#L24-L28)

### 社交卡片尺寸不对
**现象**：脚本报错提示尺寸不是 `1200×630`。  
**原因**：`og-cover.html` 或 CSS 布局被改动，导致视口或渲染尺寸变化。  
**处理**：恢复 og-cover 布局后再重跑；也可检查是否启用了缩放或滚动条。

**章节来源**
- [export-og.sh:53-76](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L53-L76)
- [og-cover.html:1-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/og-cover.html#L1-L24)

### 分享页 og 标签异常
**现象**：社交平台抓到的标题、图片或描述不正确。  
**可能原因**：
- 没有运行 `./export-og.sh`。
- 手动修改了生成的 `share/<lang>.html`。
- 只改了其中一个语言版本，导致结构不一致。

**处理**：
- 重新运行 `./export-og.sh`。
- 不要手改生成文件，统一修改 `index.html` 的 i18n 文案。

**章节来源**
- [export-og.sh:96-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/export-og.sh#L96-L157)

### 下载描述与实际产物不一致
**现象**：网页显示的页数或文件大小与真实 PDF/PPTX 不符。  
**处理**：
- 先重新导出：`./export-resume-pdf.sh && ./export-deck.sh`
- 再运行同步脚本：`./sync-download-meta.sh`
- 在 CI 或提交前检查时使用：`./sync-download-meta.sh --check`

**章节来源**
- [sync-download-meta.sh:4-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L4-L15)
- [sync-download-meta.sh:18-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L18-L126)

### 缺少 downloads 文件
**现象**：`sync-download-meta.sh` 报告缺失文件。  
**原因**：`index.html` 引用了尚未导出的产物。  
**处理**：先运行相应导出脚本，确保 `downloads/` 中存在真实文件。

**章节来源**
- [sync-download-meta.sh:90-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L90-L126)

## 结论
这四个脚本构成了一条闭环的简历站导出与发布流水线：

- `export-resume-pdf.sh` 保证简历 PDF 与用户浏览器打印一致，并修复 ATS 需要的中文文本。
- `export-deck.sh` 生成人类可读的简报产物，并有意牺牲中文文本抽取以换取体积效率。
- `export-og.sh` 用同一套视觉资源生成社交预览卡片与语言化分享入口。
- `sync-download-meta.sh` 把真实产物状态同步回 `index.html`，消除手工维护带来的过期风险。

维护者的最佳实践是：修改任何影响导出的源文件后，按顺序运行全部四个脚本；如果只是局部调整，再使用脚本的参数选择性导出，最后用 `--check` 模式验证元数据一致性。