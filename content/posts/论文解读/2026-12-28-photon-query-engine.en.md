---
title: "Paper Review: Photon (Databricks)"
date: 2026-12-28
categories: [Paper Reviews]
description: "How Photon accelerates Lakehouse queries through C++ vectorization, adaptive batching, and Spark integration"
---

Paper: Photon: A Fast Query Engine for Lakehouse Systems [^1]  
Authors: Alexander Behm et al., Databricks  
Venue: SIGMOD 2022 Industrial Track

## TL;DR

Photon is Databricks' C++ vectorized execution engine for Spark SQL. The paper is 14 pages. On TPC-H, the 22 queries run 4x faster on average, with Q1 up to 23x. Photon's design focuses on plugging into Spark, and on avoiding the case where vectorization actually makes things slower when the filtered data is very sparse.

## The Problem It Sets Out to Solve

Tables in a data lake often have hundreds of columns, numbers and dates stuffed into strings, lots of NULLs, and files that aren't well organized. Users still want to query them.

Databricks originally used Spark SQL. After adding NVMe caching and file pruning, the authors found CPU was becoming the bottleneck. Wide tables could also hit the JVM's size limit for generated methods and fall back to a slow path.

Rewriting the execution engine has a catch, too. Customers were already running Spark SQL, DataFrames, and UDFs. The new engine had to run alongside the old operators, and the results had to match.

## How It Works

![Figure 1: Execution layer](/img/photon-fig1.webp)  
Figure 1: The driver schedules tasks and executors run them. Photon handles the part of the executor that actually processes data.

Users write Spark SQL as usual. Spark plans the query first: table scan, filter, join. Steps that can be handed to Photon run in C++. Photon and Java live in the same process and pass data over JNI.

Photon takes a batch of data at a time. To take the square root of a column of order amounts, it doesn't call a function once per row; it loops over the batch. Values stored contiguously in memory also let the CPU use SIMD to compute several at once.

![Figure 2: Column batches](/img/photon-fig2.webp)  
Figure 2: In two columns of data, only rows 0 and 2 remain valid. Row 1 doesn't have to be moved; it's enough to remember that it was filtered out.

Suppose a batch has 100 rows and 10 survive the filter. Photon records the indices of those 10 rows and reads by index afterward. That moves less data. But the remaining rows are too scattered for the CPU to process contiguously. Photon can compact those 10 rows and then continue with the join. The Q24 test later measures this difference.

Strings get the same treatment. When everything is ASCII, uppercasing can take the ASCII fast path; when other characters are present, it uses a UTF-8-capable path. Photon looks at the current batch and picks the matching C++ function.

![Figure 3: Plan conversion](/img/photon-fig3.webp)  
Figure 3: Starting from the table scan, steps that can be replaced run in Photon. When it hits a step that isn't supported yet, it hands the data back to Spark.

Columnar data from a table scan can go straight to Photon, saving a copy. Handing it back to the old Spark executor means converting the columns back into rows. Too many round trips slow queries down, so the authors only replace from the scan node upward.

Memory has to be negotiated, too. Photon asks Spark for a budget before allocating. When memory runs short, a join or sort can spill some data to disk to make room. The authors also hit OOMs where a Java broadcast temporarily occupied heap and GC didn't reclaim it in time; they added cleanup logic when a query ends.

## A Walkthrough

Look at TPC-DS Q24. When a sparse batch goes straight into probing the hash table, Photon is still 2 seconds slower than DBR. Compact the valid rows first, and things change.

![Figure 9: Batch compaction](/img/photon-fig9.webp)  
Figure 9: On 16 nodes, DBR takes 118 seconds, Photon without compaction takes 120, and with compaction 76.

Moving data takes time, but after compaction more hash buckets can be loaded in parallel, and downstream operators pay less interpretation overhead.

Now the end-to-end tests.

![Figure 8: TPC-H](/img/photon-fig8.webp)  
Figure 8: Bars are run time, the line is the speedup ratio. Q1's 23x stands out.

The authors ran 8 executor nodes plus 1 driver, with data in S3. After warmup, each query ran 3 times and they took the fastest run. Q1 spends most of its time on decimal arithmetic, and Photon does the vectorized math with native integers. Once Q9's large join was accelerated, writing shuffle files made up 50% of Photon's total time.

## Boundaries

The 4x on TPC-H comes from the team's own tests; it isn't a basis for estimating production P95 or the bill. CPU-bound queries benefit most; when I/O and network are already saturated, there isn't much headroom.

Mixing the two has costs, too. Column-to-row conversion, the memory budget, and two sets of expression semantics all have to be maintained. In the paper's small JNI test, time inside JNI was 0.06% and the adapter 0.2%; for plans that cross the executor boundary often, you can't apply those ratios directly.

## Conclusion

Photon offers a way to speed up an existing Spark system. Spark keeps managing query plans, scheduling, and memory budgets, while C++ handles as much of the data processing as possible. Customers' existing SQL and DataFrames keep running, and there's a fallback path when a step isn't supported yet.

The paper's TPC-H tests run 4x faster on average, with the gains mainly from joins, aggregates, and expressions. The Q24 comparison is just as concrete: without compaction it was slower than DBR, and only faster once compacted. **What this paper shows is that speeding up a lakehouse means handling operator performance, data shape, and Spark integration at the same time.** If queries mostly wait on disk or network, the paper's 4x is hard to copy.

## Reference

[^1]: https://doi.org/10.1145/3514221.3526054
