---
title: "Paper Review: Lakehouse (Databricks)"
date: 2026-12-28
categories: [Paper Reviews]
description: "Lakehouse: open formats, a metadata layer, SQL performance, and direct machine-learning access; the 2021 CIDR architecture thesis and the 2026 AI data foundation"
---
Paper: Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics [^1]  
Authors: Michael Armbrust, Ali Ghodsi, Reynold Xin, Matei Zaharia  
Venue: CIDR 2021  
Related: Lakebase (2026)[^3]

## TL;DR

This is Databricks' 2021 CIDR (Conference on Innovative Data Systems Research) architecture position paper. The focus is the architecture argument and the TPC-DS comparison; the system implementation isn't covered. Two generations of warehouses plus a data lake brought duplicate ETL, stale warehouse data, and machine learning that couldn't read warehouse formats; Lakehouse uses open formats plus a metadata layer so SQL and machine learning read the same data. On TPC-DS 30K, Delta Engine runs in the same time range as four cloud data warehouses at a lower cost. Looking at 2026: the lakehouse has gone mainstream, Lakebase has pushed it into transactional Postgres, and the data warehouse is still here.

## What problem it raises, and what it sets out to solve

First-generation warehouses put compute and storage together, so you bought for peak; they only took structured data, and machine learning couldn't read it. The second generation, to cut cost and take in unstructured data, dropped raw data into a data lake first and then ETL'd it into the warehouse: data lives in two copies, one in the lake and one in the warehouse, ETL doubles, metric definitions and permissions come in two sets, and pipelines break more easily. In the Fivetran survey the paper cites, 86% of analysts used stale data and 62% waited on engineering resources multiple times a month. It groups the problems into four categories: reliability, data staleness, advanced analytics support, and total cost of ownership.

What Lakehouse sets out to answer: can you use open formats like Parquet/ORC on cheap object storage to build a system that gives you warehouse-grade management and performance and also lets machine learning read the data directly? The core work is breaking storage, management, compute, and advanced analytics apart and putting them back together; the file format is just the entry point.

## How it does it

Figure 1 is the evolution of data platforms. The first-generation warehouse took structured data directly; the second generation split the data lake and the warehouse into two layers, so data gets ETL'd twice; Lakehouse adds a layer of metadata, caching, and indexes on top of the data lake, and BI, reporting, data science, and machine learning all read from that layer.

![Figure 1](/img/lakehouse-fig1.webp)
Figure 1: The evolution of data platform architectures. Lakehouse puts management, caching, and indexes on top of open files, and BI, reporting, and machine learning share the same data.

Figure 2 is the system design. The bottom is still Parquet/ORC files in object storage; the middle is the metadata, caching, and indexing layer; the top exposes a SQL API and a declarative DataFrame API. The key component is the metadata layer: it records which files belong to which table version, and transactions, versions, schema validation, constraints, permissions, and auditing all live there.

![Figure 2](/img/lakehouse-fig2.webp)
Figure 2: System structure of the Lakehouse. Both SQL and DataFrame go through the metadata interface; underneath are open-format files and the metadata/cache/index layer.

The paper implements this with Delta Lake[^2]. Delta Lake stores the transaction log as Parquet too, and supports ACID, time travel, schema validation, constraints, access control, and auditing; add a transaction log to an existing Parquet directory and it becomes a Delta table with zero copy. In the paper, Delta Lake covers about half of Databricks' workloads and thousands of customers, and half of its machine-hours within three years. Apache Iceberg and Hudi take a similar route; the difference is in how the transaction log and write path are implemented.

SQL performance relies on three things: caching hot data in SSD/RAM; cutting reads of cold data with file-level min-max statistics, Bloom filters, and Z-order/Hilbert sorting; and having the query engine use that auxiliary information for data skipping and layout optimization. The paper's Delta Engine is a C++ execution engine built for Spark. On TPC-DS 30K against four cloud data warehouses: Delta Engine took 3,302 seconds and cost $104 on on-demand instances, and 3,252 seconds and $56 on spot instances; the four warehouses ran 2,996 to 37,283 seconds at a cost of $153 to $570. One warehouse at 2,996 seconds was slightly faster than Delta; Delta's cost was lower.

![Figure 3](/img/lakehouse-fig3.webp)
Figure 3: Runtime and cost for the 99 queries of TPC-DS 30K, Delta Engine vs. four cloud data warehouses; Delta costs less, one warehouse is slightly faster.

## Limits

The paper's performance chart was measured by the Databricks team itself. The four warehouses aren't publicly named, so a reader can't trace Figure 3 back to each system's concrete configuration. The chart also doesn't break out how much caching, layout, and the execution engine each contributed. Using this result to judge whether open formats can deliver competitive SQL performance is fine. To judge how fast it would run on a different engine, the material isn't enough.

The transactions the paper discusses mostly land on a single table. If the orders table and the inventory table have to commit together, each table having its own consistent snapshot isn't enough. The authors list cross-table transactions as a future design problem.

Putting the transaction log in object storage saves you one service to maintain, but object storage latency limits how many commits per second you can do. The authors also considered using a faster metadata store. Batch analytics and high-frequency small transactions ask very different things of the commit path.

## Conclusion

Parquet is what stores the data as files anyone can read; the transaction metadata decides which files a given version actually reads; the execution engine then decides how to read less and how to reuse the cache.

The paper gives measured SQL performance. As for how much ETL and operational cost an enterprise saves, it still depends on how much data can really be shared and how many processing pipelines still have to stay.

## Reference

[^1]: https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf
[^2]: https://doi.org/10.14778/3415478.3415560
[^3]: https://lastdba.com/en/2026/12/28/paper-review-lakebase-databricks/
