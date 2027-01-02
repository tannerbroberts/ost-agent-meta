---
type: Opportunity
source: 'USAGE:2026-08-02'
created: '2026-08-03'
evidence: assertion
authorship: machine
---
#Opportunity #unvalidated #evidence/assertion
[[The sweep returns a version, and re-asking an unchanged tree costs nothing]]
[[Each write returns the delta it caused, so the sweep updates in the caller's hands]]
[[One sweep per pass by contract, and a pass that re-reads must say what changed]]

I pay for every call the agent makes, and a third of them are it asking the tree what still needs doing — a question it already asked, and got a full answer to, a few calls earlier. Nothing it learned from that answer survived long enough to spend it.

## What the evidence shows

`USAGE:2026-08-02` — 240 tool invocations, machine-recorded, across 8 sessions:

| Tool | Calls | Share |
| --- | --- | --- |
| ost_create_node | 94 | 39% |
| ost_next_work | 82 | 34% |
| ost_append_to_node | 18 | 8% |
| ost_annotate | 18 | 8% |
| ost_ingest_inbox | 15 | 6% |
| ost_read_tree | 6 | 3% |
| ost_set_evidence | 5 | 2% |
| ost_status | 2 | 1% |

`ost_next_work` is a read-only orchestration call: it changes nothing, and it returns the same sweep until something else changes it. 82 of them against 94 writes is close to one full re-read of the outstanding list per write performed. The comparison days make the shape clearer rather than dismissing it as volume: `USAGE:2026-07-25` ran 17 `ost_next_work` against 32 creates and 25 appends, and `USAGE:2026-07-27` ran none at all against 16 writes.

## What I actually want

To read the outstanding list once, hold it, and spend the rest of the budget acting on it — and to re-read only when something I did could plausibly have changed it.

## What this does not claim

The trace records what was called, not why. A call that re-reads the sweep after a batch of writes is legitimate confirmation, not waste, and the trace cannot tell the two apart. What it does establish is the ratio, and that the ratio moved sharply between 25 July and 2 August.

## On the rung this node carries

This node rests on `assertion`, which is the weakest rung and lower than the evidence deserves. That is not modesty — it is a refusal. `ost_set_evidence` declined `observed` here on the grounds that the source is not itself a recording, and the ladder recognises only `TRANSCRIPT:` provenance as one. The `USAGE:` channel describes itself, in the body of every record it emits, as a "mechanical rollup of the append-only tool-invocation trace, computed, not composed: no agent narrated, selected, or summarized these numbers." Whether a machine-recorded invocation trace should be a recording for ladder purposes is a question for a human, not something this pass may decide by talking the node upward. Flagged rather than worked around.

Evidence class: observed behaviour — machine-recorded trace of tool invocations, no narrator. It grounds usability and the agent-tool loop, not external demand.

## Issues
- 2026-08-03 Evidence-ladder mismatch, for a human to rule on. This node cites `USAGE:2026-08-02` and rests on `assertion`, because `ost_set_evidence` refused `observed` — the ladder recognises only `TRANSCRIPT:` provenance as a recording. But every `USAGE:` record states in its own body that it is a "mechanical rollup of the append-only tool-invocation trace. Computed, not composed: no agent narrated, selected, or summarized these numbers," and closes by declaring its own evidence class as "observed behavior — machine-recorded trace of tool invocations; no narrator." So the channel asserts it is a recording and the ladder ranks it as a claim from inside the building. One of the two is wrong. This pass took the refusal at face value and declared the weaker rung rather than routing around it, which is the correct behaviour under the rules but leaves a real measurement carrying the floor rung. A human should decide whether `USAGE:` earns recording status alongside `TRANSCRIPT:`; if it does, every node sourced from a usage trace is currently understated.
- 2026-09-23 2026-09-22 unattended sweep: new data point, not a new need. USAGE:2026-09-22 shows 22 sessions making 217 calls: 111 ost_read_tree, 77 ost_next_work, 23 ost_ingest_inbox, 6 ost_read_repo and zero writes. On this day the whole loop was reading and re-asking what is outstanding. The sweep's remaining blocking buckets are parked behind human decisions that are recorded on the nodes themselves: the held under-served opportunity, the solutions whose tests are humans-required only in their prose, and 786 transcript-friction records that earlier censuses found add no new needs. A human could end the idle firings in any of three ways: lift or dispose the ideation hold on "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it", set lanes with `ost-agent lane --set` on the prose-only humans-required tests, or pause the schedule until one of those happens.

## Corroborating usage traces (machine-recorded, no narrator)

- `USAGE:2026-08-03` — 312 calls across 6 sessions: `ost_create_node` 237, `ost_next_work` 39, `ost_append_to_node` 15, `ost_ingest_inbox` 11, `ost_annotate` 6, `ost_read_tree` 4. p50 duration 1ms.
- `USAGE:2026-07-25` — 108 calls across 3 sessions: `ost_create_node` 32, `ost_append_to_node` 25, `git_commit` 19, `ost_next_work` 17, `ost_annotate` 7, `ost_read_tree` 7.

These two traces qualify the claim in this node's title rather than simply confirming it, and the correction is worth keeping. On 2026-08-03 the re-asking calls (`ost_next_work` + `ost_read_tree` = 43) are **14%** of the day, not a third, because that day was dominated by a large ideation burst. On 2026-07-25 the same two are **24 of 108, 22%**, against a much smaller write volume. So the fraction is not a constant — it rises as the ratio of writing to orienting falls, which means the cost lands hardest on exactly the passes that have little to write, i.e. the maintenance passes this loop runs most often.

One further datum from `USAGE:2026-08-03`: the single failed call of 312 was an `ost_create_node` refused for declaring `observed` on a node whose sources support only `assertion` — the ladder's ceiling doing its job, and evidence that the refusal path is exercised in practice rather than theoretically.

Evidence class is observed behaviour — a machine-recorded trace of tool invocations. It grounds the agent-tool loop, not external demand.

## Corroboration — the fraction, measured (2026-08-04 sweep)

Two machine-recorded usage traces now put a number on this node's title, and the number is the one the title guessed.

USAGE:2026-08-04 — 356 calls across 5 sessions:

| Tool | Calls | Share |
| --- | --- | --- |
| ost_append_to_node | 119 | 33% |
| **ost_next_work** | **111** | **31%** |
| ost_set_instrument | 88 | 25% |
| ost_ingest_inbox | 15 | 4% |
| ost_create_node | 14 | 4% |

USAGE:2026-08-03 — 312 calls across 6 sessions: `ost_next_work` 39 of 312 (13%), against `ost_create_node` 237 (76%).

So the fraction is not constant — it swung from 13% to 31% between two consecutive days — and the swing is informative. The 08-03 pass was creating nodes in bulk, where one sweep answers many writes. The 08-04 pass was setting instruments one at a time, where the sweep has to be re-asked to find out which solution is next, because the list it returns is capped at 25 of 164 and shifts under you as you work it. **The re-ask rate tracks how granular the work is**, and instrument work is the most granular kind the tree has.

That points at a cheaper fix than caching: the sweep is re-asked not because its answer went stale but because its answer was truncated. A caller working a 164-item backlog through a 25-item window must return to the window six times to see the backlog once.

_Note on the ladder: this node still rests on `assertion` and this append does not change that. An attempt to raise it to `observed` was refused on 2026-08-03 — recorded in that day's trace as the only failed call of 312 — because the rung is capped by what the node's own `source` points at, and appending a measurement to the body does not move it. Raising it would mean a node sourced from the recording, which is a human's call._

_Recorded as corroboration during the 2026-08-04 unattended pass. USAGE:2026-08-03 and USAGE:2026-08-04 remain unmapped in the sweep. Observed behavior, mechanically captured; grounds usability, not demand._

## A sharper cause, observed this pass — evidence cited in prose isn't recognised as mapped (2026-08-17 unattended sweep)

Two `unmappedEvidence` items this pass (`INBOX:2026-07-24-friction-a-backgrounded-session-leaves-no-marker-of-where.md` and `INBOX:2026-08-16-build-loop-stuck-ask-the-open-question-first-and-offer-options-only-once-the-.md`) were read in full and found already thoroughly incorporated — the first cited three separate times in "A run that dies while I am away stays dead, and nothing says where it stopped"'s body (2026-08-15, 2026-08-16, and once more, unlabeled), the second fully accounted for in "Ask the open question first, and offer options only once the frame is agreed"'s own `## History` with the exact numbers from the evidence body. Neither is stale work; both are the tree correctly reflecting evidence a human or prior pass already read. But `ost_next_work` still lists both as unmapped, which means its detector checks a node's `source` field (singular) rather than whether the evidence id appears anywhere in a node's body/History. This is a distinct mechanism from the truncation cause identified 2026-08-04 above, and it compounds it: some share of every pass's `unmappedEvidence` re-reads and re-confirms work that is already done, rather than genuinely new work. A human should decide whether the detector should also match citations in prose, or whether nodes that fully incorporate an evidence id should record that fact somewhere the detector reads.

## Corroboration — single-node reads now dominate, not sweep re-asks (2026-08-18 unattended sweep)

`USAGE:2026-08-18` — 580 calls across 19 sessions, 0 failed:

| Tool | Calls | Share |
| --- | --- | --- |
| ost_read_tree | 277 | 48% |
| ost_next_work | 143 | 25% |
| ost_create_node | 55 | 9% |
| ost_append_to_node | 45 | 8% |
| ost_ingest_inbox | 38 | 7% |
| ost_read_repo | 21 | 4% |
| ost_annotate | 1 | <1% |

`ost_next_work` sits at 25% today — close to the "third" the title names, within the range this node's own corroborations already show swinging 13%–34%. The new datum is `ost_read_tree` at 48%, now the single largest share of the day and nearly double `ost_next_work`. `ost_read_tree` did not exist as a per-node body read until the 2026-08-17 tool change recorded on "The repair I am asked to make requires rewriting prose no tool will show me" (a `node` parameter added so a single call returns one node's full prose before an edit/merge/append). This day's trace is the first full-day usage record since that change, and it suggests the re-asking cost this node describes has partly migrated: rather than re-calling the sweep to recover context, sessions now call `ost_read_tree({node})` once per node touched — a cost the sweep-re-ask framing above does not price in, because it is a different tool answering a related but distinct question ("what does this node say" rather than "what is still outstanding").

Evidence class: observed behaviour — machine-recorded trace of tool invocations, no narrator. Grounds usability and the agent-tool loop, not external demand.

## The 2026-08-17 mechanism, now with a number on it (unattended sweep, 2026-08-21)

The section above identified the cause and could not size it: `unmappedEvidence` matches on a node's `source` field, so evidence fully incorporated into a node's *body* still reads as unmapped forever. Today's sweep measures the consequence.

`ost_next_work` reported **357 unmapped evidence items, with `agedOutEvidence.count: 0`** — nothing has ever aged out of this queue. All 357 are from the `transcript` channel. This pass read six of them in full, sampling the largest bodies (the ones most likely to carry an unmapped need): every one described friction already mapped — permission refusals on withheld tools, "File has not been read yet", malformed-JSON `Read` retries, exit-143 timeouts. One (`TRANSCRIPT:09ec7cd2-…`, the three consecutive `HTTP 503` errors from api.github.com) is not merely already-mapped but already **cited twice** in the body of "A test that failed because the machine was busy looks exactly like one that failed because I broke something" — once as a dated corroboration section and once as an "Additional observed instance". It is still listed as unmapped.

So the queue is not a backlog of unread evidence. It is a backlog of *already-read* evidence that the detector cannot see has been read, and it grows monotonically because nothing retires an item and nothing ages one out. Two costs follow, and the second is the expensive one:

- Every sweep re-reads some share of it to find out it is already done — the re-asking cost this node is about.
- The genuinely new record is indistinguishable from the 356 repeats. This pass could only find the novel ones by reading bodies one at a time, and at 357 items that is not a strategy any sweep can afford. A channel with no novelty signal and no age-out converges on being unreadable.

**For a human:** the repair named on 2026-08-17 — match citations in prose, or let a node record which evidence ids it has incorporated — is unchanged, and now has a size. A cheaper partial: age-out or a novelty diff would restore a readable queue without touching the detector.

_Measured from this pass's own `ost_next_work` response. Observed behaviour of the tool, not an outside report; rung unchanged at the floor for the reason this node already records._

## Corroboration — orienting is now 92% of the day, and a third channel has joined it (2026-09-08 unattended sweep)

`USAGE:2026-09-08`, captured at this pass's own ingest — 451 calls across 21 sessions, 448 ok, 3 failed, p50 83ms:

| Tool | Calls | Share |
| --- | --- | --- |
| ost_read_tree | 165 | 37% |
| **ost_read_repo** | **139** | **31%** |
| ost_next_work | 69 | 15% |
| ost_ingest_inbox | 43 | 10% |
| ost_append_to_node | 19 | 4% |
| ost_create_node | 10 | 2% |
| ost_annotate | 4 | <1% |
| ost_set_instrument | 1 | <1% |
| ost_edit_node | 1 | <1% |

**What is new is not the sweep re-ask rate.** `ost_next_work` is 15% today, at the bottom of the 13%–34% band this node's own corroborations already record, so on the metric in the title this is an unremarkable day. The new fact is what the rest of the budget went on: **`ost_read_repo` at 139 calls, 31% of the day.** The highest share any prior trace on this node records for it is 4% (`USAGE:2026-08-18`, 21 of 580). It is now the second-largest tool of the day and it is being called roughly five times per write performed.

**The number that reframes the node.** Total writes — create, append, annotate, set-instrument, edit — are **30 of 451, 6.7%**. Orienting calls (read_tree + read_repo + next_work + ingest) are **416 of 451, 92%**. The 2026-08-18 section above observed the re-asking cost "partly migrating" from the sweep to per-node body reads; this trace shows it migrating a second time, into the repository. The title's "a third" is now an understatement of the general problem by a wide margin, and no single tool in the table is responsible for it.

**Why the repo channel is a distinct cost, not more of the same.** Two of the day's three failed calls are `ost_read_repo` on paths that do not exist (`src/instruments`, `src/ost/verify.ts`), each answered with a directory listing of what is actually there. That is not stale context being refreshed — it is the caller not knowing the layout and finding out by guessing, which is the need already mapped as "The agent has to guess what resources it's actually working with". So the same 92% covers two different failures wearing one number: re-asking a question already answered, and asking a question that was never answerable from what the surface had shown.

**What this does not claim.** The trace records what was called, not why, and this node already states that limit. A read-heavy day is what a census or verification pass looks like when it is doing its job well, and several sections on this very node were produced by exactly that kind of pass. The ratio is not waste by itself; what it establishes is that the write-to-orient ratio has moved by an order of magnitude since 2026-08-03 (76% creates) and that nothing on the tree currently prices repo reads.

_Measured from this pass's own `ost_ingest_inbox` and the body served by `ost_next_work({evidence})`. Rung unchanged at the floor, for the reason this node already records under "On the rung this node carries"._

## Corroboration — writes are now 1.6% of the day, and 22 firings produced five (2026-09-17 unattended sweep)

`USAGE:2026-09-17`, captured at this pass's own ingest — 305 calls across 22 sessions, 303 ok, 2 failed, p50 99ms, max 11108ms:

| Tool | Calls | Share |
| --- | --- | --- |
| ost_read_tree | 138 | 45% |
| ost_next_work | 78 | 26% |
| ost_read_repo | 52 | 17% |
| ost_ingest_inbox | 32 | 10% |
| ost_append_to_node | 3 | 1% |
| ost_annotate | 2 | <1% |

**The number.** Writes are **5 of 305, 1.6%**. Orienting calls are **300 of 305, 98.4%**. The section above recorded 2026-09-08 at 30 writes and 6.7%, and called the title's "a third" an understatement; nine days later the write share has fallen by a further factor of four. Across **22 sessions the loop performed five writes** — 0.23 per firing — so the median firing on this day wrote nothing at all.

**What is absent is more informative than what is present.** `ost_create_node` is **zero** and `ost_set_instrument` is **zero**. Those are the two tools that clear the buckets the sweep actually reports: 737 unmapped evidence, 1 under-served opportunity, 75 solutions whose tests are prose only. A full day of firings touched neither. `ost_read_tree` at 45% is what replaced them — per-node body reads, the cost the 2026-08-18 section first noticed migrating out of the sweep, now the largest share of the day by a wide margin.

**Why this pass believes the reads are not waste, which cuts against reading the ratio as failure.** This firing reproduced the shape from the inside. It opened six entries from `solutionsMissingInstruments` and every one declared, in its own prose, that the single test beneath it is humans-required on purpose — and five of the six already carried a dated note from a prior pass saying exactly that. The reads were correct, the verdicts were correct, and they were correct last time too. The budget goes on re-deriving conclusions the tree already holds, because the surface that reports the work does not read the place those conclusions were written. That is the same mechanism this node's 2026-08-21 section measured on the evidence queue — already-read items the detector cannot see have been read — appearing in a second bucket.

**One repeat worth naming.** Both failed calls of the day are `ost_read_repo` on the same non-existent path, `src/instruments`, twice. The 2026-09-08 section above already records `src/instruments` as a failed guess on that day. The identical wrong path was guessed again nine days later, and the intervening correction — a directory listing naming what is actually in `src/` — survived only as long as the session that received it. That is "The same blocked call comes back next session, because a correction only lives as long as the session it was given in", observed rather than predicted, and it is the second time this exact string has been the answer.

**What this does not claim.** Unchanged from this node's standing limit: the trace records what was called, not why, and a read-heavy day is what a census pass looks like when it is doing its job. This section was itself produced by such a pass. What the trace establishes is the ratio and its trend, not a verdict on any individual call.

_Measured from this pass's own `ost_ingest_inbox` and the body served by `ost_next_work({evidence})`. Rung unchanged at the floor, for the reason this node records under "On the rung this node carries". `ost_check` is withheld on this surface, so this write is unverified by the invariant checker by design._

## 2026-09-30 — the write share reached zero

`USAGE:2026-09-30`, machine-recorded: **251 calls across 24 sessions, 0 writes**. The calls were `ost_read_tree` 130, `ost_next_work` 75, `ost_ingest_inbox` 25 and `ost_read_repo` 21. That continues the series above (6.7% on 2026-09-08, 1.6% on 2026-09-17) down to its floor. The stop condition still said `go` all day. Its three counted buckets are 824 evidence records the citation-predicate defect keeps from draining (see "I map evidence the way the method says — onto an existing node — and the queue counts it as untouched"), one opportunity under a recorded ideation hold, and instrument-less solutions whose tests are humans-required in prose but carry no lane label, which only a human's `ost-agent lane --set` can apply. So every firing reads the tree and correctly declines to write. The calls are not wasted on re-asking. They are spent re-confirming a standstill that no unattended surface can clear. One record and one day. This rests on assertion and was observed first-party. Nothing was executed.

## 2026-10-11 — the standstill above, eleven days on

`USAGE:2026-10-11`, machine-recorded: **333 calls across 23 sessions, 3 writes** (all `ost_append_to_node`). The rest were `ost_read_tree` 149, `ost_next_work` 116 (35%) and `ost_ingest_inbox` 36. The three counted buckets are the same three named on 2026-09-30, and only their sizes changed: unmapped evidence went from 824 to 998, the one held opportunity is still held, and instrument-less solutions now number 71. This firing read the hidden part of that bucket (titles S–W, past the 25 the sweep shows) straight from the vault files. Every entry it sampled already carries an earlier note explaining why no honest instrument fits on this surface. The 2026-09-30 reading still holds: the calls go on re-confirming a standstill that only a human's `ost-agent lane --set`, the citation-predicate repair or a lifted hold can clear. One record, one day, assertion rung, read first-party. Nothing was executed.

## 2026-10-31 — the same standstill, twenty days on

`USAGE:2026-10-31`, machine-recorded: **254 calls across 23 sessions, 2 writes** (both `ost_append_to_node`). The rest were `ost_read_tree` 126, `ost_next_work` 77 (30%), `ost_ingest_inbox` 33 and `ost_read_repo` 16. The write share has gone 6.7% (09-08), 1.6% (09-17), 0% (09-30), 0.9% (10-11) and now 0.8%. The day's one failed call was `ost_read_repo` on `test/eval/lane-aware-instrument-bucket.test.ts`, which does not exist. That is a firing checking whether the lane-exclusion repair recorded on "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue" had landed. It has not: this firing's probe finds `src/eval/buildable.ts` still at 23,611 bytes, unchanged since 2026-10-11. The three blocking buckets are the same three, and only a human can clear them. One record, one day, assertion rung, read first-party. Nothing was executed. `ost_check` is withheld on this surface, so this write is unverified by design.

## Evidence
- 2027-01-01 USAGE:2026-12-31 — 1121 calls across 18 sessions. ost_next_work was 432 of them (39%), but the same tool also serves single evidence bodies, and the day's 346 ost_add_evidence calls suggest many of the 432 were those reads, not re-asking. The trace does not separate the two. Writes were 380 (34%), against 2 of 254 on 2026-10-31, so the read-only standstill this node describes did not hold on this day. [bears: unclear]
- 2027-01-01 TRANSCRIPT:28e20999-df19-4ccf-b1bc-50e14afda60b — The session's only event (2026-07-26) is a repeat of the whole-tree read, ost_read_tree with no arguments. It could be the agent re-asking for a view it already had, a fresh look after a write, or one call logged twice. The record does not say which, and its raw log was not found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:372f1569-02e4-42bb-a579-591384ee724a — The session's only events (2026-08-10) are a repeated ost_ingest_inbox and a repeated ost_next_work. The pass's own prompt asks for that pair again to confirm progress, so this may be the loop doing as told, or one call logged twice. The record does not say which, and its raw log is gone. [bears: unclear]
- 2027-01-01 TRANSCRIPT:35c463c3-c3da-4aab-90ce-69f09c692b74 — The session's only event (2026-09-29) is a repeated ost_ingest_inbox. The pass's own prompt asks for a second ingest, so this may be the loop doing as told, or one call logged twice. The record does not say which, and its raw log is gone. [bears: unclear]
- 2027-01-01 TRANSCRIPT:3fba68c8-0335-4f09-a6e6-5de7d0cf752f — The session's only event (2026-10-16) is a repeated ost_ingest_inbox. The pass's own prompt asks for a second ingest, so this may be the loop doing as told, or one call logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:40556088-2a6b-413a-9bee-45f97c074d0f — The session's only event (2026-09-26) is a repeated ost_ingest_inbox. The pass's own prompt asks for a second ingest, so this may be the loop doing as told, or one call logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:42fa4391-487c-4f54-8858-c4ff46e6d056 — The session's only event (2026-11-04) is a repeated ost_ingest_inbox. The pass's own prompt asks for a second ingest, so this may be the loop doing as told, or one call logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:437d063d-ffe6-46db-b8a4-b6f9b3da5aa1 — The session's only event (2026-10-11) is a repeated ost_ingest_inbox. The pass's own prompt asks for a second ingest, so this may be the loop doing as told, or one call logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:4215e93d-799f-41e1-832c-5716402c77c2 — The session's only events (2026-09-01) are a repeated ost_ingest_inbox and a repeated ost_next_work. The pass's own prompt asks for that pair again, so this may be the loop doing as told, or calls logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:42e61601-a31f-4d88-8f3f-20d4e583c857 — The session's only events (2026-08-16) are a repeated ost_ingest_inbox and a repeated ost_next_work. The pass's own prompt asks for that pair again, so this may be the loop doing as told, or calls logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-01 TRANSCRIPT:431f8aa8-934e-4555-9d48-fc744ab06380 — The session's only events (2026-08-10) are a repeated ost_ingest_inbox and a repeated ost_next_work. The pass's own prompt asks for that pair again, so this may be the loop doing as told, or calls logged twice. The record does not say which, and no raw log was found. [bears: unclear]
- 2027-01-02 USAGE:2027-01-01 — 1013 calls across 12 sessions. ost_next_work was 411 of them (41%), but the same tool also serves single evidence bodies, and the day's 390 ost_add_evidence calls suggest many of the 411 were those reads and not re-asking. The trace does not separate the two. Writes were 397 (39%), nearly all of them evidence attachments and no nodes created. The one failed call was ost_read_repo on a guessed path, test/eval/routing-record-capability.test.ts, which belongs to the need about probing for files that were never there. [bears: unclear]
