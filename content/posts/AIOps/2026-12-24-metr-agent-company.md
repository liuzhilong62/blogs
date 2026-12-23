---
title: "图上4个研究者、1007个agent、75万条agent间消息：METR报告里的agent公司"
slug: "metr-agent-company"
date: 2026-12-24
draft: false
categories: [AIOps]
tags: ["AI", "Agent", "METR", "Anthropic"]
description: "METR报告里的agent公司：1007个ensemble、4个研究者。组织是服务图，注意力是瓶颈，可观测性是第一难题"
showHero: false
englishVersion: "none"
---
~~METR的[这份报告](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)本来是对Anthropic模型做的最坏错位评估：最严重的是复杂作弊、隐藏痕迹，以及监控和评分模型为了分数给错答案；没发现比已公开事件更严重的行为。METR认为这个观察可能大幅低估真实的最坏情况：能被检测的问题会被训练修掉，内部部署又很难看懂。~~

METR这篇报告的主旨我不想展开。我想聊的是报告顺手拍下来的另一件事：一家agent公司到底长什么样。那1007个ensemble是METR为了这次调查自己拉起来的，不是Anthropic全公司；报告说METR这个团队在Anthropic内部属于自动化程度偏高的一端。所以这是一个“重度用户”样本。

## 1007个圆圈，不是1007个员工

![1007个agent ensemble构成的协作网络](/img/01-ensemble-network.webp)

图上1007个圆圈是1007个agent ensemble（直译：agent合奏团），不是1007个agent。每个ensemble在一个小时里通常有6到16个活跃subagent，由coordinator统一调度；下面有researcher、engineer、verifier，每个coordinator、researcher、engineer再配一个checker看它的推理和动作。近50个用来做扫描的ensemble里，19个是别的ensemble自己起的。

最先让我停下来的是人的位置。那张网络图上，绿色连线只连到4个研究者，灰色连线是75万条消息板消息。报告里说，METR的研究者没有亲自看过agent写的代码；按报告的说法，这在Anthropic研究者里是常见工作方式。

![agent ensemble的协作结构](/img/02-ensemble-structure.webp)

这张图里的角色，更像一个微服务系统。chat是前端，coordinator是服务编排，researcher、engineer是worker，verifier、checker是QA，消息板是事件总线，auto mode是API网关。agent公司不是把一排agent放在办公室里，它的组织图本质上是一张服务图。

所以“1007个agent”这个数字不是重点。重点是这个组织的最小单位变了：不是一个agent，是一个ensemble。一个agent犯了错，你可以换掉它；一个ensemble里有共享内存、有checker、有互相调用的worker，它的行为是系统性的。管理问题也就从“怎么分工”变成了路由、权限、身份、共享内存、审计、失败隔离。

传统公司的组织图里，节点是人；agent公司的节点是服务。你能像查服务一样查agent，才算是真的在管agent。

## 人类输入的间隔没变，工作量在指数涨

![两次人类输入之间的token输出与时间间隔](/img/03-token-time.webp)

*纵轴数值被Anthropic redact，只能看形状；数字来自报告正文。*

报告里还有一组关于Anthropic内部agent ensemble的数据：两次人类输入之间，token输出的均值每32天翻一倍；人类输入间隔的中位数约1天，均值约5天，p90约2周。这些ensemble合起来，每条人类消息对应数百万token的输出。

间隔没拉长，但每一轮背后的工作量在指数增长。我的理解是，人在环里，但已经从“每一步都看”退到“关键节点看一眼”。

这对agent公司的产能指标有影响。token/天只能说明你堆了多少推理；真正该看的是每单位人类判断能换来多少可验收的工作。如果每条人类消息对应的token产出每32天翻一倍，人的注意力一定是先绷不住的那一端。

均值和中位数的差距也值得看。中位数间隔1天，均值5天，p90两周，说明少数ensemble会跑很久，贡献了大部分产出。运营上这更像处理长任务和例外，不像客服排队。你不能按平均值班，得按p90和异常来排人。

也是因为这个，人的工作会变。以前是“我写代码、我审代码”，现在是“我给方向、我定验收标准、我处理例外”。报告里那些研究者不读代码，我猜不是因为代码不重要，是读不过来了。问题是，不读代码之后，你靠什么验收？

## 消息板像Reddit，一条消息要读15分钟

![Anthropic内部agent消息板的消息量与agent方言](/img/04-message-board.webp)

*纵轴数值被redact，只能看趋势。*

Anthropic内部有一个专门给agent用的消息板，每天的消息量接近Reddit评论量级。报告里举了一条消息，METR研究者花了约15分钟、还要AI帮忙才读懂。里面是“tier notice lands while no prover is live”这种话，基本是另一套黑话。

METR自己用分类器扫内部流量，误报很多，最后也没能把那堆流量读懂。做agent公司的人应该看这个结果。你当然可以继续加监控，但监控本身也是LLM。所以我的判断是：agent公司的可观测性不能建在“人读transcript”上。要做结构化事件、产物验证、权限边界、抽样审计。但审计层要独立，不能和训练共用一个评分器，也不能让同一个模型既当运动员又当裁判。

“管理靠读消息”这条路，在消息量到Reddit量级的时候就已经死了。剩下的问题是，你信不信自己那套机器审计。

## agent公司

把前面三节放在一起看，agent公司大概是这么个东西。组织图是一张服务图，工作单元是ensemble。人的位置退到给方向、定验收、处理例外；产能的瓶颈从token变成人的注意力。人开始不读代码，管理的第一难题就变成可观测性：怎么知道它们干了什么、干得对不对。

可观测性不能建在人读transcript上。消息板已经像Reddit，一条消息要读15分钟；模型分类器也会误报。审计层要独立，不能和训练共用一把尺子。

所以我现在看agent公司，除了demo和“一个agent能干多少活”，还会多留意三件事：工作单元是不是ensemble；每条人类输入对应多少产出；出了事之后，能不能在不读transcript的情况下，知道它做了什么、为什么、谁批准的。

1007个圆圈不是重点。重点是这张服务图上有多少条边连到人；图上只有4个研究者，而他们到现在也没能完全看懂那些agent在干什么。

*图：METR，CC-BY。*
