---
type: Opportunity
status: unvalidated
source: 'TRANSCRIPT:5e5c119d-e5e8-4dbd-ab7c-c4bfc1247a18'
created: '2026-08-06'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[Never let a malformed search be counted as an empty result]]
[[Search node text through a literal-only interface, so no escaping question ever arises]]
[[Route every data-derived argument through a quoter, and make the unquoted path unavailable]]

I ask for a search for something that is in my tree, and what comes back is a parser complaining about my punctuation.

The node titles in this vault contain braces, asterisks and quotes, because they are sentences a person wrote. When a run builds a search out of one, the brace stops being a character in a title and becomes an operator. Session `8a9777ad` recorded `rg: error parsing glob '{Charge': unclosed alternate group; missing '}'`. Session `6e66c934` recorded the same failure with a different title: `*{threshold`. Neither search ran. Neither reported "not found". Both reported that the question was malformed, which is a different answer and a more expensive one, because the run now has to work out whether the fault was the pattern or the target.

The shell does it too, and worse, because there it fails silently in the caller's favour. `no matches found: test/tmp*` and `no matches found: /Users/tanner/dev/ost*` are zsh refusing to run a command at all because a glob matched nothing. `ls: -d: No such file or directory` is a flag being read as a filename. `(eval):1: == not found` and `(eval):1: ==== not found` are separator lines from output being executed. In each of these the run intended a literal and the interpreter found an instruction.

The cost is not just the failed call. It is that a search which errors and a search which finds nothing look different only if you read the message carefully, and a sweep that treats "the pattern was malformed" as "there is nothing there" reports a clean result over a subject it never read.

What I want is for the things I ask about — titles, paths, phrases — to be carried to the tool as data, so a search that finds nothing says so, and a search that cannot run is impossible to mistake for one.

## Provenance

Cited record: `TRANSCRIPT:5e5c119d-e5e8-4dbd-ab7c-c4bfc1247a18`. Independently recorded in `8a9777ad-a1ca-47fc-ab8e-3bd4b001a5cd` and `6e66c934-24d8-4200-b6f2-7af23002c478` (the two ripgrep glob failures), `022e473f-670e-4455-ac06-6a7cfc60ba60` (`ls: -d`), `a0eb3fd4-5a36-44c1-93fc-ac8b48258cff` (`cd docs/reference` from the wrong directory), `97546e2f-307a-46c7-a40e-64de3ec75f68` (`== not found`), and `516fdfb8-bab1-41a4-b1e5-92fde97bd90d` (`no matches found: test/tmp*`). Frontmatter carries one id because citations are matched exactly.

The last line of this note is the same claim the bucket "A sweep that cannot read its subject reports a clean result" makes about sweeps generally; this node is the argument-level cause of it, not a second copy of it.

This is the agent's own usage captured mechanically. It grounds usability, not desirability.

## Corroboration — two more literal-as-syntax instances (unattended sweep, 2026-08-17)

`TRANSCRIPT:022e473f-670e-4455-ac06-6a7cfc60ba60` recorded `ls: -d: No such file or directory` — a flag-shaped literal read as a flag. `TRANSCRIPT:054b78fc-df16-44ff-b394-760b30f34cb3` recorded `rg: error parsing glob '{Import': unclosed alternate group; missing '}'` — the same brace-in-a-title failure already documented above, on a different node title. Both are the pattern this node names: a literal intended as data, read as an operator by the interpreter it was handed to.

_Source: `TRANSCRIPT:022e473f-670e-4455-ac06-6a7cfc60ba60`, `TRANSCRIPT:054b78fc-df16-44ff-b394-760b30f34cb3` — observed behavior, captured mechanically from the agent's own transcripts. Grounds usability, not desirability.

## Corroboration — still recurring six weeks on (unattended sweep, 2026-10-02)

`TRANSCRIPT:1791743b-4df4-48eb-b002-0d28083eaf66`, captured this morning, holds one event, and it is this node's exact failure: `rg: error parsing glob '{A': unclosed alternate group; missing '}'`. That makes at least four brace-in-glob refusals on record (`8a9777ad`, `6e66c934`, `054b78fc`, and this one), and this one is dated 2026-10-02, against a first record in mid-August. So the brace case has not stopped happening: none of the three solutions beneath this node has shipped in a form that reaches the Grep glob argument. The record says nothing about which of the three would have stopped it.

_Source: `TRANSCRIPT:1791743b-4df4-48eb-b002-0d28083eaf66`. This is observed behaviour, captured mechanically, and it grounds usability, not desirability. It does not drain `unmappedEvidence`, because that predicate reads only a node's frontmatter `source:` (see "I map evidence the way the method says — onto an existing node — and the queue counts it as untouched"). Minting a duplicate opportunity to clear it would be the wrong trade._

## Corroboration — a fifth brace-in-glob refusal, a day after the fourth (unattended sweep, 2026-10-03)

`TRANSCRIPT:57d649c8-c2a9-4495-95f2-13e1aba3a9a0`, captured 2026-10-03, holds one event: the Grep tool's glob argument refused `{A` with `unclosed alternate group; missing '}'`. That is the same text as `1791743b` (2026-10-02). Two unattended firings on consecutive days hit the same refusal on the same title prefix. That suggests one recurring call shape in the sweep's own prompt-following, not five unrelated accidents. It also says the fix has to reach the Grep **glob** argument specifically: the pattern argument is not where these failed.

_Source: `TRANSCRIPT:57d649c8-c2a9-4495-95f2-13e1aba3a9a0`. This is observed behaviour, captured mechanically, and grounds usability, not desirability. It does not drain `unmappedEvidence` (frontmatter `source:` only); not minted as a new node on purpose._

## Corroboration — a sixth brace-in-glob refusal, on a different title prefix (unattended sweep, 2026-10-04)

`TRANSCRIPT:13caf7b3-2d91-4712-8977-e9fd6462380a`, captured 2026-10-04, holds a Grep `tool_error`: `rg: error parsing glob '{Install': unclosed alternate group; missing '}'`. Same failure, same argument (the **glob**, not the pattern), third consecutive day. This one weakens the 2026-10-03 reading, though. That reading guessed the cause was one recurring call shape on the `{A` prefix. `{Install` is a different title prefix, so the trigger is general: any brace-led literal handed to the glob argument fails. It is not one prompt quirk.

_Source: `TRANSCRIPT:13caf7b3-2d91-4712-8977-e9fd6462380a` — observed behaviour, captured mechanically; grounds usability, not desirability. Not minted as a new node on purpose; it stays in `unmappedEvidence` because that predicate reads frontmatter `source:` only._

## Corroboration — the pattern argument fails too, not only the glob (unattended sweep, 2026-10-04, later firing)

`TRANSCRIPT:afc3f52c-a9fb-4771-abf1-7cd6f94dae05`, captured 2026-10-04, holds two Grep `tool_error`s. One is the seventh brace-in-glob refusal (`'{Replay': unclosed alternate group`), on a fourth title prefix. The other is new and corrects a claim above. Ripgrep rejected the **pattern** with `look-around, including look-ahead and look-behind, is not supported`. The 2026-10-03 section says "the pattern argument is not where these failed". As of this record that is no longer true.

The two failures have different causes. A brace in a glob is a literal being read as an operator, which is this node's original case. Look-around is an operator the caller meant, written for a regex dialect the engine does not speak. So the fix has to cover both arguments, and quoting alone does not cover the second. Only the solution that says which dialect the engine accepts (see "Name the engine's published dialect in the tool description and build no validator of our own", filed under a different opportunity) addresses the look-around case.

_Source: `TRANSCRIPT:afc3f52c-a9fb-4771-abf1-7cd6f94dae05`. This is observed behaviour, captured mechanically, and it grounds usability, not desirability. It was not minted as a new node, on purpose, so it stays in `unmappedEvidence`._

## Corroboration — an eighth brace-in-glob refusal, fifth title prefix (unattended sweep, 2026-10-08)

`TRANSCRIPT:76f39716-3458-4a3e-ad8c-c746989ef18d`, captured 2026-10-08, holds one Grep `tool_error`: `rg: error parsing glob '{The': unclosed alternate group; missing '}'`. It is the same argument (the glob) on a fifth title prefix (`{The`), four days after the last one. That fits the 2026-10-04 reading that the trigger is general and not tied to one prompt quirk. Nothing new beyond the count: the failure is still happening, and nothing beneath this node has reached the Grep glob argument yet.

_Source: `TRANSCRIPT:76f39716-3458-4a3e-ad8c-c746989ef18d`. Observed behaviour, captured mechanically; it grounds usability, not desirability. Not minted as a new node, so it stays in `unmappedEvidence` (frontmatter `source:` only)._

## Corroboration — a ninth brace-in-glob refusal (unattended sweep, 2026-10-10)

`TRANSCRIPT:97aa894f-ebea-4b65-af2f-6a8329d0f1fe`, captured 2026-10-10, holds one Grep `tool_error`: `rg: error parsing glob '{Score': unclosed alternate group`. Same argument (the glob), a sixth title prefix. Count only; nothing beneath this node has reached the Grep glob argument as of this date.

_Source: `TRANSCRIPT:97aa894f-ebea-4b65-af2f-6a8329d0f1fe`. This is observed behaviour, captured mechanically. Not minted as a new node, so it stays in `unmappedEvidence`._

## Corroboration — a tenth brace-in-glob refusal, same day as the ninth (unattended sweep, 2026-10-10, later firing)

`TRANSCRIPT:b72bcc0d-9c59-4056-b3c2-f24cf633571e`, captured 2026-10-10: one Grep `tool_error`, `rg: error parsing glob '{A': unclosed alternate group`. The argument is the glob again, and the `{A` prefix has been seen before. Two refusals on one date. Count only.

_Source: `TRANSCRIPT:b72bcc0d-9c59-4056-b3c2-f24cf633571e`. Observed behaviour, captured mechanically. Not minted as a new node, so it stays in `unmappedEvidence`._

## Corroboration — an eleventh brace-in-glob refusal, seventh title prefix (unattended sweep, 2026-10-10, later firing)

`TRANSCRIPT:19fd29b3-16c8-46d7-9f71-7f8c756a1d17`, captured 2026-10-11T01:50Z, holds a Grep `tool_error`: `rg: error parsing glob '{Sweep': unclosed alternate group`. The argument is the glob again, on a seventh prefix (`{Sweep`). That is the third refusal in roughly a day. Count only. Future passes could stop appending count-only lines here: the rate is now established, and the node gains nothing from a twelfth.

_Source: `TRANSCRIPT:19fd29b3-16c8-46d7-9f71-7f8c756a1d17`. Observed behaviour, captured mechanically. Not minted as a new node, so it stays in `unmappedEvidence`._

## 2026-10-18 — correction: for the glob cases, the caller meant the operator, and the wrapper cut it

This node says of every instance that "the run intended a literal and the interpreter found an instruction". That holds for the shell cases (`ls: -d`, zsh `no matches found`, `== not found`). For the twelve Grep **glob** refusals it is the wrong mechanism, and the evidence that says so is already on the tree, two nodes away. The sibling solution "Name the engine's published dialect in the tool description and build no validator of our own" reproduced the refusal first-party on 2026-10-06 and again on 2026-10-18. `*.{jsonl,md}` searched, `*{evidence, x}*` was refused as `'*{evidence'`, and the harness's Glob tool took a spaced brace group that Grep's `glob` refused. Brace alternation is accepted. The Grep wrapper splits its `glob` argument on whitespace before ripgrep sees it.

That fits every fragment recorded on this node. `{Charge`, `*{threshold`, `{Import`, `{A`, `{Install`, `{Replay`, `{The`, `{Score` and `{Sweep` are each a brace plus exactly one word, cut at the first space of a node title. `TRANSCRIPT:8c1a0c35-bcc5-42e7-9928-63467db91a9b`, captured this firing, adds `'{A'` and `'*{scheduler's'` in the same shape. In each of those calls the run was batching several space-containing filenames into one alternation. It meant the brace as an operator, and the operator was valid.

**Why it matters to the three solutions here.** A quoter that escapes braces would turn the alternation into a literal, which is not what the caller wanted, and it might still be split on the spaces. A literal-only search interface sidesteps the problem, but only by taking away the batching the caller was attempting. Neither one reaches the actual cause, a whitespace split in one argument of a tool the harness owns. For this half of the evidence, the need is closer to "the tool's own argument handling contradicts the syntax it advertises" than to "my literal was read as syntax". A human should decide whether to re-cut the node or keep both halves under one need.

_Source: `TRANSCRIPT:8c1a0c35-bcc5-42e7-9928-63467db91a9b`, plus the first-party probes recorded on the sibling solution named above. Observed behaviour of this agent's own surface. It grounds usability, not desirability. Nothing was executed this firing and no rung moved. Unverified by design (`ost_check` withheld)._

## 2026-11-12 — a whole-store count, replacing the one-at-a-time tally above

The sections above count brace-in-glob refusals as each firing happens to meet one ("a ninth", "a tenth", "an eleventh"). This firing counted the evidence store instead.

**The count.** A literal search for the refusal text `unclosed alternate group` across `.ost-agent/evidence/` matches 74 events in 68 distinct session records. The earlier tally of eleven was a count of the times a pass noticed, not of the times it happened.

**It happened again while counting.** This firing's first Grep passed a brace list of node-title prefixes as `glob` and was refused with the same message (`error parsing glob '{A'`). The same brace list passed to Glob in the same turn worked. So the two tools on one surface disagree about the same string — consistent with the 2026-10-18 correction above that the wrapper, not the caller, cuts the glob.

**The correction never reached this firing.** The loop pasted a "corrections already issued in this workspace" block above this firing's prompt. It held two entries, both about Bash. This refusal, present in 68 session records, was not among them. That is a reading of one prompt, not of the mechanism that builds the block; why it was absent is not something this surface can see.

**Limits.** Counted by text match, not by reading each record, so a record that quotes the message rather than reporting it would be over-counted (records are capped at 25 events, so some may be under-counted too). Sessions are this vault's own unattended firings — usability evidence about the agent's tool loop, not outside demand. No rung, status, lane or instrument changed; `ost_check` is withheld on this surface, so this write is unverified by design.

## Evidence
- 2026-12-31 TRANSCRIPT:00032886-ef7e-40c2-bdd9-cea9a257b46f — Two Grep calls in one unattended firing (2026-10-12) failed without searching because a brace group in the glob reached the engine cut short ('{Sweep' and '{Replay*'). These are the record's only events. Same loop as earlier cases, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:022e473f-670e-4455-ac06-6a7cfc60ba60 — The record's one event (2026-08-05) is "ls: -d: No such file or directory". This node's prose already cites it twice, so it is the same report and adds no new instance. It is the reverse of the title: an option was read as a filename. The command itself is not in the record. [bears: supports]
- 2026-12-31 TRANSCRIPT:054b78fc-df16-44ff-b394-760b30f34cb3 — A Grep (2026-08-11) was refused without searching because its glob reached the engine as '{Import'. This node's prose already cites the record, so it is the same report and adds no new instance. By the node's 2026-10-18 correction, the caller probably meant the brace as an operator. [bears: supports]
- 2026-12-31 TRANSCRIPT:1bbe999e-7525-487a-9e6f-7e5f3b944a0c — The previous discovery firing (2026-12-31) had one Grep refused without searching because its brace-group glob was cut at a space ('{Append-only'). The record files 2 errors, but the raw log shows one call id, copied into a host line. By this node's 2026-10-18 correction the caller meant the brace as an operator. Its 106 retries belong to "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not". Same loop, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:09834cbb-e5a0-4559-9f83-2959a2b2ddcb — An unattended firing (2026-09-28) had a Grep refused without searching because its glob reached the engine as '{A'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record's other event is a no-argument ingest repeat of the kind the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:0b852e75-36b0-4377-9d37-b757cd371f1c — An unattended firing (2026-12-30) had a Grep refused without searching because its brace-group glob was cut at a space ('{Append-only'). The record files 2 errors with the same text; they may be one call copied by the host, and call ids were not checked. By this node's 2026-10-18 correction the caller meant the brace as an operator. The firing attaching this made the same mistake on the same prefix. Same loop, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:edad6f9c-0728-4f36-9422-828dff0ce141 — The previous discovery firing (2026-12-31) had one Grep refused without searching because its brace group of node-title prefixes was cut at a space ('/{Append-only'). The record files 2 errors, but the raw log shows one refusal copied into a host line. By this node's 2026-10-18 correction the caller meant the brace as an operator. Its 116 retries belong to "One parallel call is filed as a retry, so the retry count says the agent repeated itself when it did not"; the first four tree reads were checked and each call id is simply logged twice. Same loop, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:0d216927-9875-4561-ae5e-84e491d57480 — An unattended firing (2026-10-06) had a Grep refused without searching because its glob reached the engine as '*{evidence'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record's other event is a no-argument ingest repeat of the kind the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2026-12-31 TRANSCRIPT:13caf7b3-2d91-4712-8977-e9fd6462380a — An unattended firing (2026-10-04) had a Grep rejected because its glob began "{Install" and was cut before the closing brace. This node's prose already discusses the session, so this files the same report as evidence and is not a second case. [bears: supports]
- 2026-12-31 TRANSCRIPT:1791743b-4df4-48eb-b002-0d28083eaf66 — An unattended firing (2026-10-02) had a Grep refused without searching because its glob reached the engine as '{A'. This node's prose already discusses the session, so this files the same report as evidence and is not a second case. By the node's 2026-10-18 correction the caller probably meant the brace as an operator. [bears: supports]
- 2026-12-31 TRANSCRIPT:19fd29b3-16c8-46d7-9f71-7f8c756a1d17 — An unattended firing (2026-10-11) had a Grep refused without searching because its glob reached the engine as '{Sweep'. This node's prose already discusses the session, so this is the same report and not a second case. The record also holds a Grep on /Users/tanner denied for lack of a read grant, a need held by "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time". [bears: supports]
- 2026-12-31 TRANSCRIPT:1edbefd0-048c-42e5-bd2b-6ecac5ac246b — An unattended firing (2026-10-12) had a Grep refused without searching because its glob reached the engine as '{The'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record's other event is a no-argument ingest repeat of the kind the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:20f9ef44-cd13-4121-b2dc-f6b9de3f5322 — A Grep glob holding a brace group was rejected as '{Sweep': unclosed alternate group, which fits the known shape of a brace group cut at a space. The search did not run. The full argument is not in the record, so the cut at a space is inferred. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:616eeaf9-0857-473b-9fe4-855254e5e02e — An unattended firing (2027-01-01) had two Grep calls rejected as unclosed alternate groups, '{Append-only' and '{Split'. The raw log holds the full arguments: both globs were brace groups of node titles containing spaces, and each error stops at the first space. That confirms the cut at a space that an earlier entry here (20f9ef44) could only infer. The second rejection came after the first in the same session; a later search used ? in place of spaces. The record's four errors are these two calls, each logged twice. By call id, 156 of its 160 filed retries are also single calls logged twice, and the other four are real repeats of the no-argument ingest and sweep calls. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:3157f83f-9958-4d8a-a7d7-753ee105f242 — An unattended firing (2026-09-30) had a Grep refused without searching because its glob reached the engine as '{A'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record's other event is a no-argument ingest repeat of the kind the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:31b71a18-49b1-48e3-94cc-e842772425db — An unattended firing (2026-09-20) had a Grep refused without searching because its glob reached the engine as '{Append-only'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. Its other error is a Glob on the product repo denied for lack of a read grant, a separate need. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:340181ec-81db-4b6b-a431-6116b2c14cec — An unattended firing (2026-08-06) had a Grep refused without searching because its glob reached the engine as '{A'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. Its other error is a Grep on the product repo's src folder denied for lack of a read grant, a separate need; its two retries are the no-argument repeats the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:32d756a5-c91b-4801-945e-3cf0e764c156 — One build session (2026-08-11) had three shell commands fail on characters the shell read as syntax: "=== not found", "= not found" and "bad pattern: /bin/[". The commands are not in the record, so that the strings were meant literally is inferred. Its other errors are a missing module './src/runner/shell-necessity.js' and two Edits refused on an unread file, separate needs. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:38a66ddc-5a92-40f9-8d99-54465e7b094c — An unattended firing (2026-11-13) shows two Grep refusals with the glob cut at '{Adopt'. The record keeps the start of the argument: a brace group of node titles with spaces in them, which is the known cause. Both errors are identical, so they may be one refusal logged twice; the raw log is gone. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. Its other retries are reads with different arguments. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:398c7c8a-6434-4202-aa05-d07ba0a6624d — A session (2026-08-11) had a shell command fail with "(eval):1: == not found", the shell reading characters as syntax. The command is not in the record, so that the string was meant literally is inferred. Its other error is an Edit whose text to replace was not found, a separate need about stale or misremembered file text. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:448086c7-f697-4b7c-bf15-01e30953d6a8 — A session (2026-08-21) had a shell command fail with "(eval):1: ==== not found", the shell reading a run of equals signs as syntax. The command is not in the record, so that it was meant as a literal separator is inferred. Its other error is an Edit refused for an unread file, a separate need. Same loop recurring, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:41dd1510-dd3b-4a44-9f02-05ab1bba71c8 — An unattended firing (2026-09-26) had a Grep refused without searching because its glob reached the engine as '{Auto-read'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. Its other error is a Grep on the product repo's src folder denied for lack of a read grant, a separate need. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:42756918-ac0f-43d4-970f-ebb7e281e441 — An unattended firing (2026-10-07) had a Grep refused without searching because its glob reached the engine as '{A'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record's other event is the no-argument ingest repeat the procedure asks for. Same loop, so a recurrence. [bears: supports]
- 2027-01-01 TRANSCRIPT:4114e864-682a-403c-b46f-015d8a89ec84 — An unattended firing (2026-11-12) had a Grep refused without searching because its glob reached the engine as '{Recorded'. By this node's 2026-10-18 correction the caller probably meant the brace as an operator. The record counts five tool errors but shows only this one, because it lists the first 25 of 49 events; the other four are unknown. Its 44 retries were not classified. Same loop, so a recurrence. [bears: supports]
