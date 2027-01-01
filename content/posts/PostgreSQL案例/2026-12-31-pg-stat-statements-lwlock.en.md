---
title: "Case Study: LWLock: pg_stat_statements Causes Database Hang"
date: 2026-12-31
categories: [PostgreSQL Cases]
description: "A PostgreSQL health-check hang investigation: pg_stat_statements text grew to 9 GB, viewing the stats and inserting new SQL entries contended on the LWLock, and the first select 1 waited seconds."
---
## Symptoms

select 1 blocked on the PG database, with wait event pg_stat_statements. Active sessions spiked; after a few minutes of blocking, the database recovered on its own.

We captured the scene: one pid held the LWLock pg_stat_statements in LW_EXCLUSIVE mode, and from its SQL text it was just an ordinary business query. We also found the pgss file on disk was 9 GB.

## How pg_stat_statements Works


- The pg_stat_statements extension tracks how many times each kind of SQL in the database ran, how long it took, how many data blocks it read and wrote, and so on, for performance analysis.
- It has to be loaded at database startup, because the stats live in memory shared by all sessions, and every session accumulates into the same counters.
- SQL with the same structure is merged into one entry: constants such as numbers and strings in the statement are replaced with parameter placeholders. Two queries that differ only in a filter value count as the same SQL; a different table name or a different statement structure counts as a different SQL.
- **Each entry in memory stores only the counters, the SQL's identifier, and where the SQL text sits in the on-disk file — not the SQL text itself.** Memory is fixed at startup from the configured maximum entry count and cannot grow at runtime.
- **SQL text is all kept in one temporary text file under the data directory. The first time a SQL shows up, its text is appended to the end of the file; later executions of the same SQL only update the in-memory counters and never touch the file again.**
- All sessions and background queries share the same global lock. Normal statement execution only needs a brief shared-mode lock to read and update counters, so they don't block each other. But there are **two cases that need the lock exclusively: a brand-new SQL that has never been seen before, which has to insert a row into the in-memory stats table; and a reset.**
- When the stats table fills up, entries are scored by execution count with time decay, and the few lowest-scoring entries are evicted to make room for new SQL. The text of an evicted SQL is not deleted from disk right away; it just becomes unreferenced and keeps taking up space.
- The text file on disk only grows and never shrinks. To keep space under control, **the extension watches the file size: once the file has bloated past a threshold, the next time a new SQL appears it reads the whole file, rewrites only the text that is still live, and truncates the file. That step takes time proportional to the file size, and it runs while holding the exclusive lock.**
- The stats view walks every entry and builds the entire result set at once; the outer filtering and sorting only run after all the data has been produced. **The default mode that shows SQL text also reads the entire text file and copies each entry's text. The whole process holds the shared lock, so anyone trying to insert a new entry or reset gets blocked.**
- A reset deletes all in-memory stats entries and empties the text file once every entry is gone. After a reset, SQL that was seen before is treated as new the next time it executes, so its text is written again and its entry rebuilt.
- On a clean shutdown, the extension writes the in-memory stats plus SQL text to a separate persistence file; on the next startup it reads that back and then deletes the persistence file. A crash or a hard kill saves nothing, and the stats start from zero after restart.
- **The performance overhead comes mainly from two places: every session contending for the same global lock; and long exclusive-lock holds when a table-full eviction or a text-file rewrite happens, during which other statements queue up. The larger the SQL text file, the more often new SQL shows up, the more often resets happen, and the more often the view is queried, the more likely waits become.**


## pgconfeu2026's sharp take on pg_stat_statements
![pgconfeu2026: huge numbers of unique SQL statements lead to exclusive LWLock](/img/pgss-pgconfeu-1.webp)
![pgconfeu2026: huge SQL text triggers full-file GC and view scans](/img/pgss-pgconfeu-2.webp)
## GC Trigger Conditions

```text
   1) extent  >=  512 bytes × pgss_max         // the file can't be too small
   2) extent  >=  mean_query_len × pgss_max × 2   // there must be ≥50% "bloat"
```

Neither condition holds → return false, no GC.
Both hold → return true, and we enter gc_qtexts() inside the exclusive lock to rewrite the file.

What this means:

- Condition 1: the file must reach the floor of 512 bytes per entry, so small files don't get GC'd for nothing.
- Condition 2: the current file size extent is already ≥ 2× the ideal footprint (average text length × entry count), which proves ≥50% of the file is orphaned space (dead text left behind by evicted entries). Only then is compaction worth doing.
- The comment says straight out that mean_query_len is maintained to prevent thrashing: as long as most SQL is large text (no bloat), GC won't keep running.

> For example, with pgss_max=5000 and an average text length of 200 bytes, the ideal size is about 1 MB; GC only triggers once the file reaches ≥2 MB and ≥2.4 MB (512×5000).

**Put simply: even when the entry table is full, cleanup doesn't run on demand. Cleanup exists to deal with holes in the file; it only runs once there are enough holes. That's the GC.**

## Does Tuning track_activity_query_size Help?

track_activity_query_size only affects pg_stat_activity.query. It has nothing to do with the pg_stat_statements text file pgss_query_texts.stat.

These are two independent mechanisms: they store different things in different storage:
| Item | pg_stat_activity.query | pg_stat_statements text file |
| --- | --- | --- |
| What it stores | Raw text of the SQL currently executing | Normalized text of each kind of SQL that has executed |
| Where it lives | Local memory of each backend process (in-process ring buffer) | Disk file in the shared directory: pg_stat_tmp/pgss_query_texts.stat |
| Size control | track_activity_query_size (default 1024 bytes) | No upper limit; grows by appending and is reclaimed by gc_qtexts |
| Text form | Raw SQL (literals as written) | Normalized $1/$2... version |
| Effect of raising it | More memory per connection (connections × size), possibly GBs | Completely unrelated |
| Effect of lowering it | Long SQL is truncated in display; execution and stats are unaffected | Completely unrelated |

So:

- Tuning track_activity_query_size only changes how much of the current statement you can see in pg_stat_activity; it doesn't make pgss_query_texts.stat bigger or smaller, and it doesn't change how the pgss LWLock behaves.
- Conversely, the pgss file stores normalized text (constants already replaced with $n), so it's shorter than the raw SQL to begin with. Its size is determined by the number of distinct SQL structures + average text length + whether GC keeps up — not by whether you can see the full original text in pg_stat_activity.

The only crossover case worth noting: if you suspect a slow query is being truncated and want to raise track_activity_query_size to capture the full text, that's the right call and it helps troubleshooting. But what it fixes is an observability blind spot, not the pgss wait event itself.

## Testing
### A. How to Produce a GB-Scale pgss_query_texts.stat
Easy to simulate.
10,000 distinct 400 KB `EXPLAIN (FORMAT JSON) SELECT '<payload>'` statements grew the text file from 8.6 KB to 4 GB in 53.6 s.
What does SQL text that big mean? Say a 10 GB pgss file with 10k queries (`pg_stat_statements.max` defaults to 5k; this database was raised to 10k): that's roughly 1 MB per statement on average.
A copy of Romance of the Three Kingdoms is under 2 MB, so every SQL text is half of the book. Writing it in two volumes, are we?

### B. Reproducing Concurrent LWLock/pg_stat_statements Waits

Monitoring `select * from pg_stat_statements limit 1;（showtext=true）`: 3.8–5.6 s per call (all 24 iterations).
pstack caught the monitoring query's own stack:

```text
pg_stat_statements_internal(showtext=true):1654 → qtext_load_file:2164 → __read_nocancel, i.e. rereading the entire 4 GB text file while holding the SHARED lock (source lines 1633-1661: with a concurrent writer present, a reload under SHARED cannot be avoided).
```
At the same time, newly arriving SQL queued up in droves: wait_event=pg_stat_statements was sampled 134 times (wait_event_type=LWLock 135 times), longest wait 2.674 s. A new queryid has to upgrade from SHARED to EXCLUSIVE to create an entry, and the monitoring query's whole-file read blocked it.
### C. Typing select 1 by Hand: Slow First Time, Milliseconds After

After 11 rounds of table-full evictions (each round, entry_dealloc evicts 5% ≈ 500 entries), the first select 1 on the fresh database probe04 took 3.436 s, with the text file going 4,000,632,338 → 0; the second select 1 on the same database took 0.000 s (another psql rerun: 2.758 s → 0, second run 0.011 s).
Two pstack snapshots (pid 244349):

```text
1.888s: __read_nocancel ← qtext_load_file:2164 ← gc_qtexts:2287 ← pgss_store:1372 ← pgss_post_parse_analyze:890 ← parse_analyze ← exec_simple_query "select 1;"
3.449s: unlink ← gc_qtexts:2412 ← pgss_store:1372 ← … (the same select 1)
```
Mechanism: **select 1 was a brand-new queryid in this database. After the 11th eviction round, need_gc_qtexts()'s extent >= mean_query_len*max*2 condition flipped to true, so the new-entry path ran gc_qtexts inside the EXCLUSIVE lock: qtext_load_file tried to read in the whole 4 GB (failed and returned NULL) → the gc_fail branch set query_len=-1 for every entry's text, unlinked the text file and recreated it empty, extent=0. The whole process holds EXCLUSIVE and stalls every request; the second select 1 already has an entry, so it only takes the SHARED lookup + counter path and returns directly — hence milliseconds.**

## Analyzing the pgss File from the Scene
(Analyzed by AI. Of course the original file was too large to open — and even if it opened, I'd still have AI analyze it~)
Here's the SQL length distribution histogram from the 9G pgss file:
| Length Range | Records | Share | Notes |
| --- | --- | --- | --- |
| 0–64 B | 370 | 3.9% | BEGIN/COMMIT/small DDL (no constants → not normalized; normal) |
| 64–256 B | 1262 | 13.1% | Small statements |
| 256 B–1 KB | 4113 | 42.8% | Medium statements (the vast majority already normalized) |
| 1–4 KB | 1549 | 16.1% | Larger statements (mostly normalized) |
| 4–16 KB | 492 | 5.1% | Statements near the normalization limit |
| 16–64 KB | 521 | 5.4% | |
| 1 MB – ∞ | 1163 | 12.1% | ★ These ate almost all of the 9.7 GB |
SQL over 1 MB takes up almost the whole file, so the problem is mainly MB-scale SQL text.
A few takeaways from the analysis:
 - One SQL text is 15 MB, which is too big. It should be optimized via batching, bind variables, or other write approaches
 - On other platforms, `EXPLAIN ` and `EXPLAIN (json)` triple a large SQL

## Solutions

Short-term:
Run `pg_stat_statements_reset()` during off-peak hours.

Long-term:
- Parameterize or remove MB-scale dynamic INSERTs on the application side (most important)
- Tune the pg_stat_statements parameters:
```conf
pg_stat_statements.track_utility =false  ## don't record explain
pg_stat_statements.max = 3000
pg_stat_statements.track = top
```

## One Last Thing
So who wrote that 15 MB SQL text?
AI did.


## References

https://www.postgresql.eu/events/pgconfeu2026/sessions/session/8552/slides/954/pg_stat_statements_v14_pgeu_community_events.pdf
https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-rpg-lwlockpgstat.html
