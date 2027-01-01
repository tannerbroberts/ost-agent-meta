---
type: AssumptionTest
source: >-
  INBOX:friction/2026-08-10-friction-pr-80-shipped-a-pass-claims-the-work-item-before.md
created: '2026-08-10'
evidence: assertion
threshold: >-
  Every registered subcommand is named in a file under examples/automation/ or
  carries a one-line reason in the unwired allowlist, and the allowlist holds no
  more than a third of the registry. `claim` in neither list fails the run.
instrument: npx vitest run test/cli/unwired-commands.test.ts
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**Lane: compute-only.** The registry and the scripts are both text in this repository.

**What the spec asserts.** Read the subcommand registry out of `src/cli/`, read every file under `examples/automation/`, and partition. Then two assertions:
1. Every registered subcommand is in one of the two sets — script-named, or allowlisted with a reason. `claim` is in neither today, so this fails on the current tree and is the assertion that makes the run meaningful.
2. The allowlist is at most a third of the registry. This is the assumption's real bar: an exemption list holding most of the CLI is not a statement, it is a formality, and the rule this test defends would be worthless at that size.

The second assertion is a threshold rather than a guard, and it is pre-committed here so nobody sets it after seeing the number.

**Why it is red today, stated precisely.** `test/cli/unwired-commands.test.ts` does not exist and neither does the allowlist file, so this run is **`no-spec`** and mints no build permit. Named honestly because the distinction matters: a missing file is red for a reason that has nothing to do with this question. Once the spec exists it goes red for a reason that does — `claim` unlisted — and green only when the wiring or the exemption is written.

**What a green here does not settle.** That a named subcommand is actually executed. The rule checks a string appears in a script; a command mentioned in a comment, in an unreachable branch, or behind an env flag nobody sets satisfies it. It would have caught `claim`, which appears nowhere, and it will not catch the variant that appears once and never runs. It also says nothing about the MCP tool surface, which has the same exposure and no equivalent script.

⚠️ Unvalidated. Agent-proposed; not run.

## Instrument Log
- 2026-08-10 **no-spec** (exit none) `npx vitest run test/cli/unwired-commands.test.ts` — test/cli/unwired-commands.test.ts does not exist — no spec was collected, so nothing was measured [repeated 171 more time(s) through 2026-08-21]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 2 failed) 4ms [failed at 538ms, failed again at 543ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 5ms [failed at 801ms, failed again at 854ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 4ms [failed at 609ms, failed again at 554ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 546ms, failed again at 570ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 641ms, failed again at 549ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 559ms, failed again at 547ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-30 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 631ms, failed again at 545ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 614ms, failed again at 557ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 564ms, failed again at 548ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 606ms, failed again at 537ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 616ms, failed again at 538ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 520ms, failed again at 541ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 532ms, failed again at 535ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 4ms [failed at 554ms, failed again at 560ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 523ms, failed again at 531ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 551ms, failed again at 563ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 546ms, failed again at 548ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 578ms, failed again at 550ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 569ms, failed again at 544ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 544ms, failed again at 554ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 585ms, failed again at 561ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 634ms, failed again at 552ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 612ms, failed again at 536ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 544ms, failed again at 537ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 567ms, failed again at 540ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 534ms, failed again at 534ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 563ms, failed again at 557ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 533ms, failed again at 569ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2026-12-31 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 545ms, failed again at 565ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 12ms [failed at 1,435ms, failed again at 1,979ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 15ms [failed at 1,949ms, failed again at 2,468ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 6ms [failed at 866ms, failed again at 1,854ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 24ms [failed at 3,268ms, failed again at 3,452ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 568ms, failed again at 586ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 9ms [failed at 1,327ms, failed again at 1,409ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 13ms [failed at 6,377ms, failed again at 6,620ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 13ms [failed at 2,369ms, failed again at 2,166ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 19ms [failed at 5,884ms, failed again at 1,350ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 9ms [failed at 1,169ms, failed again at 1,405ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 559ms, failed again at 554ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 563ms, failed again at 553ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 642ms, failed again at 568ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 562ms, failed again at 552ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 667ms, failed again at 674ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 91ms [failed at 15,430ms, failed again at 14,692ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 6ms [failed at 982ms, failed again at 1,155ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]
- 2027-01-01 **red** (exit 1) `npx vitest run test/cli/unwired-commands.test.ts` — ❯ test/cli/unwired-commands.test.ts (2 tests | 1 failed) 3ms [failed at 536ms, failed again at 539ms — regression, not contention; the re-run agrees and the red stands.] [spec b0222da077d5]

## Judgements
- 2026-12-30 **refuted** (judged by agent:mcp) — The threshold has two parts. (1) Every subcommand is script-named or carries a reason: the first run failed both assertions and later runs fail only one, and the message in the later runs is the share assertion, so this part is now met. (2) The allowlist holds no more than a third of the registry: it needs 92 of 118 (78%), more than twice the ceiling of 39, so this part is missed. The bar was fixed on 2026-08-10, before anyone counted. I looked for a reading that would rescue the belief: 15 of the 92 are excused with an 'unwired:' reason, meaning the builder thinks a loop ought to call them. Wiring all 15 would still leave 77, about twice the ceiling. The assumption predicted this case: if most subcommands have no script caller, the list is most of the CLI and a new line on it is not conspicuous. [reading: 92 of 118 registered subcommands need an allowlist entry; the bar allows at most 39 (a third)] [counted: All 118 runnable subcommands the spec reads out of src/cli/, counted as needing an entry when no file under examples/automation/ names them after $CLI or ost-agent. This is the registry the bar names.] [bar: Every registered subcommand is named in a file under examples/automation/ or carries a one-line reason in the unwired allowlist, and the allowlist holds no more than a third of the registry. `claim` in neither list fails the run.] [weighed: Instrument Log on this test: red on 2026-12-30, spec b0222da077d5, 2 tests | 1 failed; TRANSCRIPT:62429b01-748f-4667-a144-39e4140354b5; TRANSCRIPT:a89c5a6f-20df-4fc4-b621-4a3bd3bf2d77; REPO:test/cli/unwired-commands.test.ts; REPO:src/cli/unwired-commands.json]

## Uncovered
- 2026-12-30 (judged refuted) — Whether a reader would really fail to notice a new line on a 92-entry list: the share is a stand-in for noticeability, and nobody was watched reading it. Callers outside examples/automation/ (skills, workflows, package scripts) are not counted, so 92 is not a count of commands nothing calls. The 15/77 split is my hand count of the builder's own reason labels. I read the spec and allowlist but ran nothing.

## 2026-12-31: a stricter count gives 94, and the verdict does not change

A later build session (`TRANSCRIPT:ab276ad9-9c1f-487d-bfe9-96419a576e1a`) reports that two commands the spec counts as named, `result` and `helper-preflight`, appear only in script comments and have no exemption. Counting those as unnamed makes the figure 94 of 118 instead of 92.

The two figures use different definitions, so they do not conflict. The bar says "named in a file", which a comment satisfies, so 92 is still the reading for this bar. Both are far above the limit of 39. If the builder is right, the weakness this node predicted (a mention in a comment passes) has already happened twice.

**Limits.** This is the builder's account from its report. The scripts were not readable here.
