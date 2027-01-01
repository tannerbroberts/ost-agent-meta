---
type: Opportunity
source: >-
  INBOX:2026-08-16-build-loop-stuck-ask-the-open-question-first-and-offer-options-only-once-the-.md
created: '2026-08-20'
evidence: assertion
authorship: machine
---
#Opportunity #unvalidated #evidence/assertion
[[The builder files a structured disconfirmation that the loop carries into the tree beside the red]]
[[After two builds leave an instrument red on an assertion, the loop files the target as disputed and stops selecting it]]
[[Replay-style instruments are a distinct kind whose red is a finding, not a permit]]
[[A refuted verdict suspends the build permit until the test or the solution is revised]]

**The need (operator's voice):** "The builder ran the experiment and the idea lost — 92 turns against 72, only 28% reframed, well under breakeven. That is the best news a test can bring. And the loop filed it as 'not shipped, instrument still red' and went looking for another buildable candidate, as if the spec just hadn't been written yet."

**Why this is a child of its parent and not the parent restated.** The parent says nothing kills a candidate. This node names one specific way a kill is offered and declined: the loop's own verdict vocabulary has no word for *refuted*. A pre-committed kill criterion (the parent's first solution) would be satisfied here — the criterion was written, the bar was ~50% reframed, the data came in at 28% — and the candidate still did not die, because the thing that watched the exit code can only say red, green or no-spec. A solution that teaches the loop to file a red-that-survived-a-build as a disconfirmation serves this need and does nothing for the parent's wider claim about ideas that were never tested at all. Subset, so it hangs beneath.

**What was observed.** `INBOX:2026-08-16-build-loop-stuck-ask-the-open-question-first-and-offer-options-only-once-the-.md` (automated build note; an exit code the loop watched): the builder implemented the instrument for "Ask the open question first, and offer options only once the frame is agreed" — `src/loop/questions.ts` replaying 11 harvested sessions — and reported the solution *falsified by real data*: "tsc clean, full suite green except this one assertion, which fails by design and should not be loosened… recommend the tree record the solution as disproven." The loop's postflight appended, in the same report: "[Loop check: the instrument for this solution is still red after the build, so the definition of done was not met regardless of what the report above says.]" The same target was then re-selected and re-refuted on 2026-08-19 (PR #171), identically. A human later set the solution `deferred` by hand.

**Where the gap is in the code, read this pass via `ost_read_repo`.** `src/ost/instrument.ts` defines `Observation = "red" | "green" | "no-spec"` and `verifyInstrument` files exactly one of those three; `transitioned` is true only on red→green. There is no observation kind, and no field on the log line, that says *a build was attempted against this instrument and it stayed red on an assertion*. `examples/automation/build-pass.sh` runs `verify` in its postflight and reads red as "definition of done not met" unconditionally — the comment block is explicit that the loop never lets the model's report override the exit code, which is correct for honesty and is exactly what makes a refutation unspeakable. The "stuck after 2 attempts" note is the closest thing to a kill the loop can produce, and it is addressed to a human.

**The distinction this node turns on.** Some instruments assert *new behaviour* (red until built); some *replay recorded data against a pre-committed bar* (red means the hypothesis lost). The first kind's red is a definition of done; the second kind's red is a finding. The loop treats both as the first.

**Litmus test (more than one way?):** Yes — let the builder file a structured disconfirmation the loop carries into the tree; have the loop count builds-attempted-while-red and propose deferral mechanically after N; classify replay-style instruments apart from permit-style ones so their red is read as a result. Distinct, with different trust assumptions. Passes.

**Provenance and rung.** Source is an automated build note on the inbox channel, which the ladder caps at `assertion` (the tool refused `observed` for it this pass). Corroborated by a second identical note on 2026-08-19 and by the human's subsequent `deferred` on the solution. Observed behaviour of this loop, n=1 operator; grounds the loop's mechanics, not demand.

## 2026-12-30: a second solution hit this, and writing the refutation down made it worse

`INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md` reports the same failure on a different target, "A shipped CLI command must appear in an automation script or be declared unwired". The test had a refuted verdict and the builder says the permit still read CLEARED, so a third paid pass ran.

**What is new.** In the August case the tree recorded the refutation by deferring the solution. Here it was recorded as a verdict and a "do not build" note. By the builder's account the note changed the node file, which reset the stuck counter. So explaining why not to build bought another build.

**For a firing that meets a refuted target:** adding prose to the solution node can re-arm the loop. Put the finding on the test, or leave the node alone, unless its status is changing too. This pass did not touch that solution for that reason.

**Limits.** One automated note. The permit half matches `src/eval/buildable.ts` as read today; the counter half was not checked, because the build script was not readable here.

## 2026-12-30, later firing: the loop went back to the refuted target after filing its own "stuck" note

The stuck note is stamped 20:52Z and says the loop "will keep passing over this target" until the node changes. `TRANSCRIPT:97bdea2f-7030-48fb-b28a-92488e47d58e`, stamped 21:38Z, is a further build session that opens with `buildable "A shipped CLI command must appear in an automation script or be declared unwired"`, looks up PR 332, then searches the build script for `stuck|attempt|hash|skip|deferred`. With `a89c5a6f` (18:18Z), `62429b01` (18:37Z) and `2a2d8f4a` (19:39Z), at least four sessions today worked on this one target.

**What this adds.** The stuck note did not end the spending. The section above gives the builder's explanation (a changed node file resets the counter); this record fits it but does not prove it.

**The stop available today is a person's decision:** set that solution to `deferred`. `src/eval/buildable.ts`, read again this firing, refuses a deferred solution and still consults no verdict. This pass did not defer it, because whether an agent's judgement may halt a build is the open question on "Ask the operator whether an agent's refuted verdict may withhold a build permit".

**Limits.** The record shows truncated commands, not the session's outcome or cost. Its raw log was not readable here.

## 2026-12-31 (UTC): a fifth session on the refuted target, and it says it built nothing

`TRANSCRIPT:823d035f-e59d-472a-815c-2b46c9b21c9c`, stamped 02:03Z, opens with `buildable` on "A shipped CLI command must appear in an automation script or b…" and ends by writing: "Built nothing new; draft PR 332 stays unmerged. The belief is false: 92 of 118 commands need an exemption, bar 39."

**What this adds.** The loop was still spending on this target more than five hours after its 20:52Z stuck note, and the builder reached the same 92 of 118 the tree already holds as a refuted verdict. This is a repeat of one finding, not a second piece of evidence against the belief. What it supports is the need on this node.

**Limits.** "Fifth" counts the four sessions named above plus this one; other sessions may exist that I did not look for. The record cuts its commands and the report short, so why the target was selected again, and what the session cost, are not known.

## Correction, 2026-12-31 (UTC): the repeats were not mainly caused by a reset counter, and there were at least ten

Two statements above need correcting.

- **The cause.** The 2026-12-30 sections pass on the builder's explanation that a "do not build" note reset the stuck counter. Later builder reports (`TRANSCRIPT:0f069d58-9bd4-4715-82f6-6fed21cd630f`, `TRANSCRIPT:1abffb71-50be-4ce8-95dc-4d30f425efa5`) say the counter was holding, at 5 and then 7, on an unchanged node. The target came back because it was the only buildable one and the script falls back to a stuck target when nothing else is buildable. The reset may still explain the third pass; it does not explain the later ones.
- **The count.** "A fifth session" should read at least ten, from 18:18Z to 03:00Z. The list is on "One stuck build uses up every firing while other work waits behind it", which now holds that separate need.

**What still stands.** The need on this node is unchanged: the loop has no way to record that an idea lost. Leaving the solution's prose alone does not stop the repeats, so the advice above is not enough by itself. Deferring the solution would stop them, and that is a person's decision.

**Limits.** The cause is the builder's report. The selection code was not readable to its end here.

## Standing
- 2026-12-31 **keep** (reviewed by agent:mcp) — The node claims the loop has no way to record that an idea lost, so a refutation is treated as unfinished work. Both contrary reports are aimed at one candidate beneath it: how that candidate releases a target, and whether the existing count is obeyed. Neither says the loop can recognise a refuted idea. The later report describes the target being retried after the builder had again called its belief false, which fits the need. What would count against the need is a loop that already files refutations somewhere, and no report shows one. [contrary: 2] [weighed: INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md; TRANSCRIPT:1abffb71-50be-4ce8-95dc-4d30f425efa5]

## 2027-01-01: the top-level view hides a refutation too

The builder in `TRANSCRIPT:292e932a-5b0c-4a3e-a04d-3cebe82b00b6` noticed that `ost-agent rollup` never says an idea lost when an agent gave the verdict. Two checks this firing agree with it:

- The rollup pasted into this firing's prompt reads "executed 0 of 17" for the bucket holding "A shipped CLI command must appear in an automation script or be declared unwired", and says nothing about a refuted test, although the tree holds that verdict.
- The source that session printed shows why. `hasRecordedResult` in `src/eval/evidence-debt.ts` counts only verdicts from a person.

**What this adds to the need.** The loop cannot tell a refuted idea from an unfinished one, and neither can an operator reading the summary. By the builder's account the build brief embeds the same rollup, so the next builder is not told either.

**Leaving agent verdicts out of "executed" is deliberate and looks right.** The gap is that nothing on the page says such a verdict exists. The builder suggests a separate line counting agent verdicts, which would not need a decision on whether they may block a build. That is an idea for a person to weigh, not a candidate added here.

**Limits.** One bucket was checked. The source was read from the session's printed output, not from the repository.

## Evidence
- 2027-01-01 TRANSCRIPT:6e411005-8625-4ce9-b2f3-b867e6abeebb — A build session (2027-01-01, 17:06Z) was again working on "A shipped CLI command must appear in an automation script or be declared unwired" and reports "Built nothing; draft PR 332 stays unmerged. The belief is false: 92 of 118 commands need an exemption, bar 39". The tree has held that refuted verdict since 2026-12-30, so the loop was still spending on it two days later. This repeats the known reading and is not new evidence against the belief. Why the target was selected is not in the record. [bears: supports]
