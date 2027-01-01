---
type: Solution
source: >-
  INBOX:friction/2026-08-10-friction-pr-80-shipped-a-pass-claims-the-work-item-before.md
created: '2026-08-10'
evidence: assertion
authorship: machine
---
#Solution #unvalidated #evidence/assertion
[[The commands that legitimately have no script caller are a small nameable set]]

**The idea.** Narrow the claim to the one surface where reachability is cheap to decide. Every subcommand the CLI registers is either named by a script under `examples/automation/`, or listed in an explicit `unwired` allowlist with a one-line reason. A spec walks both lists and fails on any command in neither. Adding a command therefore forces one of two sentences: which loop runs it, or why nothing does.

**Why this shape.** It targets exactly the observed failure. `ost-agent claim` shipped with a green spec and no caller; `build-pass.sh` names eight other subcommands and not that one. This rule would have gone red on the same PR, before the friction filing existed, and it needs no static analysis to do it — the automation scripts are text and the command registry is a list.

**The allowlist is the load-bearing part, not a loophole.** Some commands are genuinely operator-facing and correctly have no script caller: `init`, `set-outcome`, `promote`, `result`, `retract`, `lane --set`. A rule that refused those would be wrong, and a rule with an unexplained escape hatch would be ignored. Making the exemption cost one sentence is what keeps the list readable as a statement about the product rather than as suppression.

**Contrast with siblings.** The caller census reports across the whole exported surface and blocks nothing; this covers only CLI subcommands and blocks. It is the cheaper and more certain of the two and the one that generalises least — nothing it does helps with an unreached MCP tool or an unreached module.

**Where it fails.** It checks that a name appears in a script, which is not the same as that line executing. A subcommand mentioned in a comment, in a dead branch, or behind an env flag nobody sets would pass. It would have caught `claim` because `claim` appears nowhere at all, and it would not catch the next instance if that one is mentioned once and never run.

**Cost.** Very small — one spec and one allowlist file.

⚠️ Unvalidated. Agent-ideated.

## Definition of done

"Count how many registered subcommands need an allowlist entry before the list stops meaning anything"

```
npx vitest run test/cli/unwired-commands.test.ts
```

Quoted rather than linked: the test hangs under the Assumption "The commands that legitimately have no script caller are a small nameable set".

Red today as **`no-spec`**. Once written it is red for this question specifically — `claim` is in neither the scripts nor an allowlist that does not yet exist — and green when the wiring or the exemption is recorded.

## 2026-12-30: built, and the belief it rests on came out false. Do not build to green

**The definition of done above is out of date.** It says the spec is `no-spec`. The spec and the allowlist (`src/cli/unwired-commands.json`) now exist, on draft PR 332, which the builder left unmerged. Every command has a reason, so that assertion passes. The size assertion fails: **92 of 118 subcommands need an entry, and the bar allows 39.** The verdict is on "Count how many registered subcommands need an allowlist entry before the list stops meaning anything".

**Why a builder should not pick this up as it stands.** The only ways to turn the spec green are to raise the bar after seeing the number, or to mention commands in scripts that do not run them. The spec accepts a mention in a comment, so the second would pass and mean nothing.

**What the count showed.** The builder sorted the 92 by reason: 31 readouts, 20 operator commands, 20 one-off censuses, 6 called in-session, and 15 marked `unwired`, meaning a loop could call them and none does. The sorting is one builder's judgement. Those 15 are closest to the failure this node was written for.

**A narrower rule the builder suggested, not adopted here:** a command whose own description says a loop should run it must be named by a loop. `briefing` and `compute-lane` are its clearest cases. That rests on a different belief (that descriptions reliably say so), which nobody has tested.

**For a human:** close PR 332, or keep its reason list as a census without the size rule. Then either defer this node or rewrite it around the narrower rule. No status was changed here.

_Sources: `TRANSCRIPT:62429b01-748f-4667-a144-39e4140354b5` and that session's raw log, the spec and the allowlist, all read and not run. PR 332's current state was not checked._

## Issues
- 2027-01-01 For a human, now urgent: defer this solution, or rewrite it around the narrower rule. Builders report 41 failed attempts on it so far, and each report says deferring it stops the repeats. A discovery pass can set that status itself; passes have left it alone because this node's own note gives the decision to you. If passes may make this call when a test beneath a solution is refuted, say so here and the next one can act.
