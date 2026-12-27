---
type: Opportunity
source: 'TRANSCRIPT:90d8aeae-192e-4adf-9dd5-746832e3753e'
created: '2026-08-22'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[Check each newly ingested record against the bars its own class names, at ingest rather than at review]]
[[Store the bar as the query that computes it, so reading the node is taking the measurement]]
[[Date every measured claim and let it expire into unverified, without ever recomputing it]]

**The need:** when my tree says a fix is working, I want that to be a reading somebody took recently — not a reading somebody took once, written down as prose, and never contradicted because nothing ever looked again.

I did the hard part. I fixed a bar before the fix shipped ("at most one denial per session"), the measurement is a mechanical count over records the vault already holds, and the record that would fail the bar was captured within the hour of it happening. And the tree still told me the fix was working for four days after it had stopped.

**The instance this is distilled from, in dates.** A census on the node "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time" was written on 2026-08-16 and states: 83 denials across 28 sessions, "unchanged from the 2026-08-10 count, to the occurrence. No session recorded since has hit any of the six withheld tools." An unattended firing on **2026-08-17T07:16Z** then made eight consecutive denied calls to `ost_flag_humans_required` — eight times the bar, in the single worst shape the bar was written to catch. The transcript was ingested. The count moved to 91 across 29 sessions. **Nothing recomputed it**, so the 2026-08-16 sentence sat on the tree reading as current until a sweep on 2026-08-21 happened to recount by hand.

**What is and is not the defect.** The measurement was not hard, missing, or expensive — it is two `Grep` counts over a folder, and any pass could have run them. The failure is that taking it is discretionary. A census here is prose an agent chose to write; the next reader inherits a sentence, not a query, and a sentence cannot notice that its own subject has changed underneath it. Every dated section on that node is the same shape, which is why the staleness is systemic rather than a slip: the node holds five censuses and each one was true on the day it was written.

**Why the cost is worse than a stale number.** A bar that is not re-taken does not merely go quiet — it actively asserts the opposite of the truth, in confident prose, at the exact moment the operator most needs to know a regression has happened. The 2026-08-16 sentence did not say "not recently measured". It said the streak covers a full week of firings. An operator reading the tree to decide whether the unattended loop is safe to leave running would have read a passing grade for a mechanism that had already failed.

**Litmus test (is there more than one way to address this?):** Yes, and the candidates are genuinely different in kind — re-run every stated bar on a schedule and flag the ones that no longer hold; make a bar a computed expression the node stores rather than a number the prose quotes, so reading the node is taking the measurement; expire a measured claim after a stated age and mark it unverified rather than letting it read as current; or check each newly-ingested record against the bars whose class it belongs to, so the regression announces itself at ingest rather than waiting for a recount. Passes.

**How this differs from the neighbours it will be read beside.** Its parent category holds "a report that says clean because nothing was looked at" — a sweep blind at the moment it runs. This node is the time-axis version: the sweep *did* read its whole subject, and reported honestly, and the report decayed afterwards because the subject kept moving and the report did not. The sibling need "The same refusal is rediscovered every session" is about a lesson not surviving into the next session; this is about a *measurement* not surviving into the next week, which fails in the opposite direction — there the knowledge is lost, here it persists past its evidence. And the node this was distilled from names the denial regression itself; the need here is not that the regression happened but that the tree kept saying it had not.

**Provenance and its limit.** Cited record: `TRANSCRIPT:90d8aeae-192e-4adf-9dd5-746832e3753e`, an unattended firing of this vault's own loop, captured mechanically. The staleness itself is established by two dated artifacts read together — that record's `2026-08-17T07:16Z` timestamp and the `2026-08-16` census section still standing unamended on 2026-08-21. Both are recordings rather than anyone's account, which is what puts this at `observed`.

This is the agent's own usage of this product. It grounds usability and feasibility. **It is not evidence that anyone outside this building wants this**, and one instance is one instance — that the same shape holds for the other four censuses on that node is an inspection of the same vault by the same agent, not independent corroboration.

⚠️ Unvalidated. Distilled by an unattended sweep, 2026-08-21.

## 2026-12-27 — 52 of the 267 tests counted "observed green" name a spec that is not in the repository

**The instance.** The rollup reports 267 tests observed green. Each rests on a dated line in the test's Instrument Log. This firing compared the spec path in all 267 lines with the contents of the product repository's `test/` directories. **215 are there. 52 (19%) are not.** Their greens are dated 2026-08-04 to 2026-09-07, and nothing in the count shows that they can no longer be re-run.

This is this node's need in its plainest form: the reading was honest when taken, its subject went away, and the number still reads as current.

**The 52, by directory under `test/` (each ends `.test.ts`):**

- `adapters/`: fleet-inbox-provenance, friction-recovery-rule, friction-signature, friction-signature-clustering, get-only-client
- `cli/`: chart-cost-estimate
- `config/`: toolless-preflight
- `eval/`: incremental-parse, riskiest-assumption-judge
- `git/`: conflict-mechanicality-census, dead-end-scan
- `guards/`: stored-probes-still-agree
- `knowledge/`: safe-form-coverage, versioned-rule-cost
- `loop/`: attempt-ledger-repeat-rate, blocked-run-independent-work, blocker-mining-replay, blocking-wait-refusal-parity, dry-run-no-writes, free-text-answer-parsing, question-banking
- `mcp/`: echo-written-line, edit-node-preserves-unsupplied-sections, status-answer-faithfulness, sweep-delta-consistency, sweep-version-and-delta
- `ost/`: branch-provenance-warning, contribution-estimate, disconfirmer-ordering, factor-table-no-composite, frontier-unblocking-order, grandfathered-backlog-replay, instrument-queue-excludes-shipped, milestone-under-outcome, next-work-instrument-visibility, next-work-rollup-count, sweep-version-cost
- `product/`: offline-trial-pass
- `runner/`: fs-event-classification, non-interactive-honoured, scaffold-manifest-coverage, verdict-leaves-spec, write-intent-preflight-false-stop
- `security/`: refusal-redaction
- `telemetry/`: gate-condition-comparability, gate-signal-density, raw-event-question-coverage, rung-suggestion-reflex, transcript-trace-parity
- `web/`: outside-in-candidate-provenance, public-movable-assumptions, research-loop-provenance

**A missing spec does not say whether the behaviour is missing.** Two were checked, and they differ:
- `git/dead-end-scan`: a build session recorded writing `src/git/dead-end-scan.ts` (`TRANSCRIPT:21d3b726-1bba-4a35-be4a-918bc3452b5c`). That module is not in `src/git/` either.
- `ost/instrument-queue-excludes-shipped`: the behaviour is live, pinned by a different spec, `test/ost/shipped-status-audit.test.ts`.

**The cause is not known.** Three candidates: built on a branch that never merged (the shape held by "A build that is finished and waiting in an open PR is picked as a target again, because selection reads only the tree"), merged and later removed or renamed, or this checkout is not on the main branch. It does not look like routine clean-up of unused code: `test/release/module-reachability.test.ts` keeps parked modules on a register, with their specs.

**What would settle it, for a human with git:** in the product repository, `git log --all --oneline -- test/git/dead-end-scan.test.ts`, then the same for the other 51. A commit that is only on a side branch means finished work is waiting to be merged.

**Why it matters.** A solution whose instrument went green can stop being offered as work to build. If its code never reached the main branch, it is neither shipped nor queued. Whether selection behaves that way was not checked.

**Limits.** Compared by path against directory listings read through `ost_read_repo`, by eye and not by a script, so the count could be off by one or two. Which branch the checkout is on cannot be seen from this surface. No spec was run, and no instrument, lane, rung or status changed. Unverified by design (`ost_check` is withheld on this surface).
