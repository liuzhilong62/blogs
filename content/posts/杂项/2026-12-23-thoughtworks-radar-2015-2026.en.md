---
title: "AI and Its Ecosystem Are Swallowing the IT Landscape"
date: 2026-12-23
categories: [Miscellaneous]
tags: ["AI", "ThoughtWorks", "Tech Radar", "Adopt"]
description: "ThoughtWorks Tech Radar 2015–2026: AI makes up 68% of entries, and AI and its ecosystem are rewriting the direction of IT."
---
Recently I was flipping through ThoughtWorks' Tech Radar, and one thing was obvious: there were more and more AI entries. At one point I even wondered if this was an AI Tech Radar. In the November 2026 issue, 80 of 117 entries are AI-related — 68%.

68% is not low. In the Adopt ring, only 4 are AI-native; another 4 are old practices that touch AI; and 3 have nothing to do with AI.

Let me explain the rings first. Adopt means "we strongly recommend the industry adopt it, and we use it in our own projects"; Trial means "worth trying"; Assess means "worth a look"; Caution means "be careful." Adopt is the most conservative ring, and the smallest.

## AI over the last decade: two surges

![AI/ML entry share](/img/01_ai_share_bar.webp)

From 2015 to 2022, AI's share of Radar entries stayed in the 1%-8% range. There was an 8% peak in 2017; the main theme then was "intelligence as a service," and the headliners were wit.ai, api.ai, DialogFlow, TensorFlow, Keras, Caffe, spaCy, Rasa, and Jupyter. That wave of AI was a tool. It didn't change how software delivery was organized, so it soon fell back to 4%-7%.

After 2023, it was different. ChatGPT, Copilot, LangChain, LlamaIndex, RAG, vector databases, agents — AI went from a tool to a way of writing software. 17% in 2023, 37% in 2024, 52% in 2025, 68% in 2026. ThoughtWorks itself wrote in its April 2024 issue: "one-third of our blips concerned some aspect of it."

![AI share in the November 2026 issue](/img/05_vol35_donut.webp)

## Why the Adopt ring is still so conservative

![AI share across the four rings in the November 2026 issue](/img/04_ring_stacked.webp)

In the November 2026 issue, Adopt was 36%, Trial 67%, Assess 72%, and Caution 90%. AI is already common in Trial, Assess, and Caution; in Adopt it's only a third.

Why is Adopt so low? At first I also thought it was because AI isn't mature yet. Then I realized half of it is a definition problem. Adopt requires production validation; "worth watching" isn't enough. AI tools change too fast. In the April 2026 issue, ThoughtWorks itself talked about how hard evaluation is: some tools are less than a month old, and the terminology is still spreading. The Adopt ring is also small: across the two 2026 issues it has 28 entries in total, 9 of them AI; of 159 AI entries overall, only 9 made it into Adopt.

Also, Adopt has 4 old practices that touch AI: Mutation testing, Path-to-production mapping, Threat modeling, and ODCS. Count them in and it's 8/11, 73%. I won't go into that here.

## What's left outside AI

![Number of non-AI new entries](/img/06_nonai_total_bar.webp)

Non-AI new entries fell from 137 in 2021 to 58 in 2026, down almost 60%. Total Radar entries, meanwhile, rose from 200 to 235.

Non-AI isn't dead, it just shrank. It has mostly shrunk into a few lines: security, platform engineering, databases, lakehouse, cloud and FinOps, dev tools, and languages and frameworks.

But some "non-AI" things were actually revived by AI. Act, Tests as data, Stacked PRs, Path-to-production mapping, Sourcebot, Figma Code Connect — these things aren't AI themselves, but the Radar put them in Adopt/Trial because once AI writes code, they're worth money again.

On security, SBOM, SLSA, zero trust, passkeys, and post-quantum are still showing up; on platforms, Backstage, platform teams, and DORA are still showing up; on dev tools, uv, Rspack, mutation testing, and Stacked PRs are still showing up. You may not know all these names, but the direction is clear: the better AI gets at writing code, the less you can cut corners on identity, permissions, supply chain, testing, verification, and cost.

## Databases, cloud computing, and lakehouse: three lines still growing

![Timeline of key projects in databases, cloud computing, and lakehouse](/img/08_nonai_db_cloud_lakehouse.webp)

On the database side, it went from distributed SQL like Spanner and CockroachDB, to embedded/OLAP like DuckDB and ClickHouse, to Serverless/Kubernetes Postgres like Neon, PGLite, Supabase, and CloudNativePG. ClickHouse and Trino made it into Adopt; CockroachDB and Cloud Spanner last appeared in 2018 and faded out of the Radar. They became background.

On the cloud computing side, the first half was Docker, Kubernetes, Lambda, Terraform, and Service Mesh; the second half is platform engineering, FinOps, edge/Wasm, and cloud development environments. Docker, Kubernetes, Terraform, Helm, and Istio — the old guard — last appeared in 2016-2020, then faded out. They became the default setup.

On the lakehouse side, it went from data lakes to Data mesh, Delta, and dbt, then to Iceberg, Hudi, Paimon, and DuckLake, and finally to data products, data contracts, semantic layers, and ODCS. Delta Lake, dbt, Iceberg, Data product thinking, and ODCS have all been in Adopt. Data mesh actually showed up in 2019, not 2021.

Looking at these three lines, something interesting: product names keep getting newer, but what actually reaches Adopt is still the stuff that keeps data, deployment, cost, and permissions under control.

## The latest Adopt entries

| Quadrant | Adopt | Short explanation |
|---|---|---|
| Techniques | Agent sandboxing | Put agents in an isolated environment and limit the files, network, and tools they can access |
| Techniques | Mutation testing | Inject small bugs into code and see whether the tests catch them, to check test quality |
| Techniques | Path-to-production mapping | Map the whole delivery path from dev machine to production to find bottlenecks |
| Techniques | Post-quantum cryptography | Cryptographic algorithms resistant to future quantum computer attacks; NIST has already standardized ML-KEM, ML-DSA, and SLH-DSA |
| Techniques | Progressive context disclosure | Load context for the LLM on demand — give what's necessary first, add more later — to save tokens and cut costs |
| Techniques | Threat modeling | Systematically identify where a system could be attacked, especially for generative AI applications |
| Platforms | VictoriaMetrics | A high-performance time-series database for large-scale metric monitoring, an alternative to Prometheus |
| Tools | mise | A dev environment tool written in Rust that manages language versions, environment variables, and tasks |
| Tools | OpenAI Codex | OpenAI's AI coding agent |
| Tools | OpenCode | An open-source AI coding agent |
| Languages & Frameworks | Open Data Contract Standard (ODCS) | A data contract standard under the Linux Foundation that uses YAML to define the schema, quality, and service levels of data products |
