# Hexo Generator 恢复钩子

**本文引用的文件**

- [scripts/restore-hexo-generators.js](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js)
- [package.json](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [_config.aurora.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml)
- [patches/hexo-plugin-aurora-categories.patch](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch)

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
Aurora 主题通过 `hexo-plugin-aurora` 删除了 Hexo 内置的 `page`、`archive`、`category`、`tag`、`links` generator，并假设路由由前端 SPA 从 `/api/*.json` 渲染。但本仓库同时安装了 `hexo-generator-tag` 和 `hexo-generator-category`，两者与 Aurora 的行为存在竞争：谁先执行就覆盖另一个，而插件加载顺序在构建之间并不稳定。这会导致 `/tags/<tag>/` 或 `/categories` 在竞态条件下出现 404，甚至 sitemap 中数千个 URL 全部失效，而构建退出码仍为 0。

`scripts/restore-hexo-generators.js` 的作用是在 Hexo 所有插件加载完毕之后、实际生成器执行之前，重新注册 `tag` 与 `category` generator，使标签页与分类页稳定产出静态页面。

## 项目结构
与本修复直接相关的脚本位于 `scripts/`；站点配置集中在根目录 `_config.yml` 与主题配置 `_config.aurora.yml`；Aurora 对默认 generator 的删除逻辑还出现在补丁文件中。

```mermaid
graph TB
  A["站点配置<br/>_config.yml"] --> H["Hexo 运行时"]
  B["主题配置<br/>_config.aurora.yml"] --> H
  C["包清单<br/>package.json"] --> H
  D["Aurora 分类补丁<br/>patches/hexo-plugin-aurora-categories.patch"] --> H
  E["恢复脚本<br/>scripts/restore-hexo-generators.js"] --> H
  H --> F["generator 注册表"]
  F --> G["标签页 /tags/*"]
  F --> I["分类页 /categories/*"]
```

**图示来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [_config.aurora.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L200)
- [patches/hexo-plugin-aurora-categories.patch:1-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch#L1-L11)

**章节来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [package.json:1-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L1-L37)
- [_config.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L200)
- [_config.aurora.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L200)
- [patches/hexo-plugin-aurora-categories.patch:1-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch#L1-L11)

## 核心组件
恢复脚本是一个 Node.js 模块，其职责可概括为：

| 维度 | 说明 |
|---|---|
| 目标 | 补回被 Aurora 删除的 `tag` 与 `category` generator |
| 触发时机 | Hexo 的 `before_generate` 过滤器 |
| 已安装依赖 | `hexo-generator-tag`、`hexo-generator-category` |
| 排除项 | `page`、`links`、`archive`（由 Aurora 接管或由其他产物处理） |
| 配置键 | `tag_generator`、`category_generator` |
| 失败策略 | 使用 `require` 捕获异常后记录警告日志，不会中断整个构建 |
| 兼容性 | 针对 Hexo 8.1.2 验证，且基于 `hexo.extend.filter.register` 与 `extend.generator` API |

**章节来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [package.json:12-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L12-L37)

## 架构总览
下面序列图展示一次典型 `hexo generate` 过程中，恢复钩子如何介入 Hexo 的生命周期。

```mermaid
sequenceDiagram
    participant CLI as "命令行"
    participant Hexo as "Hexo 运行时"
    participant Aurora as "Aurora 插件"
    participant Restore as "恢复脚本"
    participant TagGen as "标签生成器"
    participant CatGen as "分类生成器"
    participant Output as "public 输出"

    CLI->>Hexo: hexo generate
    Hexo->>Aurora: 加载插件并删除默认 generator
    Hexo->>Restore: 执行 before_generate 过滤器
    Restore->>Restore: 检查 tag/category 是否已注册
    Restore->>TagGen: require("hexo-generator-tag")
    Restore->>CatGen: require("hexo-generator-category")
    Restore->>Hexo: register("tag", TagGen)
    Restore->>Hexo: register("category", CatGen)
    Hexo->>TagGen: _runGenerators()
    Hexo->>CatGen: _runGenerators()
    TagGen-->>Output: 生成 /tags/*
    CatGen-->>Output: 生成 /categories/*
```

**图示来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)
- [package.json:12-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L12-L37)

**章节来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

## 详细组件分析

### 恢复脚本实现
`scripts/restore-hexo-generators.js` 的核心逻辑如下：

1. 定义需要恢复的目标列表，包含 generator 名称、对应 npm 包名以及 Hexo 配置键。
2. 通过 `hexo.extend.filter.register('before_generate', ...)` 注册生命周期钩子。
3. 遍历目标列表时，若该 generator 已经存在于 `this.extend.generator.store`，则跳过，避免重复注册。
4. 使用 `require(`${pkg}/lib/generator`)` 动态加载对应 generator。
5. 若 `require` 抛出异常（例如依赖被移除），记录 `warn` 日志并跳过该项，不中断构建。
6. 若用户未提供 `tag_generator` 或 `category_generator` 配置，则创建默认配置对象，以 `per_page` 兜底，防止后续 generator 读取 `config[configKey].per_page` 时报错。
7. 调用 `this.extend.generator.register(name, generator)` 完成注册。
8. 使用 `debug` 级别日志输出恢复结果。

```mermaid
flowchart TD
  Start(["进入 before_generate"]) --> Loop["遍历恢复目标列表"]
  Loop --> CheckReg{"generator 已注册？"}
  CheckReg -->|是| Next["跳过，继续下一个"]
  CheckReg -->|否| Load["动态 require 对应 generator 包"]
  Load --> LoadOk{"加载成功？"}
  LoadOk -->|否| Warn["记录 warn 日志并跳过"] --> Next
  LoadOk -->|是| InitCfg["确保 tag_generator / category_generator 配置存在"]
  InitCfg --> Register["register(generator)"]
  Register --> Debug["记录 debug 日志"]
  Debug --> Next
  Next --> End(["结束"])
```

**图示来源**
- [scripts/restore-hexo-generators.js:24-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L24-L67)

**章节来源**
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

### 与 Aurora 的关系
Aurora 插件会主动删除 `page`、`archive`、`category`、`tag`、`links` generator，并假定前端通过 `/api/*.json` 获取数据。补丁文件还显示，Aurora 的分类相关逻辑曾被调整，将 `Categories` 加入默认页面集合。

这意味着：

| 组件 | 行为 | 影响 |
|---|---|---|
| `hexo-plugin-aurora` | 删除默认 generator | 可能阻止服务端静态页面生成 |
| `hexo-generator-tag` | 提供 `/tags/*` 静态页面 | 若无恢复钩子，可能被 Aurora 覆盖或未执行 |
| `hexo-generator-category` | 提供 `/categories/*` 静态页面 | 同上 |
| `restore-hexo-generators.js` | 在 `before_generate` 中补回 | 消除竞态，稳定生成标签与分类页 |

**章节来源**
- [scripts/restore-hexo-generators.js:1-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L23)
- [patches/hexo-plugin-aurora-categories.patch:1-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch#L1-L11)

### 配置与路由
站点根配置中定义了以下内容，直接影响生成器的行为：

| 配置项 | 含义 |
|---|---|
| `tag_dir: tags` | 标签页输出目录 |
| `category_dir: categories` | 分类页输出目录 |
| `per_page: 20` | 分页默认值 |
| `theme: aurora` | 启用 Aurora 主题 |
| `sitemap.tags` | sitemap 收录标签页 |
| `sitemap.categories` | sitemap 收录分类页 |

主题配置 `_config.aurora.yml` 中启用了菜单中的 Tags、Archives、Categories 等入口，说明这些路由是用户可见且搜索引擎可能抓取的路径。

**章节来源**
- [_config.yml:44-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L44-L66)
- [_config.yml:169-189](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L169-L189)
- [_config.aurora.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L200)

### 与 Hexo 8.1 的兼容关系
`package.json` 中声明 Hexo 版本为 `^8.1.2`，因此本脚本面向 Hexo 8.1.x 系列设计。它依赖以下 Hexo 扩展 API：

- `hexo.extend.filter.register`
- `hexo.extend.generator.get`
- `hexo.extend.generator.register`
- `hexo.log.warn`
- `hexo.log.debug`

只要这些接口在 Hexo 8.1 中保持向后兼容，恢复脚本就能稳定运行。当前实现没有引入与 Hexo 内部实现强耦合的内部路径，也没有直接修改 node_modules 中的生成器源码。

**章节来源**
- [package.json:12-18](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L12-L18)
- [scripts/restore-hexo-generators.js:24-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L24-L67)

## 依赖关系分析

```mermaid
graph LR
  Site["_config.yml"] --> Hexo["Hexo 8.1"]
  Theme["_config.aurora.yml"] --> Hexo
  Pkg["package.json"] --> Hexo
  Patch["Aurora 分类补丁"] --> Hexo
  Hexo --> Restore["恢复脚本"]
  Restore --> TagPkg["hexo-generator-tag"]
  Restore --> CatPkg["hexo-generator-category"]
  TagPkg --> Tags["/tags/*"]
  CatPkg --> Cats["/categories/*"]
```

**图示来源**
- [package.json:12-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L12-L37)
- [scripts/restore-hexo-generators.js:24-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L24-L67)
- [_config.yml:44-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L44-L66)
- [_config.aurora.yml:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.aurora.yml#L1-L200)
- [patches/hexo-plugin-aurora-categories.patch:1-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/patches/hexo-plugin-aurora-categories.patch#L1-L11)

**章节来源**
- [package.json:12-37](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L12-L37)
- [scripts/restore-hexo-generators.js:1-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L1-L67)

## 性能考量
根据脚本注释中的实测数据，恢复这两个 generator 会带来以下代价：

- 构建时间增加约 2 秒
- 新增约 2623 个输出文件
- 输出体积增加约 9 MB

这是以少量额外构建成本换取大量 URL 从 404 恢复到 200，并修复 sitemap 中数千条死链的必要权衡。如果未来不再需要服务端静态标签页或分类页，应同时考虑移除相关 generator 依赖、sitemap 配置及主题菜单项，而不是继续保留此恢复脚本。

**章节来源**
- [scripts/restore-hexo-generators.js:10-23](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L10-L23)

## 故障排查指南

### 症状
- `/tags/<tag>/` 或 `/categories` 偶尔返回 404
- 连续多次干净构建得到不同结果
- sitemap.xml 中包含大量 404 URL
- 构建退出码为 0，没有明显异常堆栈

### 可能原因
1. `before_generate` 钩子未被执行。
2. `hexo-generator-tag` 或 `hexo-generator-category` 未被安装。
3. 对应 generator 已被其他插件提前注册或覆盖。
4. 用户配置中缺少 `tag_generator` / `category_generator`，导致 generator 读取 `per_page` 时出错。
5. Aurora 或其他插件在恢复脚本之后再次修改 generator 注册表。

### 诊断步骤
1. 确认 Hexo 版本：
   - 命令：`hexo version`
   - 期望：与 `package.json` 中的 `hexo.version` 一致，即 8.1.x。
2. 确认依赖是否安装：
   - 命令：`npm ls hexo-generator-tag hexo-generator-category`
   - 预期：两个包均处于已安装状态。
3. 检查 generator 注册表：
   - 可在恢复脚本中临时增加更详细的调试日志，打印 `Object.keys(this.extend.generator.store)`，观察 `tag` 与 `category` 是否在 `before_generate` 后出现。
4. 确认 `before_generate` 是否执行：
   - 查看构建日志中是否出现恢复脚本记录的 `debug` 日志。
   - 若只看到 `warn` 日志，说明 generator 包加载失败。
5. 检查配置文件：
   - `_config.yml` 中应存在 `tag_dir`、`category_dir`、`per_page`。
   - `_config.aurora.yml` 中 Tags、Categories 菜单应启用。
6. 检查 sitemap：
   - 确认 `sitemap.tags` 与 `sitemap.categories` 为真，否则即使页面生成也不会被搜索引擎发现。

### 典型错误日志
| 日志类型 | 含义 | 处置 |
|---|---|---|
| `[restore-generators] hexo-generator-tag 加载失败，tag 页不会生成：...` | 依赖缺失或路径不可用 | 运行依赖安装命令，不要静默忽略 |
| `TypeError: Cannot read properties of undefined (reading 'per_page')` | 缺少 `tag_generator` / `category_generator` 配置 | 让恢复脚本创建默认配置，或显式添加配置 |
| 构建成功但 `/tags/*` 全 404 | generator 未注册或被覆盖 | 检查 `before_generate` 是否执行、注册表是否包含 `tag` |
| 构建成功但 `/categories` 全 404 | 同上，但针对分类 | 检查 `category` 是否注册、`category_dir` 是否正确 |

### 恢复命令
推荐按顺序执行以下命令进行清理和重建：

```bash
npm ci
hexo clean
hexo generate
```

若本地开发需要增量构建，可使用：

```bash
NODE_OPTIONS='--max-old-space-size=4096' hexo generate --incremental
```

注意：生产构建脚本还会执行分类 chunk 补丁，完整命令见 `package.json` 的 `build` 字段。

**章节来源**
- [scripts/restore-hexo-generators.js:24-67](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/scripts/restore-hexo-generators.js#L24-L67)
- [package.json:5-11](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/package.json#L5-L11)
- [_config.yml:44-66](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L44-L66)

## 结论
`scripts/restore-hexo-generators.js` 是一个针对 Aurora 主题删除 Hexo 默认 generator 所引发的竞态问题的最小化修复。它在 `before_generate` 生命周期中按需重新注册 `tag` 与 `category` generator，避免“哪个插件先执行就赢”的不确定性，从而保证 `/tags/<tag>/` 与 `/categories` 稳定生成静态页面。

对于维护者而言，关键要点是：

- 不要移除 `hexo-generator-tag` 与 `hexo-generator-category`，除非你明确放弃服务端静态标签页和分类页。
- 不要绕过 `before_generate` 钩子；它是消除竞态的关键。
- 若页面仍 404，优先检查 generator 注册表和依赖安装状态，而不是盲目重启服务。
- 若未来迁移到纯 SPA 路由方案，应统一移除 generator、sitemap 相关配置和主题菜单项，而不是保留半生不熟的恢复逻辑。