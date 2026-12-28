---
type: AssumptionTest
source: 'agent-run:unattended-sweep-2026-08-29'
created: '2026-08-29'
evidence: assertion
threshold: >-
  at least 3 of 3 disposed solutions leave the bucket and at least 3 of 3 appear
  under withheldByDisposition
instrument: npx vitest run test/evidence/dispose-solution-instrument-bucket.test.ts
sight: grounded
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**Lane: compute-only.** A fixture vault, a ledger write and an assertion about a response — all artifacts already on disk or created by the spec itself.

**What the spec must assert, modelled on the one that already ships.** `test/evidence/corroborate-disposition.test.ts` pins the same contract for the evidence face and is the template: seed a fixture vault with three solutions whose tests are prose only, append a `closed` disposition of kind `solution` for each subject title via `appendDisposition`, then call `computeNextWork` and assert (1) all three leave `solutionsMissingInstruments`, (2) all three are named under `withheldByDisposition` with the list field reading `solutionsMissingInstruments`, (3) the node files are byte-identical afterwards, so a disposition parks work without touching the tree, and (4) a subsequent `reopened` entry puts all three back on the bucket.

**Assertion four is the one worth insisting on.** Reversibility is rule 3 in the ledger's own docstring — "an irreversible hide is the mirror image of the unclearable red this repository keeps re-learning" — and it is the assertion a builder wiring up a single `omitDisposed` call would most plausibly leave untested, because the reversal comes free from the shared helper right up until someone caches something.

**Why it fails today, stated honestly.** `test/evidence/dispose-solution-instrument-bucket.test.ts` does not exist, so this run is filed `no-spec` and mints no permit — the same weak red as its siblings this pass, for the same reason: authoring a spec file is outside what this surface can do. The named template file, the four assertions and the exported functions (`appendDisposition`, `omitDisposed`, `computeNextWork`) are what let the builder write an assertion rather than reconstruct the question.

**What a green would NOT settle, and it is the larger half.** That anyone will ever file such a disposition. `dispose` is a human's CLI command by design and this vault holds zero live dispositions while its evidence queue has been drainable by that exact route for weeks. This test proves the wiring; the operator's willingness to use it is untested and untestable here.

## Instrument Log
- 2026-08-29 **no-spec** (exit none) `npx vitest run test/evidence/dispose-solution-instrument-bucket.test.ts` — test/evidence/dispose-solution-instrument-bucket.test.ts does not exist — no spec was collected, so nothing was measured [repeated 2842 more time(s) through 2026-12-28]

## What a disposition would actually park, measured rather than assumed (2026-08-30 unattended sweep)

This node's closing paragraph names its own weakest point: a green proves the wiring, and "that anyone will ever file such a disposition" stays untested. This pass did not settle that — it is a person's willingness and no spec reaches it — but it did measure the thing that decides whether filing one would be worth anyone's minute, which nothing had counted.

**The measurement.** `solutionsMissingInstruments` stood at **66** this firing, capped to 25 shown. Six of the 25 were read in full and classified by whether the node itself already says an instrument does not belong:

| Solution | What the node already says |
|---|---|
| A human-edited manifest of loop-prescribed call sequences the harvester suppresses | "There is deliberately no instrument here" — plus a lane note recording it was created humans-required |
| An operator-set evidence window in ost.config.yaml, amended by hand like discovery.target | "No command: this one is humans-required on purpose" |
| A repeated wait on the same condition resumes and doubles its budget automatically, up to a ceiling set once by hand | "No instrument. The helper is on the session's PATH and supplied by the harness, not in this repository" |
| Maintain a running per-item task list the next pass reads before reconstructing state itself | "Deliberately left prose-only; not a skipped step" |
| Remote push optional and off by default | "do not write an instrument here" — the mechanism ships and is pinned by green specs |
| Name the specific mechanisms a hand process structurally cannot have | the softest of the six: it never says "no instrument" in those words, but its open assumption is whether practitioners recognise the pitch, which its own audit section says needs people |

**Six of six**, with the sixth qualified as above. Every one of them carries a prior sweep's dated section explaining the abstention, so the answer was not merely derivable — it was already written on the node, by an earlier firing that paid to derive it.

**Why that number is the case for this test rather than a complaint about the bucket.** The re-read cost is not paid once. A bucket entry that cannot be retired is re-offered to every firing, and a firing has exactly two moves available: re-read the node and re-confirm the abstention (what this pass did, at roughly a thousand tokens a node), or skip it unread and lose the ability to tell a deliberate abstention from a genuinely un-instrumented solution. There is no third move, because `ost_flag_humans_required` is withheld on the unattended surface and no agent tool records "correctly has no instrument". If the 6-of-6 rate holds across the other 41 entries, this bucket is close to entirely audited already, and what it costs from here is re-derivation of a settled answer, forever.

**The honest limit on extrapolating it.** Six of 25 shown, and the 25 are the head of 66 — this is a sample from a cap, not a census, and the cap is unfiltered so the sample is not random either. It bounds nothing about the 41 unseen entries. What it does establish is that the abstention case is common enough to be the first thing a reader hits, which is the premise this test's fixture assumes when it seeds three such solutions.

**One first-party observation about the route being unbuilt, which is why the cost recurs.** `withheldByDisposition` came back `[]` on this firing — this vault holds no live disposition of any kind. And this test's own `## Instrument Log` now carries **six consecutive `no-spec` runs** of the same command (five on 2026-08-29, one on 2026-08-30), each recording that `test/evidence/dispose-solution-instrument-bucket.test.ts` does not exist. So the solution face of the disposition ledger is unbuilt, has been re-checked once per firing since it was proposed, and the re-read cost above is what accrues in the meantime. That re-checking is deliberate — `runInstrument` short-circuits on the missing file so the queue costs nothing to re-run — but the log it writes to is a reserved section that grows by one identical line per pass, which is a small cost nobody has counted either.

**What this does not change.** No instrument was set, no threshold moved, no lane labelled, and this test's verdict is exactly as open as it was. Nothing here bears on the larger half the node already names: whether an operator files a disposition once the wiring exists.

_Method: this firing's own `ost_next_work` response, plus six `ost_read_tree` node reads. No test was run and no result is recorded. Grounds feasibility and cost only — silent on desirability. Rung unchanged at the `assertion` floor._

## 2026-08-30 (later firing) — the same census, sampled adversarially instead of off the head

The section above counts 6 of 6 and states its own limit honestly: the six were read off the unfiltered head of the bucket, so the sample is neither random nor a census, and it "bounds nothing about the 41 unseen entries." This firing extended it by four entries chosen on the opposite principle, and the result is worth one paragraph because the method is what is new, not the number.

**What was sampled and why.** Rather than reading further down the head, this pass picked the four entries it judged **most likely to be genuinely instrumentable** — the ones that would falsify the abstention hypothesis if anything would: "Remote push optional and off by default" (a config default, trivially assertable), "Axioms elicited at the moment a derivation needs them, one accept-or-reject ask at a time" and "Borrow the axiom set from a named body of practice and let the human only veto" (the proof-rung machinery is in this repository), and "A background task's own output directory is automatically readable by the Monitor call that started it". Adding "Group the queue by error signature at read time, and change nothing on disk" and "Append-only tool surface with no delete or shell tool", read earlier in the same pass, the running total is **10 of 10 ineligible**, each for a reason the node states about itself.

**The four add three distinct abstention reasons, not more of the same one.** "Remote push optional and off by default" is the sharpest: the mechanism ships and is pinned by two green specs, so an instrument there would pass on arrival — a case where instrumenting is not merely unnecessary but forbidden by the red-before-green rule. The two axiom candidates rest on desirability and viability judgements about one person's behaviour over time. The Monitor candidate's artefact is a harness tool no spec under this repository's `test/` can reach. So the bucket's ineligibility is over-determined: it is not one systematic misclassification with a single fix, but at least four independent reasons a solution can correctly have no instrument.

**Why an adversarial sample matters more here than a larger one.** A hypothesis confirmed by entries picked because they were convenient is weak evidence; the same hypothesis surviving entries picked because they were the likeliest counterexamples is stronger, and it is cheaper than reading all 68. Zero of the four best candidates for falsification turned out to be instrumentable. That does not make it a census — 10 of 68 is still a sample, still not random, and the 58 unread entries remain unbounded — but it does move the estimate from "common at the head" to "common among the entries most likely to be exceptions."

**One thing this pass paid that the section above predicts exactly.** Nine of the ten nodes already carried a dated section from an earlier firing recording the same abstention, several of them saying "Not a skipped step" in so many words. This firing re-derived answers that were already written down, at roughly a thousand tokens a node, because there is no agent-side way to retire a bucket entry — which is the cost this test exists to stop accruing.

_Method: this firing's own `ost_next_work` response plus ten `ost_read_tree` node reads, and `ost_read_repo` reads of `src/mcp/server.ts`, `src/ost/instrument.ts` and `src/ost/lanes.ts`. No test was run, no result is recorded, no instrument was set and no lane labelled. Grounds feasibility and cost only. Rung unchanged at the `assertion` floor._

## 2026-08-30 (later firing) — the log-growth cost this node calls uncounted, counted

Kept short, per this node's convention. The census above is not re-run: this firing sampled five bucket entries and all five were already among the ten, so it has nothing to add there and adds nothing. What it did instead is count the one cost the section above explicitly leaves open — "the log it writes to is a reserved section that grows by one identical line per pass, which is a small cost nobody has counted either."

**The count, from two nodes read in full this pass.**

- "A description that disagrees with the grammar its own validator enforces fails the suite" — created 2026-08-27, its observation log now holds **19 lines**, every one the identical `no-spec` for `test/mcp/description-grammar-parity.test.ts`. Distribution: 1 on 08-27, 8 on 08-28, 8 on 08-29, 2 so far on 08-30.
- This node — created 2026-08-29, **7 lines**, all identical, same shape.

**The rate, and why it is not small.** Eight firings a day against one permanently-`no-spec` instrument is roughly 2,900 lines a year, at ~230 characters each: about **670KB on a single AssumptionTest node**, none of it carrying information the first line did not. The 19-line node is already the case in miniature — its log is longer than its prose.

**The part that makes this structurally different from the bloat this vault has fixed before.** The Outcome node reached 86KB and was fixed by consolidation, and several nodes in this tree carry dated entries where a pass folded seven near-identical annotations into one standing finding. **Neither repair is available here.** The observation log is a reserved section: no tool may author, rewrite or prune it, by the same rule that stops compute forging or revoking a human's finding. So the one anti-bloat move this vault has repeatedly used is unavailable exactly where the growth is unbounded and the content is provably redundant — and correctly so, because a tool that could prune this log could prune a recorded red.

**Why this sharpens the case for the disposition route specifically.** A disposition parks the bucket entry, which stops the re-read cost the sections above measure. It does not obviously stop the log growth, because the verify pass that appends these lines is a separate route from the sweep that offers the bucket. Whoever builds this should decide deliberately whether a `closed` disposition also suppresses re-verification — if it does not, the cheaper half of the cost is fixed and the unbounded half keeps accruing. That is a design question this node's four assertions do not currently cover, and it is the one worth adding a fifth for.

**Honest limits.** Two nodes, not a census; both are recent, so the rate is extrapolated from four days and assumes firing cadence holds. The 670KB figure is arithmetic on that assumption, not an observation. Nothing here is a measurement of the product's behaviour under load, and no claim is made that any log has yet caused a problem — the cost is projected, and the projection is the finding.

_Method: two `ost_read_tree` node reads and this firing's own sweep response. No test was run, no result recorded, no instrument set, no lane labelled. Grounds feasibility and cost only. Rung unchanged at the `assertion` floor._

## 2026-09-07 — the log-growth projection, checked against the tree eight days later

Kept short, per this node's convention. The census above is deliberately NOT re-run: three prior firings established 10 of 10 bucket entries correctly ineligible, the last of them adversarially, and re-deriving that an eleventh time is the exact cost these sections exist to stop. This pass measured the one quantity the 2026-08-30 section called uncounted and left as arithmetic.

**The projection being checked.** That section extrapolated from two nodes over four days: "roughly 2,900 lines a year, at ~230 characters each: about 670KB on a single AssumptionTest node", flagged in its own limits as "arithmetic on that assumption, not an observation."

**Whole-tree count, observed today.** **3,388 `no-spec` observation lines across 36 AssumptionTest nodes.** At the ~230 characters a line the earlier section measured, that is roughly **780KB** of reserved-section text already on disk, none of it carrying information its first line did not, and none of it prunable by any tool in either direction.

**The two nodes it projected from, re-counted.** The spread is the surprise, not the total:

| Node | 2026-08-30 | 2026-09-07 | lines/day |
|---|---|---|---|
| This node | 7 | 185 | ~22 |
| "A description that disagrees with the grammar its own validator enforces fails the suite" | 19 | 68 | ~6 |

So the projected ~8 lines/day/node was close for one node and low by nearly 3× for the other. The per-node rate is not uniform, and nothing in the earlier section predicted that it would vary this much between two instruments that are both permanently `no-spec`. Why they differ was not investigated and is a real open question for whoever builds this: if re-verification frequency is per-instrument rather than per-firing, a disposition that suppresses the bucket without suppressing re-verification helps the slow nodes and barely touches the fast ones.

**The cost compounds rather than recurring flat, which is new.** `solutionsMissingInstruments` stood at 66 on 2026-08-30 and at 68 later that day. This firing it is **74**. Eight more entries in eight days, every one of them un-retireable by any agent surface, while every pass in that window correctly abstained from instrumenting. The earlier sections argue the re-read cost recurs; the measurement is that its base is growing about one entry a day.

**Stated against this node's own interest.** This section lengthens the node it is written on, which is the cost it is measuring. It is here rather than anywhere else because this node is the one that raised the question and asked for the number.

**Limits.** The 3,388 is an observed line count; the 780KB is arithmetic on it using a character-per-line figure taken from an earlier pass rather than re-measured, and line length varies with the spec path. The two per-node rates are the same two nodes the projection used, not a sample of the 36. No claim is made that any log has yet caused a failure — the cost is accumulation, and the accumulation is the finding. Nothing was executed, no result recorded, no instrument set, no lane labelled, no status changed, and no node created.

_Method: `Grep` over this vault's own node files for observation-log lines, plus this firing's own `ost_next_work` response. Observed structure of this vault, read first-party; it grounds cost and feasibility, and is silent on desirability. Rung unchanged at the `assertion` floor._

## 2026-09-20 — one row of the 6-of-6 census is false, so the rate is 5 of 6 and one entry is real work

Short, and it corrects a data point in this node's own evidence rather than adding a census.

**The row being corrected.** The 2026-08-30 census table classifies "A repeated wait on the same condition resumes and doubles its budget automatically, up to a ceiling set once by hand" as a deliberate abstention, quoting the node's own words: "No instrument. The helper is on the session's PATH and supplied by the harness, not in this repository." Read first-party this pass, that sentence is false in both clauses, and the correction is recorded at length on the node itself.

**What was read.** `src/loop/wait.ts` and `test/loop/wait-primitive-affordance.test.ts`, both whole and untruncated via `ost_read_repo` (`"truncated": false`). The `await` helper is authored in this repository: `renderWaitShim()` emits the entire POSIX `sh` script, `ost-agent wait-shim` prints it, and `examples/automation/build-pass.sh` installs it onto `PATH`. A spec already installs and *executes* it — `execFileSync` against the rendered script in a temp dir — asserting its exit statuses and its `gave up after` stderr line. So a spec under `test/` does reach it, and has for as long as that file has existed.

**What that does to the census.** The rate over the six sampled is **5 of 6**, not 6 of 6. The sixth entry is not an abstention a firing must re-derive; it is a genuinely un-instrumented solution whose stated reason for having no instrument was mistaken. The same false premise is also recorded on a second candidate in that branch, "The waited-on process reports its own last state, so the expiry carries a gradient instead of a verdict", which declines an instrument "for the same structural reason its neighbours in `solutionsMissingInstruments` do not" — corrected on that node this pass too. So the premise had propagated to at least two bucket entries before this census quoted one of them.

**Why this cuts at this test's argument rather than around it.** The census's force is the claim that "the answer was not merely derivable — it was already written on the node, by an earlier firing that paid to derive it," and from there that the bucket "is close to entirely audited already." This row is the counterexample: what was written on the node was wrong, and every later firing that read it inherited the error instead of re-deriving it. A disposition filed on that entry would have parked instrumentable work permanently, on a false ground, with the audit trail pointing at a sentence nobody had checked against the repository. That is a failure mode the census did not consider and this test's fixture does not model — not an argument against the disposition route, but a constraint on it: the thing being parked has to be checked, and a node's own account of why it has no instrument is exactly what cannot be taken at face value.

**What this does not change.** The other five rows are untouched and were not re-checked this pass. The re-read cost argument stands for them, as does the observation that no agent tool records "correctly has no instrument" and that `ost_flag_humans_required` is withheld on the unattended surface. This test's verdict is exactly as open as it was; the solution face of the ledger is still unbuilt, and its `no-spec` run history is unchanged and untouched. Nothing here bears on whether an operator would ever file a disposition.

**Limits.** One row re-checked, not six; the five others rest on the 2026-08-30 reading and could carry errors of their own that this pass did not look for. The correction rests on reading two source files, not on running anything — no spec was executed and no result is recorded. Whether the wait candidates *should* be instrumented is a separate judgement about their feasibility halves, argued on those nodes and not settled here. No rung moved, no instrument set, no status changed, no node created. `ost_check` is withheld on this surface, so this write is unverified by the invariant checker by design.

_Method: first-party `ost_read_repo` full reads of `src/loop/wait.ts` and `test/loop/wait-primitive-affordance.test.ts`, plus `ost_read_tree` reads of the two affected solutions. Observed structure of the product's own code; it grounds feasibility, not desirability._
