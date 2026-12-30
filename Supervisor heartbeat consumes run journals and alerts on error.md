---
type: Solution
status: unvalidated
source: 'INBOX:2026-07-25-friction-a-pass-that-dies-on-a-driver-error-still-exits-0.md'
created: '2026-07-25'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[The run journals already contain what an alerting rule needs]]

**The idea.** Adopt-existing lane: the tree already carries 'Supervisor heartbeat with automatic restart' under the unattended branch. Extend its contract: heartbeat reads `.ost-agent/runs/*.json`, treats `error` fields as failures, restarts or alerts. No new failure channel — the journal becomes the protocol.

**Contrast with siblings:** the only lane that acts (restart/alert) rather than reports; heaviest, depends on the supervisor existing at all.

**Trade-off:** couples two unbuilt things together; its test must not presuppose the supervisor.

## Now buildable on shipped surface — 2026-07-25

v0.5.0 shipped `src/runner/journal.ts`: `readRunJournals` (newest-first, corrupt files skipped), `failed`, `lastFailedRun`, `lastRunPerProcess`. That is most of this candidate's read layer, already written and tested, and the alert rule it uses is the one the 14-journal replay supports.

**What is genuinely left, and it is the part that matters.** This candidate's value is detecting the *absence* of runs — a schedule that stopped firing — and nothing shipped touches that. It needs an expected-cadence notion (from `processes.*.cron` in the config, which already exists) and a check that compares last-run timestamps against it. That is the difference between "tells you a run failed" (done) and "tells you runs stopped happening" (not started), and only the second one makes silence trustworthy.

## History
- 2026-08-05 unlinked "Replay the three recorded failed runs through the journal-alert rule on paper" — moved under "The run journals already contain what an alerting rule needs" — the belief this test measures now has a node of its own

## 2026-12-30: "not started" above is out of date, and why this node has no instrument

**Two claims in the 2026-07-25 section no longer match the repository.**
- It says nothing shipped has an expected-cadence notion. `src/loop/cadence.ts` now does: `evaluateCadence` compares the newest run in the ledger with a declared `loop.cadence` and answers `due`, `not-elapsed` or `undeclared`.
- It places the journal reader at `src/runner/journal.ts`. That file is no longer in `src/runner/`. There is now a `src/loop/journal.ts`, which was not opened, so whether the same functions live there is unconfirmed.

**What is still missing is smaller than "not started", but it is the valuable part.** `due` reads the same whether a run is one minute late or three weeks late, and that module decides whether to fire rather than telling anyone. The cadence file has no "overdue" state. `src/loop/liveness.ts` does not fill the gap either: it judges a run that is open now, not one that never opened. An in-host check also dies with the host, which "A dead-man's-switch outside the host, because an in-host watchdog dies with the host" addresses.

**Why no instrument was set.** The one test beneath this node, "Replay the three recorded failed runs through the journal-alert rule on paper", asks about a rule that has already shipped, so a spec for it would pass on the day it was written. What it needs is its drafted verdict recorded by a person with `ost-agent result`. Its own notes of 2026-08-05 and 2026-09-01 say the same.

**Limits.** `cadence.ts`, its spec and `liveness.ts` were read, not run. Their callers were not traced, so a surface that already reports lateness could exist elsewhere. No status, rung or lane changed. `ost_check` is withheld here, so this write is unverified by design.
