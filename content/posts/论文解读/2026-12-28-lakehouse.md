---
title: "论文解读：Lakehouse(Databricks)"
slug: "lakehouse"
date: 2026-12-28T01:04:25+08:00
draft: false
categories: [论文解读]
description: "Lakehouse：开放格式、元数据层、SQL性能和机器学习直读；2021 CIDR的架构判断与2026 AI数据底座"
showHero: false
---
论文：Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics [^1]  
作者：Michael Armbrust、Ali Ghodsi、Reynold Xin、Matei Zaharia  
会议：CIDR 2021  
相关：Lakebase（2026）[^3]

## TL;DR

这篇是Databricks 2021年CIDR（创新数据系统研究会议）的架构立场论文，重点是架构论证和TPC-DS对比，系统实现没有展开。两代数仓+数据湖带来重复ETL、仓库陈旧、机器学习读不了仓库格式；Lakehouse用开放格式+元数据层让SQL和机器学习读同一份数据。TPC-DS 30K上，Delta Engine和四家云数仓耗时同量级、成本更低。2026年看，湖仓已成主流，Lakebase把它推进到事务型Postgres；数仓今天还在。

## 提出了什么问题，要解决什么

第一代数仓把计算和存储放一起，按峰值买；只能吃结构化数据，机器学习读不了。第二代为降成本、接非结构化数据，把原始数据先丢进数据湖，再ETL到数仓：数据在湖和数仓各一份，ETL多、口径和权限两套，流水线更容易坏。论文引用的Fivetran调查里，86%分析师用过时数据，62%每月多次等工程资源。它把问题归成四类：可靠性、数据陈旧、高级分析支持、总拥有成本。

Lakehouse要回答的是：能不能用Parquet/ORC这些开放格式，在廉价对象存储上做出既有数仓管理和性能、又能让机器学习直接读数据的系统？核心工作是把存储、管理、计算和高级分析拆开再拼起来，文件格式只是入口。

## 它怎么做的

图1是数据平台的演进。第一代数仓直接吃结构化数据；第二代把数据湖和数仓拆成两层，数据要ETL两次；Lakehouse在数据湖上加一层元数据、缓存和索引，BI、报表、数据科学和机器学习都从这一层读。

![图1](/img/lakehouse-fig1.webp)
图1：数据平台架构的演进。Lakehouse把管理、缓存和索引放到开放文件上，BI、报表和机器学习共享同一份数据。

图2是系统设计。底层还是对象存储里的Parquet/ORC文件；中间是元数据、缓存和索引层；上面暴露SQL API和声明式DataFrame API。关键组件是元数据层：它记录哪些文件属于哪个表版本，事务、版本、schema校验、约束、权限和审计都放在这里。

![图2](/img/lakehouse-fig2.webp)
图2：Lakehouse的系统结构。SQL和DataFrame都走元数据接口，底层是开放格式文件和元数据/缓存/索引层。

论文用Delta Lake[^2]做实现。Delta Lake把事务日志也存成Parquet，支持ACID、时间旅行、schema校验、约束、访问控制和审计；已有的Parquet目录加一个事务日志就能零拷贝变成Delta表。论文里Delta Lake覆盖Databricks约一半的负载、数千家客户，三年覆盖一半机时。Apache Iceberg和Hudi走的是类似路线，区别在事务日志和写路径的实现。

SQL性能靠三件事：热数据缓存到SSD/RAM；冷数据靠文件级min-max统计、Bloom filter和Z-order/Hilbert排序减少读取；查询引擎在这些辅助信息上做数据跳过和布局优化。论文的Delta Engine是给Spark做的C++执行引擎，在TPC-DS 30K上和四家云数仓比：Delta Engine按需实例3302秒、成本104美元，竞价实例3252秒、56美元；四家数仓是2996到37283秒、153到570美元。有一家数仓2996秒比Delta略快，Delta的成本更低。

![图3](/img/lakehouse-fig3.webp)
图3：TPC-DS 30K的99条查询，Delta Engine和四家云数仓的耗时与成本；Delta成本更低，一家数仓耗时略快。

## 边界

论文的性能图是Databricks团队自己测的。四个数仓没有公开名字，读者没法从图3追到每个系统的具体配置。图里也没有拆开缓存、布局和执行引擎各贡献了多少。拿这个结果判断开放格式能不能跑出有竞争力的SQL性能，可以。要判断换一个引擎还能跑多快，材料不够。

论文讨论的事务主要落在单表。订单表和库存表如果要一起提交，单表快照各自一致还不够。作者把跨表事务列为后续设计问题。

事务日志放对象存储能少维护一套服务，不过对象存储的延迟会限制每秒提交次数。作者也考虑过用更快的元数据存储。批量分析和高频小事务对提交路径的要求差很多。

## 结论

Parquet负责把数据存成大家能读的文件，事务元数据决定某个版本到底读哪些文件，执行引擎再决定怎么少读、怎么复用缓存。

论文给了SQL性能的实测。至于企业能省多少ETL和运维成本，还得看有多少数据真的能共享、多少加工流程仍然要保留。

## Reference

[^1]: https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf
[^2]: https://doi.org/10.14778/3415478.3415560
[^3]: https://lastdba.com/2026/12/28/lakebase/
