---
title: "Paper Review: Data Management for Agentic Memory"
date: 2026-12-23
categories: [Paper Reviews]
description: "A close reading of the VLDB 2026 tutorial: treating agent memory as a data management system, covering a four-layer architecture, five memory types, and eight operators."
---
Paper: Data Management for Agentic Memory: Foundations, Systems, and Challenges [^1]  
Authors: Guoliang Li, Jiaqi Tian, Xuanhe Zhou  
Venue: VLDB 2026 tutorial, PVLDB 19(12): 4888–4892, 2026  
Artifact: GitHub [^2]

## TL;DR

This paper is only 5 pages. It's the extended abstract of a VLDB 2026 tutorial, with no experiments. The authors' core claim: agent memory should be built as a data management system that handles storage, organization, retrieval, updating, and maintenance. Context buffers and append-only logs aren't enough. They give a four-layer architecture, 5 memory types, and 8 operators, plus 3 kinds of text storage and model-internal storage, and they built a feature matrix over 10 systems. My biggest takeaway after reading: extraction, update, retrieval, and semantic memory are basically standard now. What's really weak is consolidation, forgetting, and reflection.

## What problem it raises, and what it sets out to solve

Most agents today are still stateless: each round of interaction is handled on its own, experience doesn't carry over, and personalization, long-term adaptation, and lifelong learning all stall here. The authors put it this way: "moving far beyond simple context buffers or append-only logs" — memory can't stop at a simple context cache, and it can't just be append-only either.

There are two layers to that sentence. First, memory is more than the current context; it has to persist across sessions. Second, it can't just append; it has to change, merge, delete, and forget. So they draw an analogy between agent memory and a DBMS: both store, organize, retrieve, update, and maintain information. The difference is that agent memory adds LLM-driven semantic extraction, conflict detection, compression, and reflection.

Conversely, memory can also enhance databases: natural language queries, dynamic query plans, semantic reasoning over structured or unstructured data, and using historical experience to optimize execution.

So the problem the paper tackles is clear: how to design agent memory as a data management system — how its workflows, memory types, operators, storage, and existing systems should be organized. What it offers is a framework and a problem map, not a new system.

## How it works

Let's start with the overall architecture.

![Figure 1](/img/agentic-memory-fig1.webp)

Figure 1: The four-layer architecture. The application layer produces conversations and trajectories; the memory layer is split into short-term and long-term; the management layer maintains memory through operators; the storage layer holds text storage and model-internal storage. Retrieval results return to the agent through context engineering.

The four layers are:

- Application layer: the loop of User, Agent, Tools, and Environment, including Conversation, Planning, Action, and Observation.
- Memory layer: short-term memory (Context, State) and long-term memory (Episodic, Procedural, Semantic, Personal).
- Management layer: the 8 operators, plus Access Control and Privacy Protection.
- Storage layer: text-level Structured, Semi-structured, and Unstructured, plus model-level Parameters and Latent State; underneath that, storage-specific indexing.

The workflow: conversations and trajectories enter short-term memory first; Extraction turns raw input into atomic memory (minimal, self-contained, reusable); Retrieval finds relevant old memories; Conflict Detection decides whether new and old contradict each other; Update decides insert, merge, or delete. Conflict detection runs at write time and also periodically scans the entire memory space. Once in long-term storage, memory is maintained through Consolidation, Forgetting, Compression, and Reflection. Retrieval queries both short-term and long-term memory, and context engineering finally assembles a memory-augmented context for the agent.

Memory types follow CoALA. Short-term memory covers the current conversation, task state, intermediate reasoning, and tool-call state; it's volatile. Long-term memory comes in four types:

| Type | What it stores |
|---|---|
| Episodic | Specific experiences and execution traces — what happened and how the agent responded |
| Procedural | Reusable task flows, behavior patterns, action policies |
| Semantic | Abstract knowledge, facts, concepts |
| Personal | User preferences, habits, interaction patterns, long-term constraints |

Personal gets its own category, alongside semantic and episodic. This split is pretty practical: from now on, whenever you look at a memory system, first ask which type it's actually storing.

The 8 operators look like this:

![Table 1](/img/agentic-memory-table1.webp)

Table 1: The 8 operators and current practice. Extraction has gone from raw trace logging to LLM summarization and structured extraction; Update has gone from append-only to deduplication and conflict-aware writes; Retrieval depends on storage; the maintenance operators are Consolidation, Forgetting, Compression, Conflict Detection, and Reflection.

The most interesting parts here are Update and Conflict Detection. Anyone can do append-only, but real updating needs conflict resolution: first decide whether new and old contradict each other, then choose insert, merge, or delete. The paper puts conflict detection before update, and also scans the whole memory periodically. This idea is closest to a "consistency check" in a DB, except it doesn't give transaction semantics.

Storage choices in turn determine how retrieval works: Structured uses a relational database, good for things like user profiles with clear entities and attributes; Semi-structured uses graphs, good for entity links, multi-hop, and temporal dependencies; Unstructured means files, Markdown, chunks, or multimodal source files, with retrieval mainly by embedding similarity; Model-level means parameters or latent state, low latency, but hard to query, edit, or delete precisely. The paper also admits that early systems put raw traces directly into the file system, which made storage expensive and retrieval hard.

Finally, the authors build a feature matrix over 10 systems:

![Table 2](/img/agentic-memory-table2.webp)

Table 2: The feature matrix for 10 systems. Extraction, Update, Retrieval, and Semantic are all 10/10; Episodic 8/10, Short-term 5/10, Personal 3/10, Procedural only MIRIX at 1/10; Consolidation 2/10, Forgetting 3/10, Reflection only MemoryBank at 1/10.

By this table, today's systems still center on "extract facts, store them, retrieve them." Extraction, update, retrieval, and semantic memory are basically standard; what's really low is Consolidation, Forgetting, Reflection, plus Procedural and Personal. In other words, most systems aren't far from "RAG with LLM extraction and vector retrieval"; they haven't reached the "lifecycle management" stage yet.

## A walkthrough

The paper has no examples, so let's analyze actual agents instead. Agents can have memory management too; it overlaps in the ecosystem with dedicated memory management, but for now neither replaces the other.

Here DeepSeek means DeepSeek Harness (DSH). DSH keeps sessions and long-term memory quite separate: a session is an append-only event log[^5] and the single source of truth for the agent's full interaction history; the message history the LLM sees is derived from the log. When the context fills up, compaction replaces the model-visible part of the context with a summary[^6]. The workspace's AGENTS.md, skills, and instruction files provide stable project/process memory[^7]. Long-term memory isn't built in; DSH's own docs put the entry point on third-party memory MCP servers[^4]. The official docs provide three reference configurations — Memorix, MCP Reference Memory, and Engram — and you can also connect memory services like Mem0 that offer MCP. DSH only does tool discovery and invocation, with tool names like `mcp__<server>__<tool>`; downloading the service, initializing the database, choosing embeddings, and creating accounts all fall to the provider.

QwenPaw's memory management is more built-in. It uses ReMe to manage a file-organized personal knowledge base: `MEMORY.md` holds stable core memory; `memory/YYYY-MM-DD.md` and `memory/YYYY-MM-DD/*.md` store daily session notes; `digest/personal`, `digest/procedure`, and `digest/wiki` hold consolidated preferences, procedures, and knowledge; raw conversations live in `mem_session/`, resources in `resource/`, and indexes, graphs, and caches in `mem_metadata/`. Its principle is "Memory as File, File as Memory": files are the source of truth, and indexes and graphs can be rebuilt.

Compare them against the tutorial's four layers:

| | DeepSeek Harness | QwenPaw |
|---|---|---|
| Short-term | session event log, compaction | current session, compaction |
| Long-term | AGENTS.md/skills; external memory MCP | MEMORY.md, daily notes, digest (personal/procedure/wiki) |
| Management | compaction, files, MCP tools | Auto Memory, Auto Dream, Auto Link, memory_search, PawGit |
| Storage | session JSONL, workspace files, external memory service | Markdown, JSONL, source resources, derived indexes/graphs; optional AnalyticDB |
| Memory ownership | harness manages context; long-term memory is external | platform ships with ReMe; long-term memory can be local or in the cloud |

QwenPaw makes this flow the default: Auto Memory turns the conversation into today's notes every 5 user turns or at compaction, and Auto Dream then sorts and corrects them into personal/procedure/wiki.

Against the tutorial, both agents cover representation, storage, retrieval, and part of updating. DSH keeps long-term memory external via MCP/plugins; QwenPaw builds ReMe in and can also connect to AnalyticDB's cloud service. They overlap with Mem0 and Zep in the ecosystem, but don't replace them: agent platforms manage their own sessions, files, and instructions, while dedicated services handle cross-session/cross-user memory, semantic retrieval, conflicts, and temporal versions.

For QwenPaw details, see long-term memory[^8], PawGit[^9], and AnalyticDB[^10].

## Boundaries

This is a 5-page tutorial extended abstract. No experiments, no benchmarks, no system implementation; it gives a taxonomy and a reference architecture, with no performance conclusions. It also has no formal semantics: memory query, consistency, isolation, crash recovery, and provenance are all undefined; conflict detection relies on rules or an LLM; security only covers Access Control/Privacy Protection; and LLM cost isn't counted. Reads and writes are asynchronous, and the freshness window isn't discussed; Table 2 only says whether a feature exists, not whether it's good; the categories aren't fully mutually exclusive either; and open problems are only listed by name.

It also doesn't answer "which system is better." That takes another paper from the same team, Are We Ready For An Agent-Native Memory System? [^3], which runs end-to-end and component evaluations with 12 memory systems plus 2 baselines, 5 workload types, and 11 datasets.

## Conclusion

The contribution of this paper is a change of perspective: agent memory moves up from "context in a prompt" to "a data management system." It gives a four-layer architecture, five memory types, eight operators, and three kinds of text storage plus model-internal storage; Table 2 also shows that today's systems are strong on extraction, update, and retrieval, and weak on consolidation, forgetting, and reflection. It works as a starter framework, not as a conclusion; whether a system is any good, you have to look at experiments.

## Reference

[^1]: https://doi.org/10.14778/3827998.3828145
[^2]: https://github.com/TsinghuaDatabaseGroup/AgenticMemory
[^3]: https://arxiv.org/abs/2606.24775
[^4]: https://deepseek-harness.github.io/deepseek-harness/guide/mcp-memory.md
[^5]: https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session
[^6]: https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/compaction
[^7]: https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/skills
[^8]: https://qwenpaw.agentscope.io/blog/qwenpaw-long-term-memory/
[^9]: https://qwenpaw.agentscope.io/blog/paw-git/
[^10]: https://www.alibabacloud.com/help/zh/analyticdb/analyticdb-for-postgresql/qwenpaw-integrates-with-the-long-term-memory-service
