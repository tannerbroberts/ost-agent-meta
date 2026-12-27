---
type: Opportunity
status: unvalidated
source: >-
  tree-restructure:2026-08-05 — split from the bucket that held these solutions
  directly
evidence: assertion
authorship: machine
---
#Opportunity #unvalidated #evidence/assertion
[[Scheduled re-synthesis of the whole tree]]
[[Staleness decay that surfaces nodes for refresh]]
[[Attempt ledger of what was already tried]]

Nodes are written once and never revisited. Nothing marks a node as stale, and nothing records that an approach was already attempted and abandoned — so the tree's older regions drift out of date silently and the same ideas are re-ideated as if new.

## 2026-12-27 — a measured case: solutions still say "red today" after their test's log went green

A solution's `## Definition of done` often says its command is "red today" and why ("no detector exists"). That sentence is written once. When the thing is built, the test's Instrument Log records the green one or two layers down, and the sentence stays. The builder is told to read the solution, so the builder reads that finished work has not been started.

**Counted.** One Grep took 46 specs from the first 60 green log lines in the vault, in alphabetical order, and looked for solutions that quote one of them and say "red today" or "fails today" just after. It found **17 solutions**:

- "A conflict marker cannot reach a commit, because the hook that would allow it refuses"
- "A question queue the run banks and works around, instead of stopping at the fork"
- "A result carries its own exclusion set, so a gate cannot read it as full coverage"
- "Classify the failed match by comparing the file against the run journal's recorded read"
- "Have the scheduler verify the environment before it dispatches a run at all"
- "Let a friction record corroborate an existing opportunity instead of demanding a new node"
- "Re-run once and report the disagreement rather than the first result"
- "Reconcile hand-edits and report drift at the start of every pass"
- "Refuse a rewrite that would drop a section the caller never accounted for"
- "Report the accounting change explicitly instead of folding it into the counts"
- "Report what a write changed, so a silent loss stops being silent"
- "Resolve every path against a declared root, so a wrong prefix cannot be constructed"
- "Snapshot the resolved environment, but only for the step that failed"
- "Test the assumption that killed the last comparable idea, before anything else"
- "The loop sleeps on a signal and is woken by the event, instead of deciding when to look"
- "The tree declares which ruleset version it was built under, and checks run against that"
- "Withhold deferred opportunities from the under-served count"

Two more, "A retraction append that supersedes an earlier node, which every reader and gate honours" and "Every regretted write becomes a new pre-write invariant, so the class cannot recur", were corrected this firing. Across the vault, 168 solution files contain "red today" or "fails today". That is a ceiling: some are still true, some use the words in another sense, and some already carry a correction further down.

**Why these were not all edited.** A green log does not say the solution is built. A spec can go green while the proposal stays unbuilt, which is the case for the regretted-write solution. Each correction means reading the spec, and the same sentence goes stale again after the next build.

**What would stop it, for a human to weigh.** Passes could stop writing the current colour into prose and say only what green would mean, since the log already holds the colour. Or the sweep could report any solution whose prose says red while its test's last log line is green. Neither has been filed as a solution here.

**Limits.** The log line matched was a green one, not necessarily the latest entry. The 17 solution bodies were read only around the matched sentence, and none of their specs were opened or run. This is the product's own upkeep and says nothing about outside demand.
