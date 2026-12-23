---
title: "AI及其生态正在吞噬IT技术方向"
slug: "thoughtworks-radar-2015-2026"
date: 2026-12-23
draft: false
categories: [杂项]
tags: ["AI", "ThoughtWorks", "技术雷达", "Adopt"]
description: "技术雷达2015-2026：AI占比68%，AI及其生态正在改写IT技术方向。"
showHero: false
englishVersion: "none"
---
最近翻ThoughtWorks的技术雷达，有个感觉很明显：AI条目越来越多，我甚至一度怀疑这是AI技术雷达。2026年11月那期，117条里80条和AI有关，68%。

68%不低。Adopt环里，AI原生只有4条；另外4条是跟AI沾边的老实践；还有3条跟AI没关系。

雷达的环先说一下。Adopt是“我们强烈建议行业采用，而且自己项目里在用”，Trial是“值得试”，Assess是“值得看”，Caution是“小心”。Adopt最保守，也最小。

## AI这十年，涨了两次

![AI/ML条目占比](/img/01_ai_share_bar.webp)

2015-2022年，AI条目在雷达里的占比一直在1%-8%之间。2017年有过一次8%的峰值，那会儿的主线叫“intelligence as a service”，主角是wit.ai、api.ai、DialogFlow、TensorFlow、Keras、Caffe、spaCy、Rasa、Jupyter。那一波AI是工具，没改变软件交付的组织方式，所以很快又回落到4%-7%。

2023年之后不一样。ChatGPT、Copilot、LangChain、LlamaIndex、RAG、向量库、agent，AI从工具变成了写软件的方式。2023年17%，2024年37%，2025年52%，2026年68%。ThoughtWorks自己在2024年4月那期也写：“one-third of our blips concerned some aspect of it。”

![2026年11月那期的AI占比](/img/05_vol35_donut.webp)

## Adopt环为什么还这么保守

![2026年11月那期四个环的AI占比](/img/04_ring_stacked.webp)

2026年11月那期，Adopt环36%，Trial环67%，Assess环72%，Caution环90%。AI在Trial、Assess、Caution里已经很多了，Adopt只有三分之一。

Adopt为什么低？我一开始也以为是因为AI还不成熟。后来发现，一半是定义问题。Adopt要的是生产验证，“值得关注”不够。AI工具变化太快，2026年4月那期ThoughtWorks自己讲评估困难：有些工具不到一个月大，术语还在扩散。Adopt环又小，2026年两期加起来28条，AI占9条；AI条目总共159条，只有9条进了Adopt。

另外，Adopt里还有4条跟AI沾边的老实践：Mutation testing、Path-to-production mapping、Threat modeling、ODCS。算进去是8/11，73%。这里不展开。

## 非AI还剩什么

![非AI新项数量](/img/06_nonai_total_bar.webp)

非AI新项从2021年137条掉到2026年58条，少了快六成。雷达总条数反而从200涨到235。

非AI没死，只是缩了。它主要缩到几条线：安全、平台工程、数据库、湖仓、云和FinOps、开发工具、语言框架。

但有些“非AI”其实是被AI救活的。Act、Tests as data、Stacked PRs、Path-to-production mapping、Sourcebot、Figma Code Connect，这些玩意儿本身不是AI，但雷达把它们放进Adopt/Trial，是因为AI写代码之后，这些东西又值钱了。

安全那块，SBOM、SLSA、零信任、passkey、post-quantum还在出；平台那块，Backstage、platform teams、DORA还在出；开发工具那块，uv、Rspack、mutation testing、Stacked PRs还在出。名字你未必都认识，但方向很清楚：AI越能写代码，身份、权限、供应链、测试、验证、成本这些东西越不能省。

## 数据库、云计算、湖仓，这三条线还在长

![数据库、云计算、湖仓的关键项目时间线](/img/08_nonai_db_cloud_lakehouse.webp)

数据库这边，从Spanner、CockroachDB这种分布式SQL，走到DuckDB、ClickHouse这种嵌入式/OLAP，再走到Neon、PGLite、Supabase、CloudNativePG这种Serverless/Kubernetes上的Postgres。ClickHouse和Trino进了Adopt，CockroachDB和Cloud Spanner最后出现在2018年，被雷达淡出。它们变成背景了。

云计算这边，前半段是Docker、Kubernetes、Lambda、Terraform、Service Mesh；后半段是平台工程、FinOps、边缘/Wasm、云开发环境。Docker、Kubernetes、Terraform、Helm、Istio这些老家伙最后一次出现是2016-2020年，后面就淡出了。它们成了默认配置。

湖仓这边，从数据湖到Data mesh、Delta、dbt，再到Iceberg、Hudi、Paimon、DuckLake，最后是数据产品、数据契约、语义层、ODCS。Delta Lake、dbt、Iceberg、Data product thinking、ODCS都进过Adopt。Data mesh其实2019年就出现了，不是2021年。

这三条线我看了下，有点意思：产品名字越来越新，但真正被Adopt的，还是那些把数据、部署、成本、权限管住的东西。

## 最新的Adopt

| 象限 | Adopt | 简短解释 |
|---|---|---|
| Techniques | Agent sandboxing | 把agent放在隔离环境里，限制它能访问的文件、网络和工具 |
| Techniques | Mutation testing | 往代码里注入小bug，看测试能不能抓出来，用来检验测试质量 |
| Techniques | Path-to-production mapping | 把从开发机到生产的整条交付路径画出来，找卡点 |
| Techniques | Post-quantum cryptography | 抗未来量子计算机攻击的密码算法，NIST已定ML-KEM、ML-DSA、SLH-DSA |
| Techniques | Progressive context disclosure | 给LLM的上下文按需加载，先给必要的，后续再补，省token也降成本 |
| Techniques | Threat modeling | 系统性识别系统可能被攻击的点，尤其用于生成式AI应用 |
| Platforms | VictoriaMetrics | 高性能时序数据库，做大规模指标监控，Prometheus的替代 |
| Tools | mise | Rust写的开发环境工具，管语言版本、环境变量和任务 |
| Tools | OpenAI Codex | OpenAI的AI编程agent |
| Tools | OpenCode | 开源的AI编程agent |
| Languages & Frameworks | Open Data Contract Standard (ODCS) | Linux Foundation下的数据契约标准，用YAML定义数据产品的schema、质量和服务级别 |
