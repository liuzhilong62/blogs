---
title: "论文解读：Are We Ready For An Agent-Native Memory System?"
slug: "are-we-ready-agent-native-memory"
date: 2026-12-23T23:39:51+08:00
draft: false
categories: [论文解读]
description: "12个memory系统、5类负载、11个数据集的系统评测：没有单一架构通吃，检索、更新、长程和成本各有瓶颈"
showHero: false
---
论文：[Are We Ready For An Agent-Native Memory System?](https://arxiv.org/abs/2606.24775)  
作者：Wei Zhou、Xuanhe Zhou、Shaokun Han、Hongming Xu、Guoliang Li、Zhiyu Li、Feiyu Xiong、Fan Wu  
出处：arXiv:2606.24775v1，2026-06-23  
artifact：https://github.com/OpenDataBox/MemoryData  
相关：[上一篇tutorial解读](https://lastdba.com/2026/12/23/agentic-memory-data-management/)

## TL;DR

这篇是2026年6月的arXiv预印本，14页，评测论文。它和上一篇VLDB2026 tutorial同一条线：tutorial给R/S/Q/U四模块框架，这篇把12个memory系统加2个baseline放到5类负载、11个数据集上跑，回答“现在的agent memory到底行不行”。答案偏保守：没有单一架构通吃；检索、更新、长程稳定和成本各有瓶颈，成本主要由维护范围决定。

## 提出了什么问题，要解决什么

现在agent memory的论文很多，评测基本停在端到端任务：给一个数据集，算F1、BLEU、EM，memory系统被当成黑盒。这样看不出是哪一层出了问题：representation、extraction、retrieval，还是update和遗忘；成本、更新冲突、长程漂移也看不到。

已有LoCoMo、LongMemEval这些benchmark偏聊天，复杂agent执行场景覆盖不足。

这篇从数据管理视角把memory拆成四个模块：R（representation and storage）、S（extraction）、Q（retrieval and routing）、U（maintenance），按这个框架做评测。它只看memory-centric systems，不把task-specific agent framework纳进来。

它要在统一测试台上回答五个问题：端到端效果、证据级检索、更新鲁棒性、长程稳定、运行成本。

## 它怎么做的

表1把14个系统放到同一个分类里。Category按表示分三族：Sequential Context、Structural Topological、Multi-Paradigm Hybrid；Method是系统名；表头就是R/S/Q/U，每格是它在这个模块上的**实现方式**。主评测跑12个系统加2个baseline（Long Context、Embedding RAG）；MEM1和Mem0g只在taxonomy里。12个系统里既有Mem0、Zep、Letta、Cognee、MemOS这些产品/框架，也有MemoChat、MemAgent、MemTree、LightMem、SimpleMem、MemoryOS、A-MEM这些研究系统。

![表1](/img/are-ready-table1.webp)

表1：14个系统的taxonomy。按记忆表示分三族，表中列出各系统在R/S/Q/U上的**实现方式**。

拿Mem0这一行读：Token-Level Sequence 是存一串离散fact，没建图或树；后面依次是 Vector DB、Schema-Free、Semantic-Based、LLM语义整合。MemTree 的 Graph & Tree 是层级树，Heterogeneous Composite 是一个对象混多种形态。圈号只是分类编号，跟排名无关。

表1里的方法，按模块拆开看（未展示全部），这里只列存储和检索与路由：

| 模块 | 方法 | 简短解释 | 表里的例子 |
|---|---|---|---|
| 存储 | Transient In-Context Registers | 只存在上下文窗口或KV cache | MEM1、MemAgent |
| 存储 | Specialized Single-Engine | 一个专用后端：向量库、图库或关系库 | Mem0、Zep、Letta |
| 存储 | Heterogeneous Multi-Engine | 多个后端一起用 | Mem0g、Cognee |
| 检索与路由 | Native Attention-Based Retrieval | 靠模型自己的attention找 | MEM1、MemAgent |
| 检索与路由 | Semantic-Based Retrieval | 向量相似度检索 | Mem0、LightMem |
| 检索与路由 | Topological Subgraph Traversal | 沿图或树走边 | Mem0g、Cognee |
| 检索与路由 | Autonomous Agentic Routing | 让LLM决定怎么取：function call、query expansion、topic selection | Letta、SimpleMem |
| 检索与路由 | Multi-Stage Hybrid Execution | 多路检索再融合：dense+BM25+BFS等 | Zep、MemOS |

评测用了5类负载、11个数据集。端到端主要是LoCoMo（长对话）、LongMemEval（跨session）、DB-Bench（有状态执行），长程看LongBench（长上下文）。指标在后面的图里，不单独展开：端到端看EM、F1、ROUGE-L、LLM Judge，检索看Recall@K，成本看统一时间轨迹。代码开源。

先看RQ1。

![图7](/img/are-ready-fig7.webp)

图7：四个端到端结果。没有单一系统全赢，结构要和负载对齐。

RQ1没有单一架构通吃：图7里Zep的LLM Judge 48.0、Cognee的ROUGE-L F1 35.3、MemOS的LoCoMo EM 11.5分别领先；MemoryOS和MemOS覆盖全负载，最接近前沿。DB-Bench这种有状态执行，保留交互轨迹的系统更强；EM在需要改写或执行任务的场景不够用。

RQ2看检索。检索质量落在“证据能不能补全”上：图8里SimpleMem的Recall@1最高39.0，但A-MEM和MemTree在Recall@5/@10分别到69.5/85.9、59.7/80.5；扁平Embedding RAG在证据距离拉大后掉得很快。

![图8](/img/are-ready-fig8.webp)

图8：LoCoMo检索。SimpleMem的Recall@1最高，A-MEM/MemTree在Recall@5/@10更高，证据距离拉大后差距更明显。

RQ3看更新鲁棒性。表2里Zep在Knowledge Update上44.4 Substring EM/36.8 ROUGE-L F1最高，Cognee在Temporal Reasoning上18.7/35.8最高，MemOS在LoCoMo EM上8.9最高。换4种LLM backbone（Qwen3-8B、DeepSeek-Chat、GPT-5.4-mini、GPT-5.4），绝对分数会变，排序基本不变；更强模型主要改善答案表达，解决不了陈旧记忆。

![表2](/img/are-ready-table2.webp)

表2：更新和时序推理。Zep在Knowledge Update、Cognee在Temporal Reasoning领先。

RQ4看长程稳定。图10里LongBench的Long Context从42.6掉到19.0，SimpleMem从35.2到34.9；LoCoMo证据距离拉大时Embedding RAG的Answer F1从37.1掉到7.4，图/整合型memory保持更高。

![图10](/img/are-ready-fig10.webp)

图10：长程稳定。上下文、会话数、证据距离变长，扁平检索掉得快。

RQ5看成本。图11里LightMem用3.67s/query拿48.3归一化效用，MemTree用15.9s拿63.5；MemoryOS要28.6s才到82.0，Cognee/Zep要116.5s/155.1s才超过84。局部维护比全局重组便宜。

![图11](/img/are-ready-fig11.webp)

图11：成本。LightMem、MemTree在效率前沿，结构复杂不一定划算。

组件消融这块，结论也很直接：保留原文比摘要好，LightMem User-Only Raw在LongMemEval Substring EM 26.0，Summary只有11.7；写时激进抽取伤多跳，MemOS Fine Memorize把LoCoMo EM从25.5打到2.5；检索用适度混合加显式planning；维护用保守合并，延迟flush和过粗摘要更差。

## 边界

这篇只测memory-centric systems，DSH、QwenPaw这种agent harness不在被测范围；主评测是12个系统，MEM1和Mem0g只在taxonomy里。结果是一个时间点上的横评，换模型、换负载、换版本都可能变。

没有多用户、权限、隐私、投毒、删除合规这些治理维度；成本只看operation latency和utility，没算token、API费用、能耗；也没有正式的一致性、恢复语义。

评测离线，metric里有EM这种硬匹配，也有LLM Judge；不能把“某个系统赢一次”当成生产选型结论。它的价值在可复现的测试台，不在给一个通用冠军。

## 结论

这篇相当于把tutorial的R/S/Q/U框架拿去做了一次体检。结果是没有单一架构通吃，检索、更新、长程和成本各有瓶颈；结构要和负载瓶颈对齐，成本由维护范围决定。

它给选型留下的是一组证据，排行榜说明不了全部。代码在github.com/OpenDataBox/MemoryData。Are we ready？作者没有给yes/no，数据给的是：还早。

## Reference

- 论文：Wei Zhou, Xuanhe Zhou, Shaokun Han, Hongming Xu, Guoliang Li, Zhiyu Li, Feiyu Xiong, Fan Wu. Are We Ready For An Agent-Native Memory System? arXiv:2606.24775, 2026. https://arxiv.org/abs/2606.24775
- 代码与测试台：https://github.com/OpenDataBox/MemoryData
- Taxonomy 仓库：https://github.com/OpenDataBox/awesome-agent-memory
- Tutorial 解读：https://lastdba.com/2026/12/23/agentic-memory-data-management/
- Tutorial 论文：https://doi.org/10.14778/3827998.3828145
