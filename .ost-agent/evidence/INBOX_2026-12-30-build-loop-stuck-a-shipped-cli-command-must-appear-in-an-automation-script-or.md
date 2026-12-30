---
id: >-
  INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md
source: >-
  INBOX:2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or.md
title: >-
  2026-12-30-build-loop-stuck-a-shipped-cli-command-must-appear-in-an-automation-script-or
timestamp: '2026-12-30T20:52:21.446Z'
actor: inbox
fetchedAt: '2026-12-30T20:54:39.604Z'
---
# Build note — "A shipped CLI command must appear in an automation script or be declared unwired" has not shipped after 2 attempt(s) in a row

Source: build loop, automated, 2026-12-30T20:52:21Z. Evidence class: observed — an exit code the loop watched, not what the model reported.

This solution cleared a build permit but has now failed to ship 2 firing(s) in a row with its own node file unchanged in between, so each firing was reasoning about the same unresolved definition. The build loop cannot write the tree and is leaving this as evidence, not a verdict.

Most recent build report:

Built nothing; draft PR 332 stays unmerged. The spec is red because the belief is false: 92 of 118 commands need an exemption, bar 39; everything else passes. New finding: this third paid pass reopened a settled question. The build permit ignores verdicts, so a refuted test still reads CLEARED, and discovery's "do not build" note changed the node file, which reset the loop's stuck counter. Only deferring the solution withdraws the permit. Suggested node: a refuted verdict suspends the permit until the test or solution is revised. [Loop check: the instrument for this solution is still red after the build, so the definition of done was not met regardless of what the report above says.] [Loop ship: NOT MERGED — a gate went red when the loop re-ran it: not shipped — the "vitest" gate went red (exit 1). the suite is the definition of done for everything already shipped.]

For discovery or a human to decide: whether this is a diagnosed negative worth deferring, a solution worth reframing, or a gate worth revisiting. The build loop will keep passing over this target in favor of other buildable candidates until this node changes.
