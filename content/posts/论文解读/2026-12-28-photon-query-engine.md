---
title: "论文解读：Photon(Databricks)"
slug: "photon-query-engine"
date: 2026-12-28
draft: false
categories: [论文解读]
description: "Photon如何通过C++向量化、批次自适应和Spark集成加速Lakehouse查询"
showHero: false
---
论文：Photon: A Fast Query Engine for Lakehouse Systems [^1]  
作者：Alexander Behm等，Databricks  
出处：SIGMOD 2022 Industrial Track

## TL;DR

Photon是Databricks给Spark SQL做的C++向量化执行器。论文14页。TPC-H的22条查询平均加速4倍，Q1最高23倍。Photon的设计重点在于接入Spark，以及在过滤后的数据很稀时避免向量化反而变慢。

## 提出了什么问题，要解决什么

数据湖里的表经常有几百列，数字和日期塞在字符串里，NULL多，文件也没怎么整理。用户照样要查。

Databricks原来用Spark SQL。加了NVMe缓存、文件裁剪后，作者发现CPU开始成为瓶颈。宽表还可能撞上JVM生成方法的大小限制，退回慢路径。

重写执行器也有个坑。客户已经在跑Spark的SQL、DataFrame和UDF。新执行器得能跟旧算子混跑，结果也得对得上。

## 它怎么做的

![图1：执行层](/img/photon-fig1.webp)  
图1：Driver安排任务，Executor执行任务。Photon负责Executor里真正处理数据的那部分工作。

用户照常写Spark SQL。Spark先排好查询计划，比如读表、过滤、关联。能交给Photon的步骤，就用C++执行。Photon和Java在同一个进程里，通过JNI传数据。

Photon一次拿一批数据处理。比如算一列订单金额的平方根，不用每读一行就调用一次函数，循环里接着处理这一批金额。连续放在内存里的数值，也方便CPU用SIMD一次算多个。

![图2：列批次](/img/photon-fig2.webp)  
图2：两列数据只剩行号0和2有效。中间那行不用搬走，记住它被过滤掉了就行。

假设一批有100行，过滤后剩10行。Photon记下这10行的编号，后面按编号取数。这样少搬数据。不过剩下的行太零散，CPU也不好连续处理。Photon可以把这10行重新排紧，再继续做Join。后面的Q24就测了这个差别。

字符串也分情况。全是ASCII字符时，转大写可以走ASCII快路径；有其他字符时，用能处理UTF-8的路径。Photon看当前这批数据的情况，挑对应的C++函数。

![图3：计划转换](/img/photon-fig3.webp)  
图3：从读表开始，能换的步骤换成Photon。碰到暂不支持的步骤，再把数据交回Spark。

读表得到的列数据可以直接交给Photon，省一次拷贝。交回旧Spark执行器时，要把列数据转成一行一行的格式。来回转太多次会拖慢查询，所以作者只从读表节点往上替换。

内存也得商量着用。Photon先向Spark申请额度，再分配内存。内存不够时，Join或排序可以把部分数据写到磁盘腾空间。作者还碰到过Java广播临时占堆、GC没及时回收导致OOM的情况，后来加了查询结束时的清理逻辑。

## 走个例子

看TPC-DS Q24。稀疏批次直接拿去探测Hash Table，Photon还比DBR慢2秒。先把有效行压紧，情况就变了。

![图9：批次压紧](/img/photon-fig9.webp)  
图9：16节点上，DBR用118秒，Photon不压紧用120秒，压紧后76秒。

搬数据要花时间，不过压紧后能并行加载更多哈希桶，下游算子也少付一些解释执行开销。

再看端到端测试。

![图8：TPC-H](/img/photon-fig8.webp)  
图8：柱子是耗时，折线是加速比。Q1的23倍最突出。

作者用8个执行节点加1个Driver，数据放S3。预热后每条查询跑3次，取最短时间。Q1主要花在Decimal运算，Photon用原生整数做向量化计算。Q9的大Join加速后，写shuffle文件占了Photon总耗时的50%。

## 边界

TPC-H的4倍来自团队自己的测试，不能拿来估算线上P95或账单。CPU吃紧的查询最容易受益，I/O和网络已经打满时，加速空间有限。

混跑也有成本。列转行、内存额度和两套表达式语义都得维护。论文的JNI小测试里，JNI内部耗时占0.06%，Adapter占0.2%；换成频繁跨执行器的计划，不能直接套这个比例。

## 结论

Photon给出了一条给现有Spark系统加速的路。查询计划、调度和内存额度继续由Spark管理，数据处理尽量交给C++。客户原来的SQL和DataFrame可以继续跑，遇到暂不支持的步骤也有回退路径。

论文的TPC-H测试平均快4倍，收益主要来自Join、聚合和表达式。Q24的对照也很实在，批次不压紧时比DBR慢，压紧后才快。**这篇论文说明，给Lakehouse加速需要同时处理算子性能、数据形态和Spark集成。** 如果查询主要在等磁盘或网络，论文里的4倍就很难照搬。

## Reference

[^1]: https://doi.org/10.1145/3514221.3526054
