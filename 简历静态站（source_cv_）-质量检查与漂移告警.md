# 质量检查与漂移告警

**本文引用的文件**

- [stats.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh)
- [sync-download-meta.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh)
- [fix-pdf-text.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh)
- [check-content-sync.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与体积影响](#性能与体积影响)
8. [检查命令清单](#检查命令清单)
9. [常见告警解读](#常见告警解读)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 引言
本仓库的简历站采用“一处事实、多处产出”的写作模式：同一份履历会导出为多个投递变体、中日英三种语系，并生成 Marp 和 Slidev 两份简报源稿。过去曾出现 PDF 过期、简报时间轴未跟进、ATS 中文关键词匹配不到等问题，因此这套质量检查体系围绕以下目标构建：

- 检测各版本与语系之间的篇幅漂移；
- 保证下载描述中的页数与体积与实际产物一致；
- 修复 Chrome PingFang 子集导致的 PDF 文字抽取编码损坏；
- 对比 resume.html/i18n 字典与 src/*.md 两份内容源，重点保障履历日期一致性。

所有脚本都提供 `--check` 模式：只报告差异、不写入文件，并在发现问题时返回非零退出码，便于集成到提交前检查或 CI。

## 项目结构
与质量检查直接相关的脚本集中在 `source/cv/` 目录：

```mermaid
graph TB
  CV["source/cv"] --> STATS["stats.sh<br/>篇幅统计与漂移告警"]
  CV --> SYNC_META["sync-download-meta.sh<br/>下载描述同步"]
  CV --> FIX_TEXT["fix-pdf-text.sh<br/>PDF 文字抽取编码修复"]
  CV --> CHECK_SYNC["check-content-sync.sh<br/>内容源日期一致性检查"]
```

**图表来源**
- [stats.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L20)
- [sync-download-meta.sh:1-16](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L16)
- [fix-pdf-text.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L20)
- [check-content-sync.sh:1-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L18)

**章节来源**
- [stats.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L20)
- [sync-download-meta.sh:1-16](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L16)
- [fix-pdf-text.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L20)
- [check-content-sync.sh:1-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L18)

## 核心组件
这套质量检查体系由四个独立但互补的检查组成：

| 脚本 | 主要职责 | 输入位置 | 输出行为 |
|---|---|---|---|
| `stats.sh` | 统计简历与简报篇幅，检测跨版本、跨语系、跨简报格式的漂移 | `src/resume*.md`、`src/deck*.md`、`src/deck.slidev*.md` | 打印表格与告警；`--check` 失败时退出码非零 |
| `sync-download-meta.sh` | 把页面中下载的页数与体积描述同步为真实值 | `resume.html`、`deck.html`、`downloads/*` | 正常模式写回 HTML；`--check` 仅报告差异 |
| `fix-pdf-text.sh` | 修正简历 PDF 中错误的 ToUnicode 映射 | `downloads/简历_马成军*.pdf` | 正常模式覆盖 PDF；`--check` 仅报告问题 |
| `check-content-sync.sh` | 比对简历与简报的两份内容源，检查日期区间是否一致 | `resume.html`/`deck.html` 与 `src/resume*.md`/`src/deck*.md` | 不一致时列出差异并返回非零退出码 |

**章节来源**
- [stats.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L20)
- [sync-download-meta.sh:1-16](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L16)
- [fix-pdf-text.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L20)
- [check-content-sync.sh:1-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L18)

## 架构总览
四个脚本分别解决不同层级的质量问题，彼此没有运行时依赖，适合并行运行：

```mermaid
flowchart TD
  Start["提交前或 CI"] --> Stats["stats.sh<br/>篇幅漂移检查"]
  Start --> ContentSync["check-content-sync.sh<br/>内容源日期一致性"]
  Start --> SyncMeta["sync-download-meta.sh --check<br/>下载描述一致性"]
  Start --> FixText["fix-pdf-text.sh --check<br/>PDF 抽取编码检查"]
  Stats --> Result{"任一失败？"}
  ContentSync --> Result
  SyncMeta --> Result
  FixText --> Result
  Result -->|是| Fail["退出码非零<br/>阻止发布或标记变更"]
  Result -->|否| Pass["通过质量门禁"]
```

**图表来源**
- [stats.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L10)
- [sync-download-meta.sh:1-12](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L12)
- [fix-pdf-text.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L10)
- [check-content-sync.sh:1-12](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L12)

## 详细组件分析

### 篇幅漂移检测：`stats.sh`

#### 计数口径
- 中日韩汉字按「字」计数；
- 拉丁字符序列按「词」计数；
- 最终报表中的数字是汉字数与拉丁词数的合计，衡量的是“页面上有多少内容”，而不是严格意义上的英文单词数；
- 中英文比值只用于横向比较各版本之间是否一致，不代表英文版信息量少多少。

#### 处理的变体与语系
- 简历变体：通用、backend、lead、ai；
- 语系：zh-CN、zh-TW、en；
- 简报格式：Marp（`deck`）与 Slidev（`deck.slidev`）。

#### 关键阈值
| 规则 | 阈值 | 含义 |
|---|---:|---|
| 某简历变体比同组中位数长 | 20% | 大致对应多出一整段 |
| 简繁篇幅差 | 3% | 可能漏译或多出一段 |
| 某变体的英文/中文比值偏离其他变体中位数 | 8 个百分点 | 该版英文稿可能单独漂移 |
| Marp 与 Slidev 两份简报源稿汉字数差 | 3% | 两份源稿内容可能不同步 |

#### 数据流
```mermaid
flowchart TD
  ReadFiles["读取简历与简报源稿"] --> Clean["剥离前端 matter、代码块、内联样式脚本、HTML 标签、链接语法"]
  Clean --> CountCJK["统计中日韩汉字数"]
  Clean --> CountLatin["统计拉丁词数"]
  CountCJK --> ComputeTotal["计算总字数 = 汉字 + 拉丁词"]
  CountLatin --> ComputeTotal
  ComputeTotal --> GroupByVariant["按简历变体分组"]
  GroupByVariant --> MedianCN["计算 zh-CN 中位数"]
  MedianCN --> CheckSpread["检查是否超过中位数 20%"]
  GroupByVariant --> CheckHant["检查简繁差距是否超过 3%"]
  GroupByVariant --> EnRatio["计算英文/中文比值"]
  EnRatio --> RatioMedian["计算比值中位数"]
  RatioMedian --> CheckRatioDrift["检查是否偏离中位数 8 个百分点以上"]
  CheckSpread --> DeckCompare["对比 Marp 与 Slidev 汉字数"]
  CheckHant --> DeckCompare
  CheckRatioDrift --> DeckCompare
  DeckCompare --> Report["汇总告警并输出表格"]
```

**图表来源**
- [stats.sh:21-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L21-L167)

#### 输出结构
脚本先输出每个简历变体的 zh-CN、zh-TW、en 总字数及 en/zh 比值，再输出简报各语系的总字数，最后集中输出告警。

```mermaid
flowchart TD
  Header["输出表头<br/>简历 × 语系 × en/zh"] --> Rows["逐变体输出字数"]
  Rows --> SpreadCheck["长度跨度与中位数比较"]
  SpreadCheck --> HantCheck["简繁差距检查"]
  HantCheck --> RatioCheck["英文/中文比值偏移检查"]
  RatioCheck --> DeckHeader["简报表头"]
  DeckHeader --> DeckCjk["Marp vs Slidev 汉字数比较"]
  DeckCjk --> Warnings["汇总告警"]
  Warnings --> ExitCode{"--check 模式？"}
  ExitCode -->|是| NonZero["退出码非零"]
  ExitCode -->|否| Zero["退出码为零"]
```

**图表来源**
- [stats.sh:69-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L69-L167)

**章节来源**
- [stats.sh:1-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L167)

### 下载描述同步：`sync-download-meta.sh`

#### 作用
导出 PDF 或 PPTX 后，页面中 `FILES` 表和静态兜底描述里的“页数 · 体积”会过期。该脚本根据实际文件大小与 macOS Spotlight 的页数元数据，把这些描述更新为真实值。

#### `--check` 模式
- 只报告差异，不写入 `index.html`；
- 如果存在差异或缺少文件，退出码非零；
- 适合放在 CI 中，让每次重新导出后都能发现描述脱节。

#### 处理逻辑
```mermaid
flowchart TD
  ReadHtml["读取 index.html"] --> FindDesc["查找带 desc 键与静态兜底的下载描述"]
  FindDesc --> Exists{"文件是否存在？"}
  Exists -->|否| Missing["记录缺失文件"]
  Exists -->|是| Pages["用 mdls 获取页数"]
  Pages --> Size["用 stat 获取文件大小"]
  Size --> UpdatePages["替换页数"]
  Size --> UpdateSize["替换体积描述"]
  UpdatePages --> Changes["收集变更"]
  UpdateSize --> Changes
  Changes --> Compare{"是否有变更？"}
  Compare -->|否| Noop["无需更新"]
  Compare -->|是| CheckMode{"--check 模式？"}
  CheckMode -->|是| ExitFail["退出码非零"]
  CheckMode -->|否| Write["写回 index.html"]
```

**图表来源**
- [sync-download-meta.sh:17-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L17-L126)

**章节来源**
- [sync-download-meta.sh:1-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L126)

### PDF 文字抽取编码修复：`fix-pdf-text.sh`

#### 问题背景
Chrome 在生成 PDF 时嵌入 PingFang 子集，部分汉字的 `/ToUnicode` 映射指向康熙部首或 CJK 部首补充区的码位，而不是统一汉字区。人眼看不出差别，但机器抽取时会得到错误字符，例如：

- “马成军”变成“⻢成军”；
- “高并发”变成“⾼并发”；
- “技术负责人”中的人字被替换成部首码位。

这会导致 ATS 无法用中文关键词匹配到简历中的对应字段。

#### 修复策略
- 只修改 `/ToUnicode` 对照表，不改字体资源本身；
- 将部首码位映射回统一汉字；
- 对已修过的 PDF 幂等：没有可改的部首码位时不会再次修改；
- 压缩后的 CMap 流重新以 Flate 压缩，避免体积膨胀；
- 只处理简历 PDF，不处理简报 PDF。

#### 算法流程
```mermaid
flowchart TD
  Scan["扫描 downloads/简历 PDF"] --> HasBad{"抽取文本含部首码位？"}
  HasBad -->|否| Skip["跳过该文件"]
  HasBad -->|是| OpenPdf["打开 PDF 对象图"]
  OpenPdf --> WalkFonts["遍历页面资源中的字体与 XObject"]
  WalkFonts --> HasTU{"存在 /ToUnicode？"}
  HasTU -->|否| NextFont["继续下一个字体"]
  HasTU -->|是| ParseCMap["解析 bfchar / bfrange"]
  ParseCMap --> IsTarget["识别目标码位"]
  IsTarget --> MapRadical["部首码位映射到统一汉字"]
  MapRadical --> Compress["Flate 压缩写回"]
  Compress --> Verify["重新抽取验证"]
  Verify --> Report["输出修正结果"]
```

**图表来源**
- [fix-pdf-text.sh:21-216](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L216)

#### 为什么只修简历 PDF
脚本注释明确说明：pypdf 重写 PDF 会改变对象流结构，导致简报体积暴涨 70–80%；而简历 PDF 体积增长约 0.8%，代价可以接受。简报主要给人阅读，抽取错误只影响复制粘贴；简历则会被 ATS 机器解析，抽取编码错误等于关键词不存在。

**章节来源**
- [fix-pdf-text.sh:1-216](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L216)

### 内容源日期一致性检查：`check-content-sync.sh`

#### 问题
站点有两处独立的内容副本：
- `resume.html` / `deck.html` 中的 i18n 字典，用于 PDF 与线上页面；
- `src/*.md` 中的 Markdown 源稿，用于预览页。

两者没有生成关系，只改一处不会自动同步另一处。真实事故是离职日期只更新了 Markdown，重新导出所有 PDF 后仍显示旧日期，且导出脚本并不报错。

#### 设计取舍
脚本不做全文比对，因为两份源的措辞本就不同；它只提取“年.月 – 年.月 / 至今 / Present”这类日期区间，聚焦最容易出错且后果最严重的字段。

#### 检查流程
```mermaid
flowchart TD
  Collect["收集 resume.html 与 deck.html 中的日期区间"] --> MCollect["收集 src/resume*.md 与 src/deck*.md 中的日期区间"]
  MCollect --> Normalize["标准化空白并去重"]
  Normalize --> Diff["计算只在 HTML 或只在 Markdown 出现的区间"]
  Diff --> AnyDiff{"存在差异？"}
  AnyDiff -->|否| Ok["输出一致数量"]
  AnyDiff -->|是| List["列出差异文件与区间"]
  List --> Fail["退出码非零"]
```

**图表来源**
- [check-content-sync.sh:19-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L19-L66)

**章节来源**
- [check-content-sync.sh:1-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L1-L66)

## 依赖关系分析

```mermaid
graph LR
  NodeJS["Node.js"] --> Stats["stats.sh"]
  Python["Python 3"] --> FixText["fix-pdf-text.sh"]
  Python --> ContentSync["check-content-sync.sh"]
  Shell["Bash"] --> SyncMeta["sync-download-meta.sh"]
  MacOS["macOS mdls/git"] --> SyncMeta
  Pypdf["pypdf"] --> FixText
```

**图表来源**
- [stats.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L10)
- [fix-pdf-text.sh:21-28](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L28)
- [check-content-sync.sh:19-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L19-L24)
- [sync-download-meta.sh:17-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L17-L36)

**章节来源**
- [stats.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L10)
- [fix-pdf-text.sh:21-28](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L28)
- [check-content-sync.sh:19-24](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L19-L24)
- [sync-download-meta.sh:17-36](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L17-L36)

## 性能与体积影响

| 脚本 | 性能特征 | 体积影响 |
|---|---|---|
| `stats.sh` | 遍历少量 Markdown 源稿，使用正则统计汉字与拉丁词，开销很小 | 无输出产物 |
| `sync-download-meta.sh` | 读取 HTML、调用 `git log` 与 `mdls`，仅涉及少量系统命令 | 正常模式写回 `index.html`；`--check` 不写 |
| `fix-pdf-text.sh` | 需要 pypdf，逐个解析 PDF 对象与 CMap；只对包含部首码位的文件修改 | 简历 PDF 体积增长约 0.8%；简报因对象流重写风险更高，故主动不处理 |
| `check-content-sync.sh` | 正则提取日期区间，集合比较，复杂度低 | 无输出产物 |

**章节来源**
- [fix-pdf-text.sh:21-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L200)

## 检查命令清单

推荐在提交前或 CI 中依次执行：

| 目的 | 命令 | 成功条件 |
|---|---|---|
| 检查简历与简报篇幅漂移 | `./source/cv/stats.sh --check` | 无告警，退出码为零 |
| 检查下载描述是否与产物一致 | `./source/cv/sync-download-meta.sh --check` | 无差异，退出码为零 |
| 检查 PDF 抽取编码是否损坏 | `./source/cv/fix-pdf-text.sh --check` | 未发现部首码位，退出码为零 |
| 检查两份内容源日期是否一致 | `./source/cv/check-content-sync.sh` | 日期区间一致，退出码为零 |

如果需要一次性运行全部检查，可在 shell 中串联：

```text
./source/cv/stats.sh --check && \
./source/cv/sync-download-meta.sh --check && \
./source/cv/fix-pdf-text.sh --check && \
./source/cv/check-content-sync.sh
```

**章节来源**
- [stats.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L10)
- [sync-download-meta.sh:1-16](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L1-L16)
- [fix-pdf-text.sh:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L1-L10)
- [check-content-sync.sh:12-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L12-L18)

## 常见告警解读

### 1. 简历某变体比同组中位数长 20% 以上
**典型原因**
- 某个投递变体新增了经历段落，但没有同步精简其他变体；
- 某个语系翻译时加入了额外说明；
- 确实有意保留更长版本，需要人工确认。

**处理方式**
- 如果确实是刻意差异，可以接受；
- 如果是遗漏，应同步精简或删除多余段落；
- 关注“最长”与“最短”版本的倍数差异，帮助定位哪一版该瘦身。

### 2. 简历简繁篇幅差超过 3%
**典型原因**
- 繁体版漏译一段；
- 繁体版多出一段中文说明；
- 繁简用词差异较大，但不一定代表内容错误。

**处理方式**
- 核对 zh-CN 与 zh-TW 对应段落；
- 若只是措辞长短差异，不必强求完全一致；
- 若明显缺段或多段，应补译或删除。

### 3. 某变体的英文/中文比值偏离其他变体中位数 8 个百分点以上
**典型原因**
- 某一版的英文稿单独增删了内容；
- 某一版的中译文增减幅度与其他变体不一致；
- 某个变体混入了更多英文术语或链接可见文字。

**处理方式**
- 对比各变体的英文与中文正文；
- 确认是否为有意的本地化差异；
- 如果是误改，应恢复与其他变体一致的体量。

### 4. Marp 与 Slidev 简报源稿汉字数差超过 3%
**典型原因**
- 两份简报源稿不同步；
- 只改了其中一种格式的幻灯片；
- 新增或调整了某页内容，但没有同时更新两种源稿。

**处理方式**
- 对比 Marp 与 Slidev 对应幻灯片；
- 优先保持两份源稿内容一致；
- 若确属格式差异，需评估是否会影响 ATS 或读者体验。

### 5. 下载描述与实际产物不符
**典型原因**
- 重新导出 PDF/PPTX 后，页数或体积发生变化；
- 页面描述仍是手写旧值；
- 缺少 `downloads/` 下的实际文件。

**处理方式**
- 先重新导出产物；
- 再运行 `./source/cv/sync-download-meta.sh` 自动修正；
- 在 CI 中使用 `--check` 防止描述再次脱节。

### 6. PDF 中存在部首码位
**典型原因**
- Chrome 生成的 PDF 使用了 PingFang 子集；
- `/ToUnicode` 映射把部分汉字映射到康熙部首或 CJK 部首补充区；
- ATS 机器抽取出的字符与人类看到的字形不一致。

**处理方式**
- 运行 `./source/cv/fix-pdf-text.sh` 修复；
- 如果只希望检查，使用 `--check`；
- 修复后重新抽取验证，确认不再出现部首码位。

### 7. 两份内容源日期不一致
**典型原因**
- 只改了 `src/*.md`，没改 `resume.html` 或 `deck.html`；
- 只改了页面 i18n 字典，没改 Markdown；
- 离职日期、入职日期或项目结束日期只更新了一处。

**处理方式**
- 同时更新简历与简报的两份内容源；
- 确保日期格式符合脚本识别的正则；
- 重新导出 PDF 后再运行检查。

**章节来源**
- [stats.sh:21-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L21-L167)
- [sync-download-meta.sh:17-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L17-L126)
- [fix-pdf-text.sh:21-216](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L216)
- [check-content-sync.sh:19-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L19-L66)

## 故障排查指南

### 步骤一：先跑篇幅检查
`stats.sh` 是最早能发现“某处变了、别处没跟”的工具。如果篇幅漂移告警很多，优先回到具体变体与语系核对。

### 步骤二：再跑内容源日期检查
`check-content-sync.sh` 专门针对“导出脚本不报错但 PDF 内容错”的问题。如果告警只出现在日期字段，通常是只改了一份源稿。

### 步骤三：检查下载描述
`sync-download-meta.sh --check` 能发现页数或体积描述过期。注意它在 macOS 上使用 `mdls` 取页数；在其他平台可能无法获取页数，但仍会尝试更新体积。

### 步骤四：修复 PDF 抽取编码
`fix-pdf-text.sh --check` 能发现简历 PDF 是否仍有部首码位。如果发现问题，运行不带 `--check` 的版本进行修复，然后再次检查。

### 常见问题速查
| 现象 | 首选检查 | 后续动作 |
|---|---|---|
| PDF 过期或时间轴不对 | `check-content-sync.sh` | 同步两份内容源 |
| 某变体突然很长 | `stats.sh` | 对比中位数与最短版本 |
| 简繁内容不对称 | `stats.sh` | 核对 zh-CN 与 zh-TW |
| 英文版突然变短或变长 | `stats.sh` | 检查英文/中文比值 |
| 简报两格式不同步 | `stats.sh` | 同步 Marp 与 Slidev |
| 下载页数或体积描述不准 | `sync-download-meta.sh --check` | 重新导出并同步 |
| ATS 搜不到中文关键词 | `fix-pdf-text.sh --check` | 修复 ToUnicode 映射 |

**章节来源**
- [check-content-sync.sh:12-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/check-content-sync.sh#L12-L18)
- [stats.sh:21-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L21-L167)
- [sync-download-meta.sh:17-126](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/sync-download-meta.sh#L17-L126)
- [fix-pdf-text.sh:21-216](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/fix-pdf-text.sh#L21-L216)

## 结论
这套质量检查体系不是单一测试，而是围绕简历站的多语言、多变体、多产出版本建立的“防漂移门栏”。它把容易忽略但代价很高的问题显性化：

- `stats.sh` 用篇幅中位数和比值检测版本间漂移；
- `sync-download-meta.sh --check` 用 CI 友好方式守护下载描述；
- `fix-pdf-text.sh --check` 守护 ATS 可读的中文关键词；
- `check-content-sync.sh` 守护最容易改漏、也最容易造成硬伤的履历日期。

建议将这四个检查纳入提交前钩子或 CI 流水线，并在出现告警时以自然语言提示对应的修复方向，而不是只留下一个模糊的非零退出码。