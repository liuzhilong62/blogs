---
title: "Paper Review: Are We Ready For An Agent-Native Memory System?"
date: 2026-12-23
categories: [Paper Reviews]
description: "A systematic evaluation of 12 memory systems across 5 workloads and 11 datasets: no single architecture wins; retrieval, update, long-horizon stability, and cost each have bottlenecks"
---

Paper: Are We Ready For An Agent-Native Memory System? [^1]  
Authors: Wei Zhou, Xuanhe Zhou, Shaokun Han, Hongming Xu, Guoliang Li, Zhiyu Li, Feiyu Xiong, Fan Wu  
Venue: arXiv:2606.24775v1, 2026-06-23  
Artifact: GitHub [^2]  
Related: the previous tutorial review [^3]

## TL;DR

This is a June 2026 arXiv preprint, 14 pages, an evaluation paper. It follows the same thread as the previous VLDB 2026 tutorial[^4]: the tutorial gave the R/S/Q/U four-module framework, and this paper runs 12 memory systems plus 2 baselines across 5 workloads and 11 datasets to answer whether agent memory is actually ready. The answer is on the conservative side: no single architecture wins everything; retrieval, update, long-horizon stability, and cost each have bottlenecks, and cost is mainly decided by the scope of maintenance.

## What Problem Does It Raise, and What Does It Solve

There are plenty of agent memory papers now, but evaluation mostly stops at end-to-end tasks: feed it a dataset, compute F1, BLEU, EM, and treat the memory system as a black box. That way you can't tell which layer is the problem: representation, extraction, retrieval, or update and forgetting; and you can't see cost, update conflicts, or long-horizon drift either.

Existing benchmarks like LoCoMo and LongMemEval lean toward chat and cover complex agent execution scenarios poorly.

From a data management perspective, this paper splits memory into four modules: R (representation and storage), S (extraction), Q (retrieval and routing), U (maintenance), and evaluates along that framework. It only looks at memory-centric systems and leaves task-specific agent frameworks out.

It wants to answer five questions on a unified testbed: end-to-end effectiveness, evidence-level retrieval, update robustness, long-horizon stability, and operating cost.

## How It Works

Table 1 puts 14 systems in one taxonomy[^5]. Category splits them into three families by representation: Sequential Context, Structural Topological, Multi-Paradigm Hybrid; Method is the system name; the headers are R/S/Q/U, and each cell is its **implementation approach** for that module. The main evaluation runs 12 systems plus 2 baselines (Long Context, Embedding RAG); MEM1 and Mem0g only appear in the taxonomy. The 12 systems include products/frameworks like Mem0, Zep, Letta, Cognee, MemOS, and research systems like MemoChat, MemAgent, MemTree, LightMem, SimpleMem, MemoryOS, A-MEM.

![Table 1](/img/are-ready-table1.webp)

Table 1: taxonomy of the 14 systems. Three families by memory representation; the table lists each system's **implementation approach** for R/S/Q/U.

Read the Mem0 row: Token-Level Sequence means a list of discrete facts, no graph or tree; then, in order, Vector DB, Schema-Free, Semantic-Based, LLM semantic consolidation. MemTree's Graph & Tree is a hierarchical tree, and Heterogeneous Composite means one object mixes multiple forms. The circled numbers are just classification IDs and have nothing to do with ranking.

Breaking the methods in Table 1 down by module (not all shown), here I only list storage and retrieval & routing:

| Module | Method | Short Explanation | Examples in the Table |
|---|---|---|---|
| Storage | Transient In-Context Registers | Lives only in the context window or KV cache | MEM1, MemAgent |
| Storage | Specialized Single-Engine | One dedicated backend: vector DB, graph DB, or relational DB | Mem0, Zep, Letta |
| Storage | Heterogeneous Multi-Engine | Multiple backends used together | Mem0g, Cognee |
| Retrieval & Routing | Native Attention-Based Retrieval | Find it with the model's own attention | MEM1, MemAgent |
| Retrieval & Routing | Semantic-Based Retrieval | Vector similarity search | Mem0, LightMem |
| Retrieval & Routing | Topological Subgraph Traversal | Walk edges along a graph or tree | Mem0g, Cognee |
| Retrieval & Routing | Autonomous Agentic Routing | Let the LLM decide how to fetch: function call, query expansion, topic selection | Letta, SimpleMem |
| Retrieval & Routing | Multi-Stage Hybrid Execution | Multiple retrieval paths then fuse: dense + BM25 + BFS, etc. | Zep, MemOS |

The evaluation uses 5 workloads and 11 datasets. End-to-end is mainly LoCoMo (long conversations), LongMemEval (cross-session), DB-Bench (stateful execution); long-horizon uses LongBench (long context). Metrics are in the figures later, so I won't break them out separately: end-to-end looks at EM, F1, ROUGE-L, LLM Judge; retrieval looks at Recall@K; cost looks at a unified time trace. Code is open source.

Start with RQ1.

![Figure 7](/img/are-ready-fig7.webp)

Figure 7: four end-to-end results. No single system wins everything; structure has to align with the workload.

RQ1: no single architecture wins everything. In Figure 7, Zep leads LLM Judge at 48.0, Cognee leads ROUGE-L F1 at 35.3, and MemOS leads LoCoMo EM at 11.5; MemoryOS and MemOS cover all workloads and come closest to the frontier. For stateful execution like DB-Bench, systems that keep interaction traces are stronger; EM isn't enough in scenarios that require rewriting or executing tasks.

RQ2 looks at retrieval. Retrieval quality comes down to whether the evidence can be completed: in Figure 8, SimpleMem has the highest Recall@1 at 39.0, but A-MEM and MemTree reach 69.5/85.9 and 59.7/80.5 at Recall@5/@10; flat embedding RAG drops fast once evidence distance grows.

![Figure 8](/img/are-ready-fig8.webp)

Figure 8: LoCoMo retrieval. SimpleMem has the highest Recall@1; A-MEM/MemTree are higher at Recall@5/@10, and the gap gets more obvious as evidence distance grows.

RQ3 looks at update robustness. In Table 2, Zep is highest on Knowledge Update at 44.4 Substring EM / 36.8 ROUGE-L F1, Cognee is highest on Temporal Reasoning at 18.7/35.8, and MemOS is highest on LoCoMo EM at 8.9. Swap in 4 LLM backbones (Qwen3-8B, DeepSeek-Chat, GPT-5.4-mini, GPT-5.4) and the absolute scores move, but the ranking stays basically the same; stronger models mainly improve answer phrasing and don't fix stale memory.

![Table 2](/img/are-ready-table2.webp)

Table 2: update and temporal reasoning. Zep leads Knowledge Update, Cognee leads Temporal Reasoning.

RQ4 looks at long-horizon stability. In Figure 10, LongBench Long Context drops from 42.6 to 19.0, while SimpleMem goes from 35.2 to 34.9; when LoCoMo evidence distance grows, Embedding RAG's Answer F1 drops from 37.1 to 7.4, and graph/integration-style memory stays higher.

![Figure 10](/img/are-ready-fig10.webp)

Figure 10: long-horizon stability. As context, session count, and evidence distance grow, flat retrieval drops fast.

RQ5 looks at cost. In Figure 11, LightMem gets 48.3 normalized utility at 3.67s/query, MemTree gets 63.5 at 15.9s; MemoryOS needs 28.6s to reach 82.0, and Cognee/Zep need 116.5s/155.1s to get past 84. Local maintenance is cheaper than global reorganization.

![Figure 11](/img/are-ready-fig11.webp)

Figure 11: cost. LightMem and MemTree are on the efficiency frontier; a complex structure isn't necessarily worth it.

Component ablation gives just as direct a conclusion: keeping the raw text beats summaries (LightMem User-Only Raw gets 26.0 LongMemEval Substring EM, Summary only 11.7); aggressive extraction at write time hurts multi-hop (MemOS Fine Memorize takes LoCoMo EM from 25.5 down to 2.5); retrieval should use moderate hybrid plus explicit planning; maintenance should use conservative merging, since delayed flush and overly coarse summaries are worse.

## Boundaries

This paper only tests memory-centric systems; agent harnesses like DSH and QwenPaw are out of scope; the main evaluation covers 12 systems, and MEM1 and Mem0g only appear in the taxonomy. The results are a cross-sectional comparison at one point in time; change the model, the workload, or the version and things can shift.

No governance dimensions like multi-user, permissions, privacy, poisoning, or deletion compliance; cost only looks at operation latency and utility, and doesn't count tokens, API fees, or energy; and there's no formal consistency or recovery semantics.

Evaluation is offline; the metrics include hard matching like EM and also LLM Judge; you can't treat "one system won once" as a production selection conclusion. Its value is in the reproducible testbed, not in crowning a universal champion.

## Conclusion

This paper is basically a check-up using the tutorial's R/S/Q/U framework. The result: no single architecture wins everything; retrieval, update, long-horizon, and cost each have bottlenecks; structure should align with the workload bottleneck, and cost is decided by the scope of maintenance.

What it leaves for selection is a set of evidence; a leaderboard doesn't tell the whole story. Code is on GitHub. Are we ready? The authors don't give a yes/no; the data says: not yet.

## Reference

[^1]: https://arxiv.org/abs/2606.24775
[^2]: https://github.com/OpenDataBox/MemoryData
[^3]: https://lastdba.com/2026/12/23/agentic-memory-data-management/
[^4]: https://doi.org/10.14778/3827998.3828145
[^5]: https://github.com/OpenDataBox/awesome-agent-memory
