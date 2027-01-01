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

**The need.** The skill's own rule for evidence is "reuse, don't duplicate": when a new record corroborates a need already on the tree, append the corroboration to that node rather than minting a second opportunity saying the same thing. Passes here have followed that rule scrupulously. The queue does not register any of it. Every correctly handled record stays in `unmappedEvidence` forever. The count was 363 when this was written (2026-08-22) and 2680 on 2026-12-27. It is by a wide margin the largest number in the sweep, and the biggest reason a pass cannot reach `done`.

## For a firing that meets this node: read this first

1. **Do not sample the queue again.** Its head, middle and tail, and its error signatures by tool, have all been sampled with no need found that the tree lacks. The ids on the shown page, and what each holds, are listed on "Every session leaves an evidence record that restates a need the tree already holds". Read only the record this firing's own ingest captured.
2. **Do not re-compare the pairs listed below** under "Pairs already compared".
3. **Do not work through solutions that say "red today" one by one.** A search returns 168 files and each fix needs its spec read. The count, 17 known cases and two ways to stop it at the source are on "The tree never revisits itself, so old nodes rot and tried things get tried again". Correct one only if you are already reading that solution and its spec.
4. **If nothing changed, write nothing.** Add here only for a need the tree lacks, a newly settled pair, or a change to one of the operator's exits.

**The exits, each the operator's:**
- **This queue:** choose a candidate under this node, run `ost-agent dispose`, or set `evidence.ageOutDays`.
- **The under-served counter:** lift or dispose of the hold on "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it".
- **The instrument bucket:** land the lane branch in `src/eval/buildable.ts`, or run `ost-agent lane --set` per test.

Until one of these happens the loop's `go` rests on three counters no unattended firing can clear.

## The natural experiment, taken from one sweep's own output

This is not inferred. On 2026-08-22 `ost_next_work` returned `unmappedEvidence` alphabetically from the start of the set, so absence from the head of that list was conclusive rather than an artifact of the 25-item cap. Three records sitting close together in that ordering behaved differently:

| Evidence id | How the tree records it | In `unmappedEvidence` on 2026-08-22? |
|---|---|---|
| `TRANSCRIPT:0b98ae8c-…` | not cited anywhere | **yes** |
| `TRANSCRIPT:0d27cebf-…` | carried as the `source:` of "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" | **no — drained** |
| `TRANSCRIPT:0e0cd6f3-…` | cited in the prose of "The agent has to guess what resources it's actually working with", under a dated Corroboration heading with a full `_Source:_` line | **yes** |

The only difference between `0d27cebf` and `0e0cd6f3` is **which part of the file names them**: one is a frontmatter `source:`, the other is prose. So the predicate for "mapped" reads the `source:` field and nothing else, and a node has exactly one `source`. An evidence record can therefore only drain the queue by **causing a brand-new node to be created for it**, which is precisely the act the method tells a pass not to perform when the need already exists.

## Why this is a need and not a preference

The rule and the counter point in opposite directions, and a pass has to disobey one of them:

- Follow the method, corroborate the existing node, and the queue reports the work as never done.
- Satisfy the counter, mint a new opportunity per record, and you get thousands of near-duplicate nodes: the exact debt `near-duplicate` hygiene, `ost_merge_nodes` and the extent-overlap rules exist to prevent.

The incentive as built rewards the second. That nobody has taken it is a fact about the passes, not about the mechanism.

**It penalises merging too.** On 2026-12-27 three merges put two records back in the queue (2660 to 2662 while ingest captured nothing). Each had been the `source:` of a merged node and of no other, so deleting that file un-mapped it although the survivor cites it in prose. "Give a node a structured list of the sources it rests on, and a tool call to add one" would need `ost_merge_nodes` to carry the merged node's source across. The cause is inferred from the matching count and a Grep of `source:` fields; the merge code was not read.

## Why it belongs under this parent

The parent names the general defect (the queue does not drain when the work is done) and already records four mechanisms of it: shipped solutions still asked for instruments, deferred opportunities still counted under-served, category buckets counted as needing direct solutions, and humans-required tests still listed as owing a command. This is the fifth and it has the same shape: a fact the product holds is applied to some analyses and not others.

**How it differs from its siblings:** every sibling concerns a **node** whose settled state the queue ignores. This concerns an **evidence record**, which is a different kind of object, drains through a different predicate, and would be fixed by different code. A repair to any sibling leaves every record in place.

## Litmus test — more than one way to address it?

Yes, and the candidates disagree about what a mapping *is*: count a prose citation as one; let a node declare several sources through a structured field; let a pass explicitly dispose of a record it has read and judged; or age records out on time and accept that some real needs go unmapped. Different mechanisms, different failure modes, genuine trade-offs. Passes.

## Limits of this finding, stated so it is not over-read

- **The predicate is confirmed from a docstring, not from the sweep's own code.** The `src/knowledge/dispositions.ts` docstring says body citations are invisible to the sweep, as recorded on "Every session leaves an evidence record that restates a need the tree already holds". `src/mcp/next-work.ts` itself has not been read.
- **The count is of records, not of unmet needs.** Nobody should read a drained queue as more discovery having happened.
- **Whether an operator wants this queue to drain is unasked.** One could argue every record should stay visible until a human has seen it, and that a growing count is the honest signal. That is the design question and this node does not settle it.

⚠️ Unvalidated. Distilled by unattended passes from their own tool output; no human has confirmed that a draining evidence queue is what they want. It grounds feasibility and usability, not demand. Rung at the `assertion` floor.

## What the sampling established (consolidated 2026-12-27)

**The count.** 363 (2026-08-22), 1017 (10-13), 1625 (11-10), 2212 (12-05), 2680 (12-27). It has grown by roughly 20 to 30 a day since mid-October, with short dips to about 10.

**The queue feeds itself.** Each firing's own reads are harvested as `retry` events, and that session is the next firing's new record. Two usage rollups a month apart match:

| Record | Sessions | Calls | Writes |
|---|---|---|---|
| `USAGE:2026-11-11` | 23 | 311 | 1 |
| `USAGE:2026-12-10` | 22 | 198 | 1 |

**No human-carried evidence was waiting on 2026-11-09.** All 51 `INBOX_*` ids were the `source:` of a node, and the newest was dated 2026-08-20. An unmapped `INBOX:` id would sort ahead of every `TRANSCRIPT:` id on the shown page.

**Samples taken, none finding a new need:**
- By position: head, middle and tail (October and November).
- By error signature: this product's tools (11-10), the non-shell harness tools (12-25), and Bash, Edit and Write over roughly the first fifth of the id range (12-26). Grep errors were not sampled as a class.
- None of these is a random sample and none gives a rate. "Already on the tree" means a literal or paraphrase match judged by the pass that read it.

**What `evidence.ageOutDays` would do.** It is unset here. Redundancy is matched on a record's **signature**, not its id, so an uncited record can retire if it looks like a cited one (finding on "An unmapped item ages out of the queue into a standing backlog line"). Ageing reads the capture stamp, which about 85% of records carried on 2026-12-23. Records whose signature no node cites stay listed at any age, and nobody has measured that share. Setting the key is a cheap partial exit, not a sure one.

**A check that paid better than sampling** was testing a recorded claim against the repository: 52 of the 267 observed greens name a spec that is not there. The list is on "A measured bar is only re-taken when a pass feels like it, so a fix reads as working long after it stopped". It needs a human with git, so do not recount it.

## Pairs already compared (2026-12-26 and 2026-12-27)

**Merged.** Other nodes may still name an old title in plain text; read it as the survivor.

| Old title | Survivor |
|---|---|
| "Commands are composed against a repo layout nobody checked, so the first thing that runs is a path that isn't there" | "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" |
| "The same blocked call comes back next session, because a correction only lives as long as the session it was given in" | "The same refusal is rediscovered every session, because nothing carries the lesson forward" |
| "My bounded wait gives up before the job it is watching finishes, so the run stalls on work that was still healthy" | "The wait stops at its own default while the call I made still had time left" |
| "Work a previous pass settled comes back on the next list, so I pay to re-decide it" | "Work I already finished keeps coming back in the queue, so the pass can never say it is done" |
| "Evidence that only confirms a need I already recorded still arrives as work I have to clear" and "Near-identical evidence can only be discharged by giving each copy its own node" | "Every session leaves an evidence record that restates a need the tree already holds" |
| "A backgrounded session leaves no marker of what it finished versus abandoned" | "An interrupted run leaves no trustworthy account of what it completed" |
| "A command stops to ask a yes no question and the unattended run has nobody to answer it" | "My unattended run stops at a prompt that assumes a person is sitting there" |
| "Two thirds of my calls failed, and each one only told me after I made it" | "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know" |
| "Publish the preconditions of every call so they can be checked before it is made" | "A preflight manifest states every tool precondition before the pass composes its first call" |
| "The queue groups identical friction shapes into one item with a count" | "Cluster friction records by signature before the queue sees them" |
| "Assert on work units instead of milliseconds" | "State timing gates as work completed rather than wall-clock, so a busy machine cannot fail one" |
| "Delete the wait let harness-tracked work announce its own completion instead of being polled" | "Remove the wait have the work the firing started announce its own completion" |

Two duplicate waiting nodes were also merged on 2026-12-26 into "When a wait gives up, I can't tell whether it was nearly there or never going to happen".

**Kept apart**, because a solution exists that serves one and not the other:
- "I write a valid pattern and the tool rejects it, because it speaks a narrower regex than the one I know" / "A string I meant literally is read as syntax, so the command fails instead of searching"
- "A scheduled run finds out its tools are missing only after it has started" / "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time"
- "A run that dies while I am away stays dead, and nothing says where it stopped" / the interrupted-run node above
- "The friction I hit leaves no record behind, so nothing can be learned from it" / "What I actually do with the tool is never recorded, so improving it runs on memory" / "The friction that matters leaves no error behind"
- "The build loop re-selects a solution I already marked deferred and re-derives the same disproven result" / "A build that refutes my idea looks, to the loop, exactly like a build that is not finished yet"
- "My unattended runs recover from tool errors and retries I never find out about" / "I cannot see what the agent did while I was away, so walking away is a leap"
- "A rule change lands on finished work, and nothing carries that work across" / "An upgrade changed what counts as done, so finished work silently reopened"
- "The loop's highlights never reach me unless I go digging" / "Nothing brings the tree's state to me, so staying current means going and reading it"
- "Work I already decided needs a person comes back every pass as work I failed to do" / "The biggest queue on my report is one the surface reading it to me has no tool to clear" (ruled on 2026-09-02; only headings re-read since)
- "Drop shipped solutions from the instrument queue" / "A shipped solution leaves the instruments queue, because built behaviour cannot carry a red-now command" (same mechanism, different needs)

**Already nested correctly:** "A build that is finished and waiting in an open PR is picked as a target again, because selection reads only the tree" is a real subset of its parent. "A second process is editing the same files, and a failed string match is the only notification" hangs beneath the stale-read node. "Improvements I ship never reach the agents already running" is a child of "A change I ship can only reach the agent by stopping it first".

**Open, for a human:**
1. Whether this node and "Every session leaves an evidence record that restates a need the tree already holds" are one need. That node rests on `observed` and this one on `assertion`.
2. Whether "My performance gate is an absolute number, so a busy machine alone can fail it" and "One red run is all I get, and nothing in it separates noise from a real break" should fold together. "Budget against a same-run baseline instead of against the clock" and "Gate on a ratio against a calibration run taken on the same machine at the same time" are one idea, and merging only those leaves one need short of three solutions.
3. Whether three preflight solutions answer one need: "A run declares the tools it needs and halts loudly when they are absent", "A pass declares the tools it needs before it starts, and refuses to begin without them" and "Declare the tool surface a pass requires and abort in the first second if it is absent". Their assumptions differ and are worth keeping.
4. Whether "The session tries to write a file before it has read it this run, and the guard fails the turn instead of reading first" should hang beneath "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know".

**For a firing that merges across categories:** `ost_merge_nodes` repoints the merged node's parent edge at the survivor, which leaves the survivor with two parents. Detach the extra edge afterwards, then re-run `ost_next_work`.

Unverified by design: `ost_check` is withheld on the unattended surface, so no invariant checker has run over these writes.

## History
- 2026-11-10 body edited, dropping `## 2026-10-13 — the count this node opens on is now 1017, nearly triple`, `## 2026-10-16 — the tail of the queue looks like its head`, `## 2026-10-17 — the middle of the queue looks like both ends`, `## 2026-10-18 — 12 of the 25 records at the head of the queue are already cited in node prose`, `## 2026-11-09 — 1600 now, and the queue grows faster than any firing reads it`, `## 2026-11-09 (later firing) — the queue by channel: every human-carried record is mapped, and the last one arrived on 2026-08-20`, `## 2026-11-10 — sampled by error signature across the whole folder, not by position: still nothing new` — Seven dated measurement sections (2026-10-13 to 2026-11-10) had grown this node to 20KB, each firing re-reading the same head-of-queue records and appending the same verdict. Folded them into one standing measurement that tells a firing what is already settled before it spends reads. The need statement and its five original sections are reproduced verbatim; every distinct count is kept; git holds the prior text.
- 2026-12-27 body edited, dropping `## Standing measurement — what eight firings of sampling established (consolidated 2026-11-10)`, `## 2026-11-11 — the growth rate changed, and one usage record says what a day of firings spends`, `## 2026-11-12 — the growth rate fell back, and the standing "do not re-read the head" rule did not reach this firing in time`, `## 2026-11-13 — the rate is back near 29 a day, so the 9 on 2026-11-12 was the odd day`, `## 2026-12-05 — a fourth exit now exists on the sweep response, and it is switched off here`, `## 2026-12-09 — the growth rate roughly halved over four days`, `## 2026-12-10 — rate back near 28 a day; a second usage record, a month after the first, says nothing has changed`, `## 2026-12-23 — correction: what `evidence.ageOutDays` would do is already recorded elsewhere, and its reach has changed`, `## 2026-12-25 — the "no harness tool" gap in the error-signature sample is closed: still nothing new`, `## 2026-12-26 — Bash, Edit and Write errors sampled too: nothing new, but the lookup exposed a duplicate`, `## 2026-12-27 — for the next firing: compare titles, not queue records`, `## 2026-12-27 (same firing) — merging duplicates puts evidence back in the queue`, `## 2026-12-27 (later firing) — the two title-only pairs above are settled`, `## 2026-12-27 (third firing) — the open merge question above now names a different node`, `## 2026-12-27 (fourth firing) — more titles compared, so the next firing does not repeat them`, `## 2026-12-27 (fifth firing) — the "bodies not compared" list above is settled: no merges`, `## 2026-12-27 (sixth firing) — one more duplicate pair merged, and two pairs compared`, `## 2026-12-27 (seventh firing) — Solution titles compared, and a check that paid better`, `## 2026-12-27 (eighth firing) — the "bodies not compared" solution pairs above are settled`, `## 2026-12-27 (ninth firing) — what paid: solutions that say "Red today" while their test's log says green`, `## 2026-12-27 (ninth firing, correction) — do not work through the "red today" lines one by one` — Sixteen dated sections (2026-11-11 to 2026-12-27, ten of them from one day) had grown the body to 41.8K characters against the 50K that ost_read_tree serves, with later sections correcting earlier ones out of order. Folded them and the 2026-11-10 standing measurement into three sections: what a firing needs first, what is established, and which node pairs were already compared. The need, the natural experiment, the parent argument and the litmus test are kept; the limit saying the predicate was unread is replaced, because it has since been read. Superseded advice (search solutions for "red today") is kept only as its correction. This is a condensation: per-firing record ids and intermediate counts now live in git.

## 2026-12-28 — the Grep gap in the error sample is closed: no new need

"What the sampling established" says Grep errors were not sampled as a class. They have been now, along with Glob, by searching the whole evidence folder by error text. Every shape found is already on the tree:

| Error shape | Where the need already lives |
|---|---|
| Permission not granted to read the product repo | "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time" |
| Path or directory does not exist | "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" |
| Brace group in Grep's `glob` cut at a space | "A string I meant literally is read as syntax, so the command fails instead of searching" |
| Look-around not supported | "I write a valid pattern and the tool rejects it, because it speaks a narrower regex than the one I know" |
| Parameter the tool does not accept | "Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know" |

**One detail the last node does not hold.** Of the 17 Glob refusals for an unaccepted parameter, 12 passed `head_limit`, which is a real parameter of Grep, and 5 passed `limit`, which is a real parameter of Read. The caller seems to be carrying one tool's vocabulary to its neighbour. The other Grep refusals were for `-c`, `-h`, `-l` and one malformed `-o`.

**Limits.** Shapes were matched by text, not by reading each record. The permission and look-around listings were capped, so those are shapes seen, not counts. The node for the permission shape was matched by title, not re-read. Usability evidence about this vault's own agent, not demand. `ost_check` is withheld here, so this write is unverified by design.

## 2026-12-30: one of the three exits has been taken

The "instrument bucket" exit in the read-first list named two routes, and the first has landed: a `humans-required` test now covers its solution, and the bucket went from 70 to 37. The second route, a person running `ost-agent lane --set`, now works where it previously changed nothing, and one labelled test per solution is enough for the 37 that remain.

The other two exits are unchanged: the evidence queue (2745) and the hold on the under-served opportunity.

## 2026-12-30 (later firing): a node can now cite several sources, and this need is still open

"A node has exactly one `source`" in the natural experiment above is out of date: `ost_create_node` now accepts a list. The need itself is unchanged, because the list is set only at creation and the records here mostly corroborate nodes that already exist. Of this node's three candidates, "Give a node a structured list of the sources it rests on, and a tool call to add one" is now the cheapest, since only the tool call is missing.

The operator's exits for this queue are the same: choose a candidate, run `ost-agent dispose`, or set `evidence.ageOutDays`.

## Evidence
- 2026-12-31 First-party count by an unattended firing, 2026-12-31 UTC: 15 records attached to existing nodes with ost_add_evidence took unmappedEvidence from 2771 to 2756 — The node claims a record that corroborates an existing node stays in the queue. With this tool it leaves: one attachment moved the count from 2771 to 2770, and 14 more moved it to 2756, with nothing captured in between. The claim still holds for a record that is only mentioned in prose. The sweep's own rule was not read, because the source file is cut off before it. [bears: contradicts]

## 2026-12-31 (UTC): a pass can now clear a record by attaching it to an existing node

**This replaces two things said above:** that no unattended firing can move this counter, and that only creating a node drains a record. `ost_add_evidence`, given the record's id, does it. Fifteen records attached this pass took the queue from 2771 to 2756.

**How to do it honestly:**
1. Read the record's body first.
2. Attach it once, to the one node it supports best, and name any other need it shows in the reason.
3. Say it is the same loop recurring. Many records from this loop are still one voice.
4. If a record shows no need, leave it. Dismissing is still the operator's `ost-agent dispose`.

**"Do not sample the queue again" now has an exception:** reading a shown record in order to attach it is useful, because it leaves and the next one takes its place. Re-reading it without attaching it is still waste.

**What a human should decide:** whether passes should spend their time on this. The queue grew by roughly 20 to 30 a day, most records repeat known needs, and each one costs a read and a write. Setting `evidence.ageOutDays` may clear many of them for far less. Long evidence lists will also make a few nodes heavy.

**Limits.** The effect was measured by counting, not read in the code; a comment in `src/processes/tree.ts` still says only a node's `source` counts. `ost_check` is withheld here, so these writes are unverified by design.

## 2026-12-31 (UTC, later firing): how to attach retry-only records, and where to stop

Thirty-two more records were attached this pass, and none showed a need the tree lacks. Two changes to the method above.

**Check the call ids before saying a record supports the parallel-call need.** That its retries all differ proves nothing, because a record lists second sightings. One Grep of the session's raw log for `"id":"toolu_…"` settles it: the same id on two lines means one call, two ids mean a real repeat. Logs seem to disappear after about a month. For an older retry-only record, say it could not be checked. The reasoning is on "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not".

**Take the records with a `tool_error`, the build sessions and the new captures first.** Their excerpts name the event kinds, so they can be picked without opening the rest. Retry-only records from discovery firings can wait for the operator's decision on `evidence.ageOutDays`: each costs a read and a write, and after a month it cannot even be classified.

`ost_check` is withheld here, so these writes are unverified by design.

## 2027-01-01: one record id per attachment, or it does not clear

Listing several record ids in one `ost_add_evidence` call does not take them off the queue. This pass put 15 ids into two grouped lines and none cleared. Filed again one at a time, all 15 did. So each record costs its own call, and the two grouped lines on "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not" are the same reports as the single lines after them, not extra cases.

**Counted this pass:** 35 records attached, 2263 to 2228, none showing a need the tree lacks. Measured from the sweep's own counts; the sweep's code was not read. `ost_check` is withheld here, so this write is unverified by design.
