---
type: Solution
source: 'agent-run:unattended-sweep-2026-08-27'
created: '2026-08-27'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Displaying an item is a sufficient signal to advance the window, with no disposition state at all]]

**Variation dimension: automated-vs-manual. Position taken: automate the selection completely; leave the disposition entirely manual.**

Stamp each member of each capped queue with the firing that last displayed it, and sort every capped list by that stamp ascending — never shown first, then longest-unshown. The stamp is written by the act of returning the item, so it needs no judgement, no agreement about what "handled" means, and no new tool. A second firing is shown members the first was not, mechanically, whether or not anybody did anything about the first 25.

**Why this line is drawn here and not further along.** The tempting adjacent move is to automate disposition too — let a pass mark an item settled and drop it from the queue. This candidate refuses that on purpose. Deciding that a correctly-declined instrument, or a piece of evidence that only corroborates an existing node, is *finished* is a judgement about the tree's content, and the sibling needs under this parent record what happens when passes make it silently. Display order is bookkeeping and is safe to automate; disposition is a claim and is not. So the queue never shrinks under this candidate — it only rotates.

**What it gives up, stated plainly.** Recency of display is not recency of attention. An item shown to a firing that ignored it is stamped as freshly seen and sinks to the bottom of the order exactly as if it had been read carefully, so a genuinely urgent item can rotate out for as many passes as a settled one. And because nothing ever leaves, the steady state is a slow carousel over a monotonically growing set: with 419 evidence items and 25 shown, full coverage takes seventeen firings, and it takes longer every week new evidence arrives. This candidate guarantees that everything is eventually seen and guarantees nothing about how soon.

**Cheapest form.** A `lastShownAt` (or last-firing-id) field in the vault's existing `.ost-agent/` sidecar, written when a list is served, read as the sort key where the ascending title/id sort is applied today in `src/mcp/next-work.ts`. No change to the `shown`/`total`/`hidden` contract, which already reports the denominator correctly; only the selection changes, which is the half the existing honesty fix did not touch.

Ideated by an unattended pass on 2026-08-27 against the assigned dimension. Not blind: this surface holds no grant to run independent parallel ideators, so all three candidates under this opportunity were composed in one context by one author, which is the condition the blind-ideation rule exists to prevent. Read the three as one author's three answers, and discount their apparent distinctness accordingly.

## Definition of done

"A second computeNextWork call on an unchanged vault returns capped-list members the first did not"

```
npx vitest run test/mcp/window-advances-per-firing.test.ts
```

Bar: at least 20 of the 25 members on the second call are absent from the first, stamped per firing rather than per call. The command is a no-spec red — the spec has to be written before it can fail on an assertion — because the instrument grammar rejects a `-t` selector as shell punctuation and so cannot name an assertion inside an existing file. The test node carries that account in full.

## 2026-12-28: this candidate as written misses the queue that needs it most

The cheapest form above changes the sort in `src/mcp/next-work.ts`. The build loop's verification queue is also capped and also frozen, but it is ordered by `testsAwaitingVerification` in `src/eval/buildable.ts` and cut at eight by `examples/automation/build-pass.sh`. Changing the sweep alone would leave it stuck.

That queue may be the easier half. Each run already writes a dated Instrument Log line, so "least recently observed" can be read from the node with no new sidecar field. The weakness this candidate admits, that being shown is not being read, does not apply either, because there the item is actually run.

Whether to widen this candidate or treat the verification queue separately is a human's call. The definition of done above covers only the sweep. The evidence is on the parent opportunity, "Most of my backlog has never been read once, because every firing is shown the same alphabetical first 25", dated 2026-12-28. `ost_check` is withheld here, so this write is unverified.
