# 英语学习站（source/english/）

**本文引用的文件**

- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [tools/generate_phonetics.py](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py)
- [tools/generate_sbs_audio.py](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py)
- [scripts/generate-sbs-pages.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js)
- [source/english/phonetics/index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html)
- [source/english/side-by-side-1/index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html)
- [source/english/side-by-side-1/assets/script.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/assets/script.js)
- [source/english/translate/index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/translate/index.html)
- [source/english/words/index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/words/index.html)

## 目录
1. [引言](#引言)
2. [设计目标与跳过 Hexo 渲染的原因](#设计目标与跳过-hexo-渲染的原因)
3. [目录结构总览](#目录结构总览)
4. [核心生成脚本](#核心生成脚本)
5. [详细组件分析](#详细组件分析)
6. [新增内容操作指南](#新增内容操作指南)
7. [依赖关系分析](#依赖关系分析)
8. [性能与发布特性](#性能与发布特性)
9. [常见问题排查](#常见问题排查)
10. [结论](#结论)

## 引言
英语学习站位于仓库的 `source/english/` 目录下，是一个围绕英语发音、对照词汇学习、翻译工具和单词查询构建的静态学习站点。它没有采用常规 Markdown 文章 + Hexo 模板渲染的方式，而是由 Python 和 Node.js 脚本直接生成完整的 HTML 页面与音频资源，再由 Hexo 原样输出到 `public/` 目录中对外访问。

该站点包含四个主要学习模块：
- **音素学习**：基于国际音标数据的树状速记页面。
- **侧边对照学习**：按课程拆分的词汇表、音标、例句与本地 MP3 发音。
- **翻译工具**：浏览器端中英双向翻译界面。
- **单词库**：浏览器端查询生词的工具页。

## 设计目标与跳过 Hexo 渲染的原因
Hexo 默认会读取 `source/` 下的 Markdown、模板和静态资源，并根据主题进行渲染。但英语学习站的核心需求是“可编辑的数据源 + 稳定输出的静态页面”，而不是让主题引擎处理每一课词汇、音标卡片、音频播放逻辑和交互状态。

关键原因如下：

| 考虑维度 | 说明 |
|---|---|
| 数据驱动 | 音素数据和 Side by Side 词汇来自结构化数据，更适合用脚本生成页面，而不是在 Markdown 中维护大量重复结构。 |
| 音频资源固定 | 每课单词和例句对应本地 MP3 文件，路径、编号和语义索引需要严格一致。 |
| 交互逻辑集中 | 音频播放、连续播放、主题切换、翻译输入等逻辑集中在前端脚本中，不需要模板变量参与。 |
| 构建稳定 | 绕过 Hexo 的主题渲染层，可以减少模板版本、主题更新对英语学习站的干扰。 |
| 发布简单 | 通过 `skip_render` 让 Hexo 原样复制这些 HTML 和音频，避免二次处理。 |

配置文件中明确将 `english/**` 加入跳过渲染列表，因此 `source/english/` 下的 HTML、CSS、JS 和音频会直接复制到发布目录。

**章节来源**
- [_config.yml:25-35](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L25-L35)

## 目录结构总览
```mermaid
graph TB
    English["source/english/"] --> Phonetics["phonetics/<br/>音素学习"]
    English --> SBS["side-by-side-1/<br/>侧边对照学习"]
    English --> Translate["translate/<br/>翻译工具"]
    English --> Words["words/<br/>单词库"]

    Phonetics --> PIndex["index.html<br/>音素主页"]
    Phonetics --> PData["phonetics-data.json<br/>音素数据"]
    Phonetics --> PAudio["audio/<br/>音素音频"]

    SBS --> SBSIndex["index.html<br/>课程目录"]
    SBS --> SBSScripts["assets/<br/>样式与脚本"]
    SBS --> SBSLessons["lesson-01 ~ lesson-08/<br/>课程页面"]
    SBS --> SBSAudio["audio/<br/>课程音频"]
    SBS --> SBSWords["words/index.html<br/>独立查询入口"]

    Translate --> TIndex["index.html<br/>翻译页面"]
    Words --> WIndex["index.html<br/>单词查询页面"]
```

**图表来源**
- [source/english/phonetics/index.html:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html#L1-L20)
- [source/english/side-by-side-1/index.html:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html#L1-L20)
- [source/english/translate/index.html:1-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/translate/index.html#L1-L15)
- [source/english/words/index.html:1-15](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/words/index.html#L1-L15)

### 各模块职责

| 目录 | 职责 | 输入 | 输出 |
|---|---|---|---|
| `phonetics/` | 展示 48 个国际音标的分类、口型提示、代表词、易混对比和音频 | `phonetics-data.json`、Python 生成的音频 | `index.html`、`audio/` |
| `side-by-side-1/` | 按课程组织词汇、音标、例句和音频；提供课程目录、导航和播放器 | `_data/side_by_side_1.yml`、Node 脚本、Python 音频 | `lesson-XX/index.html`、`audio/lesson-XX/` |
| `translate/` | 浏览器端中英翻译界面 | 用户输入 | 当前页面的交互结果 |
| `words/` | 浏览器端单词查询界面 | 用户输入 | 当前页面的交互结果 |

**章节来源**
- [source/english/phonetics/index.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html#L1-L30)
- [source/english/side-by-side-1/index.html:1-88](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html#L1-L88)
- [source/english/translate/index.html:1-96](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/translate/index.html#L1-L96)
- [source/english/words/index.html:1-94](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/words/index.html#L1-L94)

## 核心生成脚本
英语学习站有三个关键生成脚本，分别负责不同阶段的数据和资源准备。

### 脚本职责总览

| 脚本 | 语言 | 作用 | 主要输入 | 主要输出 |
|---|---|---|---|---|
| `tools/generate_phonetics.py` | Python | 生成音素数据和音频 | 内置 IPA 数据集 | `source/english/phonetics/phonetics-data.json`、`source/english/phonetics/audio/` |
| `tools/generate_sbs_audio.py` | Python | 根据课程词汇生成单词和例句音频 | `_data/side_by_side_1.yml` | `source/english/side-by-side-1/audio/lesson-XX/*.mp3` |
| `scripts/generate-sbs-pages.js` | Node.js | 根据课程 YAML 生成 Side by Side 课程页面 | `_data/side_by_side_1.yml` | `source/english/side-by-side-1/lesson-XX/index.html` |

```mermaid
flowchart TD
    Start(["开始生成英语学习站资源"]) --> PhoneticsScript["generate_phonetics.py<br/>生成音素数据与音频"]
    PhoneticsScript --> PhoneticsFiles["phonetics-data.json<br/>phonetics/audio/"]

    Start --> SBSAudioScript["generate_sbs_audio.py<br/>生成课程音频"]
    SBSAudioScript --> SBSAudioFiles["side-by-side-1/audio/lesson-XX/*.mp3"]

    Start --> SBSPagesScript["generate-sbs-pages.js<br/>生成课程页面"]
    SBSPagesScript --> SBSPagesFiles["side-by-side-1/lesson-XX/index.html"]

    PhoneticsFiles --> Build["Hexo 构建"]
    SBSAudioFiles --> Build
    SBSPagesFiles --> Build
    Build --> Public["public/<br/>静态站点"]
```

**图表来源**
- [tools/generate_phonetics.py:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L20)
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L20)
- [_config.yml:25-35](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L25-L35)

**章节来源**
- [tools/generate_phonetics.py:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L20)
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L20)

## 详细组件分析

### 音素学习模块
音素学习模块的核心是结构化音素数据。脚本中使用一个大型数据结构描述每个音素的标识符、音标符号、类别、发音提示、拼写规则、代表词以及易混对比。

#### 音素数据模型
```mermaid
classDiagram
    class PhoneticsItem {
        +string id
        +string symbol
        +string name
        +string category
        +string subCategory
        +string subCategoryName
        +string type
        +string voicing
        +string tips
        +string spellingRules
        +Word[] words
        +Contrast contrast
    }

    class Word {
        +string word
        +string phonetic
        +string trans
        +string audio
    }

    class Contrast {
        +string target
        +Pair[] pairs
    }

    class Pair {
        +string w1
        +string p1
        +string w2
        +string p2
    }

    PhoneticsItem --> Word : "包含"
    PhoneticsItem --> Contrast : "包含"
    Contrast --> Pair : "包含"
```

**图表来源**
- [tools/generate_phonetics.py:1-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L120)

#### 生成流程
```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant Py as "generate_phonetics.py"
    participant Data as "phonetics-data.json"
    participant Audio as "phonetics/audio/"

    Dev->>Py: 运行音素生成脚本
    Py->>Py: 加载内置 IPA 数据集
    Py->>Data: 写入音素 JSON 数据
    loop 遍历音素和代表词
        Py->>Audio: 使用语音合成生成音频
    end
    Py-->>Dev: 完成音素数据与音频
```

**图表来源**
- [tools/generate_phonetics.py:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L20)

#### 页面结构
音素主页 `phonetics/index.html` 是一个完整的前端页面，引用了 Side by Side 模块共享的样式和脚本，并通过标签页、分组、卡片网格组织音素内容。

**章节来源**
- [tools/generate_phonetics.py:1-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L120)
- [source/english/phonetics/index.html:1-80](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html#L1-L80)

### 侧边对照学习模块
Side by Side 模块是最复杂的部分：它同时依赖外部词汇数据、Node 页面生成器和 Python 音频生成器。

#### 数据来源与页面生成
课程数据来自 `_data/side_by_side_1.yml`。Node 脚本读取该 YAML，为每个课程创建 `lesson-XX/` 目录，并生成 `index.html`。页面中包含课程标题、词汇数量、核心词汇与专有名词分类、上一课/下一课导航、音频播放控件。

#### 音频命名约定
| 类型 | 文件名格式 | 含义 |
|---|---|---|
| 单词音频 | `w-001.mp3` | 第 1 个单词 |
| 例句音频 | `e-001.mp3` | 第 1 个例句 |
| 课程目录 | `lesson-01/` | 第 1 课 |

Node 脚本在生成页面时，会把 `originalIndex` 加回到词汇条目中，使页面中的音频路径能够与 Python 生成的 MP3 文件名一一对应。

#### 页面生成序列
```mermaid
sequenceDiagram
    participant Dev as "开发者"
    participant Yaml as "side_by_side_1.yml"
    participant JS as "generate-sbs-pages.js"
    participant PY as "generate_sbs_audio.py"
    participant Pages as "lesson-XX/index.html"
    participant Audio as "audio/lesson-XX/*.mp3"

    Dev->>Yaml: 编辑课程词汇
    Dev->>PY: 生成音频
    PY->>Audio: 输出 w-*.mp3 和 e-*.mp3
    Dev->>JS: 生成课程页面
    JS->>Pages: 输出 lesson-XX/index.html
    JS->>Audio: 引用 ../audio/lesson-XX/w-*.mp3 和 e-*.mp3
```

**图表来源**
- [scripts/generate-sbs-pages.js:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L60)
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)

#### 前端播放逻辑
`side-by-side-1/assets/script.js` 负责主题切换、音频播放、连续播放、悬停播放、点击防抖、错误处理和播放状态管理。它会查找带有 `audio-button` 的元素，从 `data-audio-src` 读取 MP3 路径，并创建 `Audio` 对象进行播放。

**章节来源**
- [scripts/generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [source/english/side-by-side-1/assets/script.js:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/assets/script.js#L1-L200)
- [source/english/side-by-side-1/index.html:1-88](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html#L1-L88)

### 翻译工具模块
`translate/index.html` 是一个独立的静态页面，提供中文到英文、英文到中文的双向翻译界面。页面包含：
- 语言方向控制
- 输入框与字符计数
- 朗读按钮
- 复制和清空按钮
- 翻译历史

它复用 Side by Side 模块的样式和通用脚本，但不依赖课程数据或本地音频。

**章节来源**
- [source/english/translate/index.html:1-96](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/translate/index.html#L1-L96)

### 单词库模块
`words/index.html` 提供“查询生词”功能，支持中英文输入，返回释义、音标、发音和例句。它也是纯静态页面，依赖浏览器端脚本和外部词典接口。

**章节来源**
- [source/english/words/index.html:1-94](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/words/index.html#L1-L94)

## 新增内容操作指南

### 新增音素
适用于扩展国际音标教学内容，例如补充新的元音、双元音、辅音、拼写规则或易混对比。

**操作步骤：**
1. 打开 `tools/generate_phonetics.py`。
2. 在内置 IPA 数据集中添加一个新的音素条目。
3. 填写必要字段，包括标识符、音标符号、类别、子类别、发音提示、拼写规则和代表词。
4. 如需易混对比，补充 `contrast` 字段及其成对词项。
5. 运行 `python tools/generate_phonetics.py`。
6. 检查 `source/english/phonetics/phonetics-data.json` 是否新增了对应条目。
7. 检查 `source/english/phonetics/audio/` 是否生成对应音频。
8. 刷新 `source/english/phonetics/index.html` 所在页面，确认新音素出现在正确分类下。

**注意事项：**
- 标识符应保持唯一且可读。
- 代表词的音频文件名必须与数据中 `audio` 字段一致。
- 如果新增的是长元音、短元音、双元音或辅音，请放入对应的分类区域，保持与现有数据结构一致。
- 修改完成后建议重新运行脚本，不要手工修改已生成的 `phonetics-data.json`，否则下次生成会被覆盖。

**章节来源**
- [tools/generate_phonetics.py:1-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L120)

### 新增对照词条
适用于增加 Side by Side 课程中的单词、短语、例句和音标。

**操作步骤：**
1. 打开外部词汇源 `_data/side_by_side_1.yml`。
2. 在对应课程的 `vocabulary` 列表中新增词条。
3. 至少填写单词、音标、释义和例句字段。
4. 运行 `python tools/generate_sbs_audio.py`，生成新的单词和例句音频。
5. 运行 `node scripts/generate-sbs-pages.js`，生成新的课程页面。
6. 检查 `source/english/side-by-side-1/audio/lesson-XX/` 是否出现 `w-NNN.mp3` 和 `e-NNN.mp3`。
7. 检查 `source/english/side-by-side-1/lesson-XX/index.html` 是否包含新词条。
8. 在浏览器中打开课程页面，验证音频可播放。

**注意事项：**
- 新增词条的顺序会影响音频编号，因为脚本按列表顺序生成 `w-001`、`w-002` 等。
- 如果词条被归类为专有名词，页面会自动显示“核心词汇”和“专有名词”两个标签页。
- 若只新增音频而不重新生成页面，HTML 可能无法引用新音频。
- 若只生成页面而没有音频，点击播放会失败。

**章节来源**
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:1-184](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L184)

### 新增音频资源
适用于修复缺失音频、替换音频、或调整已有音频。

**操作步骤：**
1. 确认音频所属课程目录，例如 `lesson-01`。
2. 确认音频对应词汇的序号，例如第 1 个单词应为 `w-001.mp3`，例句应为 `e-001.mp3`。
3. 将音频放入 `source/english/side-by-side-1/audio/lesson-XX/`。
4. 确保文件大小大于脚本判断阈值，避免被当作空文件忽略。
5. 在浏览器中打开对应课程页面，测试播放。

**注意事项：**
- 文件名必须严格遵循 `w-NNN.mp3` 和 `e-NNN.mp3` 格式。
- 如果手动放置音频后仍无法播放，优先检查 HTML 中的 `data-audio-src` 路径是否正确。
- 如果希望脚本重新生成，删除旧音频后再运行 `generate_sbs_audio.py`。

**章节来源**
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:1-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L120)

### 新增课程
适用于新增整个 Side by Side 课程。

**操作步骤：**
1. 在 `_data/side_by_side_1.yml` 中新增课程条目，并为课程分配下一个数字编号。
2. 为该课程添加 `vocabulary` 列表。
3. 运行音频生成脚本。
4. 运行页面生成脚本。
5. 检查 `source/english/side-by-side-1/` 是否出现对应 `lesson-XX/` 目录。
6. 检查 `source/english/side-by-side-1/index.html` 是否自动包含新课程链接。

**注意事项：**
- 课程编号决定目录名和音频目录名。
- 页面生成脚本会根据 YAML 顺序自动生成“上一课”和“下一课”链接。
- 如果课程列表为空，Node 脚本会跳过页面生成并给出警告。

**章节来源**
- [scripts/generate-sbs-pages.js:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L40)
- [source/english/side-by-side-1/index.html:1-88](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html#L1-L88)

## 依赖关系分析

```mermaid
graph LR
    Config["_config.yml<br/>skip_render"] --> English["source/english/"]
    PhoneticsPy["tools/generate_phonetics.py"] --> PhoneticsJSON["phonetics-data.json"]
    PhoneticsPy --> PhoneticsAudio["phonetics/audio/"]
    PhoneticsIndex["phonetics/index.html"] --> PhoneticsJSON
    PhoneticsIndex --> PhoneticsAudio

    SBSYaml["_data/side_by_side_1.yml"] --> SBSAudioPy["tools/generate_sbs_audio.py"]
    SBSYaml --> SBSPagesJs["scripts/generate-sbs-pages.js"]
    SBSAudioPy --> SBSAudioDir["side-by-side-1/audio/lesson-XX/*.mp3"]
    SBSPagesJs --> SBSPagesDir["side-by-side-1/lesson-XX/index.html"]
    SBSPagesDir --> SBSAudioDir

    SBSStyle["side-by-side-1/assets/script.js"] --> AllPages["所有英语学习页面"]
    TranslatePage["translate/index.html"] --> SBSStyle
    WordsPage["words/index.html"] --> SBSStyle
```

**图表来源**
- [_config.yml:25-35](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L25-L35)
- [tools/generate_phonetics.py:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L20)
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L60)
- [source/english/side-by-side-1/assets/script.js:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/assets/script.js#L1-L60)

### 耦合关系说明
- `phonetics/index.html` 依赖 `phonetics-data.json` 和 `phonetics/audio/`。
- `side-by-side-1/lesson-XX/index.html` 依赖 `side-by-side-1/audio/lesson-XX/*.mp3`。
- 多个页面共享 `side-by-side-1/assets/script.js`，因此该脚本的变更可能影响音素、对照学习、翻译和单词查询页面。
- 所有页面都通过相对路径引用样式和站点脚本，属于静态站点布局，不依赖后端路由。

**章节来源**
- [source/english/phonetics/index.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html#L1-L30)
- [source/english/side-by-side-1/assets/script.js:1-100](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/assets/script.js#L1-L100)

## 性能与发布特性
- **跳过渲染提升稳定性**：英语学习站不需要主题变量注入，跳过 Hexo 渲染可减少模板解析开销。
- **静态资源预先生成**：HTML、CSS、JS 和 MP3 在提交前已经就绪，发布过程只是复制文件。
- **音频按需加载**：页面中的 `<audio>` 元素通常不预加载全部音频，降低首屏体积。
- **本地 MP3 优先**：课程发音使用本地 MP3，减少运行时网络请求。
- **前端交互零后端**：翻译和单词查询在当前浏览器中运行，不依赖站点服务器动态处理。

[本节为通用指导，不直接分析具体代码文件]

## 常见问题排查

### Python 依赖缺失
**现象：** 运行 `generate_phonetics.py` 或 `generate_sbs_audio.py` 时报找不到 `edge_tts` 或其他 Python 包。

**排查步骤：**
1. 确认使用的是 Python 3。
2. 安装脚本所需的 Python 依赖，例如 `edge-tts`。
3. 如果使用虚拟环境，确认激活了正确的环境。
4. 再次运行对应脚本。

**相关实现点：**
- 音素生成脚本使用 `edge_tts` 生成音频。
- 课程音频生成脚本也使用 `edge_tts`。

**章节来源**
- [tools/generate_phonetics.py:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L10)
- [tools/generate_sbs_audio.py:1-10](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L10)

### 音频文件路径不匹配
**现象：** 页面能正常打开，但点击播放无声音，控制台报音频加载失败。

**常见原因：**
- MP3 文件名不是 `w-NNN.mp3` 或 `e-NNN.mp3`。
- MP3 放在错误的课程目录中。
- HTML 中的 `data-audio-src` 指向不存在的路径。
- 音频文件为空或过小，被生成脚本忽略。

**排查步骤：**
1. 打开浏览器开发者工具的网络面板。
2. 点击播放按钮，查看实际请求的 MP3 URL。
3. 核对 `source/english/side-by-side-1/audio/lesson-XX/` 是否存在同名文件。
4. 如路径不一致，重新运行 `generate_sbs_audio.py` 和 `generate-sbs-pages.js`。
5. 如文件存在但仍失败，检查文件大小和内容是否损坏。

**章节来源**
- [tools/generate_sbs_audio.py:1-58](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_sbs_audio.py#L1-L58)
- [scripts/generate-sbs-pages.js:60-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L60-L120)
- [source/english/side-by-side-1/assets/script.js:120-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/assets/script.js#L120-L200)

### 页面生成后未出现在导航中
**现象：** 新增了课程，但 `side-by-side-1/index.html` 的课程目录中没有对应链接。

**常见原因：**
- 没有运行 `generate-sbs-pages.js`。
- 外部 YAML 源 `_data/side_by_side_1.yml` 不存在或为空。
- YAML 中缺少 `lesson` 或 `vocabulary` 字段。
- 课程目录没有被正确生成。

**排查步骤：**
1. 检查 `_data/side_by_side_1.yml` 是否存在且包含课程数据。
2. 运行 `node scripts/generate-sbs-pages.js`。
3. 检查终端是否输出“跳过页面生成”的警告。
4. 检查 `source/english/side-by-side-1/` 是否出现对应 `lesson-XX/` 目录。
5. 检查 `source/english/side-by-side-1/index.html` 是否重新生成。

**章节来源**
- [scripts/generate-sbs-pages.js:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/generate-sbs-pages.js#L1-L40)
- [source/english/side-by-side-1/index.html:1-88](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/side-by-side-1/index.html#L1-L88)

### 音素数据更新后页面没有变化
**现象：** 修改了 `tools/generate_phonetics.py` 中的数据，但 `phonetics/index.html` 或 `phonetics-data.json` 没有更新。

**排查步骤：**
1. 重新运行 `python tools/generate_phonetics.py`。
2. 检查 `phonetics-data.json` 是否更新。
3. 检查 `phonetics/audio/` 是否生成新音频。
4. 刷新音素页面缓存。
5. 如果页面是手写 HTML，确认其是否从 `phonetics-data.json` 动态加载数据；如果是脚本生成的静态 HTML，应以生成产物为准。

**章节来源**
- [tools/generate_phonetics.py:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/tools/generate_phonetics.py#L1-L20)
- [source/english/phonetics/index.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/phonetics/index.html#L1-L30)

### 翻译或单词查询页面样式异常
**现象：** 翻译或单词查询页面的布局错乱、图标缺失或交互无效。

**排查步骤：**
1. 确认页面成功加载 `side-by-side-1/assets/styles.css`。
2. 确认页面成功加载 `side-by-side-1/assets/script.js`。
3. 检查浏览器控制台是否有资源 404 或脚本错误。
4. 确认站点根路径 `/assets/site-config.js` 可访问。
5. 如果本地预览路径与线上路径不同，检查相对路径是否失效。

**章节来源**
- [source/english/translate/index.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/translate/index.html#L1-L30)
- [source/english/words/index.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/english/words/index.html#L1-L30)

## 结论
英语学习站采用“数据源 + 生成脚本 + 静态页面”的设计，绕过了 Hexo 的主题渲染层，从而获得更稳定的构建结果、更清晰的资源边界和更可控的音频路径。`phonetics/` 适合扩展音标知识体系，`side-by-side-1/` 适合按课程组织词汇学习，`translate/` 和 `words/` 则提供浏览器端的实用工具能力。

维护该站点的关键在于：
- 保持 YAML、JSON、HTML 和 MP3 三者之间的映射一致。
- 修改数据后始终重新运行对应生成脚本。
- 通过浏览器开发者工具快速定位音频路径和脚本错误。
- 理解 `skip_render` 的作用，避免误以为 Hexo 会处理这些静态页面。