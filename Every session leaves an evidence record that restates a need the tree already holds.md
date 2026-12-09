---
type: Opportunity
source: 'TRANSCRIPT:03a79a59-682a-4528-83c6-4c39d8c658ef'
created: '2026-08-06'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[Let a friction record corroborate an existing opportunity instead of demanding a new node]]
[[Cluster friction records by signature before the queue sees them]]
[[Record a read-and-skipped judgement so the queue drains without a write]]
[[Have the transcript adapter emit one rolling record per friction shape instead of one per session]]

**The need.** Self-observation was turned on so the agent's own usage would improve the tool. What it produces is a queue that grows daily, where nearly every record restates a need the tree already holds. For 24 sweeps the only way to take an item off that queue was to create a node citing it, so honest maintenance would have made the tree worse — duplicate debt, created deliberately — and every pass faced a choice between minting a near-duplicate and leaving the item outstanding forever.

**That is no longer true, and the correction is the most important thing on this node.** A mechanism exists and ships: `ost-agent dispose`. See "The mechanism, and why no pass found it" below. What remains true is that it is a human's CLI command, deliberately off the agent surface, and that this vault has **zero live dispositions** — so the backlog has never actually been drained, and every pass still reports it.

## The six shapes every session-friction record has landed in

Corpus counts from a full grep of the evidence sidecar. The four-row table dates from 2026-08-16; rows 5 and 6 were found in consecutive sweeps afterwards, which is why the table should be read as **a floor, not a spec** — a clustering solution built to four rows would leave two shapes unclustered.

| # | What the record shows | Where the tree already holds it | Corpus count |
|---|---|---|---|
| 1 | `File has not been read yet` / `modified since read` / `String to replace not found` | "The file changed after I read it, and the failed edit is how I find out" | 289 occurrences / 173 files (2026-08-21); was 173+16 / ~109 (2026-08-16) |
| 2 | `requested permissions to read from …` (denied tool/path grants) | "The agent has to guess what resources it's actually working with"; "A sweep that cannot read its subject reports a clean result" | 82 / 69 (2026-08-21); was 56 / 49 (2026-08-16) |
| 3 | An unattended firing raising `AskUserQuestion` with nobody watching | "The work I most want to run unattended is the work that keeps needing a decision"; "The whole loop waits on one human command, and nobody is told it is waiting" | — |
| 4 | Repeated `retry` of `ost_next_work` / `ost_ingest_inbox` | "The same refusal is rediscovered every session, because nothing carries the lesson forward" | — |
| 5 | `Blocked: sleep N followed by …` — a run with no permitted way to wait for its own background work | "The Monitor tool refuses the exact commands an unattended run needs to check on its own background work"; "My loop spends its time waiting for a check it cannot subscribe to" | 34 / 31 (2026-08-21) |
| 6 | A *subprocess the agent invoked* blocking on an interactive prompt — `overwrite src/cli/index.ts? (y/n [n]) not overwritten` | "My unattended run stops at a prompt that assumes a person is sitting there", with "Non-interactive is the default, and any tool that would prompt is made to fail loudly instead" and "Detect that no terminal is attached and answer the prompt from a stated policy" | first filed 2026-08-22 |

**Row 6 is not row 3.** Row 3 is the agent raising `AskUserQuestion` itself; row 6 is a subprocess stopping to ask, which no amount of discipline about the agent's own question-asking would prevent.

**Two shapes that are NOT rows here.** Malformed tool calls / mangled tool names / shell syntax failures — `could not be parsed as JSON`, 24 occurrences / 19 files — were tracked as a candidate fifth row and **closed on 2026-08-10**: they belong to "Two thirds of my calls failed, and each one only told me after I made it", issued by the harness. And `exceeds maximum allowed size (256KB)`, 2 / 2, is homed on "More reaches my senses than fits in the window where I think". Route new instances to those nodes.

**Other records that must not be filed as friction at all.** A stale-recording guard firing, or a builder's pre-write existence check on a file it is about to create, both generate a friction-shaped record. A clustering solution has to tell "product failed" from "product worked as designed, verbosely."

## What "mapped" means, settled from the code rather than guessed

From the docstring of `src/knowledge/dispositions.ts`, verbatim: an item is mapped only when a node's frontmatter `source:` equals its id, **body citations are invisible to the sweep**, and no tool can add a `source:` to an existing node.

That settles three tests this node had named as the unblocking move, without running them, and settles two of them in the negative:

- *"Cite three ids from one node and require all three to leave the unmapped list"* — a node carries **one** `source:` field, so one distillation discharges exactly one id.
- *"A node may cite many sources, so one distillation discharges the whole cluster"* — **false as the code stands.**
- *"Scan every node body for the 363 unmapped ids and count both the hits and the negations"* — would count hits that discharge nothing.

A prior pass declined to write 369 body citations on the chance that they discharge. That judgement was correct: they would have done nothing.

## The mechanism, and why no pass found it

`src/knowledge/dispositions.ts` is an append-only JSONL sidecar at `.ost-agent/dispositions/dispositions.jsonl` whose entire purpose is recording "read and judged redundant". Its own docstring names this node's situation as the motivating case. The typed verdict vocabulary is `corroborates` / `no-genuine-need`, and a `corroborates` entry must name the node the item was counted toward — which is the solution "Let a friction record corroborate an existing opportunity instead of demanding a new node", built as specified, pointer included.

**What a filing does, pinned by a committed spec.** `test/evidence/corroborate-disposition.test.ts` files thirty transcript ids against one opportunity and asserts: all thirty leave `unmappedEvidence`; the evidence records stay on disk; every withheld item is disclosed on the response that withheld it (`withheldByDisposition`); no node is created; and the node file is **byte-identical** afterwards — so no rung moves and thirty recordings of one channel do not become thirty sources. That is exactly the discharge this node has wanted, with the corroboration-inflation failure already designed out.

**Why no pass found it: it is not on the agent surface, on purpose.** The write is `ost-agent dispose`, a human's CLI command (`test/cli/dispose.test.ts`), held off the agent surface for the same reason as `result` and `promote` — the docstring calls it "the highest-risk write on the surface", because a pass that could dismiss its own work list has a completion signal that means nothing. Whether it should ever reach the agent is already a node on this tree: "An operator would accept a pass dismissing its own work list by written assertion". So every past pass reporting "no tool on this surface records read-and-skipped" was accurate about its surface and wrong about the product.

**The actionable line for the operator.** The backlog is drainable today, by you, without creating a single node:

```
ost-agent dispose "TRANSCRIPT:<id>" --kind evidence --verdict corroborates \
  --node "The file changed after I read it, and the failed edit is how I find out" \
  --by <you> --why "another instance of the read-before-write shape"
```

The six shapes above are the routing map for doing it in bulk, and `ost-agent dispositions` prints every live dismissal for audit with the one-command reversal beside it.

**What this does not settle.** Nothing here is a result. It says the capability exists — read off a committed spec, not observed by running it — not that the operator wants ~392 items dismissed, nor that any particular filing would be judged correctly; the spec's own docstring concedes it "is blind to whether the filing was right." A surface with a shell should confirm one real filing actually clears one real id.

## Trend log

The queue has never gone down.

| Date | Unmapped | Note |
|---|---|---|
| 2026-08-06 → 2026-08-17 | 65 → 244 | 20 consecutive sweeps: 65, 73, 84, 92, 100, 102, 105, 107, 113, 115, 119, 122, 123, 124, 126, 129, 131, 132, 133, 134, 209, 210, 212, **244**. No new shape found after the fifth-row question closed 2026-08-10. |
| 2026-08-21 | 359 | Up 115 in four days. Row 5 (`sleep`/Monitor) identified. |
| 2026-08-22 | 365 | +6. Row 6 (interactive subprocess) identified from `005ca37f…`, `5e29c8b9…`. |
| 2026-08-22 (2nd firing) | 367 | `32113b68…` row 1 unmixed; `4badb8cf…` row 2 plus `No such tool available: Bash`. |
| 2026-08-22 (3rd firing) | 369 | `cfa8d099…` row 1 (Edit + Write); `c1a38258…` row 2 (`Glob` denied on `/Users/tanner/dev`). |
| 2026-08-22 (7th firing) | 391 | +3: `8fb2c38d…` (row 1 + row 6 + an exit-143 ten-minute timeout, held by "A test that failed because the machine was busy looks exactly like one that failed because I broke something"); `ffb9eb47…` (row 2); `USAGE:2026-08-22`. |
| 2026-08-22 (8th firing) | **392** | +1: `bb8f75b7…` — row 2 (`Grep` denied on `/Users/tanner/dev/OST-Agent/src`) plus row 4 (`retry` ×4 across `ost_ingest_inbox` / `ost_next_work`). No new shape. |
| 2026-08-22 (8th firing, mid-sweep) | 393 | +1: a second `ost_ingest_inbox` later in the same pass captured `c2cc5547…` — two `File has not been read yet` (row 1) and one `SyntaxError: "undefined" is not valid JSON` from a Bash call, the malformed-call class closed 2026-08-10 and routed to "Two thirds of my calls failed, and each one only told me after I made it". No new shape. Recorded as its own row because the 392 above is left accurate as of when it was observed, not edited into a live counter. |
| 2026-08-23 | **395** | +2: `e42ae959…` — row 1 (`String to replace not found`, `File has not been read yet` ×2) plus a `Tests 8 failed \| 2 passed` Bash exit 1; `d2c8dbf0…` — row 2 (`Glob` denied on `/Users/tanner/dev/OST-Agent/src/ost`) plus row 4 (`retry` ×3). No new shape; no seventh row. |
| 2026-08-26 | **412** | +17 since the 2026-08-23 row. Two records observed arriving that sweep, both in known rows: `TRANSCRIPT:4ff810f4…` is a `Bash` exit 143 / "Command timed out after 2m 0s", the machine-busy shape held by "A test that failed because the machine was busy looks exactly like one that failed because I broke something"; `USAGE:2026-08-24` is the daily rollup class. No new shape; no seventh row. **The +17 exceeds the +2 that sweep observed, so firings between 2026-08-23 and 2026-08-26 captured records without logging a row.** Originally written as prose inside Correction 3; moved here 2026-08-26 (2nd firing) so the table is the single source of trend truth. |
| 2026-08-26 (2nd firing) | **413** | +1: `TRANSCRIPT:e8429bbc…` — row 2 (`Glob` denied on `/Users/tanner/dev/OST-Agent/test`) plus row 4 (`retry` ×2 across `ost_ingest_inbox` / `ost_next_work`). No new shape; no seventh row. Also a **fifth** instance of the within-session grant split below, and the first observed *across consecutive firings of the same loop*: that firing's `Glob` on `/Users/tanner/dev/OST-Agent/test` was denied, and this firing's `ost_read_repo` served `test/` on first call. |

## The within-session grant split, now reproduced four times

`Glob`/`Grep` on the product repo is denied while `ost_read_repo` serves the same directory **in the same session**. Recorded on `4badb8cf…`, `c1a38258…`, `ffb9eb47…` and `bb8f75b7…`, and reproduced first-hand by the firings that read those records — one pass was served repo root, `test/`, `src/loop`, `src/ost`, and the full text of `src/eval/coverage.ts`, `src/eval/rollup.ts`, `src/eval/buildable.ts` and `examples/automation/build-pass.sh` while its `Glob` was refused; the 2026-08-22 eighth firing hit the identical pair, and so did the 2026-08-23 firing (`Glob` on `/Users/tanner/dev/OST-Agent` refused; `ost_read_repo` served `test/`, `src/`, `src/mcp/node-body.ts`, `src/ost/node.ts`, `src/ost/sections.ts`, `src/mcp/required-tools.ts`, `src/loop/updates.ts` and `src/loop/stall.ts` in full).

This is the separable-grants observation recorded on "A pass that cannot see the repository cannot set an instrument at all". It began as an inference from two firings behaving differently; it is now a mechanically captured transcript plus repeated same-session reproduction, which removes the reading in which it was scheduling or configuration drift between runs. **The consequence for anyone reading a pass's capability claims: "no repo sight" and "no `Glob`" are different statements, and a sweep that checks only the built-in file tools will report itself blind while holding a working read channel.**

## Corrections — claims this node made and later falsified

Kept because *how* each was caught is more transferable than the claim itself: both were found by recounting something a node asserted, which is the only way either would have surfaced. Both are instances of "A measured bar is only re-taken when a pass feels like it, so a fix reads as working long after it stopped".

**1. "The backlog is one channel, entirely" — false.** The 2026-08-21 addendum stated "every non-transcript record ever ingested — 73 of 73 — is mapped; 361 of 385 transcript records (94%) are not," and concluded "nothing else on this channel list contributes a single item to the queue." Counted directly on 2026-08-22: `.ost-agent/evidence/` holds **23 `USAGE_` records, and exactly 5 distinct usage ids appear as any node's frontmatter `source:`** — 2026-07-26, -08-02, -08-03, -08-04 and -08-05 (the last cited by four nodes). The other **18 are unmapped**: 2026-07-25, -07-27, and every day from 2026-08-06 through 2026-08-22 except those named. Neither escape applies — `agedOutEvidence` was 0 and `withheldByDisposition` was `[]` on that sweep.

*Why the earlier count reached the opposite answer:* it did not count non-transcript records, it inferred them. 458 total − 385 transcript = 73 non-transcript; the sweep reported 361 unmapped hence 97 mapped; 73 + 24 = 97 was read as "all 73 non-transcript, plus 24 transcript." That arithmetic is equally satisfied by 55 non-transcript and 42 transcript — underdetermined, and the entry said so nowhere. The addendum's sort-order argument was sound about `INBOX:` ids and silent about `USAGE:`, which sorts *after* `TRANSCRIPT:` and so hides past the display cap in exactly the way the argument ruled out for INBOX.

*What it changes, and it is not small.* The addendum used the split to relocate the remedy — "the sweep is not where the asymmetry originates: every other adapter produces records that distil into needs and leave, and one adapter produces records that never can" — and named a fourth candidate on that basis: fix it at the transcript adapter, one rolling record per shape, which none of the three existing solutions covers. **The premise is false for the usage channel**, a daily mechanical rollup with the same never-drains property and a different adapter. So the asymmetry is not transcript-specific, a transcript-adapter-only fix would leave a second channel accruing, and the three queue-side solutions beneath this node look better under the corrected count than they did under the old one.

*The bound, stated so this is not over-read:* only the `USAGE_` class was counted, by grep over frontmatter. `INBOX_` and `INBOX_friction_` were not recounted, so "73 of 73" may be wrong by more than 18. One counter-instance falsifies the claim; the true non-transcript unmapped count is still unmeasured.

**2. A standing prediction cleared and nothing noticed.** This node long asserted of `INBOX:2026-07-24-friction-a-backgrounded-session-leaves-no-marker-of-where.md` — whose actual need lives on "An interrupted run leaves no trustworthy account of what it completed" — that "no tool on this surface can repair the mapping; it will reappear every pass until a human sets `source` directly or the merge tool is fixed to union it." It is not on the queue and cannot be. Whatever repaired it, the prediction no longer holds. Left on the record rather than deleted: a human should decide whether it was genuinely fixed or merely re-cited, and the original wording is evidence either way.

## Litmus test and what sits beneath

Passes — there is more than one way to address it: cluster records by signature before the queue sees them; let a record corroborate an existing opportunity instead of demanding a new node; record a read-and-skipped judgement so the queue drains without a write. Candidate solutions for all three sit beneath this node. At least two are now **built** (see the mechanism section); the 2026-08-17 Issues note claiming all three "remain unbuilt after 20 sweeps" is false and is corrected here.

⚠️ Unvalidated. Distilled from the tree's own instrumentation, so well-grounded on what happened and not at all on what an operator would want done about it. Evidence rung `observed` covers the friction records' existence and content; it does not cover the claim that a smaller queue is preferable, which is nobody's stated preference.

## Issues
- 2026-08-22 Consolidated seven dated entries (2026-08-21, plus five separate 2026-08-22 firings and one addendum) into the structure above. The node was chronological, so a top-down reader met two overturned claims — "no tool records read-and-judged-redundant" and "73 of 73 non-transcript records are mapped" — thousands of words before their corrections. Now: current truth first, corrections preserved with their method. No claim, count, session id, shape, named node or stated bound dropped; git holds the prior text.
- **Future sweeps: add a row to the trend table. Do not add an entry.** If the only news is "+N records, all in known rows", the row IS the entry. Add prose only for a genuinely new shape, or to correct a claim above — and if you correct one, say how you caught it.
- The unblocking move is no longer a test result. It is an operator running `ost-agent dispose` once, on one id, to confirm a filing clears it in practice. Everything else on this node is waiting on that.
- 2026-11-20 2026-11-20 correction to the "later firing" trend row written today: its heading says the shown page "is now read through", which overstates it. 16 of the 25 shown records have been read in full; 9 have not (`00c3120a…`, `015d5a7e…`, `01943433…`, `01e55025…`, `021bdd98…`, `022e473f…`, `024ceca3…`, `026cb2bb…`, `02912d97…`). The row's body lists ten ids and says nine; the tenth, `0095203e…`, was read by the earlier firing. The heading cannot be corrected in place without rewriting the whole body, so the correction is recorded here.

## Correction 3 — the non-transcript unmapped count, measured (2026-08-26)

Correction 1 above closed with a stated bound: *"only the `USAGE_` class was counted, by grep over frontmatter. `INBOX_` and `INBOX_friction_` were not recounted, so '73 of 73' may be wrong by more than 18. The true non-transcript unmapped count is still unmeasured."* It is now measured. This entry is prose rather than a trend row because the node's own rule admits one — it corrects a claim above — and the rule also asks how it was caught, which is answered at the end.

**The count, 2026-08-26.** Non-transcript evidence is **67 records, of which 20 are unmapped, and every one of the 20 is `USAGE`.**

| Class | Records in the sidecar | Mapped (cited as some node's frontmatter `source:`) | Unmapped |
|---|---|---|---|
| `INBOX` | 42 | 42 | **0** |
| `USAGE` | 25 | 5 | **20** |
| Non-transcript total | 67 | 47 | **20** |

Since `unmappedEvidence` totalled 412 on this sweep, the transcript share is **392**.

**Three things this settles that were open.**

1. **There is no `INBOX_friction_` class to recount.** The friction notes are ordinary `INBOX` ids — `INBOX_2026-07-25-friction-npm-publish-cannot-complete-in-the-unattended-lo` and its neighbours — so the bound's third clause was asking after a class that does not exist. All 42 are mapped.
2. **The "every non-transcript record is mapped" claim was wrong only about `USAGE`.** Correction 1 was right to falsify it and right about where: the INBOX half of the 2026-08-21 addendum's claim holds exactly as stated, and the USAGE half is the whole of the error. The corrected count is 47 of 67, not 73 of 73 and not the 55/42 alternative the addendum's arithmetic also admitted.
3. **The mapped `USAGE` set has been frozen since 2026-08-22 while the corpus grew.** The five distinct ids cited by any node are `2026-07-26`, `-08-02`, `-08-03`, `-08-04`, `-08-05` — the same five Correction 1 named four days ago. The corpus went 23 → 25 (`-08-23`, `-08-24` arrived); mapped stayed 5; unmapped went 18 → 20. Nothing has been mapped off this channel in three weeks. The eight node citations resolve to five ids because `USAGE:2026-08-05` alone is cited four times.

**What this does not settle.** Nothing here is a result and no test was run. It is a count of files and frontmatter fields as they stand today, so it grounds the size and shape of the backlog and says nothing about whether the operator wants any of it dismissed. It also does not revisit the transcript half: 392 is derived by subtraction from the sweep's own total, not counted independently, so it inherits whatever that total inherits.

**One thing it sharpens for whoever picks up the queue.** The routing map in the shapes table covers transcript friction. It does not cover `USAGE`, which is the entire non-transcript backlog and is a mechanical daily rollup with no friction shape at all — a `corroborates` filing needs a node to name, and a usage trace corroborates whichever of "A third of my calls go on re-asking what is outstanding", "Two thirds of my calls failed, and each one only told me after I made it", or "Tests get written and instrumented all day, and not one of them has ever been run" its numbers actually move. Those three are the existing homes; picking among them per day is a judgement, not a lookup, which may be why this channel has never drained.

**How it was caught.** By recounting, which is the same method that caught Corrections 1 and 2 and is the only method that has ever caught anything on this node. Concretely: `grep` over `^source: '<CLASS>:` across the vault's `*.md`, then subtracting the sidecar's own self-citations (each `.ost-agent/evidence/<CLASS>_*.md` record carries a `source:` naming itself) to leave node-side citations, then de-duplicating those to distinct ids. The INBOX zero was cross-checked a second way rather than trusted from arithmetic: `unmappedEvidence` is returned in ascending id order — the 25 shown ran `0095203e…` through `1515b876…` strictly ascending, and those uuids are not in timestamp order, so the sort is on the id string. `INBOX:` sorts before `TRANSCRIPT:`, so any unmapped INBOX record would head the list. None did.

**Trend figure for this sweep:** 412, now recorded as its own row in the trend log above rather than here, per this node's own rule that trend figures belong in the table.

_Source: this pass's own greps over the vault and the `ost_next_work` response that reported 412. First-party observation of files on disk. No test was run and no result is recorded._

## History
- 2026-08-06 → 2026-08-17: 20 consecutive sweeps read new arrivals, confirmed each lands in a known row, and mapped none — trend 65 → 73 → 84 → 92 → 100 → 102 → 105 → 107 → 113 → 115 → 119 → 122 → 123 → 124 → 126 → 129 → 131 → 132 → 133 → 134 → 209 → 210 → 212 → **244** (2026-08-17). No new friction shape has been found since the fifth-row question closed on 2026-08-10. The queue has never gone down. Full per-sweep detail (session IDs, individual record reads, corpus-grep methodology) is preserved in git history on this node prior to this edit.
- 2026-08-17 body compressed (this edit) — 20 near-identical dated entries folded into the standing finding above; nothing dropped, see git log.
- 2026-08-17 body edited — 20 consecutive pass-entries (2026-08-06 through 2026-08-17) grew this node to 58KB, each reaching the identical conclusion — map none, queue does not drain — restated in full prose every time. Compressing to the standing finding plus a compact trend log, per the precedent already set on the Outcome node's 2026-08-04 edit ("each restated what the tree already knew structurally... git holds every one"). No claim is dropped; git history holds the full prior text.
- 2026-08-23 body edited — Seven dated entries — five of them written on 2026-08-22 alone — had grown this node to 27KB arranged chronologically, which made it actively misleading rather than merely long: the body's opening still asserted "there is no tool call that records read-and-judged-redundant... that gap is real product debt", and the entry proving that false (`ost-agent dispose` exists and ships) sat 20KB below it. The 2026-08-21 addendum's "every non-transcript record is mapped, 73 of 73" was likewise left standing above the entry that counted 18 unmapped USAGE records and falsified it. A reader going top-down met two overturned claims before their corrections. Restructured to state current truth first, with a Corrections subsection preserving the full lineage of what was claimed, what falsified it, and how — because which claims were overturned and by what method is itself the most transferable finding on this node. Every shape, corpus count, trend figure, session id, named node, named spec file and stated bound is carried across; today's record (392) is added as a trend row rather than an eighth entry. No claim dropped; git holds the prior text.
- 2026-08-23 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's two new records (`e42ae959…`, `d2c8dbf0…`) both land in known rows 1, 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's 2026-08-23 Issues bullet into the table as its own row: it was written as an entry only because it recorded a mid-sweep discrepancy (392 → 393) the table could not then express, and leaving it as a bullet violates the rule it was written under. Nothing else is touched — every shape, corpus count, session id, named node, named spec, correction and stated bound is carried across verbatim.
- 2026-08-26 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's one new record (`TRANSCRIPT:e8429bbc…`) lands in known rows 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's "Trend row, folded in here rather than added to the table" paragraph out of Correction 3 and into the table where it belongs: it was written as prose only because that firing was already editing for a different reason, and leaving a trend figure outside the trend log is the exact drift the rule exists to prevent — a reader checking the table would have seen 395 as the latest when 412 was recorded 20KB below. Nothing else is touched: every shape, corpus count, session id, named node, named spec, correction, stated bound and the whole of Correction 3's substance is carried across verbatim.

## 2026-08-28 — corpus census refreshed, and one row has stopped growing

Counted this pass by grepping every `TRANSCRIPT_*.md` in `.ost-agent/evidence/`, using the same search strings as the rows above so the columns are comparable. Denominator: **435** transcript records (was 399 on 2026-08-22).

| Row | Search string(s) | 08-16 | 08-21 | 08-22 | **08-28** |
|---|---|---|---|---|---|
| 1 | `File has not been read yet` / `modified since read` / `String to replace not found` | ~189 / ~109 | 289 / 173 | — | **397 / 214** |
| 2 | `requested permissions to read from` | 56 / 49 | 82 / 69 | 91 / 75 | **115 / 98** |
| 5 | `Blocked: sleep` | — | 34 / 31 | — | **35 / 32** |
| — | `permissions to use mcp__` (tool-class denial, tracked on the scoped-for-tools node) | 83 / 28 | 91 / 29 | 91 / 29 | **91 / 29** |

Occurrences / distinct sessions. Row 1's components split as `File has not been read yet` 374 / 206 and the other two strings 23 / 20.

**The rows are no longer moving together, and that is the finding.** Two are flat and two are not:

- **Tool-class denials: 91 / 29, byte-identical across 08-21, 08-22 and 08-28.** Seven days and 36 new transcript records produced *zero* new occurrences. The fix for that row shipped as code (OST-Agent PR #69, which derives the withheld set and names it in the system prompt).
- **Row 5 is effectively flat too** — one new occurrence and one new session in seven days.
- **Row 2 is the opposite: 82 → 91 → 115 occurrences and 69 → 75 → 98 sessions**, a 26% rise in the six days since 08-22. It is now the fastest-growing shape in the corpus. The intervention this row received was not code but a config edit — `product.repos` added to `ost.config.yaml` on 2026-08-09, with a comment recording that six consecutive passes had reported repo sight dead.
- **Row 1 remains the largest shape**, now present in 214 of 435 records — just under half of every session this vault has ever harvested.

**What a reader should take from the contrast, stated once.** The two denial rows had the same symptom and different treatments, and only the one treated in code stopped. That is weak evidence — two rows, no controlled comparison, and the treatments differed in more than code-versus-config — but it is the first time this census has been able to show a row going flat at all, and it points at where the remaining spend is. Rows 1 and 2 together account for the great majority of friction in the corpus and neither has a shipped fix.

**Not acted on here.** Nothing was disposed, no node created, no rung moved. The `ost-agent dispose` backlog described above still stands at zero live dispositions, and this pass had no more ability to drain it than its predecessors — `dispose` is a human's CLI command by design.

*Method note: counts are `rg` occurrence/file counts over the evidence sidecar, not a semantic classification. A record containing a string twice counts twice. This is the same method the earlier rows used.*

## Trend row — 2026-08-29: 448 (+35 since the 413 row)

**This is a trend row, appended rather than inserted into the table above, and the departure is deliberate and visible.** This node's standing instruction is "add a row to the trend table. Do not add an entry," and today's news is exactly the case that instruction covers: +35 records, all in known rows, no new shape. The reason it is down here instead of up there is cost, and a human should settle it rather than let each firing improvise:

- `ost_edit_node` replaces prose wholesale. Inserting one table row means re-emitting all 25,492 characters of this body verbatim, every pass.
- That is not merely expensive, it is the riskiest write available on this surface pointed at the most analytically valuable node in the tree: a single transcription slip loses a correction, a corpus count or a stated bound, recoverable only from git and only by someone who noticed.
- The sibling node "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it" hit the identical trade on 2026-08-27, departed the same way, and asked a human the same question. It is still unanswered, and now two nodes are improvising against two rewrite conventions.

**The ask, so it is not rediscovered a third time:** either bless appending for the pure "+N, no new shape" case — in which case amend the Issues instruction to say so — or confirm the rewrite is worth its cost, in which case future passes should pay it without hesitating. Both answers are fine; the current state, where the instruction says one thing and the cost argues the other, is what produces drift.

**The figures.** Unmapped went 413 (2026-08-26, second firing) → **448**. That is +35 in three days and the largest jump in this log since the +115 of 2026-08-21. Two records arrived during this firing's own ingest and both were read in full:

- `TRANSCRIPT:a66a6eaf-7c98-4a6a-ba2b-2b340e7eaeb5` — row 1 (`File has not been read yet` ×4, `String to replace not found` ×1), plus a path guess (`ls: .githooks: No such file or directory`, homed on "The agent has to guess what resources it's actually working with") and two `InputValidationError` Bash calls, the malformed-call class closed 2026-08-10 and routed to "Two thirds of my calls failed, and each one only told me after I made it".
- `TRANSCRIPT:807bed15-b54c-4915-a002-c04d1d16d1d9` — row 4 (`retry` ×4 across `ost_ingest_inbox` / `ost_next_work`), plus three `ost_create_node` refusals: two instrument rejections and one evidence-rung ceiling refusal.

**Those three refusals are not a seventh row, and it is worth saying why once.** They are the product working as designed and saying so verbosely — the case this node's own shapes table already names under "Other records that must not be filed as friction at all," alongside the stale-recording guard and the pre-write existence check. This firing hit the same class twice itself (two `threshold` refusals for bars lacking a comparator) and both refusals were correct and instructive. A clustering solution still has to tell "product failed" from "product worked as designed," and this pair is a clean fixture for that distinction: same record shape, opposite meaning.

**No new shape. No seventh row.** The six rows above still cover every record read this pass.

**Not acted on.** Nothing was disposed; the backlog still stands at zero live dispositions and `dispose` remains a human's CLI command by design, so this firing had no more ability to drain it than the twenty-odd before it. The unblocking move named in the Issues above is unchanged: one operator, one id, once.

## Trend row — 2026-08-29 (third firing): 453 (+5 since the 448 row)

Kept to a row, per this node's standing instruction. The appending-versus-inserting question the 448 row raised is still open and is **not** restated here; this row follows the same precedent for the same reason, and one unanswered ask is enough.

**The figures.** Unmapped 448 → **453**. Two records arrived during this firing's own ingest and both were read in full; both land in known rows and neither is a new shape.

- `TRANSCRIPT:5c93e6e2-2f20-4fef-b918-e6a5d8ce4b99` — row 2 (`Glob` denied on `/Users/tanner/dev/OST-Agent`) plus row 4 (`retry` ×2 across `ost_ingest_inbox` / `ost_next_work`). Also a **sixth** instance of the within-session grant split: that firing's `Glob` was refused, and this firing's `ost_read_repo` served repo root, `src/`, `test/`, `test/eval/`, `scripts/` and the full text of `test/eval/unfixed-thresholds.test.ts` on first call.
- `TRANSCRIPT:d848539e-fc27-4be1-840b-ff8c515b2e88` — row 1 (`File has not been read yet`, plus the `retry` of the same `Write`) and a `Tests 3 failed | 9 passed` Bash exit 1, the shape held by "A test that failed because the machine was busy looks exactly like one that failed because I broke something".

**No new shape. No seventh row.** The six rows above still cover every record read this pass.

**One cross-reference, because it bears on row 2 and belongs to the node that owns that census rather than to this one.** Row 2 is described above as "the fastest-growing shape in the corpus", on the strength of its cumulative rise. Re-counted this pass and normalised against a denominator that grew at the same time, that reading does not hold up: 23 of the 36 records added between 08-22 and 08-28 carried a path denial (64%), against 7 of the 42 added since (17%). The cumulative share is essentially flat — 18.8% → 22.5% → 22.0%. The full working, and the correction it forces on the "accelerating" reading, is recorded once on "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time", which owns that series. Noted here in one paragraph so a reader of this table is not left with the superseded reading, and not re-derived.

**Not acted on.** Nothing was disposed. The backlog still stands at zero live dispositions and `dispose` remains a human's CLI command by design, so this firing had no more ability to drain it than its predecessors. The unblocking move named in the Issues above is unchanged: one operator, one id, once.

## Trend row — 2026-08-29 (fourth firing): 455 (+2 since the 453 row)

Kept to a row, per this node's standing instruction. The appending-versus-inserting question raised on the 448 row is still open and is deliberately **not** restated here; this row follows the same precedent for the same reason.

**The figures.** Unmapped 453 → **455**. Both new records arrived during this firing's own ingest and both were read in full. Both land in known rows; neither is a new shape.

- `TRANSCRIPT:aedce05b-85db-4d8c-b4d1-cd14c4821a37` — row 4, and in its purest form: 2 friction events, both `retry`, both no-argument (`ost_ingest_inbox`, `ost_next_work`). No `tool_error` at all. Signal-to-noise 0 of 2 — a third instance of the well-behaved-firing-manufactures-its-own-record shape recorded on "A human-edited manifest of loop-prescribed call sequences the harvester suppresses".
- `TRANSCRIPT:c91baa0f-c57b-457b-be78-fe67ace0e1f2` — row 1 (`File has not been read yet` ×3 across Edit and Write, plus the `retry` of the same Edit and Write), and a path guess (`ls: test/cli/first-run-without-key.test.ts: No such file or directory`, homed on "The agent has to guess what resources it's actually working with").

**No new shape. No seventh row.** The six rows above still cover every record read this pass.

**Not acted on.** Nothing was disposed. The backlog still stands at zero live dispositions and `dispose` remains a human's CLI command by design, so this firing had no more ability to drain it than its predecessors. The unblocking move named in the Issues above is unchanged: one operator, one id, once.

## Trend row — 2026-09-10: 679 (+224 since the 455 row of 2026-08-29)

One row, per this node's standing instruction. The append-versus-insert question raised on the 448 row is still open and is not restated.

**The figures.** Unmapped 455 → **679** over twelve days, with no row logged in between. So the firings from 2026-08-30 to 2026-09-09 captured records without adding a trend figure. Their forward checks went to the census on "A human-edited manifest of loop-prescribed call sequences the harvester suppresses", which reports fifteen consecutive checks at zero new needs. This firing's own ingest captured **0** new records, so the whole +224 arrived before this pass.

**Three bodies read in full this pass, all in known rows:** `TRANSCRIPT:0a69f0ff…` (row 1 ×2, four `await` 300s expiries held by "A repeated wait on the same condition resumes and doubles its budget automatically, up to a ceiling set once by hand", and argument-bearing retries); `TRANSCRIPT:030e5db3…` (dated 2026-08-05, so old and not a recurrence: tool-class `permissions to use mcp__` denials plus the row-4 prescribed retries); `TRANSCRIPT:073a51de…` (a `Glob` `InputValidationError`, from the malformed-call class closed 2026-08-10, plus one prescribed retry). No new shape. No seventh row.

**Not acted on.** `withheldByDisposition` is `[]` on this sweep, so live dispositions are still zero. The unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked.

## Trend row — 2026-09-14: 711 (+32 since the 679 row of 2026-09-10)

One row, per this node's standing instruction. This firing's own ingest captured **0** new records, so the +32 arrived between firings. Two bodies were re-read (`030e5db3…`, `0a69f0ff…`), both already scored on the 679 row; no new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-15: 712 (+1 since the 711 row of 2026-09-14)

One row, per this node's standing instruction. This firing's ingest captured **0** new records. Four bodies were read (`0095203e…`, `030e5db3…`, `0a69f0ff…`, `01e55025…`). All fall in rows already on this node: row 1 (read-before-write), row 2 and tool-class denials, row 4 (prescribed retries), and `await` 300s expiries. No new shape and no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move has not changed: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is not available on this surface, so this write has not been checked.

## Trend row — 2026-09-17: 727 (+15 since the 712 row of 2026-09-15)

One row, per this node's standing instruction. This firing's ingest captured **0** new records, so the +15 arrived between firings. Two bodies were re-read (`030e5db3…`, `0a69f0ff…`), both already scored on earlier rows. No new shape and no seventh row. `withheldByDisposition` is still `[]`, so the move that would unblock this is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write has not been checked.

## Trend row — 2026-09-18: 744 (+17 since the 727 row of 2026-09-17)

One row, per this node's standing instruction. This firing's ingest captured **0** new records, so the +17 arrived between firings. Two bodies were re-read (`030e5db3…`, `0a69f0ff…`); both are already scored on earlier rows. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-18 (later firing): 745 (+1 since the 744 row)

One row, per this node's standing instruction. This firing's ingest captured **0** new records. Two bodies were re-read (`030e5db3…`, `0a69f0ff…`); both are already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19: 746 (+1 since the 745 row)

One row, per this node's standing instruction. This firing's ingest captured **0** new records, so the +1 arrived between firings. One body was read in full: `TRANSCRIPT:00b567f9…` (mirrored 2026-09-17), a single `Grep` denial on `/Users/tanner/dev/OST-Agent/src`, which is row 2. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19 (later firing): 747 (+1 since the 746 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:fdfb3666…` (mirrored 0d ago), a single no-argument `retry` of `ost_ingest_inbox` — row 4, a loop-prescribed call with no `tool_error` at all. Two older bodies re-read (`030e5db3…`, `0a69f0ff…`), both already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19 (third firing): 748 (+1 since the 747 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:b78523b4…` (mirrored 0d ago), one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`. That is row 4, a loop-prescribed call. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19 (fourth firing): 749 (+1 since the 748 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:a52988a2…` (mirrored 0d ago), one no-argument `retry` of `ost_ingest_inbox` and no `tool_error` — row 4, a loop-prescribed call. One older body re-read (`0a69f0ff…`), already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`; the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19 (fifth firing): 750 (+1 since the 749 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:5b093633…` (mirrored 0d ago). It holds one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, which is row 4, a call the loop itself prescribes. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-09-19 (sixth firing): 751 (+1 since the 750 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:31a17f64…` (mirrored 0d ago), one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`. That is row 4, a call the loop itself prescribes. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-02: 842 (+91 since the 751 row of 2026-09-19)

One row, per this node's standing instruction. No row was logged for thirteen days, so the +91 is the net arrivals across firings that did not record a figure. This firing's ingest captured **1** record: `TRANSCRIPT:8f9f5412…`, mirrored 0d ago. It holds one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, which is row 4, a call the loop itself prescribes. Two older bodies were re-read (`030e5db3…`, `0a69f0ff…`); both were already scored. No new shape and no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-02 (later firing): 843 (+1 since the 842 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:edaad325…` (mirrored 0d ago), one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`. That is row 4, a call the loop itself prescribes. One older body re-read (`0095203e…`: Monitor `command_substitution` refusal, which is row 5, plus row 1 `File has not been read yet` on a Write); already in known rows. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged. Nothing created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-02 (third firing): 844 (+1 since the 843 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:2213a457…` (mirrored 0d ago). It holds one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, which is row 4, a call the loop prescribes. Six older bodies were re-read (`0a69f0ff…`, `030e5db3…`, `08e10880…`, `0e0cd6f3…`, `0095203e…`, `00c3120a…`, `024ceca3…`). All of them fall in rows 1, 2, 4 and 5, plus the `await` 300s expiries and path guesses already homed elsewhere. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-02 (fourth firing): 845 (+1 since the 844 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:01943433…` (mirrored 0d ago), read in full — one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`. That is row 4, a call the loop itself prescribes, so the previous firing's own ingest produced this firing's only new item. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-04: 877 (+32 since the 845 row of 2026-10-02)

One row, as this node's standing instruction asks. This firing's ingest captured **0** records, so the +32 came in between firings. Three bodies not read before were read in full. `0c766947…` has a path guess (`Grep` on `/Users/tanner/ost-agent-meta/src`), a row 2 `Glob` denial on `/Users/tanner/dev/OST-Agent` and row 4 retries. `09834cbb…` has a `Grep` glob-brace refusal, filed on "Name the engine's published dialect in the tool description and build no validator of our own", plus one row 4 retry. `0915a003…` has one no-argument row 4 retry. No new shape and no seventh row. `withheldByDisposition` is still `[]`, so what would unblock this hasn't changed: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write has not been verified.

## Trend row — 2026-10-05: 885 (+8 since the 877 row of 2026-10-04)

One row, as this node's standing instruction asks. This firing's ingest captured **1** record: `TRANSCRIPT:99d21f04…` (mirrored 0d ago), read in full. It holds one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, so it is row 4, a call the loop itself prescribes. One older body was re-read (`030e5db3…`) and was already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-06: 903 (+18 since the 885 row of 2026-10-05)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:c12d5de4…` (mirrored 0d ago), read in full — one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, which is row 4, a call the loop itself prescribes. One older body re-read (`0a69f0ff…`), already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing created, executed or re-ranked; `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-06 (later firing): 904 (+1 since the 903 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record: `TRANSCRIPT:1e31d81e…` (mirrored 0d ago), read in full. It holds a row 2 `Grep` denial on `/Users/tanner/dev/OST-Agent/src` and a row 4 no-argument `retry` of `ost_ingest_inbox`. It also holds `No such tool available: ost_read_repo`, which is Shape 3 ("the call is made against a tool name the surface does not know") on "The same agent has a different tool surface on every surface I run it on". That string now appears in 5 records across the corpus. One detail is worth stating once: this firing's `ost_read_repo` call worked first time, after the deferred schema was loaded under its full `mcp__ost-agent__` name. So in that record the tool was not withheld. It was called by its bare name before it was loaded. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-06 (third firing): 905 (+1 since the 904 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:28a9b248…` (mirrored 0d ago), and it was read in full. It holds one no-argument `retry` of `ost_ingest_inbox` and no `tool_error`, which is row 4, a call the loop itself prescribes. Two older bodies were re-read (`030e5db3…`, `0a69f0ff…`) and both were already scored. No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-08: 934 (+29 since the 905 row of 2026-10-06)

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:180c684f…` (mirrored 0d ago), read in full: a single row 2 `Grep` denial on `/Users/tanner/dev/OST-Agent/src/eval/buildable.ts`. In this firing, `ost_read_repo` served that same file (23,611 bytes, truncated at the cap) on its first call. That is the within-session grant split again, this time on the identical path, across consecutive firings. This firing also made one stray built-in `Grep` call, which was denied, so the next ingest will carry one more row 2 instance that this pass caused itself. One older body was re-read (`0a69f0ff…`) and was already scored. No new shape, no seventh row. No `INBOX:` id heads the unmapped list, so no hand-dropped note is waiting. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-18: 1122 (+188 since the 934 row of 2026-10-08)

One row, per this node's standing instruction. This firing captured **1** transcript record, `TRANSCRIPT:cff6b9be…`, and read it in full. It holds 8 `retry` events, and every one is a parallel `ost_read_tree`/`ost_next_work`/`ost_read_repo` call from the previous firing, which is row 4 and is already homed on "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". It also captured `USAGE:2026-10-18`: 387 calls, 13 writes (3.4%).

**A whole-corpus check by grep this time, not a sample.** The sidecar holds **1916** `tool_error` events across **781** transcript files. **1731** of them (90%) match a single regex built from the known shapes: rows 1, 2 and 5, plus `exceeds maximum`, `Exit code`, `no product repos`, `No such tool`, `InputValidationError`. This firing listed the 185 that do not match, and they fall into shapes the tree already homes:
- `ost_*` refusals: rung ceilings, `ost_read_repo` wrong-path guesses (`src/instruments` alone about 10 times), title/id misses, git `index.lock`/`cannot lock ref` contention.
- `ScheduleWakeup` missing `prompt` (about 16).
- Monitor compound-command and path blocks.
- `Path does not exist` on Grep/Glob.
- Mangled tool names.

No seventh row. One self-caused instance to expect on the next ingest: this firing's first residue grep used a look-ahead, and ripgrep's default engine refused it. That belongs on "Name the engine's published dialect in the tool description and build no validator of our own".

_Method: Grep counts over `.ost-agent/evidence/TRANSCRIPT_*.md` and two full evidence bodies served by `ost_next_work`. The 185-residue classification is from 80-character excerpts, not full bodies. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-10-18 (later firing): 1123 (+1 since the 1122 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:e400b2a9…`, read in full: 10 `retry` and 1 `tool_error`. Nine of the ten "retries" are reads with **distinct arguments** (`ost_read_tree` on three different nodes, `ost_next_work` on four different evidence ids, two `Read`s at different offsets). They are not repeated calls. That is the misfiling held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". The `tool_error` is a ripgrep look-around rejection, which belongs on "Name the engine's published dialect in the tool description and build no validator of our own". No new shape, no seventh row. This firing also made one built-in `Grep` call against `/Users/tanner/dev/OST-Agent/src`, which was denied (row 2), and `ost_read_repo` served `src/` and `src/ost/sweep.ts` in the same session. That is the grant split again, and the next ingest will carry it. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-18 (later firing): 1124 (+2 since the 1122 row)

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:6ef98676…` (mirrored 0d ago), read in full: 12 `retry` + 1 `tool_error`. The `tool_error` is row 2 (`Grep` denied on `/Users/tanner/dev/OST-Agent/src`). Ten of the twelve retries carry **arguments**, such as `ost_read_tree` on named nodes or `ost_next_work` on named evidence ids, so they are not the no-argument prescribed calls of row 4. They are the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape and no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-10-25: 1283 (+159 since the 1124 row of 2026-10-18)

One row, per this node's standing instruction. No row was written for seven days, so this one carries a rate: about 23 records a day. This firing's ingest captured **1** record, `TRANSCRIPT:cb8a02c1…`, read in full, along with three recent head-of-queue records (`004a28b8…`, `0728b250…`, `05bf8557…`, dated 2026-10-19 to 10-25). All four are the same loop seen before. Each firing re-reads the same held opportunity, the same "Route the humans-required solution…" body and the same head-of-queue evidence ids. The harvester files those distinct-argument reads as `retry`, which is the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". The rest are a ripgrep look-around rejection and a Grep denial on the product's `src/`. That is row 2 again. No new shape and no seventh row. This firing re-read three ids, and the next ingest will file those reads too. `withheldByDisposition` is still `[]`. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## 2026-10-29 — three more records mapped here, none carrying a new need

Read in full on this unattended firing, and mapped onto this node instead of being turned into new opportunities:

- `TRANSCRIPT:c5f5692b-9dea-418f-b00c-cd947a66d1b0` (captured this firing): 6 retries, every one a re-read of a node or evidence record that earlier firings had already read. These include the held opportunity "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it", the evidence record `004a28b8`, and "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue".
- `TRANSCRIPT:004a28b8-1cfe-4c31-9b90-8d942b6880d5`: 11 retries of the same kind, plus one ripgrep look-around refusal. That refusal is already held by "A string I meant literally is read as syntax, so the command fails instead of searching".
- `TRANSCRIPT:05bf8557-4e5b-41d6-ae06-aebdd11dcb40`: 7 retries of the same kind, plus one permission refusal on the product repo's `src/`. That refusal is already held by "A scheduled run finds out its tools are missing only after it has started".

**The pattern across all three.** Consecutive firings re-read the same small set of long nodes before acting: the held opportunity at 11k characters and the routing solution at 28k. Each record then arrives here as fresh evidence of the cost. This firing paid it again. Nothing in these three records names a need the tree lacks, so no opportunity was created.

_Method: three `ost_next_work({evidence})` reads and two `ost_read_tree` node reads. These are observed records of the agent's own usage and ground usability, not desirability. The other 1,356 unmapped records were not read. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-20: 1863 (+580 since the 1283 row of 2026-10-25)

One row, per this node's standing instruction. No row was written for 26 days, so this one carries a rate: about 22 records a day, unchanged from the 23 a day of the previous row. This firing's ingest captured **1** record, `TRANSCRIPT:7cc07630…`, read in full with ten head-of-queue records (`00032886…`, `0018a4eb…`, `004a28b8…`, `00691b0d…`, `0095203e…`, `00b567f9…`, `00f85094…`, `01570f57…`, `02326b78…`, `030e5db3…`). All eleven land in known shapes: row 1 (`Write` on an unread file), row 2 (Grep or Glob denied on the product's `src/`, and withheld `ost_check` / `ost_status` / `ost_flag_humans_required`), row 5's neighbour (Monitor refusing `command_substitution`), two ripgrep syntax refusals (an unclosed `{` glob, a look-around) held by "A string I meant literally is read as syntax, so the command fails instead of searching", and argued re-reads filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape and no seventh row. The new record is itself ten re-reads of the same head-of-queue ids and the same two long nodes this firing also re-read, so the next ingest will file this firing the same way. `withheldByDisposition` is still `[]`. Nothing was created, executed or re-ranked. The other 1,852 unmapped records were not read. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-11-20 (later firing): 1865 (+2 since the 1863 row), and the shown page is now read through

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:99e81fd9…`, read in full with eight head-of-queue records: `004a28b8…` and `02326b78…` (both read by earlier firings) and six the earlier row today did not name (`01960990…`, `01cf7a9d…`, `029d739d…`, `02c9bea3…`, `03143da9…`, `0316ae5c…`). All nine are one shape: argued re-reads filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not", plus the one ripgrep look-around refusal in `004a28b8…` already routed on 2026-10-29. Every one of them is a firing re-reading the same held opportunity, the same routing solution and the same head-of-queue ids. No new shape, no seventh row, no opportunity created.

**For the next firing, so it does not pay this again.** Of the 25 records the sweep shows (alphabetical, unchanged since at least 2026-10-25), 16 have now been read in full across today's two firings and all 16 are known shapes. The nine not read are `0095203e…`, `00c3120a…`, `015d5a7e…`, `01943433…`, `01e55025…`, `021bdd98…`, `022e473f…`, `024ceca3…`, `026cb2bb…`, `02912d97…` less whichever of those the earlier row's ten covered (it named `0095203e…`). Re-reading the 16 buys nothing, and each re-read is itself filed as a `retry` by the next ingest. The 1,840 records behind the page stay unreachable from this surface; that is "Most of my backlog has never been read once, because every firing is shown the same alphabetical first 25".

`withheldByDisposition` is still `[]`. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-11-21: 1883 (+18 since the 1865 row of 2026-11-20), and the shown page is closed at 25 of 25

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:98b89486…`: nine argued re-reads filed as `retry`, the same head-of-queue ids and the same two long nodes as every recent firing.

**The nine head-of-queue records the 2026-11-20 row left unread are now read in full, so all 25 shown records carry a verdict and none names a need the tree lacks.**
- `00c3120a…`, `024ceca3…`: `Write` on an unread file (row 1).
- `015d5a7e…`: a Grep denied a read of `/dev/null`, a permission refusal held by "A scheduled run finds out its tools are missing only after it has started"; plus bare `ost_ingest_inbox` / `ost_next_work` repeats.
- `022e473f…`: `ls: -d: No such file or directory`, a flag read as a path. Held by "A string I meant literally is read as syntax, so the command fails instead of searching" as the nearest shape; it is an argument-order slip and not a quoting one, so that fit is approximate.
- `01943433…`, `01e55025…`: only the loop's own repeated no-argument `ost_ingest_inbox` / `ost_next_work` calls, filed as `retry`.
- `021bdd98…`, `026cb2bb…`, `02912d97…`: argued re-reads filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not".

**For the next firing.** The shown page has not changed since at least 2026-10-25 and is now exhausted: reading any of its 25 again buys nothing and is itself filed as a `retry` by the next ingest. The only unread record a firing can reach is the one its own ingest captures. The 1,858 behind the page stay unreachable from this surface. `withheldByDisposition` is still `[]`.

_Method: ten `ost_next_work({evidence})` reads this firing (the new record plus the nine), and five re-reads of records earlier rows had already covered, which this firing paid before reading the 2026-11-20 row. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (later firing): 1884 (+1 since the 1883 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:7ff4ad7a-ac51-4e2a-af12-78cb10cffa29`, read in full: 22 events, all `retry`, every one an argued re-read — the held opportunity "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it", this node, the routing solution, the `src/eval/buildable.ts` probe, and fifteen head-of-queue evidence ids. That is the previous firing closing the shown page, filed as repetition. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The previous row's advice was only partly followed, and the cost is stated.** This firing re-read three shown-page records (`00032886…`, `004a28b8…`, `02326b78…`) in the same batch as its first read of this node, before the "shown page is exhausted" paragraph had been seen. They said what earlier rows say they say. The other 22 shown records were not re-read. The advice sits at the bottom of a 55KB body, and a firing only reaches it after it has already chosen its first batch of reads; that ordering is why it keeps being paid.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The 1,859 records behind the page stay unreachable from this surface.

_Method: four `ost_next_work({evidence})` reads (one new, three repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (third firing): 1886 (+2 since the 1884 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:a2180250-b849-4f87-980a-09c9922d889d`, read in full: 14 events, all `retry`, every one an argued re-read — the held opportunity, the routing solution, the `src/eval/buildable.ts` probe, seven head-of-queue evidence ids and line-range reads of two long node files. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The advice was missed again, for the reason the previous row gives.** This firing re-read three shown-page records (`00032886…`, `004a28b8…`, `030e5db3…`), the held opportunity, the routing solution and "Maintain a running per-item task list the next pass reads before reconstructing state itself" in its first batch, about 45,000 characters, before reaching this node's tail. Each said what earlier rows say it says. The other 22 shown records were not re-read. Three consecutive firings today have now paid this; advice that lives at the bottom of the node a firing opens last does not get read first.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,861 records behind the page stay unreachable from this surface.

_Method: four `ost_next_work({evidence})` reads (one new, three repeats), three `ost_read_tree` node reads, one `ost_read_repo` probe, two Greps and one tail read of this file. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (fourth firing): 1888 (+2 since the 1886 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:f90abea9-3f81-4de3-a819-119e5d134ae7`, read in full: 10 events, all `retry`, every one an argued re-read — the held opportunity, this node, the routing solution, three other long solution nodes and four head-of-queue evidence ids. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The advice was missed a fourth time today, for the same reason.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `0018a4eb…`, `02326b78…`), the held opportunity and the routing solution in its first batch, about 45,000 characters, before reaching this node's tail. Each said what earlier rows say it says. The other 21 shown records were not re-read. Four firings in one day is enough to say the fix is not a better-worded paragraph here: the one text every firing reads before its first call is the loop's own prompt, which already carries a "corrections already issued" block. A line there ("the 25 shown evidence records are all read; read only the record your own ingest captured; probe `src/eval/buildable.ts` before opening the routing solution") would reach a firing in time. That block is the operator's to edit; no tool on this surface writes it.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,863 records behind the page stay unreachable from this surface.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), three `ost_read_tree` node reads, one `ost_read_repo` probe, and Grep/Read of this file's tail. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (fifth firing): 1889 (+1 since the 1888 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:b47cffc8-ddad-4a10-b72f-96c8bc01328a`, read in full: 13 events, all `retry`, every one an argued re-read — five head-of-queue evidence ids, the held opportunity, this node, the routing solution, two Greps of a persisted tool result, the `src/eval/buildable.ts` probe and the loop's own bare `ost_ingest_inbox` / `ost_next_work`. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The advice was missed a fifth time today.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `02326b78…`, `030e5db3…`) and the held opportunity in its first batch before reaching this node's tail. Each said what earlier rows say it says. The other 21 shown records were not re-read. The fourth firing's diagnosis stands unchanged: the text a firing reads before its first call is the loop's prompt, and that is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so the routing solution's cheap check passed and nothing was written there. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,864 records behind the page stay unreachable from this surface.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), one `ost_read_tree` node read, one `ost_read_repo` probe, and Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (sixth firing): 1890 (+1 since the 1889 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:8a9a56fd-aec7-4824-aa27-0d2b31dce582`, read in full: 13 events, all `retry`, every one an argued re-read — five head-of-queue evidence ids, the held opportunity, this node, the routing solution's tail and the loop's own bare `ost_ingest_inbox`. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The advice was missed a sixth time today.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `02326b78…`, `030e5db3…`) and the held opportunity in its first batch before reaching this node's tail. Each said what earlier rows say it says. The other 21 shown records were not re-read. The fourth firing's diagnosis stands: the text a firing reads before its first call is the loop's prompt, and that is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so the routing solution's cheap check passed and nothing was written there. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,865 records behind the page stay unreachable from this surface.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, and Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (seventh firing): 1891 (+1 since the 1890 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:ea7ecb91-4780-4896-8f04-c546b397838c`, read in full: 13 events, all `retry`, every one an argued re-read — five head-of-queue evidence ids, the held opportunity, this node, Grep/Read of two node files' tails and the loop's own bare `ost_ingest_inbox`. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The advice was missed a seventh time today.** This firing re-read seven shown-page records (`00032886…`, `0018a4eb…`, `004a28b8…`, `00691b0d…`, `0095203e…`, `02326b78…`, `030e5db3…`) and the held opportunity before reaching this node's tail. Each said what earlier rows say it says. The other 18 shown records were not re-read. The fourth firing's diagnosis stands: the text a firing reads before its first call is the loop's prompt, and that is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so the routing solution's cheap check passed and nothing was written there. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,866 records behind the page stay unreachable from this surface.

_Method: eight `ost_next_work({evidence})` reads (one new, seven repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, and Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (eighth firing): 1892 (+1 since the 1891 row), and the shown page stayed closed

One row, per this node's standing instruction, kept short. This firing's ingest captured **1** record, `TRANSCRIPT:1e6f5579-b945-41f9-adbd-0b2818937bb4`, read in full: 18 events, all `retry`, every one an argued re-read by the seventh firing (head-of-queue evidence ids, the held opportunity, this node, the routing solution's tail, the `src/eval/buildable.ts` probe, the loop's bare `ost_ingest_inbox`). Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row in the shapes table, no opportunity created.

**Missed an eighth time today, same cause.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `02326b78…`, `030e5db3…`) and the held opportunity in its first batch, before reaching this tail. Each said what earlier rows say it says. The fourth firing's diagnosis is unchanged and is the only actionable line here: the advice has to sit in the loop's prompt, which is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,867 records behind the page stay unreachable from this surface.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (ninth firing): 1893 (+1 since the 1892 row), and the shown page stayed closed

One row, per this node's standing instruction, kept short. This firing's ingest captured **1** record, `TRANSCRIPT:91e36d92-059d-46cd-bc04-be19f23b4008`, read in full: 12 events, all `retry`, every one an argued re-read by the eighth firing (the held opportunity, this node, five evidence ids, Grep/Read of two node files' tails). Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row in the shapes table, no opportunity created.

**Missed a ninth time today, same cause.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `02326b78…`, `030e5db3…`) and the held opportunity in its first batch, before reaching this tail. Each said what earlier rows say it says. The fourth firing's diagnosis is unchanged: the advice has to sit in the loop's prompt, which is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected. The 1,868 records behind the page stay unreachable from this surface.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), one `ost_read_tree` node read, one `ost_read_repo` probe, Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (tenth firing): 1894 (+1 since the 1893 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:33929cff-6e25-414a-a038-cb8632299a4e`, read in full: 13 events, all `retry`, every one an argued re-read by the ninth firing. Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row in the shapes table, no opportunity created.

**Missed a tenth time today, same cause, and at higher cost.** This firing read fifteen shown-page records, the held opportunity, this node and three bucket solutions before reaching this tail. Every one said what earlier rows say it says. The diagnosis is unchanged: the advice has to sit in the loop's prompt, which is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected.

_Method: fifteen `ost_next_work({evidence})` reads, six `ost_read_tree` node reads, one `ost_read_repo` probe. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-11-21 (eleventh firing): 1895 (+1 since the 1894 row), and the shown page stayed closed

One row, per this node's standing instruction, kept short. This firing's ingest captured **1** record, `TRANSCRIPT:aa32ca2c-73c6-48b5-8623-aae37fe08b94`, read in full: 24 events, all `retry`, every one an argued read by the tenth firing (fifteen evidence ids, the held opportunity, this node, four bucket solutions, a Grep and Read of a persisted tool result, the loop's bare `ost_ingest_inbox`). Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row in the shapes table, no opportunity created.

**Missed an eleventh time today, same cause.** This firing re-read four shown-page records (`00032886…`, `004a28b8…`, `02326b78…`, `030e5db3…`) and the held opportunity in its first batch, before reaching this tail. Each said what earlier rows say it says. The diagnosis is unchanged: the advice has to sit in the loop's prompt, which is the operator's to edit.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected, and no section was added to that node.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), one `ost_read_tree` node read, one `ost_read_repo` listing and one probe, Grep/Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-12-03: 2166 (+271 since the 1895 row of 2026-11-21)

One row, per this node's standing instruction. No row was written for 12 days, so this one carries a rate: about 22 records a day, unchanged from the 2026-11-20 row. This firing's ingest captured **1** record, `TRANSCRIPT:7913875f-c273-4584-968d-af5e710b703b`, read in full: 8 events, all `retry`, every one an argued read by the previous firing (five evidence ids, the held opportunity, the mapped-onto-an-existing-node opportunity, the routing solution). Held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row in the shapes table, no opportunity created.

**Missed again, same cause.** This firing re-read five shown-page records (`00032886…`, `004a28b8…`, `00fb2131…`, `02326b78…`, `0095203e…`) and the held opportunity in its first batch, before reaching this tail. Four said what earlier rows say; `00fb2131…` was mirrored on 2026-11-22, after the page was closed, so the shown page is no longer the 25 that the 2026-11-21 row closed: at least six of today's 25 were mirrored after that date (`00fb2131…`, `00feb186…`, `010f5ac6…`, `012ac34b…`, `01e1d551…`, and by excerpt `01570f57…` at 16 days is older and was already covered). `00fb2131…` is nine argued re-reads, the known shape; the other four newer ones were not opened and by excerpt are `retry`-only records of 6 to 11 events.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected, and no section was added to that node.

_Method: seven `ost_next_work({evidence})` reads (one new, one first read, five repeats), one `ost_read_tree` node read, one `ost_read_repo` probe, Grep/Read of two node files. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

**Correction to the 2026-12-03 row above.** It says "at least six" of today's shown 25 were mirrored after 2026-11-21 and then trails into a clause about `01570f57…`. The count is **five**: `00fb2131…` (11-22), `00feb186…` (11-27), `010f5ac6…` (11-26), `012ac34b…` (11-30), `01e1d551…` (11-26). `01570f57…` was mirrored 2026-11-16 and is not one of them. One of the five was read in full; four were not.

## Trend row — 2026-12-03: 2167

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:f25c3943…` (mirrored 0d ago), read in full: 16 `retry` events and no `tool_error`, all of them the previous firing re-reading the same five evidence bodies and the same three node bodies this firing also read. That is row 4. Four bodies from the shown page were read in full (`00032886…`: two `Grep` glob-brace refusals, homed on "Name the engine's published dialect in the tool description and build no validator of our own"; `0018a4eb…`: row 2; `004a28b8…` and `00fb2131…`: row 4 plus one look-around refusal of the same dialect class). No new shape, no seventh row. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design.

## Trend row — 2026-12-03 (third firing): 2168 (+1 since the 2167 row), and the shown page is closed again at 25 of 25

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:0d001174-7e4b-4c7c-b938-5362d85eb0de`, read in full: 13 `retry` events, all argued reads by the previous firing (three Greps of its own persisted sweep output, five evidence bodies, five node bodies). Row 4, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

**The four shown-page records the earlier 2026-12-03 rows left unopened are now read in full:** `00feb186…` (8 events), `010f5ac6…` (6), `012ac34b…` (11), `01e1d551…` (8). Every event in all four is a `retry` of an argued read: the held opportunity, the mapped-onto-an-existing-node opportunity, the routing solution, the `src/eval/buildable.ts` probe, and head-of-queue evidence ids. Same shape, same home. With `00fb2131…` read earlier today, all five records that entered the shown page after it was closed on 2026-11-21 carry a verdict, so all 25 shown do again.

**For the next firing.** The 25 shown are exhausted until the alphabetical head changes; the only unread record in reach is the one the firing's own ingest captures. Compare the sweep's 25 ids against the 2026-11-21 list plus the five named above before opening any body. This firing paid three repeat reads (`00032886…`, `004a28b8…`, `02326b78…`) before reaching this tail.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected, and no section was added to that node.

_Method: eight `ost_next_work({evidence})` reads (one new, four first reads, three repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-12-03 (fourth firing): 2170 (+2 since the 2168 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:9b1c2af3-dc22-4ea4-9342-c9afc7948e14`, read in full: 14 events. Twelve are `retry` events, all argued reads by the previous firing (four head-of-queue evidence bodies, five node bodies, three Greps of vault files). That is row 4, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". Two are `tool_error` events, both the same `Grep` refusal: a glob opening with a brace alternation of node titles containing commas and spaces, rejected as an unclosed alternate group. That is the dialect class already homed on "Name the engine's published dialect in the tool description and build no validator of our own". No new shape, no seventh row, no opportunity created.

**The shown 25 are the same 25 the third firing closed.** No body on the page needed opening. This firing still paid five repeat reads (`00032886…`, `004a28b8…`, `00fb2131…`, `02326b78…`, `0095203e…`) before reaching this tail, the same miss the last three rows record. The instruction to compare ids first sits at the bottom of a 55KB node that the node read truncates, so a firing meets it only after it has already opened the bodies.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. The standing ideation hold was read and respected, and no section was added to that node.

_Method: six `ost_next_work({evidence})` reads (one new, five repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-12-03 (fifth firing): 2171 (+1 since the 2170 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **1** record, `TRANSCRIPT:f376d461-75fa-46bc-9024-955cb9475998`, read in full: 12 events, all `retry`, every one an argued read by the previous firing (six evidence bodies, two node bodies, two Greps of its own persisted sweep output, two line-range reads of the routing solution). Row 4, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

The shown 25 are the same 25 the third firing closed. This firing paid four repeat reads (`00032886…`, `004a28b8…`, `02326b78…`, `0095203e…`) before reaching this tail, the same miss the last four rows record and for the same reason: the compare-ids-first instruction is at the bottom of a body the node read truncates.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected, and no section was added to that node.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, Grep/Read of two node files. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-12-08: 2240 (+69 since the 2171 row of 2026-12-03)

One row, per this node's standing instruction. About 14 records a day over the five days, down from about 22. This firing's ingest captured **1** record, `TRANSCRIPT:f3f88223-7c44-4c94-bc61-3214f365571f`, read in full: 13 events, all `retry`, every one an argued read by the previous firing (its own persisted sweep output, six evidence bodies, three node bodies, two repo reads). Row 4, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

The shown 25 are the same 25 the 2026-12-03 third firing closed. This firing paid four repeat reads (`00032886…`, `0095203e…`, `00f85094…`, `02326b78…`) before reaching this tail, the same miss the last five rows record.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`. The standing ideation hold was read and respected, and no section was added to that node.

_Method: five `ost_next_work({evidence})` reads (one new, four repeats), two `ost_read_tree` node reads, one `ost_read_repo` probe, Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._

## Trend row — 2026-12-08 (later firing): 2243 (+3 since the 2240 row), and the shown page stayed closed

One row, per this node's standing instruction. This firing's ingest captured **2** records, both read in full: `TRANSCRIPT:288aa37f-8b4a-4acc-a626-47cde9ebed64` (12 events) and `TRANSCRIPT:63fa700e-78df-47ca-804c-317dcc19ab93` (13 events). Every event in both is a `retry` of an argued read by an earlier firing: the held opportunity, this node, the routing solution, head-of-queue evidence ids, the `src/eval/buildable.ts` probe, and Greps and Reads of its own persisted sweep output. Row 4, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape, no seventh row, no opportunity created.

The shown 25 are the same 25 the 2026-12-03 third firing closed. This firing paid one repeat read (`02326b78…`) before reaching this tail, down from four or five in each of the last six rows; the miss has the same cause.

`src/eval/buildable.ts` still probes at 23,611 bytes and `solutionsMissingInstruments` is still 70, so nothing was written on the routing solution. `withheldByDisposition` is still `[]`, so the unblocking move is unchanged: one operator runs `ost-agent dispose` on one id, once. The standing ideation hold was read and respected, and no section was added to that node.

_Method: three `ost_next_work({evidence})` reads (two new, one repeat), two `ost_read_tree` node reads, one `ost_read_repo` probe, Read of two node files' tails. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked. `ost_check` is withheld on this surface, so this write is unverified by design._
