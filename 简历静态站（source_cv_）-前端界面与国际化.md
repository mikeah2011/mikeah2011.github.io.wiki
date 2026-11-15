# 前端界面与国际化

**本文引用的文件**

- [index.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html)
- [resume.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html)
- [deck.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html)
- [view.html](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html)
- [cv-ui.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js)
- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md)
- [stats.sh](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh)

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本项目的简历站是一套“一处内容、多处产出”的纯静态站点。`source/cv` 目录被 Hexo 配置为跳过模板渲染，因此它不经过构建流程，改完提交即可发布。整个前端由四个 HTML 页面组成：主入口、简历正文、简报播放器，以及按命名规则动态拼装内容的预览页；所有页面的语言、主题、工具栏和下载资源联动都由 `assets/cv-ui.js` 统一管理。

该文档重点说明：
- 四个 HTML 页面的职责分工与面向爬虫的 OG 卡片策略。
- `CVUI.init(DICT, options)` 的初始化契约、i18n 钩子、文件资源钩子和状态持久化机制。
- 语言检测优先级与分享链接中 `lang` 参数的行为差异。
- light / dark / system 三种主题模式及其与系统偏好的联动。
- 工具栏、分享弹窗、返回首页按钮、网站统计按钮的 DOM 结构与交互逻辑。
- 为什么 HTML 内联 i18n 字典需要手动同步，以及 `stats.sh` 无法发现文案漂移的原因。

## 项目结构
`source/cv` 下的关键组织方式如下：

```mermaid
graph TB
    A["source/cv"] --> B["index.html<br/>主入口与双语 OG 卡片源"]
    A --> C["resume.html<br/>简历正文页面"]
    A --> D["deck.html<br/>简报播放器"]
    A --> E["src/view.html<br/>按命名规则拼装内容的预览页"]
    A --> F["assets/cv-ui.js<br/>语言、主题、工具栏与下载资源控制器"]
    A --> G["assets/cv-ui.css<br/>共享样式"]
    A --> H["src/*.md<br/>简历与简报内容源"]
    A --> I["stats.sh<br/>篇幅统计与漂移告警"]
    A --> J["README.md<br/>站点说明与发布流程"]
```

**图表来源**
- [index.html:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L40)
- [resume.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L1-L30)
- [deck.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html#L1-L30)
- [view.html:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L20)
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)
- [stats.sh:1-20](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L20)
- [README.md:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L1-L30)

### 四个 HTML 页面的角色
| 页面 | 主要职责 | 面向爬虫的 OG 卡片 | 运行时能力 |
|---|---|---|---|
| `index.html` | 主入口，展示个人身份、技能摘要、联系方式、下载入口等。 | 使用简中 OG 标签作为统一入口卡片，并输出双语兼容信息。 | 提供语言切换、主题切换、分享、返回首页（自身即首页时隐藏）、网站统计按钮。 |
| `resume.html` | 展示完整简历正文，支持多个投递变体：通用、后端、技术负责人、AI 工程。 | 固定简中 OG 标签；`?v=` 变体和 `?lang=` 语言不影响爬虫抓取到的源码。 | 通过 `CVUI.init` 加载内联字典、工具栏、语言与主题切换、下载链接联动。 |
| `deck.html` | 播放 Marp 或 Slidev 格式的简历简报，支持翻页、进度点、直接下载当前语言/主题对应的产物。 | 固定简中 OG 标签；语言与主题切换不影响爬虫。 | 除了通用工具栏，还包含幻灯片播放器 UI、底部导航、右下角下载浮动按钮。 |
| `src/view.html` | 预览 `src/*.md` 内容源，按 `<base>[.<修饰>][.<语系>].md` 命名规则动态拼装文件名，并在同一份标记中切换不同变体与语系。 | 明确设置 `robots=noindex`，不作为独立搜索索引入口。 | 复用 `cv-ui.js` 的语言与主题控制器，但额外实现变体选择器、源码/预览分栏、幻灯片缩放预览。 |

**章节来源**
- [index.html:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L40)
- [resume.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L1-L30)
- [deck.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html#L1-L30)
- [view.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L30)
- [README.md:30-90](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L30-L90)

## 核心组件
`cv-ui.js` 是四个页面共同的前端基础设施。它对外暴露全局对象 `CVUI`，并提供唯一公开方法：

| API | 输入 | 返回值 | 作用 |
|---|---|---|---|
| `CVUI.init(DICT, options)` | `DICT`：多语言字典；`options.files`：语言/主题相关下载资源映射；`options.onLang`、`options.onTheme`：可选回调 | `{ lang, theme, setDict(nextDict) }` | 初始化语言与主题、注入工具栏、恢复本地存储、绑定事件、应用 i18n 钩子与文件资源。 |
| `controller.setDict(nextDict)` | 新字典 | 无 | 替换当前活动字典并重新渲染当前语言，用于在同一份标记中切换简历变体。 |

### 支持的语系
内部维护三个受支持语系：简中、繁中、英文。不支持的语系会回退到简中。

### 语言检测优先级
```mermaid
flowchart TD
    Start(["开始"]) --> CheckQuery["检查 URL 查询参数 ?lang="]
    CheckQuery --> QueryValid{"值在受支持列表中？"}
    QueryValid -->|是| UseQuery["使用强制语言"]
    QueryValid -->|否| CheckStorage["读取 localStorage cv-lang"]
    CheckStorage --> StorageValid{"值在受支持列表中？"}
    StorageValid -->|是| UseStorage["使用已保存语言"]
    StorageValid -->|否| ReadBrowser["读取 navigator.languages / navigator.language"]
    ReadBrowser --> DetectResult{"匹配 zh-TW / zh-CN / en？"}
    DetectResult -->|是| UseBrowser["使用浏览器偏好"]
    DetectResult -->|否| UseFallback["回退到简中"]
    UseQuery --> End(["结束"])
    UseStorage --> End
    UseBrowser --> End
    UseFallback --> End
```

**图表来源**
- [cv-ui.js:70-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L70-L120)

关键行为：
- `?lang=` 是最高优先级的强制参数，主要用于让 PDF 导出流程和社交分享链接具备确定性。
- 它不会写入 `localStorage`，因此跟随他人分享的链接打开后，不会覆盖访客自己之前保存的语言选择。
- 本地保存键名为 `cv-lang`。
- 浏览器偏好中，繁体区域（含 `hant`、`tw`、`hk`、`mo`）识别为繁中，其他中文识别为简中，英文以 `en` 开头识别为英文。

### 主题模式
主题支持三种模式：
| 模式 | 行为 | 持久化键 |
|---|---|---|
| `light` | 显式启用浅色主题，给根元素设置 `data-theme="light"`。 | `cv-theme` |
| `dark` | 显式启用深色主题，给根元素设置 `data-theme="dark"`。 | `cv-theme` |
| `system` | 不设置 `data-theme`，通过 `prefers-color-scheme: dark` 媒体查询跟随系统设置。 | `cv-theme` |

当主题为 `system` 且系统颜色方案发生变化时，模块会重新计算实际生效的主题，并刷新与主题相关的下载资源链接。

### i18n 钩子
页面中的文本可以通过数据属性声明国际化钩子：

| 钩子 | 目标 | 行为 |
|---|---|---|
| `data-i18n="key"` | 普通文本节点 | 用对应语言字典中 `key` 的值替换 `textContent`。 |
| `data-i18n-html="key"` | 可携带 HTML 的文本 | 用 `innerHTML` 渲染，适合包含 `<strong>`、`<span>` 等富文本。 |
| `data-i18n-attr="attr:key,attr:key"` | 任意属性 | 解析逗号分隔的属性对，将字典值写入指定属性。 |

一个重要设计是：如果某个语言字典中某个 key 的值为空字符串或 `null`，对应元素会被设为隐藏。这个机制让同一份 HTML 可以承载中文较长版本和英文较短版本，而不必维护两套标记。

### 文件资源钩子
对于语言或主题变化时确实需要更换链接的资源，页面通过 `data-cv-file` 声明资源键，并由 `options.files` 提供映射：

```mermaid
flowchart TD
    Hook["元素 data-cv-file=键"] --> Lookup["查找 options.files[键][当前语言]"]
    Lookup --> HasTheme{"是否有 dark/light 子键？"}
    HasTheme -->|是| ResolveTheme["根据 effectiveTheme 选择 dark 或 light"]
    HasTheme -->|否| UseFlat["直接使用扁平 href/desc"]
    ResolveTheme --> UpdateHref["更新 a 元素的 href"]
    UseFlat --> UpdateHref
    UpdateHref --> HasDesc{"是否有 data-cv-file-desc 子元素？"}
    HasDesc -->|是| UpdateDesc["更新描述文本"]
    HasDesc -->|否| Done["完成"]
    UpdateDesc --> Done
```

**图表来源**
- [cv-ui.js:180-210](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L180-L210)

典型用途包括：
- 语言切换时更换不同语言的简历 PDF 或简报文件。
- 主题切换时分别指向浅色版和深色版预览图、PDF 或其他资源。
- 同时更新链接与其相邻的描述文本。

### 工具栏 DOM 结构
工具栏由以下部分构成：
| 元素 | 标识 | 作用 |
|---|---|---|
| 语言分段 | `data-cv-toolbar` 挂载容器 | 包含一组 `data-cv-lang` 按钮，默认显示简、繁、EN。 |
| 主题按钮 | `data-cv-theme-btn` | 循环切换 `light → dark → system`，图标与提示文案随当前模式变化。 |
| 分享按钮 | `data-cv-action="share"` | 非首页时出现，打开分享弹窗。 |
| 网站统计按钮 | `data-cv-action="stats"` | 仅当配置了统计面板密钥时出现，跳转到带密钥的仪表盘地址。 |
| 返回首页按钮 | `data-cv-action="home"` | 非首页时出现，指向 `index.html` 或相对路径下的主页。 |

```mermaid
sequenceDiagram
    participant User as "用户"
    participant Toolbar as "工具栏"
    participant LangGroup as "语言分组"
    participant ThemeBtn as "主题按钮"
    participant ShareBtn as "分享按钮"
    participant StatsBtn as "网站统计按钮"
    participant HomeBtn as "返回首页按钮"

    User->>Toolbar: 点击工具栏
    alt 点击语言按钮
        Toolbar->>LangGroup: data-cv-lang 事件
        LangGroup->>LangGroup: applyLang(语言)
        LangGroup->>LangGroup: 保存到 cv-lang
        LangGroup->>LangGroup: 同步 ?lang= 但不覆盖访客已有选择
    else 点击主题按钮
        Toolbar->>ThemeBtn: data-cv-theme-btn 事件
        ThemeBtn->>ThemeBtn: 切换到下一个模式
        ThemeBtn->>ThemeBtn: 保存到 cv-theme
        ThemeBtn->>ThemeBtn: 刷新文件资源链接
    else 点击分享按钮
        Toolbar->>ShareBtn: 打开分享弹窗
    else 点击网站统计按钮
        Toolbar->>StatsBtn: 打开统计仪表盘
    else 点击返回首页按钮
        Toolbar->>HomeBtn: 跳转到 index.html
    end
```

**图表来源**
- [cv-ui.js:120-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L120-L170)
- [cv-ui.js:300-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L300-L458)

### 分享弹窗
分享弹窗不是预置在 HTML 中的，而是在点击分享按钮时动态创建：
- 弹窗 ID 为 `cvShareModal`，角色为 `dialog`，具有模态语义。
- 包含标题、说明、收件人输入框、链接预览、关闭按钮、系统分享按钮、复制链接按钮。
- 生成链接时会保留当前语言，并追加可选的 `to` 参数，最多截取前 60 个字符。
- 若浏览器支持 `navigator.share`，则调用系统原生分享；否则回退到复制链接并显示提示。
- 非首页才会启用分享功能；首页不需要分享，因为首页本身就是统一入口。

```mermaid
sequenceDiagram
    participant User as "用户"
    participant ShareBtn as "分享按钮"
    participant Modal as "分享弹窗"
    participant Clipboard as "剪贴板"
    participant System as "系统分享接口"

    User->>ShareBtn: 点击
    ShareBtn->>Modal: 动态创建 cvShareModal
    Modal->>Modal: 渲染当前语言文案与预览链接
    User->>Modal: 输入收件人或点击操作
    alt 复制链接
        Modal->>Clipboard: 调用剪贴板 API
        Clipboard-->>Modal: 成功
        Modal->>Modal: 显示“链接已复制”
    else 系统分享
        Modal->>System: navigator.share(title, text, url)
        System-->>Modal: 成功或失败
        Modal->>Modal: 关闭弹窗
    else 取消
        Modal->>Modal: 移除弹窗
    end
```

**图表来源**
- [cv-ui.js:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L230-L340)

### 网站统计按钮
网站统计功能来自外部 Worker 面板，密钥不得进入公开仓库。首次访问特定哈希片段时，脚本会校验密钥格式，存入 `localStorage`，并从地址栏清除片段，然后决定是否显示“网站统计”按钮。未配置密钥的访客不会看到该按钮。

**章节来源**
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)
- [cv-ui.js:70-170](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L70-L170)
- [cv-ui.js:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L230-L340)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)

## 架构总览
整体前端架构可概括为“页面负责结构与展示，`cv-ui.js` 负责状态与交互”。

```mermaid
graph TB
    subgraph "HTML 页面"
        Index["index.html"]
        Resume["resume.html"]
        Deck["deck.html"]
        View["src/view.html"]
    end

    subgraph "共享资源"
        CVUI["assets/cv-ui.js"]
        CSS["assets/cv-ui.css"]
        MD["src/*.md"]
    end

    subgraph "外部服务"
        Dashboard["统计面板"]
        Browser["浏览器本地存储"]
    end

    Index --> CVUI
    Resume --> CVUI
    Deck --> CVUI
    View --> CVUI
    CVUI --> Browser
    CVUI --> Dashboard
    Index --> CSS
    Resume --> CSS
    Deck --> CSS
    View --> CSS
    View --> MD
```

**图表来源**
- [index.html:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L40)
- [resume.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L1-L30)
- [deck.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html#L1-L30)
- [view.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L30)
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)

## 详细组件分析

### 主入口 `index.html`
`index.html` 是简历站的统一入口，承担以下职责：
- 提供面向搜索引擎和社交平台的元信息，包括 OG 标签和 Twitter Card。
- 由于爬虫不执行 JavaScript，OG 标签保持为简中静态源码；社交平台的预览图由构建脚本从 `assets/og-cover.html` 生成。
- 展示个人基本信息、技能概览、统计数据、文件下载入口。
- 引入 `assets/cv-ui.css` 并通过 `CVUI.init` 初始化语言、主题与工具栏。
- 作为首页时隐藏“返回首页”按钮。

需要注意：OG 标签只反映构建产出的静态源码，不随运行时语言切换而变化。这也是为什么 README 强调“不确定或混合场合”时使用统一入口，而针对性更强的场景应使用带 `lang` 参数的深链接。

**章节来源**
- [index.html:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L1-L40)
- [index.html:40-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/index.html#L40-L120)
- [README.md:10-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L10-L30)

### 简历页面 `resume.html`
`resume.html` 展示完整简历正文，并支持多个投递变体：
- 通用版、纯后端版、技术负责人版、AI 工程版。
- 每个变体可配合简中、繁中、英文内容源。
- 页面通过 `CVUI.init` 传入自己的内联字典和文件资源映射。
- 利用 `setDict` 在同一份标记中切换变体，避免维护多套 HTML。
- 允许某些语言通过空值隐藏条目，使英文简历比中文简历更紧凑。

该页面的 OG 标签同样固定为简中源码，`?v=` 和 `?lang=` 不会影响爬虫抓取结果。

**章节来源**
- [resume.html:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L1-L60)
- [resume.html:60-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/resume.html#L60-L120)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)

### 简报页面 `deck.html`
`deck.html` 是一个全屏简报播放器，核心特点包括：
- 使用绝对定位的幻灯片容器，一次只显示一张活跃幻灯片。
- 支持键盘或点击切换下一页、上一页，以及跳转至指定页码。
- 底部导航栏显示页码计数器、页码点和前后按钮。
- 右下角提供直接下载按钮，根据当前语言和主题指向对应产物。
- 同样引入 `cv-ui.js` 的工具栏，但不在简报页面启用分享弹窗。
- OG 标签固定为简中源码。

**章节来源**
- [deck.html:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html#L1-L60)
- [deck.html:60-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/deck.html#L60-L200)

### 动态预览页 `src/view.html`
`src/view.html` 的职责不是最终投递页面，而是开发者和作者查看 `src/*.md` 内容源的预览页。它的关键机制是：
- 根据当前语言、变体和语系后缀，动态拼装 `src/resume.backend.zh-TW.md` 这类文件名。
- 提供变体选择器，先选投递变体，再选渲染语言，符合简历阅读习惯。
- 在大屏幕上提供源码与预览分栏布局，在小屏幕上提供单栏切换。
- 对 Marp 和 Slidev 幻灯片使用固定 1280×720 画布，再通过 CSS `scale` 缩放以适应容器宽度。
- 复用 `cv-ui.js` 的语言与主题控制器，不再重复实现工具栏。

**章节来源**
- [view.html:1-80](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L80)
- [view.html:80-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L80-L200)
- [README.md:60-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L60-L120)

### 国际化机制深度分析
#### 字典结构
`DICT` 是一个以语言为键的对象，例如：
```text
{
  'zh-CN': { key: '简体中文值' },
  'zh-TW': { key: '繁體中文值' },
  'en': { key: 'English value' }
}
```
页面也可以定义 `html.title`，用于替换浏览器标签页标题。

#### 三态文案策略
| 字典值 | 效果 | 适用场景 |
|---|---|---|
| 未定义 key | 元素保持不变，不回写任何内容。 | 向后兼容，某些语言不需要翻译。 |
| 空字符串或 `null` | 元素被隐藏。 | 英文简历省略某些条目，保持更紧凑。 |
| 有值 | 显示元素并写入文本或属性。 | 正常国际化文案。 |

#### 跨标签页同步
语言与主题保存在 `localStorage` 中，并通过 `storage` 事件监听其他标签页的变更。当另一个标签页修改 `cv-lang` 或 `cv-theme` 时，当前标签页也会同步刷新。

**章节来源**
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)
- [cv-ui.js:210-290](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L210-L290)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)

## 依赖关系分析
```mermaid
graph LR
    Index["index.html"] --> CVUI["cv-ui.js"]
    Resume["resume.html"] --> CVUI
    Deck["deck.html"] --> CVUI
    View["src/view.html"] --> CVUI
    CVUI --> LocalStorage["localStorage<br/>cv-lang / cv-theme"]
    CVUI --> MediaQuery["prefers-color-scheme 媒体查询"]
    CVUI --> ShareAPI["navigator.share / clipboard"]
    CVUI --> StatsDashboard["统计面板"]
    View --> Markdown["src/*.md"]
```

**图表来源**
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)
- [cv-ui.js:70-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L70-L120)
- [cv-ui.js:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L230-L340)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)
- [view.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L30)

耦合关系说明：
- 四个页面都强依赖 `cv-ui.js` 提供的 `CVUI.init`。
- `cv-ui.js` 与浏览器 API 耦合，包括 `localStorage`、`matchMedia`、`history.replaceState`、`navigator.clipboard`、`navigator.share`。
- `view.html` 与 `src/*.md` 的内容命名约定耦合，这是其动态拼装能力的核心契约。
- 工具栏样式与 DOM 结构由 `cv-ui.css` 提供，JavaScript 只负责注入和交互。

**章节来源**
- [cv-ui.js:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L1-L30)
- [view.html:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/src/view.html#L1-L30)

## 性能考虑
- 工具栏和分享弹窗都是按需注入，避免在首屏渲染大量不可见 DOM。
- 语言与主题切换主要操作少量 DOM 属性和 `localStorage`，不涉及整页重渲染。
- 主题切换时通过 `effectiveTheme` 计算实际主题，只在 `system` 模式下响应系统颜色方案变化，减少不必要的刷新。
- 分享弹窗使用动态创建和销毁，避免常驻复杂对话框结构。
- 预览页对幻灯片使用固定画布加缩放，保证在不同视口下比例一致，减少重新布局成本。

## 故障排查指南

### 语言没有按预期切换
可能原因：
1. URL 中包含不受支持的 `?lang=` 值，导致检测逻辑直接回退。
2. `localStorage` 中保存的是无效语言。
3. 浏览器偏好中没有匹配 `zh` 或 `en` 的条目，最终回退到简中。
4. 页面没有正确调用 `CVUI.init`，或挂载容器缺少 `data-cv-toolbar`。

排查步骤：
- 检查 URL 是否带有 `?lang=`。
- 检查 `localStorage` 中 `cv-lang` 的值是否为 `zh-CN`、`zh-TW` 或 `en`。
- 检查浏览器语言设置是否包含中文或英文。
- 确认页面引入了 `cv-ui.js` 并调用了初始化函数。

**章节来源**
- [cv-ui.js:70-120](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L70-L120)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)

### 主题切换后下载链接没有变化
可能原因：
1. 资源映射 `options.files` 中没有对应语言或主题的子键。
2. 元素上缺少 `data-cv-file`。
3. 主题是 `system`，但系统颜色方案尚未触发媒体查询变化。
4. 资源只有扁平的 `href`，没有 `dark`/`light` 子键，因此主题切换不会改变链接。

排查步骤：
- 确认 `options.files` 中对应资源的结构。
- 确认链接元素设置了 `data-cv-file`。
- 若需要主题切换联动，确保资源结构包含 `dark` 或 `light`。
- 检查 `prefers-color-scheme` 媒体查询是否可用。

**章节来源**
- [cv-ui.js:180-210](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L180-L210)
- [cv-ui.js:340-458](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L340-L458)

### 分享弹窗没有显示
可能原因：
- 当前页面是首页；首页不启用分享弹窗。
- 页面没有正确挂载工具栏，分享按钮不存在。
- 自定义代码阻止了默认点击行为或事件冒泡。

排查步骤：
- 确认当前 URL 路径不是 `/cv/` 或 `/cv/index.html`。
- 检查工具栏是否正确注入。
- 检查分享按钮是否具有 `data-cv-action="share"`。

**章节来源**
- [cv-ui.js:230-340](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/assets/cv-ui.js#L230-L340)

### 文案与内容源不一致
这是一个已知风险：
- `index.html`、`resume.html`、`deck.html` 和 `src/view.html` 各自内联一份 i18n 字典。
- 这些页面展示的正文内容却来自 `src/*.md`。
- `stats.sh` 只扫描 `src/` 目录，统计内容源篇幅，无法检查 HTML 内联字典是否与源文件文案一致。
- 因此，修改文案时必须同时更新页面字典和 `src/*.md`，不能只改一处。

建议做法：
- 把页面字典和内容源视为两份独立事实，修改时成对检查。
- 优先关注日期、职级、公司名等硬事实字段，因为这些字段出错后果最严重。
- 使用 `check-content-sync.sh` 检查日期区间是否同步，虽然它不比较全文措辞。
- 不要误以为 `stats.sh --check` 能发现 HTML 文案漂移。

**章节来源**
- [README.md:90-134](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/README.md#L90-L134)
- [stats.sh:1-30](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L1-L30)
- [stats.sh:140-167](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/cv/stats.sh#L140-L167)

## 结论
简历站的前端采用极简架构：四个 HTML 页面分别承担入口、简历、简报和预览职责，`cv-ui.js` 集中管理语言、主题、工具栏、分享和下载资源。这种设计的优点是：
- 无构建流程，改动即发布。
- 语言与主题选择持久化，跨标签页同步。
- 通过命名规则在预览页动态拼装内容，减少重复标记。
- OG 标签保持静态，确保社交平台抓取稳定。

主要风险也来自同样的设计取舍：
- HTML 内联 i18n 字典与 `src/*.md` 是两份独立副本，必须手动同步。
- `stats.sh` 只能发现内容源篇幅漂移，不能发现页面文案与内容源不一致。
- 分享链接中的 `?lang=` 是强制参数，但不会覆盖访客已保存的语言选择，避免覆盖用户偏好。

在实际维护中，建议始终遵循“一处内容、多处产出”的原则：修改内容源的同时检查页面字典、下载描述、OG 卡片和 PDF 产物，并使用脚本辅助发现漂移，而不是完全依赖人工记忆。