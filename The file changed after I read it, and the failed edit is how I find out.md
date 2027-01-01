---
type: Opportunity
source: 'TRANSCRIPT:5960b7ec-960c-4700-9e0b-2b68c3519e92'
created: '2026-08-03'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[Carry a content hash from read to write and refuse on drift, naming what drifted]]
[[Watch the working tree and invalidate the agent's copy the moment an external write lands]]
[[Make the refusal show the text that is actually there now]]
[[A second process is editing the same files, and a failed string match is the only notification]]

**The need:** I want to know the file I am about to change is still the file I read, instead of discovering it moved from the edit that fails.

**What was observed.** Six mechanically-captured sessions in eight days each produced the same refusal — `String to replace not found in file` — from an Edit issued against text the agent had read moments earlier: `5960b7ec`, `424486ec`, `4ff7b605`, `995b8ab1`, `0d27cebf`, and `516fdfb8` (which produced the mirror-image form, `No changes to make: old_string and new_string are exactly the same`). Two of them carry the tool's own diagnostic verbatim: *"Edit also tried swapping \uXXXX escapes and their characters; neither form matched, so the mismatch is likely elsewhere in old_string. Re-read the file and co…"* — the tool exhausted its guesses and handed the problem back.

**Why it is not simply a mistake.** Session `424486ec` recorded the cause in the same breath as the symptom. Two Edit refusals, then a clarifying question opening: *"Another process is writing to this repo right now (HEAD moved to the PR #22 merge, and ~14 source files have uncommitted changes touched seconds ago, including a brand-new `pushTargetFor` that …"*. The agent was not misremembering; the file genuinely changed underneath it. Nothing announced that, so the only channel that reported it was a failed write.

**Why it is distinct from what the tree already holds.** "Two agents sharing my vault can trample each other" is about two writers corrupting shared vault state — the damage is to the data. This is about a single writer acting on a read that has silently expired — the damage is to the call, and the fix space is different (revalidate before writing, rather than serialize the writers). "Two thirds of my calls failed, and each one only told me after I made it" covers learning what *exists* from a refusal; this covers learning that what exists has *changed*.

**Litmus test — more than one way.** Carry a content hash from read to write and refuse on drift with the drift named; subscribe to external writes and invalidate the agent's copy when one lands; edit by anchor or structure rather than literal string match, so formatting churn does not break the address; make the refusal show the current text near the intended site, so one failure resolves the question instead of starting a re-read. Distinct mechanisms with real trade-offs. Passes.

**Placement:** Top-level under the Outcome. It conditions any branch where compute edits files it did not just write, which is most of them.

## Provenance

Distilled from `TRANSCRIPT:5960b7ec-960c-4700-9e0b-2b68c3519e92` — observed behavior, captured mechanically from the agent's own session transcript. Corroborated by five further sessions named above, each read in full this pass. This channel grounds usability, not desirability: it is the agent's own use of its tools, and must not be counted as outside evidence of want.

## Corroborating sessions (2026-07-29 → 2026-07-30)

- `TRANSCRIPT:424486ec-3489-4b53-8e2b-012232d221ab` — two consecutive `String to replace not found in file` errors, then the run stopped to ask the human: *"Another process is writing to this repo right now (HEAD moved to the PR #22 merge, and ~14 source files have uncommitted changes touched seconds ago, including a brand-new `pushTargetFor`…)"*. This is the clearest instance captured: the failed edit was the detector, and the run had to reason backwards from it to work out that a concurrent writer existed.
- `TRANSCRIPT:995b8ab1-5e55-4a5c-b05d-aaed9e1d7538` — `String to replace not found in file`, with the tool volunteering that it also tried swapping `\uXXXX` escapes and neither form matched.
- `TRANSCRIPT:4ff7b605-da1d-4f2e-8c05-ec6408118837` — same failure against `(!blocksDone || allOpenUnknowns.length === 0);`.

What the three together add: the failure mode is indistinguishable at the point of failure from an ordinary stale-string mistake. In two of the three the run treated it as its own error and re-read the file; only in the third did it work out that something else was writing. The cost is not the failed edit, it is the misattribution — and one of the three cost a human interruption to resolve.

Evidence class is observed behaviour of this agent using its own harness — usability, not demand.

## Four failed edits across three sessions, and one session that caught the cause in the act

The `Edit` failures captured in the transcript channel:

- `TRANSCRIPT:424486ec-3489-4b53-8e2b-012232d221ab` — two consecutive *"String to replace not found in file"*, the second carrying the harness's own diagnosis: *"Edit also tried swapping \uXXXX escapes and their characters; neither form matched, so the mismatch is likely elsewhere in old_string. Re-read the file and co…"*
- `TRANSCRIPT:995b8ab1-5e55-4a5c-b05d-aaed9e1d7538` — the same failure, same escape-swap note
- `TRANSCRIPT:4ff7b605-da1d-4f2e-8c05-ec6408118837` — *"String to replace not found in file … (!blocksDone || allOpenUnknowns.length === 0);"*
- `TRANSCRIPT:516fdfb8-bab1-41a4-b1e5-92fde97bd90d` — the inverse symptom: *"No changes to make: old_string and new_string are exactly the same"*

**Why `424486ec` is the load-bearing record.** Its third friction event is a clarifying question the agent asked immediately after the two failed edits, and it names the cause out loud: *"Another process is writing to this repo right now (HEAD moved to the PR #22 merge, and ~14 source files have uncommitted changes touched seconds ago, including a brand-new `pushTargetFor` that…"*. That is this node's mechanism, observed rather than inferred — a concurrent writer moved the file between the read and the edit, and the failed edit is exactly how it was discovered. The agent then had to stop and ask, so the cost was not one wasted call but the whole run.

That record is also evidence for "Two agents sharing my vault can trample each other", and the two nodes are not the same claim: this one is about a *stale read* discovered at write time regardless of who moved the file, and that one is about two agents in one vault specifically. `424486ec` happens to be an instance of both.

**The escape-swap detail is worth keeping.** In two of the four the harness reports it tried matching both the `\uXXXX` escape and the literal character before giving up. So the tooling already does one round of guessing about *why* the string did not match, and the guess it offers is not the one that was right here. A hash or mtime check at read time would have named the actual cause in both — which is "Replay captured sessions to count how often a hash guard would refuse a good write", already instrumented.

**The fourth record is not the same failure.** *"old_string and new_string are exactly the same"* is a no-op edit, not a stale read. It is listed for completeness and should not be counted toward this node.

_Provenance: four friction records from the transcript adapter, machine-captured, no narrator. Observed behavior of this product's own agent; grounds usability, not desirability. Unvalidated — for human review._

## Corroboration — four further sessions (2026-08-04 sweep)

- TRANSCRIPT:424486ec-3489-4b53-8e2b-012232d221ab — 2026-07-30, two consecutive `String to replace not found` failures, the second carrying the harness's own hint that it had tried swapping `\uXXXX` escapes and neither form matched. The same session then raised a clarifying question reporting that **another process was writing to the repo concurrently** — HEAD had moved to a merge commit and ~14 source files had been touched seconds earlier, including a symbol that had not existed when the file was read. That is this node's mechanism caught in the act, with the cause named rather than inferred.
- TRANSCRIPT:995b8ab1-5e55-4a5c-b05d-aaed9e1d7538 — 2026-07-29, same failure, same escape-swap hint.
- TRANSCRIPT:4ff7b605-da1d-4f2e-8c05-ec6408118837 — 2026-07-29, same failure against `(!blocksDone || allOpenUnknowns.length === 0);`.

One thing these add: in two of the three the harness had already tried the obvious repair (character/escape normalisation) and reported that it did not match, which rules out encoding as the cause and leaves staleness. So the failure mode is not ambiguous in the record — it is only ambiguous at the moment it happens, when the run cannot tell "I mis-transcribed" from "someone else moved it" without going back to re-read.

_Recorded as corroboration during the 2026-08-04 unattended pass; these items remain unmapped in the sweep. Observed behavior, mechanically captured; grounds usability, not demand._

## Census of the whole transcript corpus — 55 read-before-write refusals across 19 sessions (unattended sweep, 2026-08-06)

A count across every transcript record the vault holds, taken by grepping the evidence corpus rather than by reading sessions one at a time.

**55 occurrences of `File has not been read yet. Read it first before writing to it.`, across 19 distinct sessions.** The heaviest are `1744f10a` (7), `79d0471e` (5), `3a54bb43` (4), `fe671285` (4), `57249c25` (4), `b7bb77c7` (4) and `971dbc8e` (4).

**What this does and does not support.** It is the *precondition* half of this node's subject, not the *drift* half. This refusal fires when a write is attempted against a file the session never read; the failure this node names is subtler — a file read, then changed by someone else, with the failed edit as the only notification. The two are worth holding apart, because a mechanism that auto-satisfies the precondition would delete this 55 without touching the drift case at all, and could make the drift case worse by removing the one moment a stale read currently surfaces. That trade is exactly what the test "Auto-satisfy a read-before-write, then change the file underneath and require the write to still refuse" was written to settle, and this census gives it a denominator it did not have: 55 refusals is the volume that would be absorbed, and the question is how many of them were protecting against real drift versus enforcing a formality.

**One session shows both halves together.** `3a54bb43` carries four of these refusals alongside `Exit code 128 … error: Please commit or stash them` — a write blocked for an unread file in the same run as a git operation blocked by an unexpectedly dirty tree. A second writer touching the same working tree produces both symptoms, and neither message names the other process.

**Read the number honestly.** These are agent sessions writing to files, and an agent that has simply forgotten to read a file first generates this refusal without any second writer existing. So 55 is an upper bound on the drift-related cases and probably a loose one; nothing in the grep distinguishes "never read it" from "read it and it moved." Separating those requires the read/write timestamps the transcripts do not carry, which is itself an argument for the drift-detection candidates under this node — the record cannot currently tell the two apart, so neither can anyone reading it.

_Method: a grep of every `TRANSCRIPT_*.md` record in this vault's evidence folder, counted per file. Observed behaviour of this product's own agent, captured mechanically with no narrator — it grounds usability, not demand. Those session records remain listed as unmapped evidence in the sweep; citing them here does not clear them. Corroboration only — no test was run, no result recorded, and the node's rung is unchanged._

## Additional observed instance

TRANSCRIPT:0459d729-8ee3-43fc-ae1f-f05928ad84e2 — an unattended firing's Edit failed with "File has been modified since read, either by the user or by a linter," on `docs/reference/v1-readiness.md`, mid-edit of a figure it had just read.

## 2026-08-30 — the 2026-08-06 census re-run over the whole corpus, with a denominator this time, and it reweights this node

The 2026-08-06 section counted 55 read-before-write refusals across 19 sessions and said plainly that the count lacked a denominator. This pass re-ran the same grep over every `TRANSCRIPT_*.md` record the vault holds and also counted what the corpus is made of, so the share can be read rather than guessed.

**The corpus.** 500 transcript records. 1,195 `tool_error` events across 426 of them, and 815 `retry` events across 384 — 2,010 friction events in total. Every figure below is a share of the 1,195 tool errors.

**The refusal this node's 2026-08-06 census counted has grown 7.6× in 24 days.**

| | 2026-08-06 | 2026-08-30 |
|---|---|---|
| `File has not been read yet` occurrences | 55 | **416** |
| Sessions carrying at least one | 19 | **221** |

416 of 1,195 is **34.8% of every tool error this product has ever observed of its own use**, spread across 221 of the 500 records. Nothing else in the corpus is close: read-permission refusals (`requested permissions to read from`) are 130, `No such file or directory` 63, `InputValidationError` 46, Monitor's multi-operation approval refusal 8, and unavailable-tool refusals 8.

**The finding that reweights this node, and it cuts against its own framing.** Edit and Write account for 450 tool errors across 231 records — 37.7% of all of them. Of those 450:

- **416 (92.4%)** are the read-before-write precondition;
- **21** are `String to replace not found in file` — the drift symptom this node was distilled from;
- **7** are the explicit `has been modified since read`;
- the rest are a handful of other shapes.

So the drift case this node holds as its subject is **28 events, 2.3% of the corpus's tool errors**, while the precondition it holds as adjacent is 416. The 2026-08-06 section argued the two must be kept apart because a mechanism that auto-satisfies the precondition would absorb the 55 without touching drift, and might make drift worse by removing the moment a stale read surfaces. That argument is unchanged and still right. What changes is the price of the trade: the precondition is not a formality sitting beside the real problem, it is fifteen times the volume of the real problem, and any candidate under this node that only addresses drift is addressing the smaller half by a wide margin.

**What this does not establish.** The grep counts message text, not cause. It still cannot separate "the session never read the file" from "the session read it and something moved it", which is the same limit the 2026-08-06 section named and the same argument for the drift-detection candidates: the record cannot tell the two apart, so neither can a reader. It also says nothing about severity — 416 cheap retries may cost less in total than 28 misattributed failures that stop a run, and this vault holds no measurement of either cost. Nor is any of this demand evidence: it is the agent's own tool use, so it grounds usability and must not be read as anyone wanting anything.

**One thing a human should weigh from it.** The single largest identified friction signature in this product's entire self-observed history belongs to the harness, not to OST-Agent. The candidate that addresses it, "Auto-read a file before the first write or edit to it in a session, instead of erroring", is recorded elsewhere in this tree as un-instrumentable here because the guard lives in Claude Code. That combination — biggest measured signature, no mechanism on this side — is worth an explicit decision rather than the standing silence it currently gets.

_Method: greps of every `TRANSCRIPT_*.md` in this vault's evidence folder, counted corpus-wide, 2026-08-30. Observed behaviour of this product's own agent, captured mechanically with no narrator. Those records stay listed as unmapped evidence; citing them here does not clear them. No test was run, no result recorded, and this node's rung is unchanged._

## 2026-09-03 — the same grep on a bigger corpus: the 7.6× growth normalises to a flat rate, and that reverses how it should be read

Kept short, per this node's convention: one number moved, and normalising it corrects the reading of the section above rather than adding a new census.

**The series, all three points from the same grep over this vault's evidence folder.**

| | 2026-08-06 | 2026-08-30 | 2026-09-03 |
|---|---|---|---|
| `File has not been read yet` occurrences | 55 | 416 | **579** |
| Records carrying at least one | 19 | 221 | **283** |
| Transcript records in the corpus | not counted | 500 | **630** |
| Share of records carrying it | — | 44.2% | **44.9%** |

**The correction.** The 2026-08-30 section headlines "**The refusal this node's 2026-08-06 census counted has grown 7.6× in 24 days**", and the absolute figures support that exactly. Normalised against the corpus they were drawn from, they do not support what the phrasing invites. The share of records carrying the signature moved 44.2% → 44.9% in four days, and events per carrying record moved 1.88 → 2.05. **The signature is not deteriorating. It is a stable structural constant of roughly 45% of every session this product has ever observed of itself**, and the 7.6× was corpus growth wearing the costume of a regression.

**Why the distinction changes the decision rather than just the prose.** A signature accelerating is a regression to chase — find what changed, revert it. A signature pinned at 45% of sessions across a corpus that has grown 26× is a permanent tax: it will not improve on its own, no past change caused it, and the only thing that moves it is the mechanism this node already names. That argues for deciding the harness question the 2026-08-30 section says is owed an "explicit decision rather than the standing silence it currently gets" — and it removes the one reason a reader might defer that decision, namely a hope that the trend was a blip.

**Nothing else on this node changes.** The drift-versus-precondition reweighting stands untouched and is the more important finding: the drift case this node is named for remains the small half. This pass re-measured the precondition family and can now state its split exactly rather than approximately — **579 read-before-write against 32 `String to replace not found`, and zero occurrences of `has been unexpectedly modified` anywhere in the corpus.** 579 + 32 = 611, the whole family, so the ratio is 18:1 and nothing is unaccounted for.

**Limits.** The grep counts message text over the evidence folder as a whole (664 records, 630 of them transcript), not `tool_error` events specifically, so it cannot separate a string appearing in an error body from the same string quoted inside a retry payload — the 2026-08-30 figures were taken the same way, which is what makes the three points comparable, and it is also the shared limit of all three. The 44.2% and 44.9% shares divide a whole-folder occurrence count by a transcript-only record count, so both are slight overestimates by the same small margin and the comparison between them survives it. Still nothing here separates "never read the file" from "read it and it moved", which remains this node's standing limit. Nothing executed, no rung moved, no instrument set, no status changed, no node created. `ost_check` is withheld on this surface, so this write is unverified by the invariant checker by design.

## 2026-10-08 — one fixed path recurs in the read-before-write refusals, and it may be a cause on this side

Short. One pattern from a small sample, stated with its limit.

**What was seen.** Four records from this firing's unmapped list carry a read-before-write refusal with the retried path visible: `08e10880`, `0095203e`, `024ceca3` and `0a69f0ff`. In three of them the retried Write targets the same file, `~/.local/state/ost-build-loop/last-report.txt`. Each time the build loop is overwriting its own end-of-run report, which nobody reads first because nobody needs its old contents. The 2026-09-03 section calls this signature "a stable structural constant of roughly 45% of every session". At least part of that constant may be one write the loop repeats every firing rather than anything about stale reads.

**Why it matters for the 2026-08-30 conclusion.** That section concludes the largest friction signature "belongs to the harness, not to OST-Agent", with "no mechanism on this side". If the loop's own instructions prescribe a blind Write to a fixed path, then part of the 45% has a fix in the loop's prompt or script: write the report through a shell redirect, or read the file first. That fix is cheap, it is this project's to make, and it is separate from both the harness guard and the drift case this node is named for.

**Limits.** n=3 of 4 from one unsorted page of records, so this is not a share of the corpus. A grep for `last-report.txt` across the evidence folder would give the real share, and this surface has no grep. The loop script is not under `product.repos`, since `scripts/` in the product repo holds no build-loop file, so whether the loop prescribes this Write was not checked. Nothing was executed, no rung moved, no instrument set, no node created. `ost_check` is withheld on this surface, so this write has not been verified by the invariant checker.

_Method: four evidence bodies read via `ost_next_work({evidence})` and one `ost_read_repo` listing of `scripts/`. This is observed behaviour of this product's own agent. It grounds usability, not desirability._

## 2026-10-09 — the corpus-wide count the 2026-10-08 section asked for: the loop's own report write is in 110 records

Short. The 2026-10-08 section ended with an open limit: "A grep for `last-report.txt` across the evidence folder would give the real share, and this surface has no grep." This firing could grep, so here is that count.

| | count |
|---|---|
| Transcript records in the evidence folder | **949** |
| Records carrying `File has not been read yet` | **293** (600 occurrences) |
| Records carrying a **retried Write** to `~/.local/state/ost-build-loop/last-report.txt` | **110** |
| Records mentioning `last-report.txt` at all | 112 (116 occurrences) |

**What it shows.** A retried Write to the build loop's own end-of-run report appears in 110 records. That is about 37% of the 293 records carrying the read-before-write refusal. This is the n=3 pattern from the 2026-10-08 section, counted across the whole corpus, and it holds. A large part of this node's biggest adjacent signature looks like one fixed write the loop repeats, not stale reads. That part has a fix on this project's side (a shell redirect, or a Read before the Write), separate from the harness guard and from the drift case this node is named for.

**A second correction, to the 2026-09-03 section.** That section called the refusal "a stable structural constant of roughly 45% of every session". With the same grep, the share is now 293 of 949 = **30.9%**, down from 44.9% at 630 records. So the rate is not constant. Whether it fell because of a change in the loop or because of how the newer records are made, this pass did not determine.

**Limits.** These are co-occurrence counts by message text. A `retry (Write) … last-report.txt` line usually follows a refusal, but the grep does not check that the two are paired in the same record, so 110 is the count of records holding the retry, not a proven count of refusals it caused. The loop script that tells the agent to write this file is not under `product.repos`, so the prescription was not read. Nothing was executed, no rung moved, no instrument set, no node created. `ost_check` is withheld on this surface, so this write has not been verified by the invariant checker.

_Method: three Grep counts and one Glob over `.ost-agent/evidence/TRANSCRIPT_*.md` in this vault. This is observed behaviour of this product's own agent, captured mechanically. It grounds usability, not desirability. These records stay listed as unmapped evidence, because citing them here does not clear them._

## Evidence
- 2027-01-01 TRANSCRIPT:23784d6e-efea-4de9-a9ed-b3b3a56f97c1 — An Edit was refused because the file had been modified since it was read. The record also holds a Write refused because the file had not been read, which is the need on "The session tries to write a file before it has read it this run, and the guard fails the turn instead of reading first", and a test run with 2 of 24 failing, whose cause is not given. Same loop recurring, not an independent voice. [bears: supports]
