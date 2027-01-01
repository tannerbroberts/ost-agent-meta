---
type: Opportunity
source: 'TRANSCRIPT:0d27cebf-9b5d-4cff-906c-0134512573bc'
created: '2026-08-03'
evidence: observed
authorship: machine
---
#Opportunity #unvalidated #evidence/observed
[[Hand the run a layout of the workspace before it takes its first action]]
[[A failed path lookup answers with the nearest thing that does exist]]
[[Resolve every path against a declared root, so a wrong prefix cannot be constructed]]
[[The run is handed the workspace layout at startup, before it composes anything]]
[[Require a path to have been observed this session before a command may address it]]
[[A path failure answers with the layout it was addressed against, not with the path that was missing]]

I start work in a directory and immediately begin guessing at it — reaching for a path that sounds right, being told it does not exist, reaching for the next one. The guesses are not wild; they are the paths this project has had at some point, or has on another machine, or that a sibling project has. Nothing at the start of the run told me which of those is true here.

## What the evidence shows

- `TRANSCRIPT:0d27cebf-9b5d-4cff-906c-0134512573bc` — four separate misses in one session: `ls: /Users/tanner/dev/ost-benchmarks/bin/: No such file or directory`, `cat: .gitignore: No such file or directory`, `ls: /Users/tanner/dev/ost-agent-meta: No such file or directory`, and `tail: /Users/tanner/Library/Logs/ost-meta-loop.launchd.log: No such file or directory`.
- `TRANSCRIPT:a0eb3fd4-5a36-44c1-93fc-ac8b48258cff` — `(eval):cd:1: no such file or directory: docs/reference`.
- `TRANSCRIPT:748498c4-31fb-4110-9012-464c441a463f` — `sed: src/cli/index.ts: No such file or directory`, followed by a listing showing the directory holds only `bin` and `vaults`.
- `TRANSCRIPT:a83f0269-c09e-45a3-a1f3-68f601b476c9` — an exit-1 whose output is a bare listing of the `test/` tree, the agent enumerating to find what it should have been handed.

Note the third one especially: `/Users/tanner/dev/ost-agent-meta` does not exist, but `/Users/tanner/ost-agent-meta` does. The guess was off by one path segment, and cost a call to learn.

## Why this is narrower than the parent

The parent is about resources in general — credentials, tool surfaces, budgets. This is specifically about filesystem layout, which is unusual among resources in that it is cheap to enumerate, completely knowable at the start of a run, and stable for its whole duration. It is the resource question with the most obvious answer and it is still being answered by trial.

Evidence class: observed behaviour of the agent's own usage, captured mechanically from session transcripts. It grounds usability, not desirability, and is not outside-user evidence of want.

## Corroborating sessions (2026-07-24 → 2026-08-04)

Six sessions where a command failed because the run guessed at a path or a repo boundary rather than being told one.

- `TRANSCRIPT:748498c4-31fb-4110-9012-464c441a463f` — `sed: src/cli/index.ts: No such file or directory`, then an `exit 128` git fatal after listing a directory containing only `bin/` and `vaults/` — the run was standing outside a repository and found out from git.
- `TRANSCRIPT:ac007b7b-ac18-4a19-94f1-cb5f3c93ca42` — the same `exit 128` git fatal, in a directory holding `index.mjs` and `package.json`.
- `TRANSCRIPT:a0eb3fd4-5a36-44c1-93fc-ac8b48258cff` — `cd: no such file or directory: docs/reference`.
- `TRANSCRIPT:a83f0269-c09e-45a3-a1f3-68f601b476c9` — an `ls` over `test/` and `test/mcp/` returning exit 1: the run enumerating the layout by hand because nothing had handed it one.
- `TRANSCRIPT:8fc8d6e3-7cae-41e0-a83b-e32346e352b1` and `TRANSCRIPT:5e5c119d-e5e8-4dbd-ab7c-c4bfc1247a18` — `no matches found: /Users/tanner/dev/ost*`, a guess at where the project lives.

The pattern across them is that the run has no ground truth for three separate things — where the repository root is, what the directory tree contains, and where it currently stands — and discovers each one by issuing a command that fails. `a83f0269` is the interesting one: there the run gave up guessing and paid several calls to enumerate the layout, which is the same cost taken deliberately instead of accidentally.

Evidence class is observed behaviour of this agent using its own harness — usability, not demand.

## Six sessions, and the failures cluster into two kinds of wrongness

| Evidence | What was assumed | How it was discovered |
| --- | --- | --- |
| `TRANSCRIPT:748498c4-31fb-4110-9012-464c441a463f` | `src/cli/index.ts` exists | `sed: src/cli/index.ts: No such file or directory` |
| `TRANSCRIPT:748498c4-…` (same session) | the cwd is inside a git repo | `Exit code 128 … fatal:` after listing `bin/ vaults/` |
| `TRANSCRIPT:a0eb3fd4-5a36-44c1-93fc-ac8b48258cff` | `docs/reference` exists | `(eval):cd:1: no such file or directory: docs/reference` |
| `TRANSCRIPT:a83f0269-c09e-45a3-a1f3-68f601b476c9` | a test path | `Exit code 1`, then a listing of the sixteen real `test/` subdirectories |
| `TRANSCRIPT:ac007b7b-ac18-4a19-94f1-cb5f3c93ca42` | the cwd is inside a git repo | `Exit code 128` after listing a directory holding only `index.mjs`, `package.json` |
| `TRANSCRIPT:9a406570-323c-453a-b4ca-a29b4aa01f18` | the cwd is inside a git repo | `Exit code 128`, same directory shape |
| `TRANSCRIPT:35566d8b-a635-49b1-acc8-6bfbeeb134e7` | the cwd is inside a git repo | `Exit code 128`, same directory shape |

**Two distinct kinds, and the node currently only names one.** The title is about *files that were never there* — the first four rows, where a path was guessed and did not exist. The last three rows are a different and more systematic error: `git` invoked with exit 128 in a directory that is not a repository at all, four times, three of them in the same working directory on the same day. That is not a wrong guess about a file; it is a wrong belief about *what kind of place the session is standing in*, and every action taken on that belief fails until something says so.

The distinction matters because the remedies differ. A workspace map — the thing "Draft the workspace map and check how many past failed lookups it would have answered" proposes — answers "does this path exist". It does not answer "is this a repository, is it the repository you think, and where is its root", which is what three of these seven cost a turn to learn.

**The recovery is cheap and identical every time,** which is what makes the repetition wasteful rather than dangerous: every one of these failures is followed immediately by an `ls`, and the `ls` output is right there in the same record. The information was one call away and no call announced it.

_Provenance: six friction records from the transcript adapter, machine-captured, no narrator. Observed behavior of this product's own agent; grounds usability, not desirability. Unvalidated — for human review._

### Merged from "Commands are composed against a repo layout nobody checked, so the first thing that runs is a path that isn't there" — 2026-12-27

**Two misses not listed above.** `ls: test/adapters/transcript-model-reader.test.ts: No such file or directory`, and `(eval):1: no matches found: test/tmp*`. In both, the command was well-formed and addressed a file the agent believed existed.

**The same gap spoils instruments.** An instrument written against a guessed path fails only because nothing is at that path. That is the weakest reason a command can fail, and it tells a builder only "create this file".

**For a human to review.** This node now holds six candidates, three from each original, ideated separately. Two pairs look like the same idea:
- "Hand the run a layout of the workspace before it takes its first action" and "The run is handed the workspace layout at startup, before it composes anything". Each has its own test, with different size bars (2,000 characters against 4,000 tokens) and different coverage bars (70% of failed lookups against every failed path's parent directory).
- "A failed path lookup answers with the nearest thing that does exist" and "A path failure answers with the layout it was addressed against, not with the path that was missing". The second also covers permission denials and `git` run outside a repository.

Neither pair was merged, because each half carries its own test and choosing between the bars is a judgement about what would count as success.

## History
- 2026-12-27 merged "Commands are composed against a repo layout nobody checked, so the first thing that runs is a path that isn't there" into this node and deleted its file — Same claim in two phrasings under the same parent: the agent addresses paths it believes in because nothing told it the layout. They share a source session (748498c4), and no solution could address one without the other: both sets of candidates open with handing the run a layout at startup.

## Evidence
- 2026-12-31 TRANSCRIPT:0c766947-342b-4c67-b8c1-d004a9e52e94 — An unattended firing (2026-09-08) searched for a src folder inside the vault, where there is none; the product's src is in a different repo. Its second error, a Glob on that product repo denied for lack of a read grant, belongs to "The unattended run is scoped for tools nobody granted it, and it finds out one denial at a time". The other two events are no-argument repeats of the kind the procedure asks for. Same loop as this vault's other self-observed cases, not an independent voice. [bears: supports]
- 2027-01-01 TRANSCRIPT:32382f64-f442-44c4-901f-3548a6392b74 — A build session (2026-08-10) ran ls on test/loop/sense-census-report.test.ts, which did not exist. It may have been checking on purpose that the spec was unwritten, in which case the failure was the answer; the record does not say. Its other error is git refusing to create branch sense-census-report because it already existed, which hints at earlier work on the same target but does not show it. Same loop recurring, not an independent voice. [bears: unclear]
- 2027-01-01 TRANSCRIPT:48a30f11-cee3-47a6-8726-1c506a81fa09 — An unattended firing (2026-10-14) asked ost_read_repo for test/eval/lane-aware-instrument-bucket.test.ts, which does not exist. An earlier note in the tree describes the same path being probed on purpose, to see whether a repair had landed, so this may be a check and not a wrong guess. Its one retry is the ingest repeat the procedure asks for. [bears: unclear]
