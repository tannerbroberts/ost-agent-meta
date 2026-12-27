---
type: Solution
source: 'agent-run:unattended-sweep-2026-08-28'
created: '2026-08-29'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Most of the waits this loop actually performs are on work the firing itself started]]
[[Most of what this loop waits on is work the harness tracks, not shell-backgrounded jobs it started itself]]

**Variation dimension: who-does-the-work. Position taken: nobody — the waiting step is removed rather than reassigned.**

The observed failure is a firing polling `/tmp/ost-suite-full.txt` for a test run *it had started itself*. The producer knew when it finished; the consumer was reduced to guessing at a file. This candidate says the ambiguity is downstream of a step that should not exist: a process that starts work it owns should be told when that work ends, not left to infer it from an artifact appearing on disk.

Concretely, the loop stops backgrounding a suite and polling for its output file. It either runs the suite in the foreground and reads its exit status directly, or starts it in a form whose completion is reported back — the harness already notifies when work it tracks finishes, and this workspace's own corrections ledger says as much: "To wait for a command you started, use `run_in_background: true`." A wait that never happens cannot expire ambiguously.

**What it gives up, stated plainly.** It only covers waits on work the firing itself started. Three of the waiting cases this repository has already catalogued in `WAITING_CASES` are not that shape — a CI check on a remote server, a task directory owned by another session, a condition on a third party's state. For those there is no producer to make announce anything, and this candidate offers them nothing. It is the strongest answer for the case that actually burned twenty minutes on 2026-08-29 and no answer at all for the majority of catalogued cases.

**Against its siblings.** The other two accept that waiting happens and improve what a give-up tells you. This one denies the premise for the subset where the firing is on both ends of the transaction. If it works, the sibling improvements still matter for the remaining cases — these are complementary rather than exclusive, and a reader should not treat picking one as retiring the others.

**Sharpest risk:** feasibility — whether the loop's actual waits are mostly self-started work or mostly foreign state. That is a census over the corpus, and it is cheap.

Ideated by an unattended pass on 2026-08-28 against the assigned dimension. **Not blind:** this surface holds no grant to run independent parallel ideators, so all three candidates under this opportunity were composed in one context by one author — the condition the blind-ideation rule exists to prevent. Read them as one author's three answers and discount their apparent distinctness accordingly.

## Definition of done

"Census every blocked wait in the corpus and count how many had a producer the same firing started"

```
npx vitest run test/loop/wait-producer-census.test.ts
```

Note the order this candidate is gated in: the census is a **go/no-go on the candidate itself**, not a definition of done for building it. It settles whether the belief beneath this solution — that most waits are on self-started work — holds over all eight recorded sightings. If it comes back refuted, this candidate covers a minority of the catalogued cases and the two siblings are the load-bearing ones. Build the announcement mechanism after that number exists, not before.

The red is a `no-spec` red, and the test node says so: the file does not exist, so it fails today for a reason any question written on that path would produce. The specific work is named there — `WaitingCase` in `src/loop/wait.ts` has no field recording who started the work, and that field is what has to be added before the assertion can even be written.

### Merged from "Delete the wait let harness-tracked work announce its own completion instead of being polled" — 2026-12-27

**The mechanism is already on the surface.** The `ScheduleWakeup` description says that when harness-tracked work finishes, the session is re-invoked automatically, so polling is wasted.

**A narrower reach than "work the firing started".** The notification covers only work the harness tracks. A job backgrounded inside a shell command was started by the firing and still announces nothing, so it must first be started through a tracked channel.

**What it also gives up.** Progress visibility. A poll that greps a log can report at 30s; a completion notice is silent until the end, so healthy and dead look the same in between.

**A second need it serves.** With no poll there is no hidden 300s default, which also answers "The wait stops at its own default while the call I made still had time left".

**A second go/no-go census:** "Classify every waiting case in the corrections corpus by whether its target was harness-tracked"

`npx vitest run test/loop/wait-target-census.test.ts`

The bar is at least 50% of classified cases targeting harness-tracked work. When written, the spec file did not exist, so the red was `no-spec`. The four cases visible then all looked shell-backgrounded or external, so be prepared for the census to retire this candidate.

## History
- 2026-12-27 merged "Delete the wait let harness-tracked work announce its own completion instead of being polled" into this node and deleted its file — Same candidate in two wordings: stop polling and let completion be reported to the firing. Same variation dimension, same position, same source sweep. They differ only in which share of waits they expect to cover, and each keeps its own test for that.
