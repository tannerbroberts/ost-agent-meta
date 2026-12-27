---
type: Opportunity
source: 'agent-run:2026-08-22-unattended-sweep'
created: '2026-08-22'
evidence: assertion
authorship: machine
---
#Opportunity #unvalidated #evidence/assertion
[[Count a source citation in a node's prose as a mapping, wherever in the body it appears]]
[[Give a node a structured list of the sources it rests on, and a tool call to add one]]
[[Let a pass explicitly dispose of an evidence record it has read, naming what it corroborated]]

**The need.** The skill's own rule for evidence is "reuse, don't duplicate": when a new record corroborates a need already on the tree, append the corroboration to that node rather than minting a second opportunity saying the same thing. Passes here have followed that rule scrupulously for weeks. The queue does not register any of it. Every correctly-handled record stays in `unmappedEvidence` forever, and the count is now **363** — by a wide margin the largest number in the sweep, and the single biggest reason a pass cannot reach `done`.

## The natural experiment, taken from one sweep's own output

This is not inferred. Today's `ost_next_work` returns `unmappedEvidence` alphabetically from the start of the set, so absence from the head of that list is conclusive rather than an artifact of the 25-item cap. Three records sitting within four characters of each other in that ordering behave differently:

| Evidence id | How the tree records it | In `unmappedEvidence` today? |
|---|---|---|
| `TRANSCRIPT:0b98ae8c-…` | not cited anywhere | **yes** |
| `TRANSCRIPT:0d27cebf-…` | carried as the `source:` of "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" | **no — drained** |
| `TRANSCRIPT:0e0cd6f3-…` | cited in the prose of "The agent has to guess what resources it's actually working with", under a dated Corroboration heading with a full `_Source:_` line | **yes** |

`0d27cebf` sorts between the other two and is simply not in the list; the other two are. The only difference between `0d27cebf` and `0e0cd6f3` is **which part of the file names them** — one is a frontmatter `source:`, the other is prose. `TRANSCRIPT:09ec7cd2-…`, cited by name in two separate nodes' corroboration sections, is also still listed.

So the predicate for "mapped" reads the `source:` field and nothing else. And a node has exactly one `source`. Between those two facts, an evidence record can only ever drain the queue by **causing a brand-new node to be created for it** — which is precisely the act the method tells a pass not to perform when the need already exists.

## Why this is a need and not a preference

The rule and the counter point in opposite directions, and a pass has to disobey one of them:

- Follow the method, corroborate the existing node, and the queue reports the work as never done. Repeat for weeks and you get 363 items that no amount of correct work will ever clear.
- Satisfy the counter, mint a new opportunity per record, and you get 363 near-duplicate nodes — the exact debt `near-duplicate` hygiene, `ost_merge_nodes` and the extent-overlap rules exist to prevent.

The incentive as built rewards the second. That nobody has taken it is a fact about the passes, not about the mechanism.

## Why it belongs under this parent

The parent names the general defect — the queue does not drain when the work is done — and already records four mechanisms of it: shipped solutions still asked for instruments, deferred opportunities still counted under-served, category buckets counted as needing direct solutions, and humans-required tests still listed as owing a command. This is the fifth, it is the same shape (a fact the product holds is applied to some analyses and not others), and it is larger than the other four combined.

**How it differs from its siblings, so it is not one of them wearing a new title:** every sibling concerns a **node** whose settled state the queue ignores. This concerns an **evidence record**, which is a different kind of object, drains through a different predicate, and would be fixed by different code. A repair to any sibling leaves all 363 in place.

## Litmus test — more than one way to address it?

Yes, and the candidates disagree about what a mapping *is*: count a prose citation as one; let a node declare several sources through a structured field; let a pass explicitly dispose of a record it has read and judged; or age records out on time and accept that some real needs go unmapped. Different mechanisms, different failure modes, genuine trade-offs. Passes.

## Limits of this finding, stated so it is not over-read

- **The predicate was not read in source.** It lives in `src/mcp/next-work.ts`, which is 74KB and would truncate on a single read; this pass probed its size and did not read it. The behaviour above is established from the tool's own output, which is strong evidence of *what happens* and no evidence of *how it is implemented*. A builder should confirm the predicate before changing it.
- **363 is the count of records, not of unmet needs.** Most of these are transcript friction records whose shapes this tree already carries; a mechanism that drained them would be recording that they were handled, not surfacing new work. Nobody should read a drained queue as more discovery having happened.
- **Whether an operator wants this queue to drain is unasked.** One could argue every record should stay visible until a human has seen it, and that a growing count is the honest signal. That is the design question and this node does not settle it.

⚠️ Unvalidated. Distilled by an unattended pass from its own tool output; no human has confirmed that a draining evidence queue is what they want. First-party observation of this product's own tooling — it grounds feasibility and usability, not demand. No command executed, no result recorded; rung at the `assertion` floor.

## Standing measurement — what eight firings of sampling established (consolidated 2026-11-10)

**For a firing that meets a four-digit `unmappedEvidence` count: the head of the queue has been read many times and does not need reading again.** The records `00032886`, `0018a4eb`, `004a28b8`, `00691b0d`, `0095203e`, `00b567f9`, `01960990`, `030e5db3` and `08e10880` have each been read in full by several firings, and every one repeats a need the tree already holds. Read a record only if it is the one this firing's own ingest captured, or if it comes from somewhere not listed below. Add a line here only when a record holds a need the tree lacks, or when the growth rate changes.

**The count.** 363 (2026-08-22), 1017 (10-13), 1107 (10-18), 1600 (11-09), 1625 (11-10). That is about 21 a day since mid-October, and roughly one per firing: each ingest captures the previous firing's own session.

**How the queue has been sampled, and what each sample found.**

| Sampled by | Records | New needs found |
|---|---|---|
| Head of the alphabetical order (10-13, 11-10) | 5, then 8 | 0 |
| Tail (10-16) | 7 | 0 |
| Middle (10-17) | 5 | 0 |
| Error signature, one Grep over every evidence file for refusals from ten of this product's tools (11-10) | 49 lines, 6 signatures | 0 (5 of 6 named literally in a node, the sixth held in paraphrase) |
| The record each firing's own ingest captured (10-13 to 11-10) | about 8 | 0 |

The same ids recur across rows, so these do not add up to a count of distinct records. None of it is a random sample and none of it gives a rate.

**The shapes that keep recurring, each already on the tree.** Permission denials on withheld tools and on the product-repo path. A brace in a Grep glob read as an alternation group. Write or Edit refused on a file not yet read. A Monitor command refused for command substitution. `ost_read_repo` on a path that does not exist (`src/instruments` guessed in 11 sessions, `src/evidence` in 6) or with no product repo configured (7 sessions). `ost_set_instrument` refusing `-t "<name>"` as shell punctuation, which is the form the loop prompt's own "strong instrument" example uses. `ost_read_tree` on a title not on the tree. Refusals from `ost_edit_node`, `ost_set_evidence` and `ost_create_node` for an omitted section, a rung above the ceiling, a bar-less threshold. The prescribed `ost_ingest_inbox` / `ost_next_work` re-call filed as `retry`.

**Three structural facts the sampling turned up.**
- **Prose citations do not drain.** On 2026-10-18, 12 of the 25 head-of-queue ids were cited by name in at least one node's prose and were still listed. `0095203e` was cited in seven nodes.
- **Reading the queue feeds it.** Each firing reads the head with `ost_next_work({evidence})` and re-reads the same few node bodies. The harvester files those reads as `retry` events, and that session becomes the next firing's new record. The record captured on 2026-11-10, `6bb858d1`, is 12 such events, including reads of this node.
- **No human-carried evidence is waiting.** On 2026-11-09 all 51 `INBOX_*` evidence ids were found as the `source:` of at least one node, and the listing opens at `TRANSCRIPT:0003…`, ahead of which any unmapped `INBOX:` id would sort. The queue is this vault's own session transcripts. The newest `INBOX_*` file is dated 2026-08-20; nothing operator-written or from outside has arrived since.

**What no firing did, on purpose.** No node was minted per record, and no further corroboration lines were appended to nodes that already carry several. The three candidates under this node are where the count gets fixed, and choosing one is the operator's.

**Limits.** `USAGE_*` records were never checked one by one. "Already on the tree" means a literal or paraphrase match in a node body, judged by the pass that read it. The error-signature Grep covered this product's tools and no harness tool. Everything here is this agent's own surface observed by itself: it grounds usability, not desirability. Nothing was executed and no rung, lane, instrument or status changed. `ost_check` is withheld on the unattended surface, so none of these writes was verified by the invariant checker.

## History
- 2026-11-10 body edited, dropping `## 2026-10-13 — the count this node opens on is now 1017, nearly triple`, `## 2026-10-16 — the tail of the queue looks like its head`, `## 2026-10-17 — the middle of the queue looks like both ends`, `## 2026-10-18 — 12 of the 25 records at the head of the queue are already cited in node prose`, `## 2026-11-09 — 1600 now, and the queue grows faster than any firing reads it`, `## 2026-11-09 (later firing) — the queue by channel: every human-carried record is mapped, and the last one arrived on 2026-08-20`, `## 2026-11-10 — sampled by error signature across the whole folder, not by position: still nothing new` — Seven dated measurement sections (2026-10-13 to 2026-11-10) had grown this node to 20KB, each firing re-reading the same head-of-queue records and appending the same verdict. Folded them into one standing measurement that tells a firing what is already settled before it spends reads. The need statement and its five original sections are reproduced verbatim; every distinct count is kept; git holds the prior text.

## 2026-11-11 — the growth rate changed, and one usage record says what a day of firings spends

Added under this node's own rule (a line only when the growth rate changes or a record holds something new).

**The count.** 1658 at this firing, up from 1625 on 2026-11-10. That is 33 in about a day against the roughly 21 a day recorded above.

**Why, read from a record no firing had opened before.** `USAGE:2026-11-11` is the first `USAGE_*` record read in full from this surface (the Limits above say none had been). It is a machine rollup, no narrator: 23 sessions, 311 tool calls, 0 failed. By tool: `ost_next_work` 158, `ost_read_tree` 99, `ost_read_repo` 30, `ost_ingest_inbox` 23, `ost_append_to_node` 1. So 310 of 311 calls were reads, and 23 firings produced one write between them. Each of those sessions is also one new transcript record, which is the rate above.

**What that adds.** The loop's stop condition said `go` for this firing on three counts: unmapped evidence, one under-served opportunity, and 70 solutions missing instruments. Each is recorded on its own node as not clearable from the unattended surface (this node; the standing hold on "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it"; the standing finding on "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue", whose cheap check read 23,611 bytes again today). So the loop is firing about 23 times a day on counters that no firing can move, and the firings' own reads are most of what the queue then grows by.

**This firing.** Its ingest captured `TRANSCRIPT:8def40d1-1dc3-4d89-89d8-a919f0972cd7`: 12 events, all filed `retry`, all reads of node bodies and head-of-queue records. No need the tree lacks. No node was minted for it or for the usage record.

**Limits.** One usage record, one day. 23 sessions is the trace's count of sessions that called this server, not a count of loop firings read from the scheduler. "Cannot move" rests on the three nodes' recorded findings, re-checked today only by the byte probe and by reading the hold. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-11-12 — the growth rate fell back, and the standing "do not re-read the head" rule did not reach this firing in time

Added under this node's own rule (a line only when the growth rate changes).

**The count.** 1667 after this firing's ingest, against 1658 recorded on 2026-11-11. That is 9 in about a day, down from 33 the day before and below the roughly 21 a day of October. The cause was not read: no `USAGE_*` record was opened this firing, so whether the loop fired less often or sessions were simply not harvested is unknown.

**This firing's captured record.** `TRANSCRIPT:d850eff5-2428-4355-a5e0-a17fde52d44f`: 35 events (33 `retry`, 2 `tool_error`), the largest single record noted on this node. Both errors are the brace-in-a-Grep-glob refusal (`'{A': unclosed alternate group`) already held by "A string I meant literally is read as syntax, so the command fails instead of searching". The retries are reads of head-of-queue records and of the same few node bodies. No need the tree lacks; no node minted.

**One observation about this node's own instruction.** The standing measurement above says the head of the queue need not be read again. This firing read four head records (`00032886`, `004a28b8`, `0316ae5c`, `030e5db3`) in full before it opened this node, because nothing in the sweep response points here first. The instruction is correct and is stored one read too late to save the reads it is about. That is the same gap recorded on 2026-11-01 under "Maintain a running per-item task list the next pass reads before reconstructing state itself".

**Limits.** One day's difference between two counts taken at unrecorded times of day. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-11-13 — the rate is back near 29 a day, so the 9 on 2026-11-12 was the odd day

Added under this node's own rule (a line only when the growth rate changes).

**The count.** 1696 after this firing's ingest, against 1667 on 2026-11-12. That is 29 in about a day. The series now reads 33, 9, 29 a day, so the dip was one day and the queue is growing at roughly the 2026-11-11 rate again. The cause was not read; no `USAGE_*` record was opened.

**This firing's captured record.** `TRANSCRIPT:292db0a5-177c-47bb-95c8-93363bafd61e`: 12 events, all `retry`, all reads of head-of-queue records and of this node, the standing hold, and the instrument-bucket finding. No need the tree lacks; no node minted.

**The "one read too late" gap from 2026-11-12 repeated.** This firing read four head records (`02326b78`, `00032886`, `030e5db3`, `004a28b8`) before it opened this node. All four repeat needs already held.

**Limits.** Two counts taken at unrecorded times of day. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-05 — a fourth exit now exists on the sweep response, and it is switched off here

Added under this node's own rule (a line only when something new turns up). The growth rate has not changed: 2212 after this firing's ingest against 1696 on 2026-11-13, which is about 23 a day over 22 days.

**What is new.** The `ost_next_work` response now carries `agedOutEvidence` and its description names an operator setting, `evidence.ageOutDays`: an unmapped record that is older than that many days AND redundant with something a node has already cited leaves `unmappedEvidence` for a standing count. This vault has not set it, so the field reads `{ count: 0, oldest: null }`. That is the "age records out" route this node's litmus test listed as a fourth candidate, now present as a config key that no tool on this surface can write. It sits beside the three candidates under this node; choosing among them, or setting the key, is the operator's.

**What is not known.** Whether "already cited" there reads prose citations or only the `source:` field. If it is `source:` only, the key would retire almost nothing here, because a record that is some node's `source:` has already drained. The predicate was not read in source. The summary line on the same response also prints "captured more than undefined day(s) ago" for the staleness window, which reads as an unset `evidence.staleAfterDays` interpolated without a guard.

**This firing.** Its ingest captured `TRANSCRIPT:265b2439-18d1-4dfe-9886-a993f9b6d4f5`: 9 events, all `retry`, all reads of head-of-queue records and of this node, the standing hold and the instrument-bucket finding. No need the tree lacks; no node minted. This firing read three head records (`265b2439`, `00418fa2`, `00032886`) before opening this node, so the "one read too late" gap of 2026-11-12 repeated.

**Limits.** The new field is known from the tool's description and one response, not from source. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-09 — the growth rate roughly halved over four days

Added under this node's own rule (a line only when the growth rate changes).

**The count.** 2258 after this firing's ingest, against 2212 on 2026-12-05. That is 46 in about four days, roughly 11 a day against the 23 a day of the preceding three weeks. The cause was not read; no `USAGE_*` record was opened, so fewer firings and unharvested sessions are both possible.

**This firing.** Its ingest captured `TRANSCRIPT:cfbfbe1e-0142-4264-98a7-9e510144eea3`: 16 events (14 `retry`, 2 `tool_error`). Both errors are the brace-in-a-Grep-glob refusal already held by "A string I meant literally is read as syntax, so the command fails instead of searching"; the retries are reads of head-of-queue records and the same few node bodies. No need the tree lacks; no node minted. Four head records (`00032886`, `00418fa2`, `0095203e`, `02326b78`) were read before this node was opened, so the "one read too late" gap repeated.

**Limits.** Two counts at unrecorded times of day. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-10 — rate back near 28 a day; a second usage record, a month after the first, says nothing has changed

Added under this node's own rule (a line only when the growth rate changes).

**The count.** 2286 after this firing's ingest, against 2258 on 2026-12-09. That is 28 in about a day, back near the late-November rate after the four-day dip.

**`USAGE:2026-12-10`**, the second usage record ever read from this surface (the first was `USAGE:2026-11-11`): 22 sessions, 198 calls, 0 failed. `ost_read_tree` 84, `ost_next_work` 66, `ost_ingest_inbox` 26, `ost_read_repo` 21, `ost_append_to_node` 1. A month apart, the two records match: about 22 sessions a day, every call but one a read. The loop is still firing on the same three counters (this queue, the held opportunity, and the instrument bucket), and no firing can move any of them. This firing's own cheap check also changed nothing: `src/eval/buildable.ts` still probes at 23,611 bytes.

**This firing's captured record.** `TRANSCRIPT:63f7655a-81c2-4960-a6f9-16feb518a825`: 7 `retry` events, all re-reads of the standing hold, this node, and the instrument-bucket nodes. It has no need the tree lacks, and no node was minted. This firing repeated the same reads before it opened this node.

**For the operator.** The exits haven't changed and each one is yours: choose a candidate under this node or set `evidence.ageOutDays`; dispose of or lift the hold on "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it"; land the lane branch in `src/eval/buildable.ts` or run `ost-agent lane --set` per test. Until one of them happens, the loop's `go` costs about 22 read-only sessions a day.

**Limits.** Two counts taken at unrecorded times of day; two usage records a month apart. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-23 — correction: what `evidence.ageOutDays` would do is already recorded elsewhere, and its reach has changed

The 2026-12-05 section asks whether "already cited" reads prose or only `source:`, and guesses that a `source:`-only rule "would retire almost nothing here, because a record that is some node's `source:` has already drained". **That guess is wrong.** The spec was read on 2026-08-29 and the finding is on "An unmapped item ages out of the queue into a standing backlog line": redundancy is matched on a record's **signature**, not its id. In the fixture, one record is cited as a node's `source:`, and twenty other old records with the same signature collapse while an equally old novel one stays listed. So uncited records can retire, if they look like a cited one.

**Its reach here has flipped.** That node's 2026-08-31 section warned the key could touch at most a fifth of the queue, because ageing reads the capture stamp and 392 of 494 records had none. Today it is the same 392, out of 2575. So 2183 records (about 85%) now carry the stamp, and the undated ones are a fixed remainder.

**What still limits it.** Records whose signature no node cites stay listed at any age. "Adopt the age-out mechanism already built here and widen only its redundancy predicate to count uncited repeats" argues that most of this queue is that kind, and proposes the fix. Nobody has measured the share. For the operator: setting the key is a cheap partial exit, not a sure one, and the count it leaves behind would be that measurement.

**Limits.** This rests on those two nodes' readings of the spec and on this firing's sweep response. The predicate in `src/mcp/next-work.ts` was not read. How it treats a record with no stamp is still unknown. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-25 — the "no harness tool" gap in the error-signature sample is closed: still nothing new

The standing measurement's Limits say the 2026-11-10 error-signature Grep "covered this product's tools and no harness tool". This firing ran that other half: one Grep over every evidence file for `tool_error` lines from Read, Glob, Monitor, ScheduleWakeup, Workflow and the other non-shell harness tools.

**Result: 0 new needs.** The shapes, and a node that already holds each:

| Shape | Already held by |
|---|---|
| Glob or Read refused on the product-repo path (by far the most common) | "The agent has to guess what resources it's actually working with" |
| Read input "could not be parsed as JSON"; ScheduleWakeup missing `prompt`; an invented parameter (`head_limit`, `limit`, `timeout`) | "Two thirds of my calls failed, and each one only told me after I made it" |
| Monitor refusing compound commands, expansions, or files outside the working directory | "The Monitor tool refuses the exact commands an unattended run needs to check on its own background work" |
| Workflow script rejected as not plain JavaScript (2 records, the same 2 already cited) | "I compose a hundred and seventy lines before the surface tells me it does not accept that dialect" |
| Read over the token cap | "I only find out an artifact is too big to read after the read has already cost me the turn" |
| Read or Glob on a path that does not exist | "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" (matched by title, body not opened) |

**For the next firing.** Position samples and both halves of the signature sample now agree, so a further sample of the existing records is unlikely to pay. The count is 2614, still about 20 a day.

**Limits.** Matched on error text, not by reading each record. The listing was capped, so rows were read by shape and not counted. Grep, Edit, Write and Bash errors were not part of this query. `retry` events, which hold no error text, were not sampled. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-26 — Bash, Edit and Write errors sampled too: nothing new, but the lookup exposed a duplicate

The 2026-12-25 section left Grep, Edit, Write and Bash errors out. This firing listed the first 110 Bash, Edit and Write error lines from a filename-filtered part of the evidence folder and found no need the tree lacks. Most are "File has not been read yet". The two shapes that looked new, `await` giving up at 300s and GitHub returning HTTP 503, both turned up in existing node bodies.

**What did pay.** Searching node bodies for the `await` line showed two Opportunities making the same claim under different categories. They were merged into "When a wait gives up, I can't tell whether it was nearly there or never going to happen". The sweep had reported no hygiene issues. Comparing similar titles across categories may be a better use of a firing than sampling this queue again.

**Limits.** The listing was capped and covers roughly the first fifth of the id range, so it is not a full census. Grep errors were not sampled. Nothing was executed, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 — for the next firing: compare titles, not queue records

This firing followed yesterday's suggestion to compare similar opportunity titles across the tree, and merged three duplicates the sweep had not flagged (`hygieneIssues` was empty):

- "Commands are composed against a repo layout nobody checked, so the first thing that runs is a path that isn't there" into "I probe for files that were never there, because nothing hands me the layout of the workspace I am in"
- "The same blocked call comes back next session, because a correction only lives as long as the session it was given in" into "The same refusal is rediscovered every session, because nothing carries the lesson forward"
- "My bounded wait gives up before the job it is watching finishes, so the run stalls on work that was still healthy" into "The wait stops at its own default while the call I made still had time left"

**Compared and left alone.** "A build that is finished and waiting in an open PR is picked as a target again, because selection reads only the tree" is a real subset of its parent. "A second process is editing the same files, and a failed string match is the only notification" already hangs beneath the stale-read node.

**Not settled, and it concerns this node.** "Evidence that only confirms a need I already recorded still arrives as work I have to clear" looks like the same claim as this one, and each has a candidate for filing a record as corroboration. It was not merged: that node rests on `observed` and this one on `assertion`, so folding it in here would lose the higher rung, and folding this one in there would move the standing measurement every firing looks for. Which should survive is a human's call.

**Pairs matched by title only, bodies not compared:** "Work a previous pass settled comes back on the next list, so I pay to re-decide it" with "Work I already finished keeps coming back in the queue, so the pass can never say it is done"; and "I write a valid pattern and the tool rejects it, because it speaks a narrower regex than the one I know" with "A string I meant literally is read as syntax, so the command fails instead of searching".

**The queue itself.** 2660, still about 23 a day. Thirteen listed records were read and none held a new need. Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (same firing) — merging duplicates puts evidence back in the queue

After the three merges above, the queue went from 2660 to 2662 while ingest captured nothing. The two extra records are `TRANSCRIPT:470cb94a-d709-43b1-85aa-dedd917ac866` and `TRANSCRIPT:2a686fb9-1bf7-4f01-b2f9-b66c8aea20ef`. Each was the `source:` of a merged node and of no other node, so deleting that node's file un-mapped it, although the surviving node cites both in prose. The third merged node's record, `748498c4`, is still the `source:` of six other nodes and did not return.

So the queue penalises merging as well as corroborating: minting a node drains a record, and folding a duplicate away can restore it. "Give a node a structured list of the sources it rests on, and a tool call to add one" would need `ost_merge_nodes` to carry the merged node's source across.

**Correction to the section above.** It says thirteen listed records were read. It was twelve from the listed page, plus the one this firing captured.

**Limits.** The cause is inferred from the matching count and a Grep of `source:` fields. The merge code was not read.

## 2026-12-27 (later firing) — the two title-only pairs above are settled

- **Merged.** "Work a previous pass settled comes back on the next list, so I pay to re-decide it" went into "Work I already finished keeps coming back in the queue, so the pass can never say it is done". Both bodies were read. They cited the same run and the same causes.
- **Kept apart.** "I write a valid pattern and the tool rejects it, because it speaks a narrower regex than the one I know" and "A string I meant literally is read as syntax, so the command fails instead of searching" are different needs. Publishing the regex dialect does nothing for a brace in a title, and quoting does nothing for look-around.

**The queue.** This firing's ingest captured `TRANSCRIPT:8e1add1a-5699-4221-9be5-b1f4cd704465`, the previous firing: 59 `retry` events, the largest record noted here. The 25 it shows are reads and searches. It holds no need the tree lacks.

**Still a human's call:** which survives of this node and "Evidence that only confirms a need I already recorded still arrives as work I have to clear".

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (third firing) — the open merge question above now names a different node

"Evidence that only confirms a need I already recorded still arrives as work I have to clear" no longer exists. It was merged into "Every session leaves an evidence record that restates a need the tree already holds", its sibling at the same `observed` rung, along with "Near-identical evidence can only be discharged by giving each copy its own node".

**Still a human's call:** whether this node and "Every session leaves an evidence record that restates a need the tree already holds" are one need. The objection recorded above still applies: that node rests on `observed` and this one on `assertion`, and each holds guidance that firings look for.

**For a firing that merges across categories:** `ost_merge_nodes` repoints the merged node's parent edge at the survivor, which leaves the survivor with two parents. Detach the extra edge afterwards, then re-run `ost_next_work`.

**Compared and kept apart:** "A scheduled run finds out its tools are missing only after it has started" (tools absent) and "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time" (tools present but denied). Deriving the allowlist fixes only the second; falling back to the command line fixes only the first.

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (fourth firing) — more titles compared, so the next firing does not repeat them

**Merged:** "A backgrounded session leaves no marker of what it finished versus abandoned" into "An interrupted run leaves no trustworthy account of what it completed"; "A command stops to ask a yes no question and the unattended run has nobody to answer it" into "My unattended run stops at a prompt that assumes a person is sitting there", with two matching pairs of solutions beneath them. One record, `TRANSCRIPT:005ca37f-b0fc-4ddf-b8b6-971bc90384e1`, went back in the queue because of it (2665 to 2666). Its need is held by the second survivor.

**Compared and kept apart:** "A run that dies while I am away stays dead, and nothing says where it stopped" (needs a restart, not only an account), and "A build that is finished and waiting in an open PR is picked as a target again, because selection reads only the tree" (a real subset of its parent).

**Close by title, bodies not compared:** "The friction I hit leaves no record behind, so nothing can be learned from it", "The friction that matters leaves no error behind" and "What I actually do with the tool is never recorded, so improving it runs on memory"; "The session tries to write a file before it has read it this run, and the guard fails the turn instead of reading first" with "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know".

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (fifth firing) — the "bodies not compared" list above is settled: no merges

All read in full except where noted. Each pair has a solution that serves one node and not the other.

- "The friction I hit leaves no record behind, so nothing can be learned from it" and "What I actually do with the tool is never recorded, so improving it runs on memory" are the closest pair. Kept apart: filing friction as it happens records only the painful moments, while an invocation trace records ordinary use too.
- "The friction that matters leaves no error behind" is about conceptual dead ends that a mechanical harvest cannot see, so harvesting errors serves the first node above and not this one.
- "The session tries to write a file before it has read it this run, and the guard fails the turn instead of reading first" is one instance of "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know". Auto-reading the file fixes only the first. Whether it should hang beneath the second is a human's call; it was not moved.
- "Improvements I ship never reach the agents already running" is already a child of "A change I ship can only reach the agent by stopping it first".
- "The build loop re-selects a solution I already marked deferred and re-derives the same disproven result" and "A build that refutes my idea looks, to the loop, exactly like a build that is not finished yet" share one incident. The first is a recorded status being ignored; the second is a refutation that never gets recorded.
- "Work I already decided needs a person comes back every pass as work I failed to do" and "The biggest queue on my report is one the surface reading it to me has no tool to clear" were ruled not duplicates on 2026-09-02 according to a heading on the second. Only headings were read this firing.

**The queue.** 2667. This firing's ingest captured `TRANSCRIPT:29bb01f6-31d3-4cca-99de-dff77f22d927`, the previous firing: 43 `retry` events, of which the 25 it shows are reads and searches. No need the tree lacks.

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (sixth firing) — one more duplicate pair merged, and two pairs compared

**Merged, both bodies read:**
- "Two thirds of my calls failed, and each one only told me after I made it" into "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know". Other nodes still name the old title in plain text; read it as the survivor.
- Beneath them, "Publish the preconditions of every call so they can be checked before it is made" into "A preflight manifest states every tool precondition before the pass composes its first call". Both tests are kept.

`USAGE:2026-07-26` was the first merged node's `source:` and is no other node's, so expect it back in the queue. Its need is held by the survivor.

**Compared, not merged, for a human:** "My performance gate is an absolute number, so a busy machine alone can fail it" and "One red run is all I get, and nothing in it separates noise from a real break". The needs differ: re-running a failure helps any flaky test, while a load-adjusted bar helps only timed ones. But "Budget against a same-run baseline instead of against the clock" and "Gate on a ratio against a calibration run taken on the same machine at the same time" are the same idea. Merging them would leave one of the two needs with fewer than three solutions, so the choice is whether to fold the needs together as well.

**Compared and kept apart:** "My unattended runs recover from tool errors and retries I never find out about" and "I cannot see what the agent did while I was away, so walking away is a leap". A friction summary serves the first and says little about what changed in the tree.

**This firing's captured record.** `TRANSCRIPT:c551b87c-2acd-4d7f-8a89-aea8f96994dc`, the previous firing: 31 events (29 `retry`, 2 `tool_error`). Of the 25 it shows, the one error is the brace-in-a-Grep-glob refusal already on the tree. No need the tree lacks.

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (seventh firing) — Solution titles compared, and a check that paid better

**Merged:** "The queue groups identical friction shapes into one item with a count" into "Cluster friction records by signature before the queue sees them".

**Same mechanism, not merged because they serve different needs:** "Drop shipped solutions from the instrument queue" and "A shipped solution leaves the instruments queue, because built behaviour cannot carry a red-now command".

**Same-sounding titles under different needs, bodies not compared:** "Assert on work units instead of milliseconds" with "State timing gates as work completed rather than wall-clock, so a busy machine cannot fail one"; "Remove the wait have the work the firing started announce its own completion" with "Delete the wait let harness-tracked work announce its own completion instead of being polled"; and "A run declares the tools it needs and halts loudly when they are absent", "A pass declares the tools it needs before it starts, and refuses to begin without them" and "Declare the tool surface a pass requires and abort in the first second if it is absent".

**What paid better:** checking a recorded claim against the repository. 52 of the 267 greens name a spec that is not there. The list is on "A measured bar is only re-taken when a pass feels like it, so a fix reads as working long after it stopped". It needs a human with git, so do not recount it.

**The queue.** 2670. This firing's captured record, `TRANSCRIPT:1c7a6083-0ab3-43ff-b506-5b8298622c44`, is 37 `retry` events; the 25 it shows are the previous firing's reads. No need the tree lacks.

## 2026-12-27 (eighth firing) — the "bodies not compared" solution pairs above are settled

All seven bodies were read.

- **Merged:** "Assert on work units instead of milliseconds" into "State timing gates as work completed rather than wall-clock, so a busy machine cannot fail one", now under "One red run is all I get, and nothing in it separates noise from a real break".
- **Merged:** "Delete the wait let harness-tracked work announce its own completion instead of being polled" into "Remove the wait have the work the firing started announce its own completion", under "When a wait gives up, I can't tell whether it was nearly there or never going to happen".
- **Same mechanism, not merged, for a human:** "A run declares the tools it needs and halts loudly when they are absent", "A pass declares the tools it needs before it starts, and refuses to begin without them" and "Declare the tool surface a pass requires and abort in the first second if it is absent". All three are a preflight that stops the run. Their three assumptions differ and are worth keeping. The three needs above them also overlap, so the real choice is whether those needs are one.

Other nodes still name the two merged titles in plain text; read them as the survivors.

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (ninth firing) — what paid: solutions that say "Red today" while their test's log says green

**Compared and kept apart, bodies read:** "A rule change lands on finished work, and nothing carries that work across" with "An upgrade changed what counts as done, so finished work silently reopened" (applying new rules forward only fixes the first; reading the old ledger as a fallback fixes only the second); and "The loop's highlights never reach me unless I go digging" with "Nothing brings the tree's state to me, so staying current means going and reading it" (announcing a flip serves the first; answering questions about the tree serves only the second).

**What paid.** Two solutions told a builder their command was red when its Instrument Log had read green for months: "A retraction append that supersedes an earlier node, which every reader and gate honours" and "Every regretted write becomes a new pre-write invariant, so the class cannot recur". Both were corrected. **For the next firing:** 267 tests have been observed green, so more solutions probably carry the same stale line. Search solution bodies for "red today", then read each test's log and its spec.

**The queue.** 2679. This firing's captured record, `TRANSCRIPT:bfb55589-c5bd-4c39-be29-36bd67638483`, is 43 `retry` events; the 25 it shows are the previous firing's reads. No need the tree lacks.

Unverified by design (`ost_check` is withheld on this surface).

## 2026-12-27 (ninth firing, correction) — do not work through the "red today" lines one by one

The section above suggests that the next firing search solution bodies for "red today" and fix them. Ignore that. The search returns 168 solution files, and each fix needs its spec read. The count, 17 known cases and two ways to stop it at the source are on "The tree never revisits itself, so old nodes rot and tried things get tried again". Correct one only if you are already reading that solution and its spec.

Unverified by design (`ost_check` is withheld on this surface).
