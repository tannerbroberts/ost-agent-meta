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

## For a firing that meets this node: read this first

Written 2026-12-08, at the top on purpose. From 2026-11-21 to 2026-12-08 at least nineteen consecutive firings recorded re-reading evidence bodies and long nodes that earlier firings had already judged, because this advice sat at the bottom of a body the node read truncates.

1. **Compare the sweep's 25 shown evidence ids against this list before opening any body.** All 25 carry a verdict and none names a need the tree lacks: `00032886…` (two `Grep` glob-brace refusals, homed on "Name the engine's published dialect in the tool description and build no validator of our own"), `0018a4eb…` (row 2), `00418fa2…` (13 argued reads filed as `retry`, read 2026-12-08), `004a28b8…` (argued reads plus one ripgrep look-around refusal), `00691b0d…`, `00f85094…`, `01570f57…` (known shapes, read 2026-11-20), `0095203e…` (Monitor `command_substitution` refusal plus row 1), `00b567f9…` (row 2), `00c3120a…`, `024ceca3…` (row 1), `00fb2131…`, `00feb186…`, `010f5ac6…`, `012ac34b…`, `01e1d551…`, `01960990…`, `01cf7a9d…`, `021bdd98…`, `026cb2bb…`, `02326b78…` (argued reads filed as `retry`), `015d5a7e…` (a Grep denied on `/dev/null` plus bare repeats), `01943433…`, `01e55025…` (only the loop's own no-argument calls), `022e473f…` (`ls: -d`, a flag read as a path). The page is alphabetical by id and changes only when a new id sorts into it. Open a shown body only if its id is not in this list.
2. **The only unread record in reach is the one this firing's own ingest captured.** Read that one. Since 2026-10-18 every such record has been the previous firing's argued reads filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not".
3. **Probe before opening the routing solution.** `ost_read_repo` with `probe: true` on `src/eval/buildable.ts`. While it reads 23,611 bytes and `solutionsMissingInstruments` is 70, "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue" has nothing new to say and needs no read.
4. **The under-served opportunity is held on purpose.** "The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it" carries a standing hold in its own prose. Do not ideate under it and do not add a section to it.
5. **If the only news is "+N, same shape", append one `## Trend row` section of two or three lines, or nothing.** Give the figure, the captured id and its shape. Do not restate the hold, the probe or the method. When about ten rows have accumulated, fold them into the table below as this edit did.
6. **What would actually change this node:** `withheldByDisposition` no longer `[]` (an operator ran `ost-agent dispose`), a record in a shape the table below does not hold, or an `INBOX:` id heading the unmapped list (a hand-dropped note is waiting).

The fourth firing of 2026-11-21 diagnosed that this advice belongs in the loop's own prompt, whose "corrections already issued" block every firing reads before its first call. That block is the operator's to edit; no tool on this surface writes it. This section is the nearest place a tool can reach.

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
| 2026-08-29 | 448 | +35 in three days, the largest jump since the +115 of 2026-08-21. `TRANSCRIPT:a66a6eaf-7c98-4a6a-ba2b-2b340e7eaeb5`: row 1 (`File has not been read yet` ×4, `String to replace not found` ×1), a path guess (`ls: .githooks: No such file or directory`, homed on "The agent has to guess what resources it's actually working with") and two `InputValidationError` Bash calls (malformed-call class). `TRANSCRIPT:807bed15-b54c-4915-a002-c04d1d16d1d9`: row 4 (`retry` ×4) plus three `ost_create_node` refusals (two instrument rejections, one rung-ceiling refusal). |
| 2026-08-29 (3rd firing) | 453 | `TRANSCRIPT:5c93e6e2-2f20-4fef-b918-e6a5d8ce4b99`: row 2 (`Glob` denied on `/Users/tanner/dev/OST-Agent`) plus row 4 (`retry` ×2); a **sixth** grant-split instance (that firing's `ost_read_repo` served repo root, `src/`, `test/`, `test/eval/`, `scripts/` and `test/eval/unfixed-thresholds.test.ts`). `TRANSCRIPT:d848539e-fc27-4be1-840b-ff8c515b2e88`: row 1 plus a `Tests 3 failed \| 9 passed` Bash exit 1, the machine-busy shape. |
| 2026-08-29 (4th firing) | 455 | `TRANSCRIPT:aedce05b-85db-4d8c-b4d1-cd14c4821a37`: two no-argument `retry` events and no `tool_error`, signal 0 of 2. `TRANSCRIPT:c91baa0f-c57b-457b-be78-fe67ace0e1f2`: row 1 ×3 across Edit and Write plus a path guess (`ls: test/cli/first-run-without-key.test.ts: No such file or directory`). |
| 2026-09-10 | 679 | +224 over twelve days with no row between. Ingest captured 0. Read: `0a69f0ff…` (row 1 ×2, four `await` 300s expiries, argued retries), `030e5db3…` (dated 2026-08-05: tool-class `permissions to use mcp__` denials plus row 4), `073a51de…` (a `Glob` `InputValidationError` plus one prescribed retry). |
| 2026-09-14, -15, -17 | 711, 712, 727 | Ingest captured 0 each time. Bodies read: `0095203e…`, `030e5db3…`, `0a69f0ff…`, `01e55025…`. Rows 1, 2, 4, tool-class denials and `await` expiries. |
| 2026-09-18 (two firings) | 744, 745 | Ingest captured 0. Re-reads of `030e5db3…`, `0a69f0ff…`. |
| 2026-09-19 (six firings) | 746 → 751 | `00b567f9…` read: one `Grep` denial on `/Users/tanner/dev/OST-Agent/src`, row 2. Five captured records, each one no-argument `retry` of `ost_ingest_inbox` and no `tool_error` (row 4): `fdfb3666…`, `b78523b4…`, `a52988a2…`, `5b093633…`, `31a17f64…`. |
| 2026-10-02 (four firings) | 842 → 845 | +91 over thirteen days with no row between. Four captured records, each one no-argument `retry` of `ost_ingest_inbox`: `8f9f5412…`, `edaad325…`, `2213a457…`, `01943433…`. Older bodies read: `0a69f0ff…`, `030e5db3…`, `08e10880…`, `0e0cd6f3…`, `0095203e…`, `00c3120a…`, `024ceca3…`, all rows 1, 2, 4, 5, `await` expiries or path guesses. |
| 2026-10-04 | 877 | Ingest captured 0. `0c766947…` (a path guess, `Grep` on `/Users/tanner/ost-agent-meta/src`; a row 2 `Glob` denial; row 4), `09834cbb…` (a `Grep` glob-brace refusal plus one row 4 retry), `0915a003…` (one no-argument retry). |
| 2026-10-05 | 885 | `99d21f04…`: one no-argument retry. |
| 2026-10-06 (three firings) | 903, 904, 905 | `c12d5de4…` and `28a9b248…`: one no-argument retry each. `1e31d81e…`: row 2, row 4 and `No such tool available: ost_read_repo`. |
| 2026-10-08 | 934 | `180c684f…`: one row 2 `Grep` denial on `/Users/tanner/dev/OST-Agent/src/eval/buildable.ts`, while `ost_read_repo` served the same file in the reading firing. No `INBOX:` id headed the list. |
| 2026-10-18 (three firings) | 1122, 1123, 1124 | +188 in ten days. `cff6b9be…` (8 `retry`, all parallel argued reads); `USAGE:2026-10-18` (387 calls, 13 writes, 3.4%); `e400b2a9…` (10 `retry`, nine with distinct arguments, plus a ripgrep look-around rejection); `6ef98676…` (12 `retry`, ten argued, plus row 2). Whole-corpus grep, see below. |
| 2026-10-25 | 1283 | About 23 records a day. `cb8a02c1…`, `004a28b8…`, `0728b250…`, `05bf8557…`: argued re-reads filed as `retry`, a look-around rejection, a row 2 denial. |
| 2026-10-29 | not recorded | `TRANSCRIPT:c5f5692b-9dea-418f-b00c-cd947a66d1b0` (6 argued re-reads), `TRANSCRIPT:004a28b8-1cfe-4c31-9b90-8d942b6880d5` (11, plus a look-around refusal held by "A string I meant literally is read as syntax, so the command fails instead of searching"), `TRANSCRIPT:05bf8557-4e5b-41d6-ae06-aebdd11dcb40` (7, plus a permission refusal on the product's `src/` held by "A scheduled run finds out its tools are missing only after it has started"). |
| 2026-11-20 (two firings) | 1863, 1865 | +580 in 26 days, about 22 a day. Captured `7cc07630…` and `99e81fd9…`. Sixteen head-of-queue bodies read across the two firings, all known shapes. |
| 2026-11-21 (eleven firings) | 1883, 1884, 1886, 1888, 1889, 1890, 1891, 1892, 1893, 1894, 1895 | The shown page was closed at 25 of 25. Captured, in order, every event an argued re-read filed as `retry`: `98b89486…` (9), `7ff4ad7a-ac51-4e2a-af12-78cb10cffa29` (22), `a2180250-b849-4f87-980a-09c9922d889d` (14), `f90abea9-3f81-4de3-a819-119e5d134ae7` (10), `b47cffc8-ddad-4a10-b72f-96c8bc01328a` (13), `8a9a56fd-aec7-4824-aa27-0d2b31dce582` (13), `ea7ecb91-4780-4896-8f04-c546b397838c` (13), `1e6f5579-b945-41f9-adbd-0b2818937bb4` (18), `91e36d92-059d-46cd-bc04-be19f23b4008` (12), `33929cff-6e25-414a-a038-cb8632299a4e` (13), `aa32ca2c-73c6-48b5-8623-aae37fe08b94` (24). |
| 2026-12-03 (five firings) | 2166, 2167, 2168, 2170, 2171 | +271 in twelve days, about 22 a day. Captured: `7913875f-c273-4584-968d-af5e710b703b` (8 argued reads), `f25c3943…` (16), `0d001174-7e4b-4c7c-b938-5362d85eb0de` (13), `9b1c2af3-dc22-4ea4-9342-c9afc7948e14` (12 argued reads plus two `Grep` glob-brace refusals), `f376d461-75fa-46bc-9024-955cb9475998` (12). Five records had sorted into the shown page since 2026-11-21 and were read in full, closing it again. |
| 2026-12-08 (two firings) | 2240, 2243 | About 14 a day over five days, down from about 22. Captured: `f3f88223-7c44-4c94-bc61-3214f365571f` (13 argued reads), `288aa37f-8b4a-4acc-a626-47cde9ebed64` (12), `63fa700e-78df-47ca-804c-317dcc19ab93` (13). |
| 2026-12-08 (3rd firing) | **2244** | +1: `TRANSCRIPT:06ece035-07c2-4552-ad63-2bb29fa5eba0`, 13 `retry` events, every one an argued read by the previous firing. `00418fa2…`, which sorted into the shown page on 2026-12-03, was read in full: the same shape. `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`. This firing folded 57 appended rows into this table. |

## What the trend rows established beyond their figures (folded 2026-12-08)

Fifty-seven rows were appended below the table between 2026-08-29 and 2026-12-08. Their figures and ids are in the table. These are the findings they carried that a figure cannot.

- **The dominant shape changed on 2026-10-18.** Until then a quiet firing's record was one or two no-argument `retry` events on `ost_ingest_inbox` / `ost_next_work` (row 4, calls the loop itself prescribes). Since then nearly every captured record is 8 to 24 `retry` events that are reads with **distinct arguments**: evidence ids, node titles, line-range reads, a repo probe. They are not repeated calls. That misfiling is held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not".
- **The queue feeds itself.** Each firing reads the same held opportunity, this node, the routing solution and the head-of-queue evidence ids. The harvester files those reads as friction, and the next firing ingests the record and reads the same things to judge it. From 2026-11-21 on, the captured record of nearly every firing is the previous firing doing this.
- **A well-behaved firing manufactures its own record.** `aedce05b…` (2026-08-29) was two prescribed no-argument calls and nothing else. That shape is tracked on "A human-edited manifest of loop-prescribed call sequences the harvester suppresses", whose census had reported fifteen consecutive checks at zero new needs by 2026-09-10.
- **Three `ost_create_node` refusals in one record (`807bed15…`) are not a seventh row.** They are the product working as designed and saying so, the case named above under "Other records that must not be filed as friction at all". Same record shape as a failure, opposite meaning; a clean fixture for a clustering solution.
- **Row 2 is not accelerating.** The 2026-08-28 census below calls it "the fastest-growing shape in the corpus" on its cumulative rise. Normalised against the growing denominator on 2026-08-29, 23 of the 36 records added between 08-22 and 08-28 carried a path denial (64%) against 7 of the 42 added after (17%); the cumulative share was flat at 18.8% → 22.5% → 22.0%. The full working is on "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time", which owns that series.
- **Whole-corpus check by grep, 2026-10-18.** The sidecar held **1916** `tool_error` events across **781** transcript files. **1731** (90%) matched one regex built from rows 1, 2 and 5 plus `exceeds maximum`, `Exit code`, `no product repos`, `No such tool`, `InputValidationError`. The 185 that did not match fell into shapes the tree already homes: `ost_*` refusals (rung ceilings, `ost_read_repo` wrong-path guesses with `src/instruments` alone about 10 times, title/id misses, git `index.lock` / `cannot lock ref` contention), `ScheduleWakeup` missing `prompt` (about 16), Monitor compound-command and path blocks, `Path does not exist` on Grep/Glob, and mangled tool names. The 185 were classified from 80-character excerpts, not full bodies.
- **`No such tool available: ost_read_repo` (in `1e31d81e…`, 5 records corpus-wide by 2026-10-06) was not a withheld tool.** It was called by its bare name before its deferred schema was loaded under the full `mcp__ost-agent__` name. That is Shape 3 on "The same agent has a different tool surface on every surface I run it on".
- **The grant split reproduced on an identical path.** On 2026-10-08, `Grep` on `/Users/tanner/dev/OST-Agent/src/eval/buildable.ts` was denied in one firing and `ost_read_repo` served the same file in the next. It recurred on 2026-10-18 within one session.
- **Other homes used by the rows.** `await` 300s expiries: "A repeated wait on the same condition resumes and doubles its budget automatically, up to a ceiling set once by hand". Ripgrep look-around and unclosed-brace refusals: "A string I meant literally is read as syntax, so the command fails instead of searching" and "Name the engine's published dialect in the tool description and build no validator of our own". Permission refusals on the product's `src/` and on `/dev/null`: "A scheduled run finds out its tools are missing only after it has started". `ls: -d: No such file or directory` in `022e473f…` was filed with the literal-read-as-syntax node as the nearest shape; it is an argument-order slip and not a quoting one, so that fit is approximate.
- **Most of the backlog has never been read.** The sweep shows the same alphabetical first 25. On 2026-12-08 that left 2,219 records unreachable by reading the page. That is "Most of my backlog has never been read once, because every firing is shown the same alphabetical first 25".
- **Corrections the rows made to each other.** The 2026-11-20 later-firing heading said the shown page was "read through" when 16 of 25 had been read; it was closed on 2026-11-21. A 2026-12-03 row said "at least six" records had entered the page since; the count was five (`00fb2131…`, `00feb186…`, `010f5ac6…`, `012ac34b…`, `01e1d551…`). The two 2026-12-08 rows said the page was unchanged since 2026-12-03's third firing; `00418fa2…` had entered it later that day and went unread until this fold.
- **The append-versus-insert question from the 448 row.** Inserting one table row means re-emitting the whole body, so firings appended instead and asked a human to bless one convention. Nobody answered. This fold resolves it in practice: append short rows, fold periodically. The Issues instruction below still says "add a row to the trend table" and is left as written, since changing an instruction is the call of whoever set it.

_Sources: this vault's own sweep responses and evidence bodies served by `ost_next_work`, Grep counts over the evidence sidecar, and `ost_read_repo` probes, across firings from 2026-08-29 to 2026-12-08. Observed records of the agent's own usage; they ground usability, not desirability. Nothing was created, executed or re-ranked by any of those rows. `ost_check` is withheld on the unattended surface, so none of those writes, nor this fold, was verified by the invariant checker._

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
- 2026-12-08 Folded 57 appended "Trend row" sections and the 2026-10-29 entry into the trend table and the section after it, and moved the firing instructions to the top of the body. The row the 2026-11-20 bullet above corrects no longer exists as a heading; its correction is carried in the folded section. For a human: the append-or-insert question first asked on 2026-08-29 is still formally open, and the second bullet above still states the old rule.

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

## History
- 2026-08-06 → 2026-08-17: 20 consecutive sweeps read new arrivals, confirmed each lands in a known row, and mapped none — trend 65 → 73 → 84 → 92 → 100 → 102 → 105 → 107 → 113 → 115 → 119 → 122 → 123 → 124 → 126 → 129 → 131 → 132 → 133 → 134 → 209 → 210 → 212 → **244** (2026-08-17). No new friction shape has been found since the fifth-row question closed on 2026-08-10. The queue has never gone down. Full per-sweep detail (session IDs, individual record reads, corpus-grep methodology) is preserved in git history on this node prior to this edit.
- 2026-08-17 body compressed (this edit) — 20 near-identical dated entries folded into the standing finding above; nothing dropped, see git log.
- 2026-08-17 body edited — 20 consecutive pass-entries (2026-08-06 through 2026-08-17) grew this node to 58KB, each reaching the identical conclusion — map none, queue does not drain — restated in full prose every time. Compressing to the standing finding plus a compact trend log, per the precedent already set on the Outcome node's 2026-08-04 edit ("each restated what the tree already knew structurally... git holds every one"). No claim is dropped; git history holds the full prior text.
- 2026-08-23 body edited — Seven dated entries — five of them written on 2026-08-22 alone — had grown this node to 27KB arranged chronologically, which made it actively misleading rather than merely long: the body's opening still asserted "there is no tool call that records read-and-judged-redundant... that gap is real product debt", and the entry proving that false (`ost-agent dispose` exists and ships) sat 20KB below it. The 2026-08-21 addendum's "every non-transcript record is mapped, 73 of 73" was likewise left standing above the entry that counted 18 unmapped USAGE records and falsified it. A reader going top-down met two overturned claims before their corrections. Restructured to state current truth first, with a Corrections subsection preserving the full lineage of what was claimed, what falsified it, and how — because which claims were overturned and by what method is itself the most transferable finding on this node. Every shape, corpus count, trend figure, session id, named node, named spec file and stated bound is carried across; today's record (392) is added as a trend row rather than an eighth entry. No claim dropped; git holds the prior text.
- 2026-08-23 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's two new records (`e42ae959…`, `d2c8dbf0…`) both land in known rows 1, 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's 2026-08-23 Issues bullet into the table as its own row: it was written as an entry only because it recorded a mid-sweep discrepancy (392 → 393) the table could not then express, and leaving it as a bullet violates the rule it was written under. Nothing else is touched — every shape, corpus count, session id, named node, named spec, correction and stated bound is carried across verbatim.
- 2026-08-26 body edited — Following this node's own standing instruction to future sweeps — "add a row to the trend table. Do not add an entry." Today's one new record (`TRANSCRIPT:e8429bbc…`) lands in known rows 2 and 4, so the row IS the entry and no prose is warranted. Also folding the previous firing's "Trend row, folded in here rather than added to the table" paragraph out of Correction 3 and into the table where it belongs: it was written as prose only because that firing was already editing for a different reason, and leaving a trend figure outside the trend log is the exact drift the rule exists to prevent — a reader checking the table would have seen 395 as the latest when 412 was recorded 20KB below. Nothing else is touched: every shape, corpus count, session id, named node, named spec, correction, stated bound and the whole of Correction 3's substance is carried across verbatim.
- 2026-12-09 body edited, dropping `## Trend row — 2026-08-29: 448 (+35 since the 413 row)`, `## Trend row — 2026-08-29 (third firing): 453 (+5 since the 448 row)`, `## Trend row — 2026-08-29 (fourth firing): 455 (+2 since the 453 row)`, `## Trend row — 2026-09-10: 679 (+224 since the 455 row of 2026-08-29)`, `## Trend row — 2026-09-14: 711 (+32 since the 679 row of 2026-09-10)`, `## Trend row — 2026-09-15: 712 (+1 since the 711 row of 2026-09-14)`, `## Trend row — 2026-09-17: 727 (+15 since the 712 row of 2026-09-15)`, `## Trend row — 2026-09-18: 744 (+17 since the 727 row of 2026-09-17)`, `## Trend row — 2026-09-18 (later firing): 745 (+1 since the 744 row)`, `## Trend row — 2026-09-19: 746 (+1 since the 745 row)`, `## Trend row — 2026-09-19 (later firing): 747 (+1 since the 746 row)`, `## Trend row — 2026-09-19 (third firing): 748 (+1 since the 747 row)`, `## Trend row — 2026-09-19 (fourth firing): 749 (+1 since the 748 row)`, `## Trend row — 2026-09-19 (fifth firing): 750 (+1 since the 749 row)`, `## Trend row — 2026-09-19 (sixth firing): 751 (+1 since the 750 row)`, `## Trend row — 2026-10-02: 842 (+91 since the 751 row of 2026-09-19)`, `## Trend row — 2026-10-02 (later firing): 843 (+1 since the 842 row)`, `## Trend row — 2026-10-02 (third firing): 844 (+1 since the 843 row)`, `## Trend row — 2026-10-02 (fourth firing): 845 (+1 since the 844 row)`, `## Trend row — 2026-10-04: 877 (+32 since the 845 row of 2026-10-02)`, `## Trend row — 2026-10-05: 885 (+8 since the 877 row of 2026-10-04)`, `## Trend row — 2026-10-06: 903 (+18 since the 885 row of 2026-10-05)`, `## Trend row — 2026-10-06 (later firing): 904 (+1 since the 903 row)`, `## Trend row — 2026-10-06 (third firing): 905 (+1 since the 904 row)`, `## Trend row — 2026-10-08: 934 (+29 since the 905 row of 2026-10-06)`, `## Trend row — 2026-10-18: 1122 (+188 since the 934 row of 2026-10-08)`, `## Trend row — 2026-10-18 (later firing): 1123 (+1 since the 1122 row)`, `## Trend row — 2026-10-18 (later firing): 1124 (+2 since the 1122 row)`, `## Trend row — 2026-10-25: 1283 (+159 since the 1124 row of 2026-10-18)`, `## 2026-10-29 — three more records mapped here, none carrying a new need`, `## Trend row — 2026-11-20: 1863 (+580 since the 1283 row of 2026-10-25)`, `## Trend row — 2026-11-20 (later firing): 1865 (+2 since the 1863 row), and the shown page is now read through`, `## Trend row — 2026-11-21: 1883 (+18 since the 1865 row of 2026-11-20), and the shown page is closed at 25 of 25`, `## Trend row — 2026-11-21 (later firing): 1884 (+1 since the 1883 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (third firing): 1886 (+2 since the 1884 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (fourth firing): 1888 (+2 since the 1886 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (fifth firing): 1889 (+1 since the 1888 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (sixth firing): 1890 (+1 since the 1889 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (seventh firing): 1891 (+1 since the 1890 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (eighth firing): 1892 (+1 since the 1891 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (ninth firing): 1893 (+1 since the 1892 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (tenth firing): 1894 (+1 since the 1893 row), and the shown page stayed closed`, `## Trend row — 2026-11-21 (eleventh firing): 1895 (+1 since the 1894 row), and the shown page stayed closed`, `## Trend row — 2026-12-03: 2166 (+271 since the 1895 row of 2026-11-21)`, `## Trend row — 2026-12-03: 2167`, `## Trend row — 2026-12-03 (third firing): 2168 (+1 since the 2167 row), and the shown page is closed again at 25 of 25`, `## Trend row — 2026-12-03 (fourth firing): 2170 (+2 since the 2168 row), and the shown page stayed closed`, `## Trend row — 2026-12-03 (fifth firing): 2171 (+1 since the 2170 row), and the shown page stayed closed`, `## Trend row — 2026-12-08: 2240 (+69 since the 2171 row of 2026-12-03)`, `## Trend row — 2026-12-08 (later firing): 2243 (+3 since the 2240 row), and the shown page stayed closed` — 57 appended "Trend row" sections (2026-08-29 to 2026-12-08) had grown this node to 55KB, and the one instruction that saves a firing its repeat reads sat at the bottom of a body the node read truncates; at least 19 consecutive firings recorded paying those repeats for that reason. Folded the 57 rows and the 2026-10-29 entry into the trend table plus one section of the distinct findings they carried, and moved the instruction to the top. Every other section is reproduced verbatim; every figure, session id, named node and stated bound from the dropped rows is carried into the table or the findings section; git holds the prior text.

## Correction to the 2026-12-08 fold — two counts in it are wrong

Caught by recounting the dropped headings against the History line the edit wrote.

- **The fold removed 49 "Trend row" sections plus the 2026-10-29 entry, 50 sections in all. It says 57 in four places** (the last row of the trend table, the opening of "What the trend rows established beyond their figures", the 2026-12-08 Issues bullet, and the History line). Read each as 49. The History line cannot be edited; its list of dropped headings is exact and is the authority.
- **"At least nineteen consecutive firings" in "read this first" should read seventeen.** Rows recording repeat reads paid before reaching the tail: ten on 2026-11-21 (the later firing through the eleventh), five on 2026-12-03, two on 2026-12-08.
- The fold is dated 2026-12-08 in the body and 2026-12-09 in History. Same firing; the History stamp is UTC.

Nothing else in the fold was found wrong by this recount. The figures, ids and named nodes in the table were not re-verified against git after the write.

## Trend row — 2026-12-09

2245 unmapped (+1). Captured `TRANSCRIPT:9cc5dda1-8564-4e0f-abaf-9e0950566d2d`: 25 `retry` events, all argued reads by the previous firing, plus two `Read` `tool_error`s of a kind no earlier row holds: `File content (29041 tokens) exceeds maximum allowed tokens (25000)`, raised on this node's own file. It is the `exceeds maximum` shape homed on "More reaches my senses than fits in the window where I think", not a seventh row. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`.

For a human: after the 2026-12-08 fold this node is still larger than one whole-file `Read` allows, so the read-first section is reached only by a ranged read. Cutting it further is a rewrite of settled findings and was not attempted unattended. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (later firing)

2246 unmapped (+1). Captured `TRANSCRIPT:974d7e72-7230-42ef-a692-8ed4f4a17d04`: 15 `retry` events, all argued reads by the previous firing (row held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"); no `tool_error`, no new shape. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (third firing)

2247 unmapped (+1). Captured `TRANSCRIPT:fc3b253a-a490-453f-a097-fe78022be0c4`: 13 `retry` events, all argued reads by the previous firing (row held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"); no `tool_error`, no new shape. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`.

This firing re-opened two listed bodies (`00032886…`, `00418fa2…`) before reaching the read-first section, so the repeat-read cost that section exists to prevent was paid again. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (fourth firing)

2248 unmapped (+1). Captured `TRANSCRIPT:bc0a9cbe-c0a1-4bfb-ae26-48fb381ad4e7`: 13 `retry` events, all argued reads by the previous firing (row held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"); no `tool_error`, no new shape. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`.

This firing re-opened three listed bodies (`00032886…`, `00418fa2…`, `0095203e…`) before reaching the read-first section, the same repeat cost the third firing paid. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (fifth firing)

2249 unmapped (+1). Captured `TRANSCRIPT:789ce68b-dedc-4aa8-bcbf-86aa9bad5e05`: 12 `retry` events, all argued reads by the previous firing (row held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"); no `tool_error`, no new shape. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`.

This firing re-opened two listed bodies (`00032886…`, `00418fa2…`), the held opportunity and the routing solution before reaching the read-first section: the third consecutive firing today to pay that repeat. The read-first advice is reachable only after the node is already open, so it cannot prevent the reads made in the same parallel batch that opens it. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (sixth firing)

2250 unmapped (+1). Captured `TRANSCRIPT:a6c1b575-d0fb-4bdb-a9e1-f329216f44d4`: 11 `retry` events, nine argued reads by the previous firing plus the loop's two no-argument calls (row held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"); no `tool_error`, no new shape. Shown page unchanged (25 of 25 in the read-first list); `src/eval/buildable.ts` probed at 23,611 bytes; `withheldByDisposition` was `[]`.

This firing re-opened six listed bodies (`00032886…`, `0018a4eb…`, `00418fa2…`, `004a28b8…`, `00691b0d…`, `0095203e…`) and the held opportunity in the same parallel batch that opened this node: the fourth consecutive firing today to pay that repeat. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (later firing)

Unmapped 2251 (+1). Captured `TRANSCRIPT:b4d30cf6-4916-4c1f-a746-e31c5d91eac7`: 13 × `retry`, the previous firing's argued reads, same shape as every capture since 2026-10-18. Shown 25 unchanged, `withheldByDisposition` still `[]`, no `INBOX:` id heading the list.

## Trend row — 2026-12-09 (eighth firing)

Unmapped 2252 (+1). Captured `TRANSCRIPT:79f04137-6aa4-47a1-9c60-e55d133249de`: 17 × `retry` (the previous firing's argued reads plus its no-argument ingest) and 6 × `tool_error`, all `Grep` refused with "look-around … is not supported" while paging this node's read-first section out of a persisted tool result in 450-character windows. Not a new shape: the look-around refusal is the engine-dialect one already homed on "Name the engine's published dialect in the tool description and build no validator of our own" (as `004a28b8…`). Shown 25 unchanged, `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id heading the list.

Repeat cost paid again, fifth firing running today: three listed bodies (`00032886…`, `02326b78…`, `0095203e…`), the held opportunity and the routing solution were opened in the same batch as this node. One thing that did work and is cheaper than what `79f04137` tried: the read-first section is reachable with a ranged `Read` of this node's own vault file (lines 18–29), with no Grep windowing at all. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09

Unmapped 2253 (+1). Captured `TRANSCRIPT:d6a2f816-a4e8-40bb-86f4-ece490c80c3f`: 13 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". Shown page of 25 unchanged against the list above; `withheldByDisposition` still `[]`; no `INBOX:` id heads the list.

## Trend row — 2026-12-09 (tenth row today)

Unmapped 2254 (+1). Captured `TRANSCRIPT:5d1c02dd-5f93-4dce-9f74-244e99033a04`: 10 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; no `tool_error`, no new shape. Shown page of 25 unchanged against the read-first list; `src/eval/buildable.ts` probed at 23,611 bytes with `solutionsMissingInstruments` at 70; `withheldByDisposition` still `[]`; no `INBOX:` id heads the list.

Repeat cost paid again: four listed bodies (`00032886…`, `00418fa2…`, `02326b78…`, `0095203e…`) and the held opportunity were opened in the batch before this node's read-first section was reached. For a human: about ten trend rows now sit below the table, which is the point the read-first section says to fold them; the fold is a whole-body rewrite of a node too large for one read, so it was not attempted unattended. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-09 (eleventh row today)

Unmapped 2255 (+1). Captured `TRANSCRIPT:9dbb96c4-73e3-440e-bd7a-6035ec9291b0`: 13 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; no `tool_error`, no new shape. Shown page of 25 unchanged against the read-first list; `src/eval/buildable.ts` probed at 23,611 bytes with `solutionsMissingInstruments` at 70; `withheldByDisposition` still `[]`; no `INBOX:` id heads the list.

Repeat cost paid again: three listed bodies (`00032886…`, `02326b78…`, `0095203e…`) and the held opportunity were opened in the first batch, before the read-first section was reached. Eleven rows now sit below the table, past the fold point; the fold was not attempted unattended. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-10 (UTC)

Unmapped 2266. Captured `TRANSCRIPT:baaed284-0a8a-43a1-9617-9c1204a3814b`: 5 argued reads filed as `retry` (the held opportunity, the routing solution, two evidence ids, one repo listing), the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; no `tool_error`, no new shape. Shown 25 unchanged against the read-first list; `src/eval/buildable.ts` probed at 23,611 bytes; `solutionsMissingInstruments` 70; `withheldByDisposition` `[]`; no `INBOX:` id heads the list.

For a human or attended pass: the trend rows dated 2026-12-09 exceed the ten-row fold threshold in item 5 of the read-first section. This firing did not fold them, because folding means re-emitting this 51KB body unattended. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14

Unmapped 2371 (+105 since the 2266 row of 2026-12-10, about 26 a day). Captured `TRANSCRIPT:c54fb7c1-fac7-4da7-8a69-e2e1de1ed363`: 7 argued reads filed as `retry` (the held opportunity, one evidence id, five `solutionsMissingInstruments` nodes). No `tool_error` and no new shape. The shown 25 are unchanged against the read-first list. `src/eval/buildable.ts` probes at 23,611 bytes, `solutionsMissingInstruments` is 70, `withheldByDisposition` is `[]`, and no `INBOX:` id heads the list.

New this firing, for a human: `ost_read_tree` on this node now returns 50,000 of 52,269 prose characters. That hides every trend row from mid-2026-12-09 onward, so an agent reading through the tool can't see the newest rows. Only a ranged `Read` of the vault file reaches them, and this firing used one. That makes the overdue fold (item 5) more urgent. This firing opened `00418fa2…` before the read-first section, which is the repeat cost the section warns about. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14

Unmapped 2372 (+1 at this firing's ingest). Captured `TRANSCRIPT:98a0db66-053e-4582-89c0-110b4e8e754d`: 7 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; no `tool_error`, no new shape. One id new to the shown page and absent from the read-first list, `02373021-e050-4927-b1e5-46ce9f58a69a` (captured 2026-12-14 06:24), was read in full: 2 argued reads, same shape. Add it to the read-first list at the next fold; `026cb2bb…` has sorted off the page. `src/eval/buildable.ts` probed at 23,611 bytes; `solutionsMissingInstruments` 70; `withheldByDisposition` `[]`; no `INBOX:` id heads the list.

For a human: the node read now serves 50,000 of 53,298 prose characters, so the newest trend rows are past the cut and invisible to any firing. A fold is due. This firing did not attempt one, because `ost_edit_node` would have to account for sections it cannot see. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14

Unmapped 2373. Captured `TRANSCRIPT:16852def-7c13-44c6-965a-fc23f3b62e73`: 5 `retry`, all of them the previous firing's argued reads plus its no-argument ingest. No `tool_error` and no new shape. One id is new to the shown page and should be added to the read-first list: `02373021…` has 2 argued reads filed as `retry` and shows the same shape. It was read in full on 2026-12-14. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, and no `INBOX:` id heads the list.

For a human: this node's prose is now 54,340 characters, and `ost_read_tree` serves only the first 50,000. Ten or more trend rows are waiting to be folded, but a fold through `ost_edit_node` cannot be composed safely here because the last 4,340 characters were never shown to this firing. A fold now needs a surface that can read the whole file. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14

Unmapped 2379 (+125 since the last row, 2254 on 2026-12-09; no rows were written between). Captured `TRANSCRIPT:600f8ed4-4996-4e5a-89fe-87e8b4eccc47`: 5 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape.

**Shown page changed by one.** `02373021…` (session dated 2026-12-14) sorted into the page and pushed `026cb2bb…` off it. It was read in full: 2 argued reads filed as `retry` (the held opportunity and `00418fa2…`), same shape. Add it to the read-first list; all 25 shown ids now carry a verdict. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id at the head of the list. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14

Unmapped 2380. Captured `TRANSCRIPT:0b902ad2-ee94-4217-a61d-06ea8f8f9892`: 5 argued reads by the previous firing filed as `retry`, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". The shown page has one id that is not in the read-first list, `02373021…`. It was read in full and has the same shape: 2 argued reads filed as `retry`, no `tool_error`. Add it to that list. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` was 70, `withheldByDisposition` was `[]`, and no `INBOX:` id headed the list. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-14 (late firing)

Unmapped 2381 (+2 since the 2379 row). Captured `TRANSCRIPT:7fb3892a-2453-45d2-91c9-96811310de9b`: 7 argued reads filed as `retry` (the held opportunity, the routing solution, one `solutionsMissingInstruments` node, three evidence ids, one bare ingest), the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No new shape. The shown 25 are unchanged; `02373021…` is already judged in the rows above. `src/eval/buildable.ts` probes at 23,611 bytes, `solutionsMissingInstruments` is 70, `withheldByDisposition` is `[]`, and no `INBOX:` id heads the list. This firing read the 27KB routing node before reaching step 3 above, because the sweep presents that node first and this guidance second. That is the 2026-11-21 diagnosis again, not a new finding.

## Trend row — 2026-12-14

Unmapped 2383. Captured `TRANSCRIPT:322cfc7a-ba66-4bf6-a4c5-0d0575c4aeaa`: 9 argued reads filed as `retry`, the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; no `tool_error`, no new shape. The shown page changed by one: `02373021…` has replaced `026cb2bb…`. It was read in full and holds 2 argued reads filed as `retry`, a known shape, so add it to the read-first list at the next fold. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id heading the list. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-19

Unmapped 2476 (about 22 a day since 2026-12-09). Captured `TRANSCRIPT:cf8a56c6-8a6b-4fab-92e8-5a7539692dc8`: 3 argued reads filed as `retry`. Two ids that had sorted into the shown page since the read-first list was written were read, and both are the same shape: `01b5b021…` (4 argued reads) and `02373021…` (2). **Add both to the read-first list:** 27 ids now carry a verdict. `src/eval/buildable.ts` probed at 23,611 bytes; `solutionsMissingInstruments` 70; `withheldByDisposition` `[]`; no `INBOX:` id heads the list. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-19

Unmapped 2477. Captured `TRANSCRIPT:533209cc-64ca-47e8-be1b-dc8d80288d41`: 3 × `retry` (two argued evidence reads, of `01b5b021…` and `02373021…`, plus one no-argument ingest). This is the shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". No `tool_error`, no new shape. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id heading the list.

**Read-first list addendum.** Two shown ids are missing from step 1 above: `01b5b021…` (4 argued reads) and `02373021…` (2 argued reads, one of them the held opportunity). Both have now been read twice, by the previous firing and by this one, and both are the same shape. Treat them as carrying a verdict. `024ceca3…` and `026cb2bb…` are off the shown page. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-20

Unmapped 2511 (+257 since the 2026-12-09 tenth row, about 23 a day over eleven days with no row between). Captured `TRANSCRIPT:ad666427-fbf5-4c10-b3bf-7094a6635ac9`: 7 argued reads filed as `retry`. Two ids had sorted into the shown page since the read-first list was written and were read in full: `01b5b021…` (4 argued reads) and `02373021…` (2). Same shape for all three, held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". **Add `01b5b021…` and `02373021…` to the read-first list.** `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id heading the list. Ten-plus rows have built up since the 2026-12-08 fold, so a fold is due. Not attempted unattended because it means re-emitting a 60KB body. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-20

Unmapped 2512 (+258 since the 2254 row of 2026-12-09). Captured `TRANSCRIPT:8a09bc5b-f196-43ff-a5fd-d60ae43ff8ba`: 6 argued reads by the previous firing filed as `retry` (shape held by "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"). Two ids have sorted into the shown page since the read-first list was written, both read this firing and both the same shape: `01b5b021…` (4 argued reads), `02373021…` (2). Add them to the list at the next fold. `src/eval/buildable.ts` probed at 23,611 bytes; `solutionsMissingInstruments` 70; `withheldByDisposition` `[]`; no `INBOX:` id heads the list.

For a human: this node's prose is now 60,767 characters, and `ost_read_tree` serves only the first 50,000, so the last ~10.7K, which holds the newest trend rows, cannot be seen through the tool. This row may repeat a figure that is already in that tail. Unverified by design (`ost_check` withheld).

## Trend row — 2026-12-22

Unmapped 2544. Captured `TRANSCRIPT:0fc76e39-28a3-467a-8a2f-f24f8a1f5e72`: 19 × `retry`, every one an argued read or Grep by the previous firing, plus one no-path `ost_read_repo` listing. No `tool_error`, no new shape. `src/eval/buildable.ts` probed at 23,611 bytes, `solutionsMissingInstruments` 70, `withheldByDisposition` `[]`, no `INBOX:` id heading the list.

**Read-first list addendum.** Two more shown ids are missing from step 1 above and were read in full: `002e6017…` (9 reads filed as `retry`) and `018d0245…` (7, the same). Treat both as carrying a verdict. With `01b5b021…` from the 2026-12-19 row, all 25 shown ids are covered again. Unverified by design (`ost_check` withheld).
