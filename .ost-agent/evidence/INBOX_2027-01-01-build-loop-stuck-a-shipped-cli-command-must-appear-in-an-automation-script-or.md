---
id: >-
  INBOX:2027-01-01-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md
source: >-
  INBOX:2027-01-01-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md
title: >-
  2027-01-01-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or
timestamp: '2027-01-01T22:06:10.037Z'
actor: inbox
fetchedAt: '2027-01-02T00:31:28.582Z'
---
# Build note — "A shipped CLI command must appear in an automation script or be declared unwired" has not shipped after 2 attempt(s) in a row

Source: build loop, automated, 2027-01-01T22:06:10Z. Evidence class: observed — an exit code the loop watched, not what the model reported.

This solution cleared a build permit but has now failed to ship 2 firing(s) in a row with its own node file unchanged in between, so each firing was reasoning about the same unresolved definition. The build loop cannot write the tree and is leaving this as evidence, not a verdict.

Most recent build report:

Built nothing; draft PR 332 stays unmerged. The belief is false: 92 of 118 commands need an exemption, bar 39. New: I tested the remedy on a throwaway vault copy. Setting this solution to deferred blocks its permit and empties the buildable list, which is when the loop turns to the 112 tests waiting for a spec. Also, discovery's note asking a person to defer it changed the node, so the attempt counter restarted and reads 1, which is not progress. Full suite not rerun because no code changed. Needed from a person: defer this solution. [Loop check: the instrument for this solution is still red after the build, so the definition of done was not met regardless of what the report above says.] [Loop ship: NOT MERGED — a gate went red when the loop re-ran it: not shipped — the "vitest" gate went red (exit 1). the suite is the definition of done for everything already shipped.]

For discovery or a human to decide: whether this is a diagnosed negative worth deferring, a solution worth reframing, or a gate worth revisiting. The build loop will keep passing over this target in favor of other buildable candidates until this node changes.
