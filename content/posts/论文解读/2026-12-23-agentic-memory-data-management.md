---
title: "论文解读：Data Management for Agentic Memory"
slug: "agentic-memory-data-management"
date: 2026-12-23T15:33:00+08:00
draft: false
categories: [论文解读]
description: "VLDB2026 tutorial精读：把agent memory当数据管理系统，讲四层架构、五类记忆、八个算子"
showHero: false
englishVersion: "none"
---
论文：[Data Management for Agentic Memory: Foundations, Systems, and Challenges](https://doi.org/10.14778/3827998.3828145)  
作者：Guoliang Li、Jiaqi Tian、Xuanhe Zhou  
会议：VLDB2026 tutorial，PVLDB 19(12): 4888–4892, 2026  
artifact：https://github.com/TsinghuaDatabaseGroup/AgenticMemory

## TL;DR

这篇只有5页，是VLDB2026 tutorial的extended abstract，没有实验。作者的核心主张是：agent memory要当数据管理系统来做，管存储、组织、检索、更新、维护；context buffer和append-only log都不够用。作者给了四层架构、5类记忆、8个算子，加上3类文本存储和模型内存储，并拿10个系统做了功能矩阵。看完最大的感受：抽取、更新、检索和语义记忆已经基本是标配，真正薄弱的是巩固、遗忘和反思。

## 提出了什么问题，要解决什么

现在大多数agent还是stateless的：每轮交互单独处理，经验留不下来，个性化、长期适应和终身学习都卡在这里。作者的原话是“moving far beyond simple context buffers or append-only logs”——记忆不能停留在简单的上下文缓存，也不能只追加。

这句话有两层意思。第一，记忆不止是当前上下文，它要跨会话保存；第二，它不能只追加，还要能改、能合并、能删、能忘。所以他们把agent memory和DBMS做了个类比：两者都在存储、组织、检索、更新、维护信息，区别是agent memory多了LLM驱动的语义抽取、冲突判断、压缩和反思。

反过来，memory也能增强数据库：自然语言查询、动态query plan、结构化或非结构化数据上的语义推理，以及用历史经验优化执行。

论文要解决的问题因此很清楚：怎么把agent memory当数据管理系统来设计，它的工作流、记忆类型、算子、存储和现有系统该怎么组织。它提供的是框架和问题地图，没有提出新系统。

## 它怎么做的

先看整体架构。

![图1](/img/agentic-memory-fig1.webp)

图1：四层架构。应用层产生conversation和trajectory，记忆层分短期和长期，管理层用算子维护，存储层保存文本存储和模型内存储；检索结果经过context engineering回到agent。

四层是：

- 应用层：User、Agent、Tools、Environment的循环，包含Conversation、Planning、Action和Observation。
- 记忆层：短期记忆（Context、State）和长期记忆（Episodic、Procedural、Semantic、Personal）。
- 管理层：8个算子，加上Access Control和Privacy Protection。
- 存储层：文本级的Structured、Semi-structured、Unstructured，以及模型级的Parameters、Latent State；下面还有storage-specific indexing。

工作流是：conversation和trajectory先进入短期记忆；Extraction把原始输入抽成atomic memory（最小、自包含、可复用）；Retrieval找相关旧记忆；Conflict Detection判断新旧是否矛盾；Update决定insert、merge还是delete。冲突检测除了在写入时执行，还会周期性扫描整个memory空间。进到长期存储之后，再通过Consolidation、Forgetting、Compression、Reflection维护。检索会同时查短期和长期记忆，最后用context engineering拼成memory-augmented context交给agent。

记忆类型沿用CoALA。短期是当前对话、任务状态、中间推理、工具调用状态，易失；长期分四类：

| 类型 | 存什么 |
|---|---|
| Episodic | 具体经历、执行轨迹，发生了什么、agent怎么回应 |
| Procedural | 可复用的任务流程、行为模式、action policy |
| Semantic | 抽象知识、事实、概念 |
| Personal | 用户偏好、习惯、交互模式、长期约束 |

Personal被单列成一类，和semantic、episodic并列。这个划分挺实用，后面看任何memory系统，先问它到底在记哪一类。

8个算子长这样：

![表1](/img/agentic-memory-table1.webp)

表1：8个算子和现有做法。Extraction从raw trace logging走到LLM摘要和结构化抽取；Update从append-only走到判重、conflict-aware write；Retrieval依赖存储；维护类算子是Consolidation、Forgetting、Compression、Conflict Detection和Reflection。

这里最值得看的是Update和Conflict Detection。append-only谁都会，但真正的更新要带冲突消解：先判断新旧是否矛盾，再决定insert、merge还是delete。论文把conflict detection放在update之前，还会周期性扫描整个memory，这个思路最像DB里的“一致性检查”，不过它没给事务语义。

存储选择也会反过来决定检索方式：Structured用关系库，适合user profile这种明确实体和属性；Semi-structured用图，适合entity link、multi-hop和temporal dependency；Unstructured是文件、Markdown、chunk或多模态原文件，检索主要靠embedding相似度；Model-level是参数或latent state，延迟低，但很难精确query/edit/delete。论文也承认，早期系统把raw trace直接放进文件系统，存储开销大、检索也难。

最后，作者拿10个系统做了个功能矩阵：

![表2](/img/agentic-memory-table2.webp)

表2：10个系统的功能矩阵。Extraction、Update、Retrieval和Semantic都是10/10；Episodic 8/10，Short-term 5/10，Personal 3/10，Procedural只有MIRIX 1/10；Consolidation 2/10，Forgetting 3/10，Reflection只有MemoryBank 1/10。

按这张表看，现在系统的重心还是“抽事实、存起来、检索出来”。抽取、更新、检索和语义记忆基本是标配；真正占比低的是Consolidation、Forgetting、Reflection，以及Procedural和Personal。换句话说，大多数系统离“带LLM抽取和向量检索的RAG”并不远，还没进入“生命周期管理”阶段。

## 走个例子

论文没有例子，但我们通过agent实例来分析。agent同样可以有记忆管理，跟专用的记忆管理有生态交叉，但目前没有替代关系。

这里的DeepSeek指DeepSeek Harness（DSH）。DSH把session和长期memory分得很开：session是一条append-only事件日志，是agent完整交互历史的唯一真源，LLM看到的message history从日志派生；上下文满了做compaction，用摘要替换模型可见的那部分上下文。工作区的AGENTS.md、skills、指令文件提供稳定的项目/流程记忆。长期记忆不内置，DSH自带文档把接入口放在第三方memory MCP上，官方给了Memorix、MCP Reference Memory、Engram三份参考配置，也可以接Mem0这类提供MCP的memory服务。DSH只做工具发现和调用，工具名是`mcp__<server>__<tool>`；下载服务、初始化数据库、选embedding、建账号这些事都归提供方。

QwenPaw的记忆管理更内置。它用ReMe管一个按文件组织的个人知识库：`MEMORY.md`放稳定的核心记忆；`memory/YYYY-MM-DD.md`和`memory/YYYY-MM-DD/*.md`按天存会话笔记；`digest/personal`、`digest/procedure`、`digest/wiki`放整合后的偏好、流程和知识；原始对话在`mem_session/`，资料在`resource/`，索引、图和缓存在`mem_metadata/`。它的原则是“Memory as File, File as Memory”：文件是source of truth，索引和图可以重建。

拿tutorial的四层对一下：

| | DeepSeek Harness | QwenPaw |
|---|---|---|
| 短期 | session事件日志、compaction | 当前session、compaction |
| 长期 | AGENTS.md/skills；外挂memory MCP | MEMORY.md、daily notes、digest（personal/procedure/wiki） |
| 管理 | compaction、文件、MCP工具 | Auto Memory、Auto Dream、Auto Link、memory_search、PawGit |
| 存储 | session JSONL、工作区文件、外部memory服务 | Markdown、JSONL、资源原文件、派生索引/图；可选AnalyticDB |
| 记忆归属 | harness管上下文，长期记忆外挂 | 平台自带ReMe，长期记忆可本地可上云 |

QwenPaw把流程做成了默认实现：Auto Memory在5个用户回合或compaction时把对话抽成当天笔记，Auto Dream再按personal/procedure/wiki归类和纠错。

对到tutorial，两个agent都覆盖了表示、存储、检索和部分更新。DSH把长期记忆外挂在MCP/插件上，QwenPaw把ReMe内置，还能接AnalyticDB的云端服务；它们和Mem0、Zep是生态交叉，没有替代关系：agent平台管自己的会话、文件和指令，专用服务管跨会话/跨用户、语义检索、冲突和时间版本。

QwenPaw的细节见[长期记忆博客](https://qwenpaw.agentscope.io/blog/qwenpaw-long-term-memory/)、[PawGit博客](https://qwenpaw.agentscope.io/blog/paw-git/)、[AnalyticDB接入文档](https://www.alibabacloud.com/help/zh/analyticdb/analyticdb-for-postgresql/qwenpaw-integrates-with-the-long-term-memory-service)；DSH见[会话](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)、[记忆MCP](https://deepseek-harness.github.io/deepseek-harness/guide/mcp-memory.md)。

## 边界

这篇是5页的tutorial extended abstract，没有实验、benchmark和系统实现；给的是taxonomy和参考架构，没有性能结论。它也没有形式化语义：memory query、一致性、隔离、崩溃恢复、provenance都没定义；冲突检测靠规则或LLM，安全只覆盖Access Control/Privacy Protection，LLM成本没算。读写异步，fresh窗口没讨论；表2只表示功能有没有，不表示质量高低，分类也不完全互斥；开放问题只列了名字。

它也不回答“哪个系统更好”。这件事得看同团队的另一篇[Are We Ready For An Agent-Native Memory System?](https://arxiv.org/abs/2606.24775)，用12个memory系统加2个baseline、5类负载、11个数据集做了端到端和组件评测。

## 结论

这篇的贡献在于换了视角：agent memory从“prompt里的上下文”升级成“数据管理系统”。它给了四层架构、五类记忆、八个算子和三种文本存储加模型内存储；表2也说明，今天的系统强在抽取、更新和检索，弱在巩固、遗忘、反思。它适合当入门框架，别当结论；系统好不好，要去实验里看。

## Reference

- 论文：Guoliang Li, Jiaqi Tian, Xuanhe Zhou. Data Management for Agentic Memory: Foundations, Systems, and Challenges. PVLDB 19(12): 4888–4892, 2026. https://doi.org/10.14778/3827998.3828145
- 代码：https://github.com/TsinghuaDatabaseGroup/AgenticMemory
- 后续评测：Are We Ready For An Agent-Native Memory System? https://arxiv.org/abs/2606.24775
- DSH 记忆 MCP：https://deepseek-harness.github.io/deepseek-harness/guide/mcp-memory.md
- DSH session / compaction / skills：https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session ；https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/compaction ；https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/skills
- QwenPaw 长期记忆：https://qwenpaw.agentscope.io/blog/qwenpaw-long-term-memory/
- QwenPaw PawGit：https://qwenpaw.agentscope.io/blog/paw-git/
- QwenPaw AnalyticDB 长期记忆服务：https://www.alibabacloud.com/help/zh/analyticdb/analyticdb-for-postgresql/qwenpaw-integrates-with-the-long-term-memory-service
