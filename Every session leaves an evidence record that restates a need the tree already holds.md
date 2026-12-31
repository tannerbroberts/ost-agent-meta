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
[[An unmapped item ages out of the queue into a standing backlog line]]
[[One human dismissal can name a class of evidence rather than a single id]]
[[A node may cite many sources, so one distillation discharges the whole cluster]]

**The need.** Self-observation was turned on so the agent's own usage would improve the tool. What it produces is a queue that grows daily, where nearly every record restates a need the tree already holds. The only way the agent can take an item off that queue is to create a node citing it, so honest maintenance would make the tree worse, and every pass chooses between minting a near-duplicate and leaving the item outstanding.

**The way out exists and is a human's.** `ost-agent dispose` ships, is deliberately off the agent surface, and has never been used on this vault (`withheldByDisposition` is `[]`). See "The mechanism, and why no pass found it" below.

## For a firing that meets this node: read this first

1. **Compare the sweep's 25 shown evidence ids against this list before opening any body.** Every id here has been read and names no need the tree lacks. The page is alphabetical and changes only when a new id sorts into it. Open a shown body only if its id is absent, and then add it here.
   - Argued reads filed as `retry`: `002e6017`, `00418fa2`, `00691b0d`, `00f85094`, `00fb2131`, `00feb186`, `010f5ac6`, `012ac34b`, `01570f57`, `018d0245`, `01960990`, `01b5b021`, `01cf7a9d`, `01e1d551`, `021bdd98`, `02326b78`, `02373021`, `026cb2bb`.
   - `00032886`: two `Grep` glob-brace refusals. `004a28b8`: argued reads plus one look-around refusal. `0018a4eb`, `00b567f9`: row 2. `00c3120a`, `024ceca3`: row 1. `0095203e`: row 1 plus a Monitor `command_substitution` refusal. `015d5a7e`: a Grep denied on `/dev/null` plus bare repeats. `01943433`, `01e55025`: only the loop's own no-argument calls. `022e473f`: `ls: -d`, a flag read as a path.
2. **The only unread record in reach is the one this firing's own ingest captured.** Read that one. Since 2026-10-18 it has almost always been the previous firing's argued reads filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not".
3. **Probe before opening the routing solution.** `ost_read_repo` with `probe: true` on `src/eval/buildable.ts`. While it reads 23,611 bytes and `solutionsMissingInstruments` is 70, "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue" has nothing new to say.
4. **The under-served opportunity is held on purpose.** "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it" carries a standing hold in its own prose. Do not ideate under it or add to it.
5. **If the only news is "+N, same shape", write nothing.** The trend is established and another row changes no decision. Write here only for a shape the table below does not hold, a new id for step 1, or a change named in step 6.
6. **What would change this node:** `withheldByDisposition` no longer `[]`, a new shape, or an `INBOX:` id heading the unmapped list (a hand-dropped note is waiting; `INBOX:` sorts before `TRANSCRIPT:`).

**This advice is in the wrong place, and only the operator can move it.** A firing opens this node in the same parallel batch as the bodies it says not to open, so it arrives too late; firings on 2026-12-09, 12-14 and 12-22 all paid that cost. It belongs in the loop's prompt, in the "corrections already issued" block that is read before the first call. No tool on this surface writes that block.

## The six shapes every session-friction record has landed in

A floor, not a spec: rows 5 and 6 were found after the first four.

| # | What the record shows | Where the tree already holds it |
|---|---|---|
| 1 | `File has not been read yet` / `modified since read` / `String to replace not found` | "The file changed after I read it, and the failed edit is how I find out" |
| 2 | `requested permissions to read from …` (denied path grants) | "The agent has to guess what resources it's actually working with"; "A sweep that cannot read its subject reports a clean result" |
| 3 | An unattended firing raising `AskUserQuestion` with nobody watching | "The work I most want to run unattended is the work that keeps needing a decision"; "The whole loop waits on one human command, and nobody is told it is waiting" |
| 4 | Repeated no-argument `ost_next_work` / `ost_ingest_inbox`, which the loop prescribes | "The same refusal is rediscovered every session, because nothing carries the lesson forward" |
| 5 | `Blocked: sleep N followed by …` | "The Monitor tool refuses the exact commands an unattended run needs to check on its own background work"; "My loop spends its time waiting for a check it cannot subscribe to" |
| 6 | A subprocess the agent invoked blocking on an interactive prompt. Not row 3: discipline about the agent's own questions would not prevent it | "My unattended run stops at a prompt that assumes a person is sitting there" |

**Homes for shapes that are not rows.**
- Malformed calls, mangled tool names, JSON parse failures: "Two thirds of my calls failed, and each one only told me after I made it".
- `exceeds maximum allowed` size or tokens: "More reaches my senses than fits in the window where I think".
- Exit 143 and command timeouts: "A test that failed because the machine was busy looks exactly like one that failed because I broke something".
- `await` 300s expiries: "A repeated wait on the same condition resumes and doubles its budget automatically, up to a ceiling set once by hand".
- Ripgrep look-around and glob-brace refusals: "A string I meant literally is read as syntax, so the command fails instead of searching" and "Name the engine's published dialect in the tool description and build no validator of our own".
- `No such tool available: ost_read_repo`: a bare name used before the deferred schema was loaded. "The same agent has a different tool surface on every surface I run it on".

**Not friction at all.** A stale-recording guard firing, a pre-write existence check, or an `ost_create_node` refusal is the product working as designed. A clustering solution has to tell that from failure; `TRANSCRIPT:807bed15-b54c-4915-a002-c04d1d16d1d9` (three designed refusals) is a clean fixture.

## What "mapped" means, settled from the code rather than guessed

From the docstring of `src/knowledge/dispositions.ts`: an item is mapped only when a node's frontmatter `source:` equals its id, **body citations are invisible to the sweep**, and no tool can add a `source:` to an existing node. A node carries one `source:`, so one distillation discharges exactly one id. Mentioning a record in prose, here or anywhere, takes nothing off the queue.

## The mechanism, and why no pass found it

`src/knowledge/dispositions.ts` is an append-only sidecar at `.ost-agent/dispositions/dispositions.jsonl` recording "read and judged redundant". Verdicts are `corroborates` (which must name the node) and `no-genuine-need`. `test/evidence/corroborate-disposition.test.ts` files thirty transcript ids against one opportunity and asserts that all thirty leave `unmappedEvidence`, the records stay on disk, each withheld item is disclosed, no node is created, and the node file is byte-identical afterwards.

It is a human's command on purpose: a pass that could dismiss its own work list has a completion signal that means nothing. Whether that should change is already a node, "An operator would accept a pass dismissing its own work list by written assertion".

**The actionable line for the operator:**

```
ost-agent dispose "TRANSCRIPT:<id>" --kind evidence --verdict corroborates \
  --node "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not" \
  --by <you> --why "argued reads filed as retry"
```

The table above is the routing map for doing it in bulk, and `ost-agent dispositions` prints every live dismissal with its reversal. `evidence.ageOutDays` in `ost.config.yaml` is the other route: it retires items that are both old and redundant.

**What this does not settle.** The capability was read off a committed spec, not observed running. The spec "is blind to whether the filing was right", and nobody has said the operator wants the items dismissed. Confirm one real filing clears one real id first.

## Trend log

The queue has never gone down. Selected points; every per-firing row and captured id is in git.

| Date | Unmapped |
|---|---|
| 2026-08-06 | 65 |
| 2026-08-17 | 244 |
| 2026-08-29 | 448 |
| 2026-09-10 | 679 |
| 2026-10-02 | 842 |
| 2026-10-18 | 1122 |
| 2026-11-20 | 1863 |
| 2026-12-09 | 2255 |
| 2026-12-22 | 2554 |

Since late October it has grown by roughly 22 a day.

## What the trend rows established beyond their figures

- **The queue feeds itself.** Each firing reads the same held opportunity, this node, the routing solution and the head-of-queue ids. The harvester files those reads as friction, and the next firing ingests that record and reads the same things to judge it. The record captured on 2026-12-22 (`TRANSCRIPT:54bb3dce-dd76-4233-bf07-7786ed90b59d`) is 25 `retry` events of this kind.
- **The dominant shape changed on 2026-10-18**, from one or two prescribed no-argument repeats to batches of reads with distinct arguments. Those are not repeated calls.
- **Whole-corpus check, 2026-10-18.** 1916 `tool_error` events across 781 transcript files; 1731 (90%) matched one regex built from the known shapes, and the other 185, classified from 80-character excerpts, fell into shapes the tree already homes.
- **December's errors, 2026-12-22.** A grep of every record timestamped in December found 13 with a `tool_error`: 7 glob-brace refusals, 4 row 2 denials, 1 look-around refusal, 1 `exceeds maximum allowed tokens`. All known. None was row 1, once the largest shape. The most frequent live error is now one the harness's `Grep` raises on a spaced brace group in its `glob` argument.
- **Row counts, 2026-08-28 (435 records), occurrences / sessions.** Row 1: 397 / 214. Row 2: 115 / 98. Row 5: 35 / 32. Tool-class denials (`permissions to use mcp__`): 91 / 29, unchanged since 08-21, after a fix shipped as code (OST-Agent PR #69). Row 2 had been treated by a config edit and was still rising in absolute count, though its share of the corpus was flat (18.8%, 22.5%, 22.0%); "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time" owns that series.
- **Most of the backlog has never been read**, because the page is a fixed alphabetical 25. "Most of my backlog has never been read once, because every firing is shown the same alphabetical first 25".

## The within-session grant split

`Glob`/`Grep` on the product repo is denied while `ost_read_repo` serves the same path in the same session, reproduced at least six times from 2026-08-22 on. "No repo sight" and "no `Glob`" are different statements: a sweep that checks only the built-in file tools reports itself blind while holding a working read channel. Recorded on "A pass that cannot see the repository cannot set an instrument at all".

## Corrections — claims this node made and later falsified

Each was caught by recounting something the node asserted. They are instances of "A measured bar is only re-taken when a pass feels like it, so a fix reads as working long after it stopped".

1. **"Every non-transcript record is mapped, 73 of 73" was false.** The figure was inferred by subtraction, and the arithmetic fitted other splits equally well. Counted on 2026-08-26: `INBOX` 42 of 42 mapped, `USAGE` 5 of 25. So the never-draining property is not specific to transcripts, and a fix at the transcript adapter alone would leave the daily `USAGE` rollup accruing. A `USAGE` record has no friction shape; its candidate homes are "A third of my calls go on re-asking what is outstanding", "Two thirds of my calls failed, and each one only told me after I made it" and "Tests get written and instrumented all day, and not one of them has ever been run".
2. **A standing prediction cleared and nothing noticed.** This node said `INBOX:2026-07-24-friction-a-backgrounded-session-leaves-no-marker-of-where.md` would reappear every pass until a human repaired its mapping. It no longer does. Whether it was fixed or merely re-cited is unknown.
3. **"All three solutions remain unbuilt" (2026-08-17) was false.** At least two are built; see the mechanism section.

## Litmus test and what sits beneath

Passes: cluster records by signature before the queue sees them; let a record corroborate an existing opportunity; record a read-and-skipped judgement; or emit one rolling record per shape at the adapter. Candidates for all four sit beneath this node.

Unvalidated. Distilled from the tree's own instrumentation, so well-grounded on what happened and not on what an operator would want done about it. The `observed` rung covers the friction records' existence and content; it does not cover the claim that a smaller queue is preferable, which is nobody's stated preference.

## Issues
- 2026-12-22 Folded the per-firing trend rows and three dated sections, and changed the rule for future sweeps from "add a row" to "write nothing unless something changed" (step 5). A human who wants the per-firing log back can restore it from git.
- What unblocks this is an operator running `ost-agent dispose` once, on one id, to confirm a filing clears it in practice.

### Merged from "Evidence that only confirms a need I already recorded still arrives as work I have to clear" — 2026-12-27

From "Evidence that only confirms a need I already recorded still arrives as work I have to clear" (distilled 2026-08-07 from `TRANSCRIPT:49d6b2d3-b867-4996-9d9d-8f10dd0871de`, with sessions `3a54bb43`, `32cac6f7` and `2a4bcf6e` sampled; rung `observed`):

**Frequency is lost as well as attention.** A need observed 76 times and a need observed once look identical once each has a node. The count is the most interesting number in the corpus, and the tree has no way to hold it on the need it bears on.

**What this is not.** It is not a request to auto-map evidence. Deciding that a new observation is an instance of an existing need is a judgement, and its errors hide novelty. The need is for that judgement to be recordable, so that frequency accumulates on the node and the queue shows what is genuinely unread.

### Merged from "Near-identical evidence can only be discharged by giving each copy its own node" — 2026-12-27

From "Near-identical evidence can only be discharged by giving each copy its own node" (source `TRANSCRIPT:3b9eaea5-d098-4f47-ad0a-65871012d639`, rung `assertion`; it sat under "The pass never says it is done, so I can't tell when to stop paying for compute"):

**The missing unit is the class.** `ost-agent dispose` dismisses one id per invocation, but what an operator judges is a class, such as "session-friction records whose only content is a permission this surface does not hold". Paying per member for a judgement made once is the cost that scales the wrong way, because the loop manufactures new members by running. This is not an argument for handing dismissal to a pass.

**Whose problem this is.** Any operator who turns on a mechanical channel (transcripts, usage, a webhook) buys a stream where most records restate one fact. Hand-written inbox notes do not have this property.

**The candidates it brings disagree about the answer:** let one human judgement cover a named class, or let a node cite many sources. The first is dismissal, the second distillation.

**Auditing is cheap, discharging is not.** Evidence records are ordinary files, so a few `Grep` calls can audit the whole corpus without one `ost_next_work` call per body. That discharges none of them. Its corpus counts by signature (2026-08-10 over 177 records, 2026-08-21 over 351) are in git. Two classes they name that the shapes table does not: an unquoted `===` banner expanded by zsh (about 22 sessions, held by "A string I meant literally is read as syntax, so the command fails instead of searching"), and `ScheduleWakeup` called without `prompt` (about 17 sessions, held by "Two thirds of my calls failed, and each one only told me after I made it").

## History
- 2026-08-06 → 2026-08-17: 20 consecutive sweeps read new arrivals, confirmed each lands in a known row, and mapped none — trend 65 → 73 → 84 → 92 → 100 → 102 → 105 → 107 → 113 → 115 → 119 → 122 → 123 → 124 → 126 → 129 → 131 → 132 → 133 → 134 → 209 → 210 → 212 → **244** (2026-08-17). No new friction shape has been found since the fifth-row question closed on 2026-08-10. The queue has never gone down. Full per-sweep detail (session IDs, individual record reads, corpus-grep methodology) is preserved in git history on this node prior to this edit.
- 2026-08-17 body compressed (this edit) — 20 near-identical dated entries folded into the standing finding above; nothing dropped, see git log.
- 2026-08-17 body edited — 20 consecutive pass-entries (2026-08-06 through 2026-08-17) grew this node to 58KB, each reaching the identical conclusion — map none, queue does not drain — restated in full prose every time. Compressing to the standing finding plus a compact trend log, per the precedent already set on the Outcome node's 2026-08-04 edit ("each restated what the tree already knew structurally... git holds every one"). No claim is dropped; git history holds the full prior text.
- 2026-08-23 body edited — Seven dated entries — five of them written on 2026-08-22 alone — had grown this node to 27KB arranged chronologically, which made it actively misleading rather than merely long: the body's opening still asserted "there is no tool call that records read-and-judged-redundant... that gap is real product debt", and the entry proving that false (`ost-agent dispose` exists and ships) sat 20KB below it. The 2026-08-21 addendum's "every non-transcript record is mapped, 73 of 73" was likewise left standing above the entry that counted 18 unmapped USAGE records and falsified it. A reader going top-down met two overturned claims before their corrections. Restructured to state current truth first, with a Corrections subsection preserving the full lineage of what was claimed, what falsified it, and how — because which claims were overturned and by what method is itself the most transferable finding on this node. Every shape, corpus count, trend figure, session id, named node, named spec file and stated bound is carried across; today's record (392) is added as a trend row rather than an eighth entry. No claim dropped; git holds the prior text.
- 2026-08-23 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's two new records (`e42ae959…`, `d2c8dbf0…`) both land in known rows 1, 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's 2026-08-23 Issues bullet into the table as its own row: it was written as an entry only because it recorded a mid-sweep discrepancy (392 → 393) the table could not then express, and leaving it as a bullet violates the rule it was written under. Nothing else is touched — every shape, corpus count, session id, named node, named spec, correction and stated bound is carried across verbatim.
- 2026-08-26 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's one new record (`TRANSCRIPT:e8429bbc…`) lands in known rows 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's "Trend row, folded in here rather than added to the table" paragraph out of Correction 3 and into the table where it belongs: it was written as prose only because that firing was already editing for a different reason, and leaving a trend figure outside the trend log is the exact drift the rule exists to prevent — a reader checking the table would have seen 395 as the latest when 412 was recorded 20KB below. Nothing else is touched: every shape, corpus count, session id, named node, named spec, correction, stated bound and the whole of Correction 3's substance is carried across verbatim.
- 2026-12-09 body edited, dropping `## Trend row — 2026-08-29: 448 (+35 since the 413 row)`, `## Trend row — 2026-08-29 (third firing): 453 (+5 since the 448 row)`, `## Trend row — 2026-08-29 (fourth firing): 455 (+2 since the 453 row)`, `## Trend row — 2026-09-10: 679 (+224 since the 455 row of 2026-08-29)`, `## Trend row — 2026-09-14: 711 (+32 since the 679 row of 2026-09-10)`, `## Trend row — 2026-09-15: 712 (+1 since the 711 row of 2026-09-14)`, `## Trend row — 2026-09-17: 727 (+15 since the 712 row of 2026-09-15)`, `## Trend row — 2026-09-18: 744 (+17 since the 727 row of 2026-09-17)`, `## Trend row — 2026-09-18 (later firing): 745 (+1 since the 744 row)`, `## Trend row — 2026-09-19: 746 (+1 since the 745 row)`, `## Trend row — 2026-09-19 (later firing): 747 (+1 since the 746 row)`, `## Trend row — 2026-09-19 (third firing): 748 (+1 since the 747 row)`, `## Trend row — 2026-09-19 (fourth firing): 749 (+1 since the 748 row)`, `## Trend row — 2026-09-19 (fifth firing): 750 (+1 since the 749 row)`, `## Trend row — 2026-09-19 (sixth firing): 751 (+1 since the 750 row)`, `## Trend row — 2026-10-02: 842 (+91 since the 751 row of 2026-09-19)`, `## Trend row — 2026-10-02 (later firing): 843 (+1 since the 842 row)`, `## Trend row — 2026-10-02 (third firing): 844 (+1 since the 843 row)`, `## Trend row — 2026-10-02 (fourth firing): 845 (+1 since the 844 row)`, `## Trend row — 2026-10-04: 877 (+32 since the 845 row of 2026-10-02)`, `## Trend row — 2026-10-05: 885 (+8 since the 877 row of 2026-10-04)`, `## Trend row — 2026-10-06: 903 (+18 since the 885 row of 2026-10-05)`, `## Trend row — 2026-10-06 (later firing): 904 (+1 since the 903 row)`, `## Trend row — 2026-10-06 (third firing): 905 (+1 since the 904 row)`, `## Trend row — 2026-10-08: 934 (+29 since the 905 row of 2026-10-06)`, `## Trend row — 2026-10-18: 1122 (+188 since the 934 row of 2026-10-08)`, `## Trend row — 2026-10-18 (later firing): 1123 (+1 since the 1122 row)`, `## Trend row — 2026-10-18 (later firing): 1124 (+2 since the 1122 row)`, `## Trend row — 2026-10-25: 1283 (+159 since the 1124 row of 2026-10-18)`, `## 2026-10-29 — three more records mapped here, none carrying a new need`, `## Trend row — 2026-11-20: 1863 (+580 since the 1283 row of 2026-10-25)`, `## Trend row — 2026-11-20 (later firing): 1865 (+2 since the 1863 row), and the shown page is now read through`, `## Trend row — 2026-11-21: 1883 (+18 since the 1865 row of 2026-11-20), and the shown page is closed at 25 of 25`, `## Trend row — 2026-11-21 (later firing): 1884 (+1 since the 1883 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (third firing): 1886 (+2 since the 1884 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (fourth firing): 1888 (+2 since the 1886 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (fifth firing): 1889 (+1 since the 1888 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (sixth firing): 1890 (+1 since the 1889 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (seventh firing): 1891 (+1 since the 1890 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (eighth firing): 1892 (+1 since the 1891 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (ninth firing): 1893 (+1 since the 1892 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (tenth firing): 1894 (+1 since the 1893 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (eleventh firing): 1895 (+1 since the 1894 row), and the shown page stayed closed`, `## Trend row — 2026-12-03: 2166 (+271 since the 1895 row of 2026-11-21)`, `## Trend row — 2026-12-03: 2167`, `## Trend row — 2026-12-03 (third firing): 2168 (+1 since the 2167 row), and the shown page is closed again at 25 of 25`, `## Trend row — 2026-12-03 (fourth firing): 2170 (+2 since the 2168 row), and the shown page stayed closed`, `## Trend row — 2026-12-03 (fifth firing): 2171 (+1 since the 2170 row), and the shown page stayed closed`, `## Trend row — 2026-12-08: 2240 (+69 since the 2171 row of 2026-12-03)`, `## Trend row — 2026-12-08 (later firing): 2243 (+3 since the 2240 row), and the shown page stayed closed` — 57 appended "Trend row" sections (2026-08-29 to 2026-12-08) had grown this node to 55KB, and the one instruction that saves a firing its repeat reads sat at the bottom of a body the node read truncates; at least 19 consecutive firings recorded paying those repeats for that reason. Folded the 57 rows and the 2026-10-29 entry into the trend table plus one section of the distinct findings they carried, and moved the instruction to the top. Every other section is reproduced verbatim; every figure, session id, named node and stated bound from the dropped rows is carried into the table or the findings section; git holds the prior text.
- 2026-12-22 body edited, dropping `## What the trend rows established beyond their figures (folded 2026-12-08)`, `## The within-session grant split, now reproduced four times`, `## Correction 3 — the non-transcript unmapped count, measured (2026-08-26)`, `## 2026-08-28 — corpus census refreshed, and one row has stopped growing`, `## Correction to the 2026-12-08 fold — two counts in it are wrong`, `## Trend row — 2026-12-09`, `## Trend row — 2026-12-09 (later firing)`, `## Trend row — 2026-12-09 (third firing)`, `## Trend row — 2026-12-09 (fourth firing)`, `## Trend row — 2026-12-09 (fifth firing)`, `## Trend row — 2026-12-09 (sixth firing)`, `## Trend row — 2026-12-09 (eighth firing)`, `## Trend row — 2026-12-09 (tenth row today)`, `## Trend row — 2026-12-09 (eleventh row today)`, `## Trend row — 2026-12-10 (UTC)`, `## Trend row — 2026-12-14`, `## Trend row — 2026-12-14 (late firing)`, `## Trend row — 2026-12-19`, `## Trend row — 2026-12-20`, `## Trend row — 2026-12-22` — The body had passed 60K characters while ost_read_tree serves 50K, so the newest rows and the additions to the read-first list were invisible to every firing that used the tool. Earlier firings deferred the fold because they could not see the whole body; this one read the full file from disk. Folded the per-firing trend rows, the 2026-08-26 and 2026-08-28 counts and the fold correction into shorter sections, brought the read-first id list up to date, and stopped asking for a row per firing. This is a condensation, not a verbatim carry: per-firing captured ids and intermediate trend figures now live only in git.
- 2026-12-27 merged "Evidence that only confirms a need I already recorded still arrives as work I have to clear" into this node and deleted its file — Same claim, same parent, same rung: a record that restates a held need can only leave the queue by creating a node, so each pass chooses between a near-duplicate and an item left outstanding. No solution would serve one and not the other; both already held a corroboration candidate and a group-by-signature candidate. Its source record is still the source: of five other nodes, so it does not return to the queue. (carried 1 reserved section(s) across)
- 2026-12-27 merged "Near-identical evidence can only be discharged by giving each copy its own node" into this node and deleted its file — Same claim: records that restate one fact can each be discharged only by a node of their own. Every candidate under either node (class dismissal, multi-source nodes, rolling up at the adapter, corroboration) serves both. The survivor holds the higher rung (observed against assertion) and the read-first guidance. The source record is still the source: of its solutions, so it does not return to the queue. (carried 1 reserved section(s) across)
- 2026-12-27 link "An evidence item can be filed as corroboration of a node that already exists" repointed to "Let a friction record corroborate an existing opportunity instead of demanding a new node" — that node was merged away
- 2026-12-27 link "The transcript adapter rolls near-identical sessions into one record before storing them" repointed to "Cluster friction records by signature before the queue sees them" — that node was merged away
- 2026-12-27 link "The queue groups identical friction shapes into one item with a count" repointed to "Cluster friction records by signature before the queue sees them" — that node was merged away

## History

- 2026-08-07 — Distilled from the unattended transcript corpus during a maintenance pass. Sampled sessions 49d6b2d3 (6 of 10 events were permission refusals across three withheld ost_* tools), 3a54bb43 (three consecutive read-before-write refusals plus a dirty-worktree git failure), 32cac6f7 (read-before-write again, then an operator rejection), 2a4bcf6e (a clarifying question raised inside an unattended firing). Every one of those instances an opportunity the tree already carries.

## History
- 2026-08-10 body edited — The first wording claimed the tree offers exactly one way to take an evidence record off the outstanding list. That is false and this pass verified it false: `ost-agent dispose --kind evidence` ships, pinned by `test/cli/dispose.test.ts`, which dismisses an evidence id with an author, a reason and a one-command reversal. Leaving the overstatement in would have sent a reader to build an escape hatch that already exists. The need survives the correction and is sharper for it — the escape is per-record and human-only, so the cost is linear in a stream that grows from being worked.

## Addition to the step 1 id list — 2026-12-27

`005ca37f` is back on the shown page because a merge removed the node that cited it as `source:`. Read in full: rows 1 and 6, plus an unquoted `===` expanded by zsh and a git pathspec that matched no file. The first three are already homed above; the pathspec miss is one occurrence of a wrong path, held by "I probe for files that were never there, because nothing hands me the layout of the workspace I am in" (matched by title). No need to open it again.

## Correction to step 3 of the read-first list (2026-12-30)

Step 3 compares against 23,611 bytes and a bucket of 70. Both have changed: `src/eval/buildable.ts` is 29,243 bytes and `solutionsMissingInstruments` is **37**, because solutions with a `humans-required` test no longer count. Use 37 as the figure to compare against. While it holds, skip the instrument bucket: what remains needs a person's `ost-agent lane --set`.

Steps 1, 2, 4 and 5 held today. All 25 shown ids are on the step 1 list, and the one record this firing captured was the previous firing's reads filed as `retry`. Unmapped: 2745.

## Correction to 'What "mapped" means' (2026-12-30): one new node can now discharge many records

That section says a node carries one `source:`, so one distillation discharges exactly one id. That is no longer true. `ost_create_node` takes a list of sources, and every id in it leaves the queue. The node is ranked by its weakest source.

**What a firing should do differently:** if several records show a need the tree lacks, write one node and list every record you read. **What stays the same:** no tool adds a source to an existing node, so a record that restates a need already here still cannot be cleared by a pass. Do not create a second copy of a node just to carry a list.

**Newly read, no need to open again:** `06c236d7`, an attended-style build session (Bash calls filed as `retry`, two missing-path `ls` or `grep` exits, and two `buildable: BLOCKED` exits that were the answer being asked for; that last shape is held by "A command whose non-zero exit was the answer I wanted is filed as something that went wrong"). Only its first 25 of 26 events are shown. `68de9857` is an earlier discovery firing's own reads filed as `retry`, with two errors among the 22 events the record does not show.

_Correction to the paragraph above: `06c236d7` is labelled an unattended firing by its own record. "Attended-style" was my guess from its Bash calls and should be ignored. That its two `Exit code 2` errors were missing paths is also inferred from truncated output._

## Correction to step 2 (2026-12-30): a build session's record can hide a result

Step 2 says the newly captured record is almost always the previous firing's reads. Two of today's three were not. `62429b01` and `a89c5a6f` are build-loop sessions, and their `retry` lines hid a finished experiment: an assumption came out false, and nothing on the tree except a red instrument line said so.

**What to do differently:** if a new record contains `Write` calls to `last-report.txt` or a PR body, the session built something. Read the report's visible text, find the test it names, and check that the test carries a verdict. The excerpt is cut short; a `Grep` with `-o` and a bounded match (`.{0,420}`) on that session's raw `.jsonl` returns the rest, while an unbounded match is omitted as too long.

**Read, no need to open again:** `62429b01`, `a89c5a6f` (both now weighed in the verdict on "Count how many registered subcommands need an allowlist entry before the list stops meaning anything") and `960edc16` (an earlier discovery firing's reads). All 25 shown ids were on the step 1 list and the instrument bucket is still 37.

## Newly read (2026-12-30, later firing), no need to open again

`8fa3fb59`: the previous discovery firing's reads filed as `retry`; it holds 50 events and shows 25, and its two errors are not among those shown. `2a2d8f4a`: a build-loop session on the refuted "unwired commands" target; its result reached the tree through the build loop's `INBOX:` note of the same day.

## Newly read (2026-12-31 UTC), no need to open again

- `5ce64a9d`: the previous discovery firing's reads filed as `retry`; 27 events, 25 shown, one error a denied read of the build report.
- `1abffb71`, `0f069d58`, `ed749d7e`, `bde7da16`, `a777c473`: build sessions on the "unwired commands" target. Two of them reported something the tree lacked, now on "One stuck build uses up every firing while other work waits behind it".

**Step 2's correction paid off again.** `0f069d58` had been on disk since the firing before last, and its visible excerpt ends at "New finding, c…". An excerpt that stops there is worth one bounded `Grep` of that session's raw log.

All 25 shown ids were already on the step 1 list, and the instrument bucket is still 37.

## Correction (2026-12-31 UTC): attaching a record to an existing node now clears it

The sections above say a record that restates a known need cannot be cleared by a pass. It can: `ost_add_evidence` with the record's id takes it off the queue. Fifteen were cleared this way today (2771 to 2756). The method and its limits are on "I map evidence the way the method says — onto an existing node — and the queue counts it as untouched".

**What this changes in the read-first list.** Step 1 says not to open a listed id again. That was right while nothing could be done with it. Now, open it if you are going to attach it. The shapes table says which node each kind belongs to.

**Cleared today, so no longer on the page:** `002e6017`, `00032886`, `0018a4eb`, `00418fa2`, `004a28b8`, `005ca37f`, `00691b0d`, `0095203e`, `00b567f9`, `00c3120a`, `00f85094`, `015d5a7e`, `01943433`, and today's two captures, `05f6cb4d` and `e8f801e4`.

**One reading tip.** A build session's raw log also quotes the previous report. In `05f6cb4d` the first match for "Built nothing" was the older one. Match on words from the record's own `Write` line instead.
