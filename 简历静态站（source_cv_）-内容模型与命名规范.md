# 内容模型与命名规范

**本文引用的文件**

- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)
- [view.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与规模特性](#性能与规模特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本仓库的简历站点位于 `source/cv`，是一套独立于 Hexo 博客主体的静态站点。Hexo 配置了跳过渲染该目录的规则，因此所有产出都是直接发布到线上的纯静态资源，不需要走 Hexo 构建流程。

内容模型的核心设计目标是「一处事实、多处产出」：所有文案集中在 `src/*.md` 中，通过不同的文件名变体表达投递方向（通用 / backend / lead / ai）和语系（简中 / 繁中 / 英文），再由脚本导出 PDF、PPTX、社交卡片和预览页面。

同时需要明确一个固有风险：HTML 页面内联的 i18n 字典（`index.html`、`resume.html`、`deck.html`、`src/view.html`）与 `src/*.md` 源文件之间没有自动同步机制。修改文案时两边必须一起改；现有的检查脚本只比对关键区间而非全文。

## 项目结构
简历站的关键源码集中在 `source/cv/src`，主要包含三类 Markdown 源文件和一份预览页：

```mermaid
graph TB
    subgraph "简历站源码 source/cv"
        SRC["src/"]
        HTML["HTML 入口<br/>index.html / resume.html / deck.html"]
        SCRIPTS["导出与校验脚本<br/>export-resume-pdf.sh / export-deck.sh / export-og.sh / sync-download-meta.sh"]
    end

    subgraph "Markdown 源文件 src/*.md"
        RESUME["简历正文<br/>resume[.<变体>][.<语系>].md"]
        DECK_MARP["简报 Marp 源稿<br/>deck[.light][.<语系>].md"]
        DECK_SLIDEV["简报 Slidev 源稿<br/>deck.slidev[.<语系>].md"]
        VIEWER["源文件预览器<br/>view.html"]
    end

    SRC --> RESUME
    SRC --> DECK_MARP
    SRC --> DECK_SLIDEV
    SRC --> VIEWER

    HTML --> RESUME
    HTML --> DECK_MARP
    HTML --> DECK_SLIDEV

    SCRIPTS --> RESUME
    SCRIPTS --> DECK_MARP
    SCRIPTS --> DECK_SLIDEV
```

**图示来源**
- [README.md:1-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L134)
- [view.html:201-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L201-L773)

### 命名规则
源文件统一遵循以下命名模式：

| 位置 | 含义 |
|------|------|
| `<base>` | 内容基名，如 `resume`、`deck`、`deck.slidev` |
| `[.<修饰>]` | 可选修饰段，可组合多个修饰符，例如 `backend`、`lead`、`ai`、`light`、`slidev` |
| `[.<语系>]` | 可选语系后缀，`zh-CN` 不写后缀，`zh-TW` 和 `en` 显式标注 |
| `.md` | 固定扩展名 |

具体分类如下：

| 文件类型 | 命名示例 | 职责 |
|----------|----------|------|
| 简历正文 | `resume.md`、`resume.backend.zh-TW.md`、`resume.ai.en.md` | 对应 4 个投递变体 × 3 个语系，共最多 12 份简历源 |
| Marp 简报 | `deck.md`、`deck.light.zh-TW.md` | 使用 Marp 导出的简报源稿 |
| Slidev 简报 | `deck.slidev.md`、`deck.slidev.en.md` | 同一份简报的 Slidev 源稿 |

其中：

- **投递变体**：通用（无修饰）、`backend`（纯后端）、`lead`（Tech Lead）、`ai`（AI 工程）。
- **简报修饰**：`light` 表示浅色版简报；`slidev` 表示另一种简报格式。
- **语系**：简中省略后缀，即 `resume.md` 就是 `resume.zh-CN.md`；繁中用 `zh-TW`，英文用 `en`。

**章节来源**
- [README.md:39-70](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L39-L70)

## 核心组件
简历站的内容模型由三个核心部分组成：

1. **Markdown 源文件集合**：承载唯一的事实来源，按变体和语系拆分。
2. **HTML 预览与展示层**：包括 `index.html`、`resume.html`、`deck.html` 以及 `src/view.html`。
3. **构建与校验脚本**：负责生成 PDF、PPTX、社交卡片，并检查版本一致性。

`src/view.html` 是理解整个内容模型的关键，它不仅是 Markdown 源文件的预览器，还实现了“切语系保持当前变体、切变体保持当前语系”的双轴联动逻辑。

**章节来源**
- [README.md:39-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L39-L134)
- [view.html:201-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L201-L773)

## 架构总览
下面的架构图展示了从源文件到产出的整体路径：

```mermaid
flowchart TD
    Author["作者编辑<br/>src/*.md"] --> Parser["文件名解析<br/>view.html"]
    Author --> Export["构建脚本<br/>PDF / PPTX / OG"]
    Parser --> Preview["预览界面<br/>源码 + 渲染结果"]
    Parser --> Toolbar["语言 / 主题 / 变体工具栏"]
    Toolbar --> URL["URL 参数 f / lang / v"]
    URL --> Parser

    Preview --> MarpPreview["Marp 简报预览"]
    Preview --> SlidevPreview["Slidev 简报预览"]
    Preview --> PlainPreview["普通简历 Markdown 预览"]

    Export --> Output["静态产物<br/>PDF / PPTX / share/"]
```

**图示来源**
- [README.md:39-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L39-L134)
- [view.html:201-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L201-L773)

## 详细组件分析

### 一、源文件命名与语义映射

#### 简历正文：`src/resume[.<变体>][.<语系>].md`
- 变体维度：通用、`backend`、`lead`、`ai`。
- 语系维度：简中省略后缀，`zh-TW`、`en` 显式后缀。
- 最大规模：4 × 3 = 12 份。
- 用途：作为简历正文的事实源，也被 PDF 导出和线上简历页引用。

#### 简报源稿：`src/deck[.light][.<语系>].md`
- 修饰维度：可带 `light`，用于浅色版简报。
- 语系维度：同样支持 `zh-CN`（省略）、`zh-TW`、`en`。
- 用途：Marp 源稿，经 `export-deck.sh` 导出 PDF 与 PPTX。

#### 简报源稿：`src/deck.slidev[.<语系>].md`
- 固定前缀 `deck.slidev`，表示另一种简报格式。
- 语系维度：支持 `zh-CN`（省略）、`zh-TW`、`en`。
- 用途：与 Marp 简报同源但渲染方式不同，通常用于 Slidev 生态或特定导出需求。

```mermaid
flowchart LR
    Base["<base>"] --> Resume["resume<br/>简历正文"]
    Base --> Deck["deck<br/>Marp 简报"]
    Base --> DeckSlidev["deck.slidev<br/>Slidev 简报"]

    Mod["<修饰>"] --> Variant["backend / lead / ai"]
    Mod --> Light[".light"]
    Mod --> Slidev[".slidev"]

    Lang["<语系>"] --> ZhCN["zh-CN<br/>省略后缀"]
    Lang --> ZhTW["zh-TW"]
    Lang --> En["en"]
```

**图示来源**
- [README.md:39-70](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L39-L70)

**章节来源**
- [README.md:39-70](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L39-L70)

### 二、`src/view.html` 的文件名拆解与双轴联动

`view.html` 是一个运行时解析器：它从 URL 的 `f` 参数读取当前要查看的文件名，再按 `<base>[.<mod>][.<lang>].md` 规则拆出三部分：

- `base`：内容基名。
- `mod`：修饰段拼接结果，可能是空字符串、`backend`、`lead`、`ai`，也可能包含 `light`、`slidev` 等。
- `lang`：语系，默认 `zh-CN`，若最后一个段匹配 `zh-TW` 或 `en` 则取该值。

重建文件名时遵循相同规则：先拼接 `base`，再拼接修饰段，最后根据是否为 `zh-CN` 决定是否添加语系后缀。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Viewer as "view.html"
    participant Filesystem as "src/*.md"

    User->>Viewer: 打开 ?f=resume.backend.zh-TW.md
    Viewer->>Viewer: parseFile("resume.backend.zh-TW.md")
    Viewer-->>Viewer: base="resume"<br/>mod="backend"<br/>lang="zh-TW"
    Viewer->>Filesystem: fetch("resume.backend.zh-TW.md")
    Filesystem-->>Viewer: 返回 Markdown 文本
    Viewer->>Viewer: 判断 kind = plain / marp / slidev
    Viewer->>Viewer: 渲染源码面板 + 预览面板
    Viewer->>Viewer: 初始化语言 / 主题 / 变体工具栏
    User->>Viewer: 切换语系为 en
    Viewer->>Viewer: buildFile({ base, mod, lang="en" })
    Viewer-->>User: 跳转到 ?f=resume.backend.en.md&lang=en
```

**图示来源**
- [view.html:230-280](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L230-L280)
- [view.html:280-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L280-L340)
- [view.html:620-700](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L620-L700)

#### 双轴联动语义
- **切语系时维持当前变体**：当用户在简历类文件中切换语系，`buildFile` 会保留现有 `mod`，只替换 `lang`。
- **切变体时维持当前语系**：当用户点击简历变体按钮，`go(buildFile({ base: 'resume', mod: v, lang: parsed.lang }))` 会保留当前 `lang`，只替换 `mod`。
- **URL 参数同步**：每次跳转都会设置 `f` 和 `lang`；如果初始 URL 已带 `?lang=`，它会覆盖页面默认语言，而不是被用户上次选择覆盖。

```mermaid
flowchart TD
    Start(["进入预览页"]) --> Parse["解析 ?f 得到 base / mod / lang"]
    Parse --> DecideKind{"是否包含 slidev？"}
    DecideKind -->|是| KindSlidev["kind = slidev"]
    DecideKind -->|否| CheckDeck{"是否以 deck 开头？"}
    CheckDeck -->|是| KindMarp["kind = marp"]
    CheckDeck -->|否| KindPlain["kind = plain"]

    KindPlain --> RenderPlain["渲染普通简历 Markdown"]
    KindMarp --> RenderDeck["解析并渲染 Marp 简报"]
    KindSlidev --> RenderSlidev["解析并渲染 Slidev 简报"]

    RenderPlain --> Stats["计算字数与行数"]
    RenderDeck --> Stats
    RenderSlidev --> Stats

    Stats --> Toolbar["显示语言 / 主题 / 简历变体工具栏"]
```

**图示来源**
- [view.html:310-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L310-L340)
- [view.html:340-514](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L340-L514)
- [view.html:515-570](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L515-L570)

**章节来源**
- [view.html:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L230-L340)
- [view.html:620-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L620-L773)

### 三、三类渲染路径

#### 1. 普通简历 Markdown 渲染
对于 `resume.*.md`，`view.html` 使用一个轻量级渲染器，仅处理该简历源实际使用的子集：

- 标题：`#`、`##`、`###`。
- 分隔线：`---`。
- 表格：以 `|` 起始的行。
- 列表：以 `- ` 起始的行。
- 其余行视为段落。
- 加粗和链接由内联辅助函数处理。

这个渲染器不是完整 Markdown 解析器，而是面向简历源结构的精简实现。

```mermaid
flowchart TD
    Text["原始 Markdown"] --> Split["按行分割"]
    Split --> Classify["逐行分类"]
    Classify --> H1H2H3["识别 # / ## / ###"]
    Classify --> HR["识别 ---"]
    Classify --> Table["识别表格行"]
    Classify --> List["识别 - 列表"]
    Classify --> Paragraph["其他行当作段落"]
    H1H2H3 --> BuildHTML["构建 HTML"]
    HR --> BuildHTML
    Table --> BuildHTML
    List --> BuildHTML
    Paragraph --> BuildHTML
```

**图示来源**
- [view.html:340-430](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L340-L430)

#### 2. Marp 简报渲染
Marp 源稿使用 `---` 分隔幻灯片，且可能包含 YAML front matter 和内联 CSS。解析逻辑会：

- 按 `---` 切分。
- 从第一个片段提取 `style:` 块中的 CSS。
- 去除注释后收集每张幻灯片的正文。
- 将提取的 CSS 注入预览样式标签。
- 将幻灯片正文渲染为 `<section>`，并通过缩放适配当前视口宽度。

#### 3. Slidev 简报渲染
Slidev 源稿也使用 `---` 分隔，但结构与 Marp 不同：

- 第一张幻灯片之前有 front matter。
- 第一张幻灯片内部包含 `<style>` 块。
- 奇数索引片段是幻灯片正文，偶数索引片段是该页的配置块。
- 解析器跳过 front matter 和每页配置，只保留幻灯片正文。

```mermaid
flowchart TD
    Source["deck*.md"] --> Detect["检测是否包含 slidev"]
    Detect -->|是| ParseSlidev["parseSlidev"]
    Detect -->|否| ParseMarp["parseMarp"]

    ParseMarp --> Frontmatter["提取 front matter 与 style 块"]
    ParseMarp --> SlidesMarp["按 --- 拆分幻灯片"]
    SlidesMarp --> CleanMarp["去除注释"]

    ParseSlidev --> SkipFrontmatter["跳过 front matter"]
    SkipFrontmatter --> ExtractStyle["提取 <style>"]
    ExtractStyle --> CollectSlides["按奇偶索引收集幻灯片"]

    CleanMarp --> RenderSlides["renderSlides"]
    CollectSlides --> RenderSlides

    RenderSlides --> Zoom["1280×720 画布缩放适配"]
    Zoom --> Navigation["上一页 / 下一页 / 指示点 / 键盘 / 触摸"]
```

**图示来源**
- [view.html:340-514](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L340-L514)

**章节来源**
- [view.html:340-514](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L340-L514)

### 四、i18n 字典与手动同步风险

简历站存在两套相对独立的本地化副本：

| 位置 | 作用 |
|------|------|
| `index.html`、`resume.html`、`deck.html` | 线上页面的界面文案与业务 i18n 字典 |
| `src/view.html` | 预览器的界面文案、简历变体标签、统计单位 |
| `src/*.md` | 简历、简报等内容的主体事实 |

关键点：

- HTML 页面内的 i18n 字典与 `src/*.md` 之间没有自动生成关系。
- 修改文案时必须同时更新 HTML 页面字典和对应 Markdown 源文件。
- 这不是脚本缺陷，而是该站点刻意保持“无构建、纯静态、`skip_render` 直接发布”的结构所付出的代价。
- `check-content-sync.sh` 只比对履历日期等关键区间，不能保证全文一致。

```mermaid
flowchart LR
    MD["src/*.md<br/>内容事实"] -->|手动维护| HTMLDict["HTML 内联 i18n 字典<br/>index / resume / deck / view"]
    MD -->|手动维护| PDF["PDF 与线上展示"]
    HTMLDict -->|不会反向同步| MD
```

**图示来源**
- [README.md:70-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L70-L134)

**章节来源**
- [README.md:70-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L70-L134)

### 五、篇幅统计与前端元信息

`view.html` 还会计算每个源文件的统计信息，包括字符数、词数和行数：

- 先剥离多行代码块、`<style>`、`<script>` 等块级标签。
- 对 Markdown 语法标记做清理。
- 统计中日韩文字符数量和拉丁字母词数量。
- 若 CJK 字符更多，使用“字”为单位；否则使用“词”。
- 最终在预览页头部显示字数与行数。

```mermaid
flowchart TD
    Raw["原始 Markdown"] --> StripFront["stripFrontMatter<br/>丢弃 YAML front matter 与连续 key: 行"]
    StripFront --> StripBlocks["丢弃 ``` 代码块 / <style> / <script>"]
    StripBlocks --> StripTags["移除 HTML 标签"]
    StripTags --> Normalize["清理 Markdown 标记"]
    Normalize --> CountCJK["统计 CJK 字符"]
    Normalize --> CountLatin["统计拉丁词"]
    CountCJK --> DecideUnit{"CJK ≥ Latin ?"}
    DecideUnit -->|是| UnitCjk["单位 = 字"]
    DecideUnit -->|否| UnitLatin["单位 = 词"]
    UnitCjk --> Stats["输出 n + lines"]
    UnitLatin --> Stats
```

**图示来源**
- [view.html:640-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L640-L773)

**章节来源**
- [view.html:640-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L640-L773)

## 依赖关系分析

### 组件耦合关系
- `src/view.html` 依赖 `../assets/cv-ui.js` 提供语言与主题控制能力。
- `src/view.html` 依赖 `/assets/site-config.js`，用于站点级配置。
- `src/view.html` 依赖 `../assets/cv-stats.js` 进行访问统计。
- `src/view.html` 自身实现简历变体按钮、文件名解析、渲染器和统计逻辑。
- 构建脚本依赖本机 Chrome 或 Node，与 `src/*.md` 解耦。

```mermaid
graph TB
    View["src/view.html"] --> CVUI["assets/cv-ui.js"]
    View --> SiteConfig["assets/site-config.js"]
    View --> StatsJS["assets/cv-stats.js"]
    View --> MD["src/*.md"]

    Scripts["构建与校验脚本"] --> MD
    Scripts --> Output["output / 下载产物 / share/"]
```

**图示来源**
- [view.html:201-230](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L201-L230)
- [README.md:70-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L70-L134)

### 潜在循环与边界
- `view.html` 的语言切换会触发 URL 重写，但不会无限循环，因为 `syncLangParam` 只在 `lang` 与当前文件解析出的 `lang` 不一致时才更新。
- 变体按钮只对 `resume` 基名生效，简报文件不会显示简历变体分组。
- 简报预览使用 DOM 事件注册键盘导航和触摸滑动，切换文件时会通过整页重载释放旧状态，避免复杂的销毁逻辑。

**章节来源**
- [view.html:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L230-L340)
- [view.html:620-773](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L620-L773)

## 性能与规模特性

### 时间复杂度
- 文件名解析 `parseFile` 和重建 `buildFile` 都是常量时间操作，输入长度极小。
- Markdown 渲染 `renderPlainMarkdown` 是线性扫描，时间复杂度为 O(n)。
- 简报解析 `parseMarp` 和 `parseSlidev` 也是线性扫描，时间复杂度为 O(n)。
- 篇幅统计 `measure` 会多次正则匹配，整体接近 O(n)，但在单份 Markdown 源上开销很小。

### 空间复杂度
- 所有文本都保存在内存中，未使用流式处理。
- 简报渲染会为每张幻灯片创建 DOM 节点，属于一次性构建成本。
- 预览器只保留当前活跃幻灯片的状态，其余幻灯片通过类名切换可见性。

### 适用场景
- 适合少量源文件（约 21 份以内）的静态预览与导出。
- 不适合大型文档库，因为每次切换都需要重新 fetch、解析、渲染。
- 由于是本地开发预览，刷新成本可以接受。

[本节为一般性讨论，不直接分析具体文件]

## 故障排查指南

### 常见问题与应对策略

| 问题 | 原因 | 处理方式 |
|------|------|----------|
| 切换语系后简历变体丢失 | 文件名解析或构建逻辑异常 | 检查 `f` 参数是否仍指向正确简历文件，确认 `parsed.mod` 未被清空 |
| 切换变体后语系变化 | 工具栏调用 `buildFile` 时传入了错误 `lang` | 确认变体按钮回调使用了 `parsed.lang` |
| 简报预览颜色不跟随主题 | 简报源稿内嵌固定色值 | `view.html` 会通过 `DECK_PALETTE` 将已知色值映射到 CSS 变量，需确认源稿色值与映射表一致 |
| 简报缩放在全屏模式下不正确 | 视口宽度变化后缩放变量未更新 | 检查 `ResizeObserver` 或 `expand-btn` 回退逻辑 |
| PDF 中文关键字无法检索 | 中文字形编码问题 | 运行 `fix-pdf-text.sh --check` |
| 简历日期已更新但 PDF 仍是旧日期 | HTML 页面字典未同步 | 同时更新 `resume.html` 与对应 `src/*.md`，然后运行 `check-content-sync.sh` |
| 下载描述与实际产物不一致 | 导出后未回写元数据 | 运行 `sync-download-meta.sh` |
| 某变体篇幅明显偏长 | 翻译遗漏或新增内容未同步 | 运行 `stats.sh --check` |

### 关键脚本说明

| 脚本 | 功能 |
|------|------|
| `export-resume-pdf.sh` | 导出 4 变体 × 3 语系共 12 份简历 PDF |
| `export-deck.sh` | 导出 6 源稿 × 2 格式共 12 份简报 PDF 与 PPTX |
| `export-og.sh` | 生成社交分享卡片和 `share/` 入口页 |
| `sync-download-meta.sh` | 把真实页数和体积写回 `index.html` 的下载描述 |
| `stats.sh` | 输出各变体篇幅表，并可告警漂移 |
| `check-content-sync.sh` | 比对履历日期等关键区间是否一致 |

**章节来源**
- [README.md:70-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L70-L134)

## 结论
简历站的内容模型以 `src/*.md` 为核心事实源，通过明确的命名规则区分投递变体和语系，并由 `src/view.html` 提供文件名解析、双轴联动预览和简报渲染能力。

其优势在于：

- 一处事实、多处产出。
- 无需 Hexo 构建即可直接发布。
- 预览器能同时展示源码与渲染结果。
- 简报支持 Marp 与 Slidev 两种格式。

其固有风险在于：

- HTML 页面内联 i18n 字典与 `src/*.md` 不自动同步。
- 文案修改必须两边一起改。
- 现有检查脚本只覆盖关键区间，不能替代人工核对。

因此，最佳实践是：**先改 `src/*.md`，再同步更新对应 HTML 页面字典，最后运行导出与校验脚本**。这样可以在保持“无构建、纯静态”目标的同时，尽可能降低内容漂移的风险。