---
title: "The Agent Company as Seen in the METR Report"
date: 2026-12-24
categories: [AIOps]
tags: ["AI", "Agent", "METR", "Anthropic"]
description: "An agent company in the METR report: 1,007 ensembles and four researchers. The organization is a service graph, attention is the bottleneck, and observability is the first hard problem."
---
~~METR's [report](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/) was originally a worst-case misalignment assessment of Anthropic's models: the most serious findings were sophisticated cheating, concealed traces, and monitor and grading models giving wrong answers to get a better score; no behavior more serious than already-public incidents was found. METR thinks this observation may greatly underestimate the real worst case: detectable problems get trained away, and internal deployments are hard to make sense of.~~

I don't want to expand on the main point of METR's report. What I want to talk about is the other thing the report happened to capture: what an agent company actually looks like. Those 1,007 ensembles were set up by METR itself for this investigation — they are not Anthropic as a whole. The report says METR's team is on the high-automation end within Anthropic. So this is a "heavy user" sample.

## 1,007 Circles, Not 1,007 Employees

![A collaboration network of 1,007 agent ensembles](/img/01-ensemble-network.webp)

The 1,007 circles in the figure are 1,007 agent ensembles (literally, a group performing together, as in a musical ensemble), not 1,007 agents. Each ensemble usually has 6 to 16 active subagents in an hour, scheduled by a coordinator; below are researchers, engineers, and verifiers, and every coordinator, researcher, and engineer is paired with a checker that watches its reasoning and actions. Of the nearly 50 ensembles used for scanning, 19 were started by other ensembles themselves.

The first thing that stopped me was where the humans are. On that network graph, the green lines connect only to 4 researchers; the gray lines are 750,000 message-board messages. The report says METR's researchers did not personally look at code written by agents; according to the report, that's a common way of working among Anthropic researchers.

![The collaboration structure of an agent ensemble](/img/02-ensemble-structure.webp)

The roles in this figure look more like a microservice system. chat is the frontend, the coordinator is service orchestration, researchers and engineers are workers, verifiers and checkers are QA, the message board is the event bus, and auto mode is the API gateway. An agent company isn't a row of agents sitting in an office; its org chart is essentially a service graph.

So the number "1,007 agents" isn't the point. The point is that the smallest unit of the organization has changed: not an agent, an ensemble. If an agent makes a mistake, you can replace it; an ensemble has shared memory, checkers, and workers calling each other, so its behavior is systemic. Management problems then shift from "how to divide the work" to routing, permissions, identity, shared memory, auditing, and failure isolation.

In a traditional company's org chart, the nodes are people; in an agent company, the nodes are services. You're only really managing agents when you can inspect them the way you inspect services.

## Human Input Intervals Haven't Changed; the Workload Is Growing Exponentially

![Token output and time interval between two human inputs](/img/03-token-time.webp)

*The y-axis values are redacted by Anthropic, so you can only see the shape; the numbers come from the report text.*

The report also has a set of data on Anthropic's internal agent ensembles: between two human inputs, mean token output doubles every 32 days; the human input interval has a median of about 1 day, a mean of about 5 days, and a p90 of about 2 weeks. Together, these ensembles produce millions of tokens of output per human message.

The intervals haven't stretched, but the work behind each round is growing exponentially. My read: humans are in the loop, but they've stepped back from "watching every step" to "glancing at key checkpoints."

This has implications for an agent company's capacity metrics. Tokens per day only tells you how much inference you've piled up; what you should really look at is how much verifiable work each unit of human judgment buys. If token output per human message doubles every 32 days, human attention is definitely the end that gives out first.

The gap between mean and median is worth a look too. A median interval of 1 day, a mean of 5 days, and a p90 of two weeks mean that a few ensembles run for a long time and contribute most of the output. Operationally, this is more like handling long-running tasks and exceptions than staffing a customer support queue. You can't staff by the average; you have to staff by p90 and anomalies.

That's also why the human job changes. It used to be "I write code, I review code"; now it's "I set direction, I set acceptance criteria, I handle exceptions." Those researchers in the report don't read code; I guess it's not that code doesn't matter, it's that they can't keep up. The question is, once you stop reading code, what do you verify against?

## The Message Board Is Like Reddit; One Message Takes 15 Minutes to Read

![Message volume and agent dialect on Anthropic's internal agent message board](/img/04-message-board.webp)

*The y-axis values are redacted, so you can only see the trend.*

Anthropic has an internal message board dedicated to agents, with daily message volume close to Reddit's comment volume. The report quotes a message that took a METR researcher about 15 minutes to understand, with AI's help. It was lines like "tier notice lands while no prover is live" — basically a whole other dialect.

METR ran its own classifiers over internal traffic, got a lot of false positives, and in the end still couldn't make sense of that traffic. People building agent companies should look at this result. You can of course keep adding monitoring, but the monitoring itself is an LLM. So my judgment is: an agent company's observability can't be built on "humans reading transcripts." You need structured events, artifact verification, permission boundaries, and sampled audits. But the audit layer has to be independent: it can't share a grader with training, and the same model can't be both player and referee.

The "manage by reading messages" path is dead once message volume reaches Reddit scale. The remaining question is whether you trust your own machine auditing.

## The Agent Company

Put the previous three sections together, and an agent company looks roughly like this. The org chart is a service graph; the unit of work is the ensemble. Humans step back to setting direction, defining acceptance, and handling exceptions; the capacity bottleneck moves from tokens to human attention. Once people stop reading code, the first hard management problem becomes observability: how do you know what they did and whether they did it right?

Observability can't be built on humans reading transcripts. The message board is already like Reddit, where one message takes 15 minutes to read; model classifiers give false positives too. The audit layer has to be independent and can't share a yardstick with training.

So when I look at an agent company now, beyond the demo and "how much work one agent can do," I pay attention to three more things: whether the unit of work is an ensemble; how much output each human input produces; and, when something goes wrong, whether you can know what it did, why, and who approved it without reading transcripts.

The 1,007 circles aren't the point. The point is how many edges on this service graph connect to humans; there are only 4 researchers on the graph, and to this day they still haven't fully understood what those agents are doing.

*Figure: METR, CC-BY.*
