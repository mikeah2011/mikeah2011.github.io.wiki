# 结构化知识库（wiki/）

**本文引用的文件**

- [README.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md)
- [_config.yml](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml)
- [source/_posts/go/go-for-php-developers-goroutine-channel-laravel-队列对比.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/source/_posts/go/go-for-php-developers-goroutine-channel-laravel-%E9%98%9F%E5%88%97%E5%AF%B9%E6%AF%94.md)
- [wiki/DevOps/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md)
- [wiki/Flutter/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Flutter/index.md)
- [wiki/Go/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md)
- [wiki/MySQL/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md)
- [wiki/PHP-Laravel/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/PHP-Laravel/index.md)
- [wiki/Redis/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md)
- [wiki/前端/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E5%89%8D%E7%AB%AF/index.md)
- [wiki/架构设计/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1/index.md)
- [wiki/消息队列/index.md](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/index.md)

## 目录
1. [简介](#简介)
2. [项目结构定位](#项目结构定位)
3. [十个一级分类与核心主题](#十个一级分类与核心主题)
4. [wiki 与 source/_posts 博客文章的区别](#wiki-与-source-posts-博客文章的区别)
5. [新增 wiki 条目的命名规范](#新增-wiki-条目的命名规范)
6. [归类原则与知识地图](#归类原则与知识地图)
7. [在博客文章中交叉引用 wiki](#在博客文章中交叉引用-wiki)
8. [编辑与发布注意事项](#编辑与发布注意事项)
9. [常见问题排查](#常见问题排查)
10. [总结](#总结)

## 简介
`wiki/` 是本仓库中的独立 Markdown 知识体系，用于组织结构化、体系化的专题参考文档。它不是 Hexo 的 `source/` 目录，也不会被 Hexo 作为站点内容构建。它的目标是把技术知识从单篇博客中抽离出来，形成可导航、可复用、按主题组织的“知识图谱”。

每个一级分类通常包含一个 `index.md` 总索引，列出该领域的核心主题、阅读顺序和关联关系；同时配合 `source/_posts/` 中的实战博客文章，形成“体系化参考 + 实践案例”的组合。

**章节来源**
- [README.md:1-80](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/README.md#L1-L80)

## 项目结构定位
本仓库中，Hexo 站点的正文内容位于 `source/`，而 `wiki/` 是同级目录下的独立知识库：

```mermaid
graph TB
    Root["仓库根目录"] --> Source["source/ — Hexo 站点源码"]
    Root --> Wiki["wiki/ — 独立 Markdown 知识库"]
    Root --> Themes["themes/ — Hexo 主题"]
    Root --> Config["_config.yml — Hexo 配置"]

    Source --> Posts["source/_posts/ — 博客文章"]
    Wiki --> Categories["wiki/* — 一级分类目录"]
    Categories --> DevOps["DevOps/"]
    Categories --> Flutter["Flutter/"]
    Categories --> Go["Go/"]
    Categories --> MySQL["MySQL/"]
    Categories --> PHP["PHP-Laravel/"]
    Categories --> Redis["Redis/"]
    Categories --> Frontend["前端/"]
    Categories --> Architecture["架构设计/"]
    Categories --> MQ["消息队列/"]
    Categories --> AIAgent["AI-Agent/"]
```

**图表来源**
- [_config.yml:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L60)

**章节来源**
- [_config.yml:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L60)

## 十个一级分类与核心主题
当前仓库已明确存在的 wiki 一级分类包括以下九个，加上目标中要求的 AI-Agent，共十个方向：

| 分类 | 核心主题 | 说明 |
|---|---|---|
| AI-Agent | Agent 框架、工作流编排、记忆系统、工具调用、安全护栏、成本优化、评估体系、调试与可观测性、错误恢复、多租户、LLM 推理基础设施 | 面向 Agent 应用的结构化能力参考 |
| DevOps | Docker、Kubernetes、CI/CD、监控告警、日志聚合、分布式追踪、SRE、混沌工程、安全合规、蓝绿部署、基础设施即代码、开发者门户 | 面向运维与平台工程的体系化索引 |
| Flutter | Dart 语言基础、Widget、状态管理、路由、网络、本地存储、Firebase、CICD、测试、响应式布局、热更新、国际化 | 面向移动端跨平台开发的知识图谱 |
| Go | 语言基础、泛型、goroutine、Context、错误处理、测试、数据库、微服务、gRPC、部署与工具链、与 PHP/Laravel 生态集成 | 面向 PHP 开发者的 Go 进阶路径 |
| MySQL | 索引、事务、MVCC、锁、存储引擎、主从复制、分库分表、JSON、性能优化、慢查询、OLAP、Serverless SQL、PostgreSQL 对比 | 以 MySQL 为中心扩展到其他数据库 |
| PHP-Laravel | 语言基础、Composer、容器、生命周期、认证授权、Eloquent、队列事件、API、性能优化、测试、代码质量、实时通信、部署 | Laravel 全栈工程实践的主知识域 |
| Redis | 缓存策略、写入模式、分布式锁、数据结构、消息队列、持久化、内存管理、高可用、限流、Stampede 防护、Valkey | 围绕缓存与高并发场景展开 |
| 前端 | Vue 3、Nuxt、React、SvelteKit、Vite、uni-app、Pinia、Tailwind、微前端、构建优化、Core Web Vitals | 现代前端框架与工程化知识体系 |
| 架构设计 | DDD、CQRS、六边形架构、事件驱动、微服务、分布式事务、CAP、BFF、API 网关、幂等性、Outbox、Data Mesh | 面向系统设计的中高层抽象 |
| 消息队列 | Kafka、RabbitMQ、Pulsar、NATS、Redis Stream、选型对比、可靠性保障、Outbox 模式 | 异步解耦与事件驱动的基础设施 |

这些分类并非互斥：例如 Redis 既属于中间件，也与 PHP-Laravel、架构设计、消息队列紧密相关；MySQL 知识与架构设计中的分布式事务、CDC、Outbox 高度耦合。因此，每个 `index.md` 通常会提供“跨领域关联”，帮助读者在不同知识域之间跳转。

**章节来源**
- [wiki/DevOps/index.md:1-80](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L80)
- [wiki/Flutter/index.md:1-40](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Flutter/index.md#L1-L40)
- [wiki/Go/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L60)
- [wiki/MySQL/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md#L1-L60)
- [wiki/PHP-Laravel/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/PHP-Laravel/index.md#L1-L60)
- [wiki/Redis/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md#L1-L60)
- [wiki/前端/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E5%89%8D%E7%AB%AF/index.md#L1-L60)
- [wiki/架构设计/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1/index.md#L1-L60)
- [wiki/消息队列/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/index.md#L1-L60)

## wiki 与 source/_posts 博客文章的区别
可以把二者理解为两种互补的写作形态：

| 维度 | `wiki/` 结构化知识库 | `source/_posts/` 博客文章 |
|---|---|---|
| 主要目标 | 体系化、可导航、长期稳定的专题参考 | 单篇技术分享、踩坑记录、实战复盘 |
| 组织结构 | 按主题分类，常带 `index.md` 知识地图 | 按日期或分类归档，偏时间线 |
| 内容风格 | 概念、模型、对比、学习路径、关键术语表 | 个人经验、问题现象、解决方案、过程记录 |
| 可维护性 | 适合持续补充、合并、重构为知识单元 | 适合即时输出、快速传播 |
| 构建行为 | 不参与 Hexo 构建 | 会被 Hexo 生成站点页面 |
| 引用方式 | 更适合被其他文章引用为权威参考 | 更适合被读者直接消费 |

现有 wiki 已经大量通过“相关页 + 相关文章”的方式链接到 `source/_posts/` 中的实战文章。例如：

- DevOps 知识图谱链接了 Coolify、Caddy、kubectl、minikube、Helm、Prometheus、Loki、OpenTelemetry、Backstage、SRE、Chaos Engineering、FinOps 等实战博客。
- Go 知识图谱将 goroutine、Context、错误处理、泛型、数据库、gRPC、FrankenPHP、RoadRunner 等 wiki 条目与对应实战文章对照。
- MySQL、PHP-Laravel、Redis、前端、架构设计、消息队列 的 `index.md` 也都明确区分“知识地图/核心概念”与“来自博客的实战文章”。

这种分工让读者既能通过 wiki 建立完整认知，又能通过博客了解真实生产场景中的踩坑细节。

**章节来源**
- [wiki/DevOps/index.md:1-196](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L196)
- [wiki/Go/index.md:1-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L145)
- [wiki/MySQL/index.md:1-178](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md#L1-L178)
- [wiki/PHP-Laravel/index.md:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/PHP-Laravel/index.md#L1-L200)
- [wiki/Redis/index.md:1-168](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md#L1-L168)
- [wiki/前端/index.md:1-151](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E5%89%8D%E7%AB%AF/index.md#L1-L151)
- [wiki/架构设计/index.md:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1/index.md#L1-L157)
- [wiki/消息队列/index.md:1-127](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/index.md#L1-L127)

## 新增 wiki 条目的命名规范
### 文件名规范
建议采用以下规则：

1. **使用中文文件名**  
   例如：`缓存策略.md`、`分布式锁.md`、`微服务拆分策略.md`。这样中文读者可以直接理解目录含义，也符合现有 wiki 的风格。

2. **语义化 slug 优先于拼音**  
   文件名应表达概念，而不是缩写或拼音。  
   - 推荐：`分布式锁.md`、`CTE递归查询.md`、`消息可靠性保障.md`
   - 不推荐：`fl.md`、`fenbu.md`、`mqxuanxing.md`

3. **避免过长文件名**  
   如果标题很长，保留核心名词和动词，例如：  
   - `Kafka深度实战.md`
   - `RabbitMQ与AMQP.md`
   - `Vue3-Composition-API.md`

4. **英文与符号的使用**  
   专有名词可以使用英文或英文连字符，如：
   - `React-Server-Components.md`
   - `Cache-Stampede防护.md`
   - `Apache-Pulsar.md`

5. **保持同类一致**  
   同一分类内的命名风格应尽量统一。例如 `Go/` 下既有 `Go语言基础.md`，也有 `Go泛型.md`，命名都以“Go + 主题”开头，便于扫描。

### 目录命名规范
- 一级分类目录使用中文，例如 `AI-Agent/`、`PHP-Laravel/`、`消息队列/`、`架构设计/`。
- 二级分类可使用子目录，例如 `DevOps/Kubernetes/`。
- 若某个分类已有 `index.md`，新条目应先考虑是否应放入该分类，而不是随意新建一级目录。

### 标题与摘要
- 文件首行标题应与文件名语义一致。
- 若条目较长，可在开头添加简短摘要，说明该 wiki 覆盖的范围、前置知识和适用场景。
- 若存在对应的博客文章，应在末尾或侧边标注“相关文章”。

**章节来源**
- [wiki/DevOps/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L60)
- [wiki/Go/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L60)
- [wiki/MySQL/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md#L1-L60)
- [wiki/Redis/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md#L1-L60)

## 归类原则与知识地图
### 先判断主题边界
新增 wiki 时，先问自己三个问题：

1. 这个知识点更偏向“概念/模型/体系”，还是“某次具体问题的解决过程”？  
   - 前者优先放 wiki。
   - 后者优先写博客。

2. 读者是否需要从这个知识点跳转到其他相关主题？  
   - 如果需要，应放在合适的分类下，并在 `index.md` 中建立双向引用。

3. 它是否与现有分类重复？  
   - 如果与 Redis 的“分布式锁”重复，应合并或明确差异点。
   - 如果涉及多个分类，则在一个分类中做主索引，另一个分类中做交叉引用。

### 参考现有分类的划分逻辑
- **语言与框架类**：`Go/`、`PHP-Laravel/`、`Flutter/`、`前端/`
- **基础设施类**：`DevOps/`、`MySQL/`、`Redis/`、`消息队列/`
- **设计方法类**：`架构设计/`
- **前沿应用类**：`AI-Agent/`

### 知识地图的作用
每个分类的 `index.md` 都承担了“知识地图”的职责：
- 列出核心主题
- 标注阅读顺序
- 标注前置依赖和后续关联
- 链接到相关博客文章
- 提供关键概念导航表

新增 wiki 后，应同步更新所在分类的 `index.md`，否则知识地图会失去导航价值。

**章节来源**
- [wiki/DevOps/index.md:1-196](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L196)
- [wiki/Flutter/index.md:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Flutter/index.md#L1-L200)
- [wiki/Go/index.md:1-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L145)
- [wiki/MySQL/index.md:1-178](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md#L1-L178)
- [wiki/PHP-Laravel/index.md:1-200](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/PHP-Laravel/index.md#L1-L200)
- [wiki/Redis/index.md:1-168](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md#L1-L168)
- [wiki/前端/index.md:1-151](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E5%89%8D%E7%AB%AF/index.md#L1-L151)
- [wiki/架构设计/index.md:1-157](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1/index.md#L1-L157)
- [wiki/消息队列/index.md:1-127](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97/index.md#L1-L127)

## 在博客文章中交叉引用 wiki
### 推荐方式
在博客文章中引用 wiki 时，建议使用相对路径或绝对路径指向 `wiki/` 下的条目。例如：

- 相对路径：`../wiki/Redis/分布式锁.md`
- 绝对路径：`/wiki/Redis/分布式锁.md`

选择哪种方式取决于你的站点部署路径和 Hexo 配置。如果站点根路径下直接映射 `wiki/`，则 `/wiki/...` 更稳定；如果部署路径不同，则使用相对路径更安全。

### 典型引用场景
1. **在博客中引入体系化参考**  
   当一篇实战文章涉及分布式锁、缓存穿透、Outbox 等概念时，可以在正文中先给出 wiki 链接，再展开具体实现。

2. **在 wiki 中引用博客案例**  
  现有 wiki 已经广泛使用“相关文章”小节，把理论索引链接到 `source/_posts/` 中的实战文章。

3. **在 wiki 内部建立双向引用**  
   例如 Redis 的分布式锁可以引用架构设计中的幂等性设计；消息队列的 Outbox 模式可以引用 MySQL 的 binlog/CDC。

### 示例：Go 博客与 Go wiki 的关系
以 Go 相关博客为例，博客侧重“用 Go 重写 Laravel 高性能模块”“goroutine/channel 与 Laravel 队列思维对比”等实战体验；而 `wiki/Go/index.md` 则把语言基础、并发、错误处理、测试、数据库、微服务、部署工具链串联成一条学习路径。

```mermaid
flowchart TD
    Blog["博客文章<br/>source/_posts/"] --> Wiki["Wiki 条目<br/>wiki/"]
    Wiki --> Concept["概念与体系"]
    Wiki --> RelatedBlog["相关文章"]
    Blog --> Practice["实战与踩坑"]
    RelatedBlog --> Practice
```

**图表来源**
- [wiki/Go/index.md:1-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L145)

**章节来源**
- [wiki/Go/index.md:1-145](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L145)
- [wiki/DevOps/index.md:1-196](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L196)
- [wiki/MySQL/index.md:1-178](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/MySQL/index.md#L1-L178)
- [wiki/Redis/index.md:1-168](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Redis/index.md#L1-L168)

## 编辑与发布注意事项
### wiki 不会触发 Hexo 重建
这是最重要的操作约定：

- `wiki/` 不是 Hexo 的 `source/`。
- 编辑 `wiki/` 下的 Markdown 文件后，运行 `hexo generate` 或 `hexo server` 不会自动把 wiki 页面加入站点。
- 如果要让 wiki 出现在站点中，需要将其移动到 `source/` 下的合适位置，或通过外部静态站点生成器、IDE 预览、文档网站单独托管。

### 推荐编辑流程
1. 先在 `wiki/<分类>/` 下新增或修改 Markdown 文件。
2. 更新该分类的 `index.md`，确保知识地图、阅读顺序和交叉引用正确。
3. 如果是 wiki 与博客联动的内容，检查博客文章是否正确引用 wiki。
4. 提交前确认文件名、标题、链接没有拼写错误。
5. 如果需要把某个 wiki 发布为站点页面，再决定是否迁移到 `source/`。

### 与 Hexo 构建系统的关系
Hexo 的配置和站点源码集中在 `source/` 与 `_config.yml` 等文件中。`wiki/` 是独立目录，其存在价值在于辅助作者整理知识、维护知识地图，以及为未来可能的文档站点提供素材。

**章节来源**
- [_config.yml:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/_config.yml#L1-L60)

## 常见问题排查
| 问题 | 可能原因 | 处理方式 |
|---|---|---|
| 修改 wiki 后站点没有变化 | wiki 不参与 Hexo 构建 | 确认是否误以为 wiki 是 `source/` 的一部分 |
| 博客中 wiki 链接失效 | 路径错误或文件名大小写不一致 | 检查相对路径或绝对路径，确认文件名完全匹配 |
| wiki 条目无法从知识地图找到 | 未更新对应分类的 `index.md` | 在分类索引中添加链接并说明主题 |
| 内容与博客重复 | 未区分“体系参考”和“实战案例” | 把概念定义放进 wiki，把踩坑细节留在博客 |
| 分类归属不明确 | 主题跨多个领域 | 选择一个主分类，其他分类做交叉引用 |
| 文件名难以搜索 | 使用了拼音或缩写 | 改为中文语义化文件名 |

**章节来源**
- [wiki/DevOps/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/DevOps/index.md#L1-L60)
- [wiki/Go/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/Go/index.md#L1-L60)
- [wiki/PHP-Laravel/index.md:1-60](https://github.com/mikeah2011/mikeah2011.github.io/blob/main/wiki/PHP-Laravel/index.md#L1-L60)

## 总结
`wiki/` 是一个独立的 Markdown 知识体系，适合用来沉淀结构化、体系化的技术参考。它与 `source/_posts/` 的博客文章形成互补：

- `wiki/` 回答“这个领域有哪些核心概念、它们如何关联、我应该按什么顺序学习”。
- `source/_posts/` 回答“我在某个项目中遇到了什么问题、怎么分析、怎么解决”。

维护 wiki 的关键不是写得多，而是：
1. 保持分类清晰。
2. 保持 `index.md` 与条目之间的链接准确。
3. 保持 wiki 与博客之间的交叉引用清晰。
4. 坚持中文语义化文件名。
5. 记住 wiki 不会自动参与 Hexo 站点构建。

当你新增一个 wiki 条目时，最理想的产出是：一个新的概念节点，既能独立阅读，也能嵌入现有知识地图，并能引导读者进入相关的实战博客。