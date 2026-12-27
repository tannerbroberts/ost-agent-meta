---
type: Solution
status: unvalidated
created: '2026-08-03'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[Most regretted writes could have been refused by a check needing no judgement]]

When a human finds a write that should never have been accepted, the response is not to fix that node but to write the check that would have refused it, and add it to the set every mutating call runs before touching disk. The backlog of regretted writes becomes the specification for the refusal set.

The vault already works this way in places — reserved headings that no argument may contain, a status value that simply does not exist on the tool, an evidence ceiling enforced at the call. Each of those is a lesson that became a mechanism. This proposes making that conversion routine rather than occasional.

**Compared to the alternatives.** The only option that reduces the number of bad writes rather than managing them afterwards, and the only one whose benefit compounds — every invariant added protects every future call for free. It is also the slowest to pay off, since it can only learn from mistakes already made, and it does nothing whatsoever for the write that is on disk right now. Retraction and this one are natural partners: retract the instance, then add the invariant.

**What would make this the wrong pick.** Invariants are themselves permanent and accumulate. A refusal set grown one regret at a time will eventually refuse something legitimate, and the person hitting that refusal will have no idea which past mistake they are being protected from.

## Definition of done

"Take the last ten regretted writes and check whether each could have been refused mechanically"

```
npx vitest run test/ost/regretted-write-invariants.test.ts
```

Green was meant to show that at least 6 of the 10 regretted writes already recorded in this vault are refused by a pre-write invariant evaluable over the call's own arguments and the tree's state — no model opinion in the loop.

**Already green: the test's Instrument Log records it on 2026-08-20.** The spec replays ten regrets and finds eight refused or prevented. That shows those eight guards exist. It does not establish the 6-in-10 rate; the reasons are on the test node, under "2026-12-27". What is still unbuilt is the proposal itself: a routine that turns each new regret into a check. The spec replays past cases and does not test for such a routine.

**Why 6 of 10 and not all 10.** If most regrets turn on judgement rather than on anything checkable, the refusal set cannot grow to meet them and this whole approach is the wrong shape. Six is the point at which the mechanism carries more than half its own weight; demanding ten would make the test unpassable for a reason that has nothing to do with whether the idea works.

**What green does NOT settle, and it is a selection problem rather than a coverage one.** The fixture set is drawn from regrets that were *noticed and written down*. Bad writes nobody has spotted are absent by construction, and there is a live reason to think they are the harder class: a write that looked fine at the time is exactly the one no invariant over call-time information would have caught. Green says the recorded regrets were mechanical; it cannot say the unrecorded ones are.

## History
- 2026-08-05 unlinked "Take the last ten regretted writes and check whether each could have been refused mechanically" — moved under "Most regretted writes could have been refused by a check needing no judgement" — the belief this test measures now has a node of its own
- 2026-12-27 body edited — The Definition of done said the command is red today because no invariant set or fixtures exist. The Instrument Log has read green since 2026-08-20 and the spec, read in full, holds ten fixtures. Replaced that sentence with what green shows and what is still unbuilt; the rest is unchanged.
