---
type: AssumptionTest
source: 'agent-ideation:2026-08-30-unattended-sweep'
created: '2026-08-30'
evidence: assertion
threshold: >-
  0 solutions carrying a compute-runnable test are dropped, and at least 1
  all-cautious solution is
instrument: npx vitest run test/eval/lane-aware-instrument-bucket.test.ts
sight: grounded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**The design.** Build a fixture tree with three solutions and run `solutionsMissingInstruments` over it. The first carries two tests, both `humans-required`, neither with an instrument — it must not be listed. The second carries two tests, one `humans-required` and one in a lane `computeMayRun` allows — it must still be listed, because a live path to a builder exists beneath it and a filter keyed on "any" rather than "every" would lose it. The third carries two tests with no lane field at all — the case the assumption names as the second way this goes wrong, since `computeMayRun` fails closed on a missing lane and would silently drop every pre-lanes solution in the tree. The spec asserts which of the three come back and pins the unlabelled case explicitly rather than letting it ride on the cautious default.

**Pre-committed bar, stated before running:** 0 solutions carrying a compute-runnable test are dropped, and at least 1 all-cautious solution is. A filter that drops nothing has not been built; a filter that drops the second solution is worse than no filter and the candidate should be refused rather than fixed, because losing a buildable solution silently is the failure the bucket exists to prevent.

**What kind of red this is, said plainly rather than left for the log to reveal.** `test/eval/lane-aware-instrument-bucket.test.ts` does not exist, so this command is red today for the weakest available reason — it would be equally red under any question written on that filename, and `runInstrument` will file it as `no-spec` rather than as a measurement. That is the strongest red this surface can author: writing the failing assertion requires a write grant on the product repository, which an unattended sweep does not hold and should not. The pre-committed bar above is what carries the builder across that gap, and it is doing real work here rather than filling a field — `confirmPermit` keeps a weak red's permit only when the threshold is bound, on the precedent of one complete lifecycle this vault watched succeed that way.

**What a green here does not settle.** Only that the filter behaves as specified against a fixture. It says nothing about whether the lanes on this vault's 488 real tests were set by anyone's judgement — the candidate that distrusts the bare field is built on exactly that doubt, and this spec is blind to it. It also says nothing about desirability or viability: nobody outside this project has been asked whether a quieter bucket is what they want.

## 2026-09-01 — the write grant is not the only thing standing between this surface and a strong red

Four lines, per this branch's convention. Only what is new, and it corrects one sentence above rather than adding a census.

**The claim being qualified.** The section above says the weak red is "the strongest red this surface can author: writing the failing assertion requires a write grant on the product repository, which an unattended sweep does not hold and should not." That is true and it is not the whole obstacle. A second, independent one sits in the instrument grammar itself, and nothing on this tree records it.

**Read first-party this pass from `src/knowledge/instruments.ts`.** `INSTRUMENT_FORMS` holds exactly one form, and its pattern is anchored end-to-end: `^npx vitest run (?<target>[A-Za-z0-9][A-Za-z0-9._/-]*\.test\.ts)$`. Nothing may follow the filename. Separately, `SHELL_METACHARACTERS` rejects `'` and `"` on sight. So the form the unattended sweep's own instructions hold up as the strong-red exemplar — an existing spec file narrowed by `-t "the assertion that must be added"` — is refused twice over by this product before it ever reaches a runner. It is not merely unwritten here; it is inexpressible.

**Why that changes the advice and not just the accounting.** A reader of the paragraph above would reasonably conclude that granting an unattended pass write access to the product repository closes the gap. It does not close it by itself. With the grammar as it stands, an instrument may name one whole spec file and nothing narrower, so the only strong red available to any author — granted or not — is a spec file that exists and whose assertions genuinely fail today. And a third mechanism narrows even that: `collectedNothing` in `src/ost/instrument.ts` matches "No test suite found in file" as well as "No test files found", so creating the file empty is classified `no-spec` too. The honest strong red is therefore a spec carrying a real failing assertion, or one importing a module the solution has not created yet — which that file's own comment calls "the commonest honest one in test-first work."

**What this does not establish.** It is a reading of two modules, not a run: nothing was executed and no observation was filed. It says nothing about whether the grammar *should* admit a filter — widening `INSTRUMENT_FORMS` is a real decision, and that file argues at length that a closed vocabulary is the anti-fabrication guarantee, since an agent that can write any string can write one that exits 0. A `-t` filter is not obviously safe under that argument: the filter text is author-chosen, and a filter matching nothing exits non-zero for a reason no more specific than a missing file. So this is a finding about why the exemplar cannot be followed here, offered to whoever weighs a grammar change, and not a request for one.

**Nothing else about this node changed.** Its instrument, its bound threshold, its design and its statement of what a green does not settle are all untouched.

## 2026-09-01 (later firing) — the third fixture case has a denominator on the real tree, and it is 67

Four lines, per this branch's convention. Only what is new: this node pins three cases on a fixture and has no count of any of them against the vault. One of the three now has one.

**Method.** Four counts over this vault's own node files, by frontmatter field: files carrying `type: AssumptionTest`, files carrying `instrument:`, files carrying `lane:`, and files carrying either. Nothing executed, nothing inferred from a sample.

**The numbers.** 500 tests. 371 carry `instrument:`. 62 carry `lane:` — every one of them `humans-required`. The union is **exactly 433 = 371 + 62**, so the two sets are disjoint: on the real tree no test carries both a lane and an instrument. That leaves **67 tests carrying neither**.

**What it does for the design above.** The spec's third fixture case is the solution "with two tests with no lane field at all — the case the assumption names as the second way this goes wrong, since `computeMayRun` fails closed on a missing lane and would silently drop every pre-lanes solution in the tree." That case is not hypothetical and it is not marginal: 67 of 500 tests (13.4%) have no lane field and no instrument, which is the precise population a fails-closed lane check would misjudge. The fixture pins the behaviour; this says how much of the tree rides on it. It is also the reason the pinning is load-bearing rather than defensive — a filter keyed on `computeMayRun` alone, with no explicit unlabelled case, would drop solutions beneath 67 real tests silently.

**And one hazard the numbers retire.** The second fixture case guards against a filter keyed on "any" rather than "every" losing a solution that has one cautious test beside one runnable test. Disjointness does not by itself rule that out — it is a fact about tests, not about solutions, and a solution may still carry one test of each kind. What it does rule out is the narrower confusion of a single test being both at once, which the `ost_set_instrument` refusal is supposed to prevent and which nothing on this tree had checked against the real corpus until now. The refusal holds: 0 of 500.

**Limits.** Counts are per-file by frontmatter field, so a test whose lane or instrument was written into prose rather than frontmatter is counted as carrying neither. The disjointness is an arithmetic identity over three counts, not a per-file check that no single file holds both — a file holding both plus a file the `type:` grep missed would preserve the totals and break it. Nothing here counts *solutions*, so the second fixture case above still has no denominator and is the obvious next thing to measure. The tally of 500 supersedes the "488 real tests" this node cites above; the corpus grew.

_Method: four `Grep` counts over this vault's node files. Observed structure of this vault, read first-party — it grounds feasibility, not desirability. Nothing executed, no rung moved, no instrument set, no status changed._

## 2026-09-07 — the spec this node asks for has an existing home, and it already builds the fixture

Four lines, per this branch's convention. It closes a limit two nodes state in the same words and neither could resolve.

**The limit being discharged.** The 2026-09-03 note on "The biggest queue on my report is one the surface reading it to me has no tool to clear" ends: an assertion that an all-cautious solution is absent from `solutionsMissingInstruments` "goes red against today's code for a reason specific to this question — not the `no-spec` red that a merely-unwritten file produces … available to whoever can write a spec file." The 2026-09-07 note on "Route the humans-required solution into the ask queue instead of dropping it from the instrument queue" looked for the home in `test/eval/` and stopped: "which of these files is the right home is a judgement this pass did not make", with `clearability.test.ts` unread at 33,252 bytes. The home is not in `test/eval/`.

**It is `test/mcp/lane-consumer.test.ts`, read in full this pass (5,932 bytes, untruncated).** Its stated subject is the one this node is about — "every lane has a behavioural consumer … the routing is behavioural — the same tree with a test in a different lane produces a different `assumptionWork`" — and it already holds every part of the fixture this node's design paragraph specifies:

- It imports `computeNextWork` from `src/mcp/next-work.js`, `runnableByCompute` from `src/ost/lanes.js`, and `LANES` from `src/knowledge/lanes.js`.
- `withOneTest(lane: LaneId | undefined)` already builds Outcome → Opportunity → Solution → AssumptionTest and calls `v.setLane(...)` — the exact tree shape, with the lane as the parameter.
- It already pins this node's **third** fixture case as its own assertion: "an unlabelled test falls to needsHumans — the fail-closed default, never runnable". That is the behaviour the parent assumption names as the second way the filter goes wrong, asserted and green in the same file the new assertion would live in.

**And the gap is real: the file consults `assumptionWork` and never once names `solutionsMissingInstruments`.** Every assertion in it is about the four lane buckets. So the two queues disagreeing — one honouring the lane, one not — is unasserted in the spec whose whole subject is lane consumers. That is the assertion to add, and it fails on an assertion rather than on a missing file.

**What this changes for whoever builds it.** This node's instrument names `test/eval/lane-aware-instrument-bucket.test.ts`, a new file, and the node correctly calls that "the weakest available reason" for a red. Writing the assertion into `lane-consumer.test.ts` instead is cheaper — the fixture helper exists, only an instrument-less variant and the second and third solutions need adding — and it upgrades the eventual red from `no-spec` to a failing assertion. One consequence worth carrying: at the moment that assertion lands, `npx vitest run test/mcp/lane-consumer.test.ts` becomes a strong red for this question, and this node's instrument should be re-pointed at it then. It cannot be re-pointed now — that file passes today, and a green instrument is refused for measuring nothing, which is the same rule working correctly in both directions.

**Limits.** One file read; that `lane-consumer.test.ts` currently passes is inferred from its being a shipped spec in the suite, not observed — nothing was executed on this surface. Whether some other spec already asserts the lane exclusion was not established: `test/eval/` and `test/mcp/` were listed and `clearability.test.ts` (33,252 bytes) still exceeds what this surface can read, so this names a sufficient home rather than proving no other exists. No instrument set, no lane set, no rung moved, no status changed, no node created, and this node's design, bound threshold and statement of what a green does not settle are untouched. `ost_check` is withheld here, so this write is unverified by the invariant checker by design.

_Method: `ost_read_repo` on `test/mcp/lane-consumer.test.ts` in full, plus directory listings of `test/`, `test/eval/` and `test/mcp/` and a size probe of `test/eval/clearability.test.ts`. First-party read of the product's own suite; it grounds feasibility, not desirability._

## 2026-09-09 — the exclusion this candidate needs is already shipped in the same module, and its spec carries the control this node's design is missing

Four lines, per this branch's convention. Only what is new, and it changes this node's fixture design rather than its instrument.

**The errand this closes.** The 2026-09-07 note above found the strong home for the eventual assertion (`test/mcp/lane-consumer.test.ts`) and correctly ruled out re-pointing the instrument today, since that file passes and a green instrument measures nothing. What it did not establish is what a correct exclusion spec against this module actually looks like. This pass read one.

**What was read: `test/eval/deferred-permit.test.ts`, 8,865 bytes, whole and untruncated.** No prior note on this tree names it. It imports `buildPermit` and `buildableSolutions` from `src/eval/buildable.js` — the same module this candidate proposes to add one line to — and drives them over a real vault built by `initVault` and `buildPassContext`, with a real process observing a real non-zero exit, rather than over a stubbed tree. `status: deferred` on the Solution withdraws the permit and empties `buildableSolutions`. Its header states the rule in this candidate's own words: it is "the same definedness argument `solutionsMissingInstruments` already makes for the same status in the same file." So exclusion-on-a-node-property is not a new mechanism here — it is shipped, in this exact function neighbourhood, and the lane guard would be a second instance of an established pattern rather than a first.

**The part that changes this node's design, and it is the builder-useful part.** That spec opens with a case titled "non-vacuity: without the deferral, every case below would clear", whose comment is exact about why: "If this stopped clearing, the assertions further down would pass for a reason that has nothing to do with the status they name." The design paragraph above specifies three fixture cases and no such control. That is a gap, and this node's own parent assumption names precisely the failure a control catches — "The failure is silent: the solution vanishes and the one runnable test beneath it goes with it." A three-case spec whose fixture stopped being listed for some unrelated reason — a changed helper, a renamed field, a solution that fell out of the bucket for want of a test at all — would go green while asserting nothing about lanes. **A fourth case should be added and asserted first: with no lane set anywhere, all three solutions come back from `solutionsMissingInstruments`.** Only then do the three lane cases mean what they say.

**Why this is worth more than it looks.** The bar this node pre-commits to is "0 solutions carrying a compute-runnable test are dropped, and at least 1 all-cautious solution is." The second half of that bar is unfalsifiable without the control: a filter that drops a solution for the wrong reason satisfies "at least 1 is dropped" exactly as well as a correct one. The control is what makes the pre-committed bar measure the thing it names.

**Limits.** One spec file read; that it currently passes is inferred from its being a shipped spec in the suite, not observed — nothing was executed on this surface. Whether `buildPermit`'s deferred refusal and `solutionsMissingInstruments`' status exclusion are literally the same code path was not read: `src/eval/buildable.ts` probes at 23,611 bytes with `wouldTruncate: true` and cannot be served whole here, so "same module, same neighbourhood" rests on that spec's imports and its own header rather than on the implementation. Nothing here bears on the 67-test residue, on whether the lanes on real nodes were set by anyone's judgement, or on desirability. No instrument was set — this node's stands unchanged and still points at the weak `no-spec` red, correctly, until the lane-consumer assertion lands. No rung moved, no lane set, no status changed, no node created. `ost_check` is withheld on this surface, so this write is unverified by the invariant checker by design.

_Method: first-party `ost_read_repo` size probe and full read of `test/eval/deferred-permit.test.ts`, a full read of `test/eval/coverage.test.ts`, a directory listing of `test/eval/` confirming `lane-aware-instrument-bucket.test.ts` still does not exist, and size probes of `test/eval/clearability.test.ts` and `src/eval/buildable.ts`. Observed structure of the product's own spec suite; it grounds feasibility, not desirability._

## 2026-09-15 — the "no other home asserts this" limit narrows by one, and the excluded file is the one that looked likeliest

Three lines, per this branch's convention. It closes part of a limit the 2026-09-07 section states and does not add a census.

**The limit being narrowed.** That section names `test/mcp/lane-consumer.test.ts` as the strong home for the eventual assertion and ends: "Whether some other spec already asserts the lane exclusion was not established: `test/eval/` and `test/mcp/` were listed and `clearability.test.ts` (33,252 bytes) still exceeds what this surface can read, so this names a sufficient home rather than proving no other exists." One plausible home was never checked, and it is not in either directory that was listed.

**What was read: `test/ost/flag-humans-required.test.ts`, whole and untruncated.** No prior note on this tree names it. It is the spec that owns lane restriction end-to-end — it imports `CAUTIOUS_LANE`, `computeMayRun` and `LANES` from `src/knowledge/lanes.js` and `flagHumansRequired`, `cautionBacklog`, `laneConflicts`, `runnableByCompute` and `setLane` from `src/ost/lanes.js`, and its own header calls the first assertion "the whole safety argument in one assertion." If any shipped spec were going to assert that a lane label is honoured by the queues that read it, this is the file.

**The finding: it asserts nothing about either consuming function.** Every assertion is about the writer and the readers of the lane itself — that `flagHumansRequired` can only reach `CAUTIOUS_LANE`, that flagging only ever shrinks `runnableByCompute`, that a prose conflict is refused, that `cautionBacklog` skips already-laned tests. Neither `solutionsMissingInstruments` nor `permitFrom` is imported or named anywhere in it. So the spec that exists to keep the lane meaningful never checks that the two queues downstream of it agree, which is the same shape of gap the 2026-09-07 note found in `lane-consumer.test.ts` — that file consults `assumptionWork` and never names the bucket either. Two of the three plausible homes are now excluded by reading them.

**What this does not establish.** It narrows the limit rather than closing it: `test/eval/clearability.test.ts` (33,252 bytes) still cannot be served whole from this surface and remains unchecked, and no search over `test/` is possible here — `ost_read_repo` lists and reads, it does not grep — so this excludes one named candidate and does not prove no assertion exists anywhere. It bears on nothing else: the 67-test residue, whether real lanes reflect anyone's judgement, and desirability are all untouched.

**Nothing else about this node changed.** Its instrument still points at the weak `no-spec` red, correctly, and this pass re-derived the grammar constraint in the 2026-09-01 section above independently from `src/knowledge/instruments.ts` and found it unchanged — one form, anchored end-to-end, `SHELL_METACHARACTERS` still rejecting quotes. Its bound threshold, its three fixture cases, the fourth control case the 2026-09-09 section asks for, and its statement of what a green does not settle are untouched. Nothing was executed, no instrument set, no lane set, no rung moved, no status changed, no node created. `ost_check` is withheld on this surface, so this write is unverified by the invariant checker by design.

_Method: first-party `ost_read_repo` full read of `test/ost/flag-humans-required.test.ts` and `src/knowledge/instruments.ts`, a full read of `src/eval/buildable.ts` (truncated at 23,611 bytes, exactly at the `solutionsMissingInstruments` doc comment), and directory listings of `test/`, `test/ost/`, `test/eval/`, `test/gate/`, `test/instruments/`, `test/config/` and `test/loop/`. Observed structure of the product's own spec suite; it grounds feasibility, not desirability._

## 2026-12-30: do not write this spec as designed until a person has ruled on it

**What shipped.** `test/eval/evidence-agnostic-coverage.test.ts` (read whole) pins a new predicate, `testNamesItsAnswer`, exported from `src/eval/buildable.ts`. A solution is covered "when one of its tests says how it will be answered": a command, a person, or a recorded verdict. The first half of this test's bar is asserted there: a solution whose only test is `humans-required` leaves the bucket, and one whose only test is prose stays.

**The conflict.** The shipped rule needs **any** one test. This node's second fixture case needs **every** test: a solution with one `humans-required` test beside one compute-runnable test must stay listed. Under the shipped rule that solution should leave. So the spec as designed would probably fail, and the way to turn it green would be to undo a deliberate product change.

**Why it matters now.** The changelog says the build loop now writes missing specs first (`ost-agent buildable --spec-first`). This node names an unwritten spec and has a bound threshold, so it may be picked up. Its solution's status is still open, so I expect nothing withholds it.

**For a person to choose:**
- Accept "any": defer "The bucket gains the lane filter the function two doors down already has", because the need it served is met.
- Keep "every": say so here, and treat the shipped rule as the thing to change.

**How sure.** The "any" reading comes from the shipped spec's header and its fixtures, none of which holds a mixed solution. The function body was not read: `src/eval/buildable.ts` is now 29,243 bytes and truncates before it. Nothing was executed.

## Instrument Log
- 2026-12-30 **no-spec** (exit none) `npx vitest run test/eval/lane-aware-instrument-bucket.test.ts` — test/eval/lane-aware-instrument-bucket.test.ts does not exist — no spec was collected, so nothing was measured
