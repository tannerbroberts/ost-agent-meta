---
type: Opportunity
status: unvalidated
source: 'TRANSCRIPT:fe671285-5ba3-422e-9cbe-2ea1ac7e3714'
created: '2026-08-06'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[A preflight manifest states every tool precondition before the pass composes its first call]]
[[The surface satisfies a precondition it could have satisfied itself]]
[[Every response that can be refused for size states its size first]]
[[A call with several defects is refused one defect at a time, so I pay a turn per objection]]
[[The refusal states the value that would have worked, not just the one that did not]]
[[A cheap validating call the caller may make before committing to the real one]]

When I hand a run a file to change, it does not fail because the change was wrong. It fails because it did not know it had to read the file first — and the only way it learned that was by trying to write.

Across four unattended sessions the same refusal appears eight times: "File has not been read yet. Read it first before writing to it." Session `fe671285` spent four of its five friction events on it in a row. Session `79032a63` hit it twice and each time re-issued the identical Edit. Session `a9d23c64` hit it on Edit and then again on Write, against a path outside the repo entirely. Session `20d3f9af`'s single friction event of the whole run was this one refusal.

The same shape shows up wherever a tool has a precondition the caller cannot see before calling: an argument the schema does not accept (Glob refused an unexpected `limit` parameter), a body that will not parse (a Read whose JSON carried a stray comma), an evidence rung the node's own provenance cannot support. In every case the contract exists, the caller is willing to honour it, and the only channel that communicates it is the failure.

What I want is for the cost of a rule to be paid once, when the run is composed, rather than a turn at a time in the middle of work I am not watching. The read-before-write handshake is not unreasonable; being told about it only after spending the turn is.

This is not the same need as "The same refusal is rediscovered every session, because nothing carries the lesson forward" — that one is about a lesson failing to survive between runs, and its remedy is a store. This one is about the first discovery inside a single run, and its remedy is declaration or preflight. A pass that remembered every refusal it ever hit would still pay full price for a rule it is meeting for the first time.

## Provenance

Cited record: `TRANSCRIPT:fe671285-5ba3-422e-9cbe-2ea1ac7e3714`. The same pattern is independently recorded in sessions `79032a63-70dc-460c-bc63-fece67b7ecd1`, `a9d23c64-bba1-4c4e-8764-0fbdec34cd79`, `20d3f9af-7d1b-4f4d-9f8f-fe3755ea5a1c`, and `8a9777ad-a1ca-47fc-ab8e-3bd4b001a5cd` (schema-rejected Glob parameter, refused evidence rung). Frontmatter carries one id because citations are matched exactly; the others are named here in plain text so a reader can find them.

This is the agent's own usage captured mechanically from its transcripts. It grounds usability, not desirability — it is not evidence that anyone outside this building wants the product.

## Corroboration from the second ingest, same pass

This node was distilled from four sessions. Re-ingesting an hour later captured eighteen more, and they thickened it considerably rather than adding anything new.

Session `1744f10a` is the sharpest single record in the vault for this need: nine friction events, and **seven** of them are "File has not been read yet. Read it first before writing to it." Six Edits and one Write, in a row, against `src/runner/context.ts` and a state file under `~/.local/state`. Between the second and third the run re-issued the identical Edit unchanged, which is what learning a rule by collision looks like from outside — the caller does not yet know what changed, so it tries the same thing again. That session was an unattended firing; nobody was there to say "read it first".

Sessions `030e5db3`, `3a54bb43`, `4bd3582d`, `57249c25`, `79d0471e`, `491c205c` and `31a2e8bb` are the same shape at lower counts. Across the full corpus the read-before-write refusal now stands at roughly twenty occurrences in eleven sessions, which makes it the single most frequent friction event this vault has recorded about itself.

One new instance of the general form, and it happened to the pass writing this: `ost_read_tree` returned 134,240 characters and was refused for exceeding the response limit, with the size discoverable only by asking. Session `28d14def` hit the same wall from the other direction — a Read refused at 73,874 tokens against a 25,000 cap. In both, the cost of the rule is paid by the call that trips it, and in both there was a cheaper path available to a caller who knew the size in advance.

That is the same disease as the read-before-write handshake and it is worth stating as one claim rather than two: a caller cannot plan around a limit it can only observe by exceeding it.

Provenance: this pass, 2026-08-06, reading records `TRANSCRIPT:1744f10a-e7ce-4e46-a573-a1d99c44960c` and `TRANSCRIPT:28d14def-76a2-4bbb-bd55-6f9b80c8ca8c` in full, plus the `ost_read_tree` refusal observed first-party. Frontmatter still cites the single record it was created from; ids are matched exactly, so the rest are named here in plain text.

## Corroboration — twelve more sessions, same handshake (unattended sweep, 2026-08-17)

The read-before-write refusal continues to be the single most common self-observed friction in this vault. Twelve further sessions from the 2026-08-05 through 2026-08-17 window each hit "File has not been read yet. Read it first before writing to it." on a Write or Edit call, several immediately re-issuing the identical call — the same by-collision learning shape already documented above.

_Source: `TRANSCRIPT:0095203e-ab42-4179-a53e-a2d4d6dd6032`, `TRANSCRIPT:00c3120a-411d-4c42-ba04-aaf9c43aadd7`, `TRANSCRIPT:024ceca3-0f40-42af-9937-aa2ad9a95278`, `TRANSCRIPT:0a5010a7-07f7-481b-b777-b529d6e7463b`, `TRANSCRIPT:0e0cd6f3-7541-4221-a6f1-efe977d0e2e2`, `TRANSCRIPT:09ec7cd2-2b93-4f4a-8942-319456e8ce11`, `TRANSCRIPT:11e16f3d-f49a-491c-be33-164eb7059774`, `TRANSCRIPT:13d01f73-0c88-4be1-a704-d2ccc78e1c38`, `TRANSCRIPT:19ccdb48-e5f7-4dda-8289-38b25a651397`, `TRANSCRIPT:1c8a3722-b8a5-4828-b57e-c45b1566cf6d`, `TRANSCRIPT:1e4cae02-74ec-4d78-8feb-fd351495f24d`, `TRANSCRIPT:1ec21bc8-95d9-42c5-a6bd-5e1ca1dba7ac` — observed behavior, captured mechanically from the agent's own transcripts. Grounds usability, not desirability.

## Corroboration — the refusal is now happening on this product's own surface (unattended sweep, 2026-08-22)

Every instance recorded above is a *harness* tool refusing the agent — Read, Write, Edit, Glob. Session `14f184b4` is the first record of this opportunity happening inside `ost-agent` itself, and it is worth separating because it is the one case the team can fix directly.

The session was working the `solutionsMissingInstruments` queue. It composed `npx vitest run test/git/commit-provenance.test.ts -t …` for the test "Have someone with the vault-write code open confirm every commit path can carry a session id without breaking commit-message parsers", and `ost_set_instrument` refused it twice for the form. On the third attempt the tool refused for an entirely different reason — the test is labelled humans-required, so no instrument may be set on it at all. Three calls spent, and the disqualifying fact was available before the first one: the lane is a field on the node.

Two separate preconditions were each paid for by tripping them:

- **The instrument grammar.** `src/knowledge/instruments.ts` accepts exactly one anchored form, `npx vitest run <path>.test.ts`, and `SHELL_METACHARACTERS` rejects quotes outright — so a `-t "…"` filter is doubly unexpressible. Nothing states this before the call; the composing agent learns the grammar from the rejection text.
- **The lane.** `solutionsMissingInstruments` names solutions. It does not say which of the tests beneath them are labelled humans-required and therefore ineligible. A queue that lists work its consumer is forbidden to do, without saying so, spends that consumer a call per ineligible entry.

Same disease, one layer in: the contract exists, the caller is willing to honour it, and the only channel that communicates it is the failure. It is also the cheapest instance to fix on record — both facts are already in the vault, and neither is in the response that sends a pass to look.

_Source: `TRANSCRIPT:14f184b4-6ca1-41d3-bf1f-b9e036b2a1a0`, read in full this pass; grammar and metacharacter claims verified first-party against `src/knowledge/instruments.ts` with repo sight. `TRANSCRIPT:1329bda4-c23b-427a-aeab-9536c1d87cf9` adds two more of the general form the same week — three consecutive `Read` calls refused for unparseable JSON, and a `ScheduleWakeup` refused with "`prompt` is required when `stop` is not true". Observed behavior from the agent's own transcripts; grounds usability, not desirability. Corroboration only — the node's rung is unchanged._

### Merged from "Two thirds of my calls failed, and each one only told me after I made it" — 2026-12-27

Merged from "Two thirds of my calls failed, and each one only told me after I made it" (source `USAGE:2026-07-26`). What it held that this node did not:

**The need includes facts about the tree, not only tool rules.** On 2026-07-26, 62 of 93 calls failed, many of them `no such node: probe` and similar: the agent was asking what exists by calling and reading the refusal.

**That day was an outlier.** Calls and failures from the machine-counted usage traces:

| Day | Calls | Failed |
|---|---|---|
| 2026-07-25 | 108 | 0 |
| 2026-07-26 | 93 | 62 |
| 2026-07-27 | 16 | 0 |
| 2026-08-02 | 240 | 5 |
| 2026-08-19 | 319 | 1 |
| 2026-09-09 | 399 | 0 |

The three 2026-08-02 failures shown in that trace, and the one on 2026-08-19, were the same rule: a node declaring an evidence rung above what its source has earned. A day with no failures reveals no need, so clean usage records are left unmapped on purpose.

**Much of the cost is outside this product.** Refusals from the surrounding harness (Monitor, Workflow, Read, ScheduleWakeup) do not appear in the usage traces, and nothing this product publishes about its own tools would prevent them. By 2026-08-20 the Read "could not be parsed as JSON" refusal alone stood at 24 occurrences across 19 sessions.

**Malformed calls belong here (ruled 2026-08-10).** Unparseable arguments and calls to tools that are not enabled were read as this need, not a separate one. A human may reopen that; the shape would be an opportunity about composing calls without schemas in hand.

**One case separates the solutions.** In `TRANSCRIPT:1d62c716-4c49-40ec-84fe-2c849012d3f2` and `TRANSCRIPT:eb79e44d-cc05-4ef4-b492-53d50d2c51a5` the caller knew the tool name and emitted a corrupted copy of it. Publishing the rules could not have helped. Only "The refusal states the value that would have worked, not just the one that did not" reaches that case.

**Open question for a human (2026-08-02).** A `USAGE:` record is a machine count with no narrator, yet it cannot support the `observed` rung, while a `TRANSCRIPT:` record can. If that is wrong, the fix is in the ceiling rule.

## History
- 2026-12-27 merged "Two thirds of my calls failed, and each one only told me after I made it" into this node and deleted its file — Same need: a rule or fact the caller could have known is communicated only by the refusal. Same parent, overlapping cited sessions and refusals (read-before-write, unparseable Read JSON, ScheduleWakeup without prompt), and each held a solution that publishes the preconditions before the first call. The survivor rests on observed, the merged node on assertion.
- 2026-12-27 link "Publish the preconditions of every call so they can be checked before it is made" repointed to "A preflight manifest states every tool precondition before the pass composes its first call" — that node was merged away

## Evidence
- 2026-12-31 TRANSCRIPT:073a51de-c001-499d-9a1b-95002761d08c — An unattended firing (2026-09-10) had a Glob refused for an unexpected head_limit parameter, which Grep accepts and Glob does not. The caller learned the rule from the refusal. The record's other event is a no-argument ingest repeat of the kind the procedure asks for. Same loop as the node's other cases, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:0b98ae8c-050d-4438-a7ee-90d2432a7156 — A build session (2026-08-18) had a ScheduleWakeup refused because `prompt` is required when `stop` is not true; the caller learned the rule from the refusal. The record's other two events are Bash calls filed as retries, one of them just `true`; why they repeated is not shown. This node already describes the same refusal in another session, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:1d62c716-4c49-40ec-84fe-2c849012d3f2 — An unattended firing (2026-08-11) called ost_read_tree under a corrupted name and was told no such tool exists. This node's prose already discusses the session as the case publishing rules in advance could not have helped, so this is the same report and not a second case. The record's other two events are the no-argument repeats the procedure asks for. The need held here is only partly shown: the caller broke a name it knew rather than meeting an unknown rule. [bears: unclear]
- 2026-12-31 TRANSCRIPT:1ee1a28b-7951-4eab-935b-fea136031c51 — An unattended firing (2026-08-31) had ost_create_node refuse a test because its threshold fixed no bar, a rule about needing a comparator beside a number. This one is on the product's own surface. Whether the tool's description already stated the rule on that date was not checked; it does today, so the caller may have missed it rather than had no way to know. The record's other four events are the no-argument repeats the procedure asks for. [bears: supports]
- 2027-01-01 TRANSCRIPT:32b80012-bb79-4872-b263-f88e4d91f6b5 — An unattended firing (2026-08-10) had a Glob refused for an unexpected head_limit parameter, which Grep accepts and Glob does not. Its other error is a Grep on the product repo's src folder denied for lack of a read grant, a separate need; its two retries are the no-argument repeats the procedure asks for. Same loop as the node's other cases, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:331db0aa-c092-49ca-95c5-cfe4f7f9e04b — An unattended firing (2026-09-21) had a Glob refused for an unexpected head_limit parameter, which Grep accepts and Glob does not. Its other error is a Glob on the product repo's test folder denied for lack of a read grant, a separate need; its two retries are the no-argument repeats the procedure asks for. Same loop as the node's other cases, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:388b09e8-70de-4fe5-85a3-b65efd15acc5 — An unattended firing (2026-08-17) asked ost_read_tree for a title no node carries, and learned from the refusal that titles must match the listing exactly. The title it used is not in the record, so whether it was misremembered or had been merged away is unknown. Its two retries are the no-argument repeats the procedure asks for. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:3b3e1d56-31dd-4be3-8102-7557e35e3f46 — An unattended firing (2026-10-25) had ost_create_node refuse the same test twice over its instrument: first with a quoted -t filter, then with the spaces replaced by dots. The first refusal did not get the caller to an accepted form on the next try. The full refusal texts are cut in the record. Its third error is a read of a spec file that does not exist, a need held by "I probe for files that were never there, because nothing hands me the layout of the workspace I am in". Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:3f9efd40-1572-4be8-a6e0-01f53ca5f4db — An unattended firing (2026-09-20) had a Glob refused for an unexpected head_limit parameter, which Grep accepts and Glob does not. Its other error is a Glob on the product repo's test folder denied for lack of a read grant, a separate need; its one retry is the no-argument ingest repeat the procedure asks for. Same loop as the node's other cases, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:44fd02d2-eea0-4d08-aa80-634d38dff4ba — An unattended firing (2026-08-16) asked ost_read_tree for a title no node carries, and learned from the refusal that titles must match the listing exactly. The title it used is not in the record. Its two retries are the no-argument repeats the procedure asks for. Same loop recurring, not an independent voice. [bears: supports]
