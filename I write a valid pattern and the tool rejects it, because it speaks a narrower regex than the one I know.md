---
type: Opportunity
source: 'TRANSCRIPT:9c00df65-1c8d-4171-a870-22efc103d834'
created: '2026-09-03'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[The search surface takes a declared intent instead of a raw pattern, so there is no dialect to know]]
[[The pattern is parsed before it runs, and every unsupported construct in it is named in one refusal]]
[[Name the engine's published dialect in the tool description and build no validator of our own]]

I write a search the way I know how to write searches, and the tool tells me the construct I used does not exist here.

`error: look-around, including look-ahead and look-behind, is not supported` — the pattern was well-formed, I meant every character of it as syntax, and it was refused because this engine implements a narrower regex than the one the pattern was written in. Nothing before the call said which dialect was on offer. The refusal is the first and only place the boundary is stated, and it is stated one construct at a time: I learn that look-ahead is missing, and I still do not know whether backreferences, named groups or possessive quantifiers are there until I spend another call finding out.

**How this differs from the node beside it.** "A string I meant literally is read as syntax, so the command fails instead of searching" is the opposite direction: there I meant a brace as a character and the interpreter read it as an operator. Here I meant the construct as syntax and the engine does not have it. The two are separable by their repairs, which is why they are two nodes: a literal-only interface — the sibling's own candidate — makes this failure *more* likely, because it removes the expressive path entirely rather than telling me where its edge is. Conversely, publishing the supported dialect does nothing whatever for a brace in a node title.

**What I want.** To know the boundary of the pattern language before I compose against it, so a rejected search is a mistake I could have avoided rather than a fact I could only discover by paying for it. Failing that, a refusal that names the whole edge at once rather than the single construct I happened to reach for first.

**Litmus test (more than one way to address this?):** Yes, and they are genuinely different. State the accepted dialect in the tool's own description, so it is read before composing rather than after failing. Validate the pattern up front and name every unsupported construct in it at once, with a supported rewrite where one exists. Translate the common look-around forms into the two-step search that gets the same answer. Fall back automatically and report that a narrower search was substituted. Passes.

## Provenance

Cited record: `TRANSCRIPT:9c00df65-1c8d-4171-a870-22efc103d834`, captured by this firing. The same rejection is independently recorded in five further sessions — `301aaed8-fe21-428e-9e1d-314877cf46d1`, `82c427bd-ace7-4594-9e9e-5c8996d37258`, `5eca05e6-4342-46bc-a310-4befd694d127`, `214fae1a-0bcc-4f67-b92e-a0a594571093` and `00908faf-a23c-4c02-a792-9c402a4df8ac` — so this is a recurring shape across six distinct sessions rather than a single slip. Frontmatter carries one id because citations are matched exactly.

**Method and its limit.** The six were found by one grep for the look-around error string across this vault's stored evidence, and the count is of files containing that string, not of separate hand-verified incidents; one body was read in full. No node in the tree cited any of the six before this one, which is why this is a new node rather than a corroboration appended to an existing one — that absence was checked by grepping the vault's node files for the same string and finding none.

This is the agent's own usage captured mechanically. It grounds usability, not desirability: it says the boundary is discovered expensively, not that anyone outside this building wants it moved.

**Deliberately not ideated under.** This node maps evidence only. The unattended pass that created it set no solutions beneath it, so it will appear in `underservedOpportunities` at 0 of 3 on the next sweep; that is the ordinary state of a newly mapped need, not a defect.

## 2026-09-03 — three candidates ideated, and they were not ideated blind

The node's "Deliberately not ideated under" paragraph above is now spent: an unattended firing on 2026-09-03 ideated the three candidates the sweep asked for, on the dimensions it assigned — `who-does-the-work`, `automated-vs-manual`, `bought-vs-built`.

**They were composed in one context by one author.** This surface holds no grant to run independent parallel ideators, so the blind-ideation rule the method prescribes was not satisfied — the three were written in sequence, each with the previous ones in view, which is the exact condition that rule exists to prevent. Read them as one author's three answers and discount their apparent distinctness accordingly. The named dimensions constrain the search; they do not substitute for separate contexts.

**One thing this branch has that most do not.** The dimensions fell out cleanly here because the underlying trade is genuinely three-way — remove the pattern surface, validate it, or document it — and each candidate states what it gives up rather than only what it buys. Whether that makes the set more distinct than an unconstrained one is a person's blind rating of shuffled candidates, and nothing here establishes it.

**Instrument honesty, stated once for the branch.** Only the `automated-vs-manual` candidate carries a runnable command, and that command names a spec file nobody has written — so it is a `no-spec` red and mints no build permit. The other two rest on human-required tests on purpose: one needs a reader to tell an exploratory search from a confirmatory one, the other needs a reader to tell a description gap from an unread description. Neither is a command anybody declined to write.

## Evidence
- 2026-12-31 TRANSCRIPT:e05a151d-6cfa-4e11-9191-8576cea60b63 — An unattended firing (2026-12-30) had a Grep refused with "write the pattern without backreferences and look-around"; one of its listed patterns uses a negative look-ahead. The refusal now names two missing constructs at once, where this node's prose describes learning them one at a time. Two errors are filed with the same text; they may be one call copied by the host, and call ids were not checked. Same loop as this node's other cases, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:3c119ded-2882-4c2d-9726-f408bad6e99b — An unattended firing (2026-12-29) had a Grep refused with "write the pattern without backreferences and look-around". The refused pattern is not shown, and the record's second error falls outside the 25 events listed. Same loop as this node's other cases, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:2c94a828-4552-4d91-ac51-37a4612d3f8d — An unattended firing (2026-12-29) had a Grep refused with "write the pattern without backreferences and look-around"; one of its listed patterns uses a negative look-ahead. The text is filed twice, which may be one call copied by the host; call ids were not checked. The record's other errors are a Bash call on a surface that has no Bash, a separate need. Same loop as this node's other cases, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:1a149209-a55e-45d7-be8f-f2192dcda986 — An unattended firing (2026-10-12) had a Grep refused because look-around is not supported, its only friction event. The pattern itself is not in the record. Same loop as this node's other cases, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:214fae1a-0bcc-4f67-b92e-a0a594571093 — A Grep pattern using look-around was rejected as unsupported. This node's prose already cites the record, so this adds no new instance; it files the record where it was already counted. The record also holds one denied Glob read of the product repo. [bears: supports]
- 2027-01-01 TRANSCRIPT:25ca0609-8874-4836-9401-e6ec0cef613b — An unattended firing (2026-12-23) had two Grep errors with the text "write the pattern without backreferences and look-around". They may be one call copied by the host; call ids were not checked. The assumption "A caller reads a tool's stated dialect before composing against it" already discusses this record, so it is the same report and not a new instance. Its 20 retries were not classified. [bears: supports]
- 2027-01-01 TRANSCRIPT:2dd3ecb8-b238-4b2d-957a-264413ed50d3 — An unattended firing (2026-10-12) had a Grep pattern rejected because look-around is not supported, so nothing was searched. The pattern itself is not in the record. Its other error is a Grep on the product repo's src/eval/buildable.ts denied for lack of a read grant, a separate need. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:301aaed8-fe21-428e-9e1d-314877cf46d1 — An unattended firing (2026-09-03) had a Grep pattern rejected because look-around is not supported, so nothing was searched. The pattern itself is not in the record. Its other error is a Glob on the product repo denied for lack of a read grant, a separate need. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:30bc9037-0dd0-4360-8416-59b07349a311 — An unattended firing (2026-10-16) had a Grep pattern rejected because look-around is not supported, so nothing was searched. The pattern itself is not in the record. Its 13 retries are reads, no two alike, and a no-argument ingest; no raw log was found to check their call ids. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:32303504-c5a6-4b2d-b118-6ecc21b66143 — The whole record (2026-09-20) is one Grep pattern rejected because look-around is not supported, so nothing was searched. The pattern itself is not in the record. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:32d143a2-664d-487c-9527-813b01fc724e — An unattended firing (2026-11-05) had a Grep pattern rejected because look-around is not supported, so nothing was searched. The pattern itself is not in the record. Its six retries are reads, no two alike; no raw log was found to check their call ids. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:3fdad057-db9f-497d-9874-e50295079d6e — An unattended firing (2026-12-26) had two Grep errors with the text "write the pattern without backreferences and look-around". A Grep listed between them uses a negative look-ahead, which fits. They may be one call copied by the host; call ids were not checked. Its 30 retries were not classified. Same loop recurring, not an independent voice. [bears: supports]
