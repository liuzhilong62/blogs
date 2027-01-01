---
title: "The Components of Agent Memory"
date: 2026-12-21
categories: [Paper Reviews]
tags: ["Translation", "Agent Memory", "Anthropic", "Claude"]
description: "A full translation of Anthropic's engineering post: how Claude uses dreaming to organize memory, build a wiki, and decide what is worth remembering."
---
> Original link: https://www.anthropic.com/research/components-of-agent-memory  
> Translator's note: This is a full translation. It is a November 6, 2026 practical write-up from Anthropic's engineering team. It splits Claude's memory-related structures into four layers: transcripts (session logs), memory notes, memory representations (such as wikis), and injected context (context loaded for each session). Running through the whole article is dreaming: using idle compute between interactions to organize memory in the background. Not all of these concepts originated at Anthropic; logs, notes, and context injection show up in similar designs in many agent harnesses. But this article is very well written, so I recommend it.

![Hero image](/img/hero.webp)

Søren Kierkegaard wrote that life can only be understood backwards, but it must be lived forwards. When designing memory for AI agents, we ran into a similar dilemma. As humans, we store experiences as memories throughout our lives. The hippocampus plays a central role: it captures experiences in the moment, so memories form quickly and are immediately usable. But only some experiences are consolidated into long-term knowledge.

This consolidation seems to happen mostly when our brains aren't processing external input. When we sleep or rest quietly, the hippocampus replays recent experiences. It is thought that this process gradually refines those experiences and integrates them into the neocortex—the part of our brain where most of our "knowledge" is stored.

Agent memory can follow a similar division of labor. A lot of an agent's work ends up in logs or session transcripts. Researchers at Letta and UC Berkeley proposed sleep-time compute, which lets models use idle time between interactions to reorganize existing context. The same idea can be used to organize an agent's memory: reflect on logs, correct mistakes, and generate new notes and representations. This process is usually called dreaming (literally "to dream", Figure 1).

We've found that dreaming is very helpful for building effective memory for Claude. In this article, we describe our understanding of agent memory and introduce several evaluations we used to study it—including the role of dreaming and what each component contributes to memory organization.

![Figure 1](/img/fig1.webp)

**Figure 1**: Claude can use dreaming to organize its memory. It can correct errors, generate notes, build new memory representations, and decide what gets preloaded into future sessions.

## Memory notes

By "agent memory" here, we mean the knowledge Claude learns from experience and keeps across sessions: it may come from interactions with users, or from tasks assigned to it. This knowledge is stored as context that can be read later. It does not include other ways a model learns or manages context, such as changing weights (the internal parameters set during training), in-context learning (knowledge acquired within a single conversation), and context compaction (compaction: Claude writes a summary to replace earlier conversation turns so it can keep working in a new context window).

In the human brain, chemical signals released before, during, or after an experience mark that memory as "important." When we are not processing external information, tagged memories tend to be replayed more often than untagged ones. This process is called replay, and it helps them stabilize and integrate into long-term memory.

Similarly, Claude can flag important events on the spot in session logs so they are easy to find later, and it can also write those events into a memory store, such as a folder of memory notes (Figure 2). But here's the question: how can Claude know something is worth remembering at the moment it happens, before it knows what will happen next?

![Figure 2](/img/fig2.webp)

**Figure 2**: Claude can write notes into memory.

## Memory can be a prediction of future needs

Memory is sometimes a kind of prediction. When an agent writes down a rule, it is making a prediction: the pattern it describes will be needed again. Writing down a verified fact, for example, predicts that an agent in some future session will use it directly without checking again. Over time, Claude has gotten much better at making these kinds of predictions.

Take a task from the continual learning benchmark (CL-Bench) 1.0. This benchmark tests whether an agent can use memory to complete long-horizon tasks. One task asks Claude to answer a series of questions by querying databases. After Claude gives an answer, it is told the correct answer; it can write a memory to help answer later questions.

Here, memory can support a learning loop. If Claude answers wrong, it can record the failure, guess what went wrong, test those guesses, and turn the conclusion into a rule for answering later questions.

We ran this CL-Bench 1.0 task with Claude Managed Agents. Each question starts a new session. The only exception is the memory directory: it persists across sessions, and Claude can read files from it.

Different models build the learning loop to different degrees. Claude Sonnet 4.6 only gets as far as "guessing why the answer was wrong." Its memory directory holds scattered files, each listing a few unverified guesses.

![Figure 3](/img/fig3.webp)

**Figure 3**: The CL-Bench database task, comparing each model with memory against a stateless baseline.

Claude Opus 4.7 merges notes into a reference document and starts marking which facts have been checked and which are still unconfirmed. Claude Sonnet 5 waits for the grader to check, then marks each answer as confirmed; when an answer is wrong, it writes down a correction.

Claude Opus 5 is the first to close the loop. Most entries it writes include: a rule (and how it confirmed the rule holds), answers to earlier questions, and the pitfalls it hit along the way plus explicit warnings (Figure 3).

Claude Opus 5.5 and Claude Sonnet 5.5 also close the loop: they use memory to store verified rules and tell their future selves how to answer better. With memory, both score about the same as Opus 5; their no-memory baselines are just slightly higher.

## Claude has learned to judge what is worth remembering

We also had Claude play Pokémon Red to test its judgment about what should go into memory. The game requires the model to find its own way through a complex, long-horizon task. At the start of each run, we give each model a memory folder containing memory files it can read and write while playing (Figure 4).

We compared the memory folders of Claude Sonnet 3.7 and Claude Fable 5 at about 10,000 steps into one run each. One key difference was that each model judged what was worth remembering differently. Sonnet 3.7 assumed anything might be useful and wrote to memory indiscriminately. Its memory folder was like a running log: every battle fought, every item picked up, and every non-player character met often got a separate file. In the end, it wrote 413 memory files in 225 folders and earned only one badge (badges mark a player's progress in the game).

By contrast, Fable 5 wrote only 9 files across 2 folders, plus a top-level file, global.md, and earned 4 badges.

![Figure 4](/img/fig4.webp)

**Figure 4**: Sonnet 3.7's and Fable 5's memory directories while Claude plays Pokémon.

Sonnet 3.7's problem was that Pokémon's game state keeps changing, so its detailed record quickly went stale. As the game went on, Claude had to spend more time and resources digging through memory instead of playing. Around step 10,000, for example, Sonnet 3.7 started building a fourth "main" memory folder. Over the next 17 steps, it created 6 files and deleted 9, without making a single move in the game.

Fable 5 used memory to record things the game doesn't tell it directly. Some of what Sonnet 3.7 put into memory—how much money the player has, where the player is on the map—is visible on screen every turn, so saving it is redundant. By contrast, strategy, plans, and verified rules exist only if Claude works them out itself; if it doesn't write them down, they disappear.

Fable 5 organized its memory along these lines. global.md works as a dashboard: the current goal, a gym-battle plan written in advance (gyms are the challenges that earn badges), and the model's own rules for using memory all live there. The locations folder holds directions for specific routes, and the gameplay folder holds the game strategies it worked out. After 7 Poké Balls in a row failed to catch a Magikarp (one of the easiest Pokémon to catch), for example, Claude wrote: "If more than 3 balls fail in a row, change the timing (press 'wait' a few more times between menu steps)—I caught it right away after doing that."

Fable 5's memory folder was much smaller, yet it got further in the game. Opus 5.5 was similar: it maintained only a small folder recording the current goal and next step, revised it as it played, and finished the game.

## Guiding Claude to write memories

We found that telling Claude what memory is for is enough; we don't need to teach it how to use memory. On CL-Bench, we only told it that "there's a memory folder you can use." With just this one general hint, Opus 4.7 and Opus 5 started using memory, and their scores improved noticeably (Figure 3).

We also tried giving the model specific rules about what to write to memory, adding one rule at a time. We compared how much memory helped the model with that rule versus without it. When we set the rule to "only record failures," Opus 5 and Opus 4.7 lost most of the gain they got from memory (Figure 5, right). For stronger models, letting them judge for themselves what is worth remembering works better than fixing the rules in advance; rules can actually hold them back.

![Figure 5](/img/fig5.webp)

**Figure 5**: Left: Sonnet 4.6 on the CL-Bench database task, with and without a hint guiding it to use memory. Right: how much each model's gain from memory changed after being told to "only record failures."

We also found that hints help older models the most. For example, Sonnet 4.6 often doesn't read the files in its memory directory, or verify its guesses about why an answer was wrong. In that case, simply telling it to "read the memory files before answering, then explicitly verify your guesses" nearly doubled its benchmark score (Figure 5, left). Sonnet 5 does this without being told: 9 times out of 10, it read memory on its own before answering. By comparison, Sonnet 4.6 did so less than half the time.

For frontier Claude models, we usually give just one simple instruction: write memory notes when the user asks, or when something is clearly worth remembering; the judgment is left to Claude.

## Dreaming can correct memory

Claude writes memories in a session based on its own judgment. A note can be wrong from the start, or drift as the environment changes; later sessions read it and take it at face value. Dreaming lets Claude check notes against the original session transcripts (Figure 6). We saw a positive example when Claude played Pokémon with Managed Agents: its memory directory was provided as a mounted directory.

![Figure 6](/img/fig6.webp)

**Figure 6**: Dreaming can correct errors in memory.

At one point in the game, the player has to cross Mt. Moon: a cave with its entrance on the west side of the map and its exit on the east. Near the entrance is a trap: a one-way ledge that sends you back the way you came if you step down, with no visible way to climb back up. Claude used the PokéCenter at the foot of the mountain, near the entrance, as a landmark. Whether it stepped down the ledge depended on which side of the mountain it thought the PokéCenter was on.

Once, Claude got it wrong and wrote that the PokéCenter was on the east side. It walked out of the PokéCenter, said "Mt. Moon is behind me now," and changed its note to "Mt. Moon: complete." It wasn't. A few moves later, it walked past the ledge and fell back onto the path it came from (Figure 7). The navigation tool didn't show the fall, so Claude concluded "I went too far west" and still thought it had been on the right side. It hadn't.

![Figure 7](/img/fig7.webp)

**Figure 7**: One corrected memory note changed the outcome in Pokémon. With the uncorrected note, Claude said "Mt. Moon is behind me now" and headed for the next city, only to end up back on the route it came from. After dreaming corrected the note, it said "Now I need to find the Mt. Moon entrance and go back in," then returned to the cave.

Then we tested whether dreaming could help it avoid this trap. We ran dreaming over the memory folder that had the wrong PokéCenter location: Claude compared the notes with the session transcript, found the error, and rewrote them. With the session transcript, Claude had a primary source to check memory against. After the correction, Claude went straight back to Mt. Moon and eventually reached Cerulean City.

Running with the uncorrected notes, Claude fell back onto the same path three times. After the third failure, it seemed ready to give up and wrote, "I'm not going to go around again, stop." An automated reply we had set up told it to continue. So it kept walking, all the way back to Pewter City in front of the mountain, wanting to heal and restock there. By the end of the run, Claude still hadn't reached Cerulean City.

![Figure 8](/img/fig8.webp)

**Figure 8**: Dreaming corrected the memory, and Claude returned to the cave and reached the next city. The run with the uncorrected note (the "original memory") never got past the mountain, and neither did the run without memory.

## Dreaming can build new memory representations

With dreaming, Claude can also build representations for "navigating" memory (Figure 9). One of these is a wiki: a set of pages that Claude writes and maintains itself, gathering knowledge on a topic and linking to other notes. These links act like a map, helping it search through memory and locate things quickly when needed.

![Figure 9](/img/fig9.webp)

**Figure 9**: Dreaming can build memory representations.

Representations like a wiki can help Claude find its way through a growing knowledge base. We used an internal document corpus to test the value of a wiki. The corpus comes from Stainless, a software company we acquired in May, and contains about 350,000 files and 420 million tokens. We wrote 25 questions about this corpus and gave Claude a search tool. We also had it use dreaming to build a wiki over these files. Across 128 sessions, we had an Opus 5 agent go through files, write or edit linked wiki pages, merge duplicate content, and check claims against the original sources.

Each session continued from where the previous one left off, coordinated through a shared log. As dreaming grew from 2 sessions to 128, the score on these 25 questions against the rubric rose from 13% to 48% (Figure 10).

![Figure 10](/img/fig10.webp)

**Figure 10**: Center: Claude's score on 25 questions about a company's document corpus while building a wiki across successive sessions. Left and right: an example wiki after 2 and 128 sessions, respectively; each dot is a page, and lines connect linked pages.

Claude built the wiki bit by bit. It started with an initial wiki; later rounds of dreaming added, edited, and deleted. In the early rounds, its knowledge was like a new employee's: a wiki alone could answer only so many questions. The more rounds of dreaming, the richer the knowledge map, and the more it looked like a veteran employee. In our tests, we found that the wiki was most useful when paired with a search tool. With search and wiki together, the combined score rose from 54% to 61% as the wiki grew; with only a search tool, it was 53%. Answering with only the wiki, the best score was 48%. Search plus wiki also saved about 20,000 tokens per question.

We also wanted to know which tasks really benefit from a wiki. For that, we used the Harvey LAB benchmark and a set of documents about an acquisition. The benchmark gives Claude a set of documents and asks it to write a legal summary based on their content; it then scores the summary against a rubric. These evaluations weren't as fun as playing Pokémon, but they gave us documents in a wide range of styles to build wikis from.

We had Claude build wikis from these documents, then answer acquisition questions or generate legal summaries (the LAB benchmark) either from the wiki or by searching the files directly. One test had 24 questions about an acquisition (Figure 11, left); more than half required finding information across several documents, and many required it to make judgments or do arithmetic. On these items (the red and orange lines), checking the wiki scored 87%, versus 73% for searching only the files.

![Figure 11](/img/fig11.webp)

**Figure 11**: Each panel lists the scored items on the left and the source documents needed to satisfy each on the right. Left: 24 questions about an acquisition, most of which can be answered by consulting public documents. More than half of the criteria require combining information from multiple documents. Right: a LAB task where the wiki had no clear benefit. Most criteria can be met with a single document.

There were also times when it wasn't very useful. In one LAB task (Figure 11, right), most of the summary's scoring points could be found by searching a single document, and the wiki was no clear improvement over search. In another LAB task, the wiki grew larger than the original documents (Figure 12). Borges has a one-minute short story, "On Exactitude in Science," in which mapmakers draw a map the size of the empire; Claude's wiki here was about as detailed as the original documents, which is to say it abstracted nothing.

![Figure 12](/img/fig12.webp)

**Figure 12**: The wiki grew larger than the original files.

## Dreaming can promote notes to the top of the memory hierarchy

Dreaming can also push notes to the top of the memory hierarchy, where the agent harness can preload them into Claude's context at the start of each session (Figure 13). That way Claude doesn't have to search, or even know there is anything to search.

Lifting memory into a new session (a form of context injection) takes care. Injected memory takes up tokens, and one wrong note can get carried into every session. And loading a note doesn't guarantee Claude will follow it: in our docs for Claude Code, we specifically warn that the longer the instruction file, the less the model follows it. So the top layer has to stay small, and that's a big part of what dreaming does here: move details down and leave only links.

Claude Code's auto memory controls the injection layer the same way, with Claude maintaining it in the session. Claude doesn't stuff all of auto memory into every session's context window; it loads only the first 200 lines, or the first 25 KB, of MEMORY.md. This header is an index that tells Claude what it knows and where to look.

![Figure 13](/img/fig13.webp)

**Figure 13**: Dreaming can write to the top of the memory hierarchy. Injected context is loaded into every session, while the lower layers are read or searched when Claude needs them.

## Dreaming can organize memory around specific goals

Dreaming can also shape how memory grows. For assistants like Claude Duet, memory that revolves around the person it is helping is often more useful; dreaming can also build memory around a specific goal. Instructions that guide how memory grows vary by task; they tell Claude which information really matters.

Take a LAB task that simulates a company acquisition: it gives a set of contracts, and the summary is scored on whether the contract clauses are written correctly. At first, we gave only basic instructions for generating a wiki, without saying how the wiki should be used. The key to this task was the contract clauses. While building the wiki, several agents wrote at the same time to a shared contract-clause table (Figure 14, left).

![Figure 14](/img/fig14.webp)

**Figure 14**: How many scored contract facts made it into the wiki before and after the instructions changed. Left: several agents wrote to the same shared page, and 41 of 57 facts were retained. Right: each contract was handled by one agent, which wrote its own page and quoted the clauses verbatim; all 57 facts were retained.

The result was a wiki that missed key facts. We scored a summary written from this wiki, and only 41 of 57 facts made it in (72%). Looking back at what went wrong, we found that the shared table summarized the contract clauses poorly and dropped some outright, because agents overwrote each other's writes.

Contract clauses were the most important part of this wiki, but the instructions didn't say so. To find better instructions, we ran a loop: Claude reflected on the failure, proposed instruction changes, and rebuilt the wiki. This loop let Claude discover for itself how important contract clauses were, so it changed the instructions for building the wiki. After the change, each contract had its own page in the wiki, written by one agent, with clauses quoted verbatim and no longer collected in a shared table. Scoring the summary written from this wiki again, 100% of the rubric was met, up from 72%.

## Dreaming can fill in gaps left by sessions

When Claude writes memory notes, it can see only the context of the current session. Dreaming can search across multiple sessions, find common patterns, and correct common errors. When building wikis for the LAB benchmark (such as Figure 14), Claude sometimes linked to pages that hadn't been created yet. A second round of dreaming filled in many of the empty links. In one task (Figure 15), dreaming found 9 links pointing to missing pages and redirected them to existing pages for the same documents. It also added three pages, including an index, making the wiki more complete.

![Figure 15](/img/fig15.webp)

**Figure 15**: The wiki before and after the second round of dreaming.

## Looking back, looking forward

There are still many unanswered questions about how to design memory systems for agents. One is: when should Claude write memory? While doing a task, Claude can write memory to a store (folders, files, or a database all work), capturing important things on the spot so they are immediately available in later rounds or sessions. But taking notes on the spot inevitably pulls Claude's attention away from the main task. By contrast, dreaming can push memory writing into the background, but its output may not be immediately usable by Claude.

Another is: how to keep memory reliably up to date. Claude can guess wrong, or write a rule into memory that was wrong from the start. When the environment changes, memory can also drift and become useless. Dreaming is one way to fix errors (Figure 8), but it costs compute. Having Claude constantly check all of its memory may not be realistic. A more practical approach might be to focus dreaming on information that changes easily, or to tune its rhythm carefully (for example, based on how often a memory is accessed).

Treating session transcript search as the foundation of Claude's memory also makes sense. Combining representations (such as a wiki) with search (Figure 10) is sometimes very effective. But maintaining these representations costs compute, and we also have to make sure they don't accumulate errors or hallucinations.

Claude's ability to judge what is worth remembering has gotten stronger, but no model can say for sure what will happen next. Dreaming gives it a chance to look back: spend compute organizing memory and correcting errors, and maintain the representations that make it easier for later sessions to find memories. The stronger Claude gets, the more its memory system will change along with it; there is still a lot for us to learn about how to design Claude's memory system.
