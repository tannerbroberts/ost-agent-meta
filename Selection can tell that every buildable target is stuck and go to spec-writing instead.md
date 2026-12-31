---
type: Assumption
created: '2026-12-31'
evidence: assertion
authorship: machine
---
#Assumption #unvalidated #evidence/assertion
[[With one stuck target and one waiting spec, the next firing picks the spec]]

**Kind: feasibility.** The loop already records stuck targets and already has a step that writes missing specs. This belief is that the two can be put in the other order without letting a firing start both.

It would be wrong if the spec-writing step depends on the build list being empty for some reason beyond ordering.
