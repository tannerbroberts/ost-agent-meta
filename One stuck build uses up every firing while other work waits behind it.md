---
type: Opportunity
source: 'TRANSCRIPT:1abffb71-50be-4ce8-95dc-4d30f425efa5'
created: '2026-12-31'
evidence: assertion
authorship: machine
---
#Opportunity #unvalidated #evidence/assertion
[[When every buildable target is stuck, write a waiting spec before retrying one]]
[[Each failed retry of a stuck target doubles the wait before the next one]]
[[A firing with only stuck targets asks the operator one question and spends nothing]]

**The need (operator's voice, inferred):** "When one piece of work is stuck, I need the loop to get on with something else. I came back to find a night of firings spent on the same dead end, with other work sitting untouched."

**What was observed.** On 2026-12-30 and 12-31 (UTC) at least ten build sessions opened on one target, "A shipped CLI command must appear in an automation script or be declared unwired", whose test had already failed for good. By record stamp: `a89c5a6f` 18:18, `62429b01` 18:37, `2a2d8f4a` 19:39, `bde7da16` 20:42, `97bdea2f` 21:38, `a777c473` 22:52, `ed749d7e` 23:47, `0f069d58` 01:16, `823d035f` 02:03, `1abffb71` 03:00. Several end by reporting that they built nothing.

**Why it keeps happening, by the builder's account.** Two reports (`0f069d58`, `1abffb71`) say the stuck counter works: it read 5, then 7, on an unchanged node. But this is the only buildable target, so `build-pass.sh` falls back to it (`FALLBACK_STUCK_TARGET`), and that happens before the step that writes missing specs. The later report counts 39 spec candidates waiting behind it.

**What I could check.** `test/automation/build-pass-reports.test.ts` requires the script to contain `[ "$BUILD_COUNT" -eq 0 ] && pick_spec_first`, which fits the account: one stuck target keeps the count above zero. The selection code itself lies past the point where the repository reader cuts the script off, so I have not read it.

**How it differs from its neighbours.**
- "A build that refutes my idea looks, to the loop, exactly like a build that is not finished yet" is about recognising a refuted idea. A target that is merely too hard, and not refuted, would hold up the queue in the same way.
- "The build loop re-selects a solution I already marked deferred and re-derives the same disproven result" is about a person's status being ignored. Here nobody has deferred anything.

Letting other work go first would serve this need and leave both of those open.

**More than one way to address it?** Yes: change what goes first, retry the stuck target less often, or stop and ask the operator.

**Limits.** One operator's loop, one target, one night. The voice above is mine; nobody has said it. It says nothing about demand. What each session cost was not measured. If the 39 waiting specs turned out not to be writable, nothing would really be waiting and this need would shrink to wasted spend.

## Evidence
- 2026-12-31 TRANSCRIPT:05f6cb4d-2725-407e-a471-a0889910eda7 — A further build session (began 2026-12-31 04:07Z, after the ten listed here) opened on the same stuck target and built nothing. Its report says the stuck table held 8 failed attempts before it ran, and that the script retries a stuck target before trying to write missing specs, so 89 tests wait behind it, including the fix that would let a refuted verdict stop a build. The builder suggests calling pick_spec_first before FALLBACK_STUCK_TARGET, which is the candidate "When every buildable target is stuck, write a waiting spec before retrying one". Conflict to settle: this report counts 89 tests waiting, the earlier one (1abffb71) counted 39 spec candidates; they may count different things, so neither figure should be relied on. This is the builder's account from the session's raw log, not checked in the script. Same loop, same target, same night: a repeat of the pattern, not an independent case. [bears: supports]
- 2026-12-31 TRANSCRIPT:73482452-2836-4540-b56d-fb2a4b84a221 — The next build session (record stamped 2026-12-31 05:15Z) opened on the same target, re-ran the spec, got the same 92 of 118 and built nothing. Its report says the stuck table already held nine failed attempts, and names examples/automation/build-pass.sh:740 as the line that retries a stuck target before trying to write missing specs. It counts 94 tests waiting for a spec; earlier reports said 39 and 89, so the size of the queue is still unsettled. One of the 94 is said to be test/eval/refuted-permit.test.ts, for the rule that would withhold this very permit. This is the builder's account from the session's raw log; the script line was not read. Same loop and target as the earlier cases, so a repeat and not an independent one. [bears: supports]
- 2026-12-31 TRANSCRIPT:45021f19-dc9a-435c-a897-668355ab0559 — The next build session (record stamped 2026-12-31 06:22Z) opened on the same target, got the same 92 of 118 against a bar of 39, and built nothing. Its report says ten unshipped attempts are now logged, that the build gate still clears because it never reads the refuted verdict, and recommends deferring the solution. This is the builder's account from the session's raw log. Same loop and target as the earlier cases, so a repeat and not an independent one. [bears: supports]
- 2026-12-31 TRANSCRIPT:920a70f2-2323-4ab3-852f-ba7914d6161f — The next build session (record stamped 2026-12-31 07:34Z) opened on the same target, got the same 92 of 118 against a bar of 39, and built nothing. Its report says the stuck table already showed 11 failed attempts. It counts 110 tests waiting for specs and says the earlier 39 came from a stale list saved on December 30, which would explain that figure but not the 89 and 94 reported in between. It also says both proposed loop fixes sit in that waiting queue, 34th and last, so the loop cannot reach its own repair while this target stays buildable. This is the builder's account from the session's raw log; the queue was not counted here. Same loop and target as the earlier cases, so a repeat and not an independent one. [bears: supports]
- 2026-12-31 TRANSCRIPT:4fd7cf2b-2a6c-43fb-a696-de62fb54773f — The next build session (record stamped 2026-12-31 08:30Z) opened on the same target, got the same 92 of 118 against a bar of 39, and built nothing. Its report says 12 failed attempts were logged before it, that 112 tests now wait for specs including three that would repair the loop, and asks a person to set the solution to deferred. It adds that a prose edit to the solution resets the failed-attempt count. This is the builder's account from the session's raw log; neither the script nor the queue was checked here. Same loop and target as the earlier cases, so a repeat and not an independent one. [bears: supports]
