---
id: 'TRANSCRIPT:c551b87c-2acd-4d7f-8a89-aea8f96994dc'
source: 'TRANSCRIPT:c551b87c-2acd-4d7f-8a89-aea8f96994dc'
title: Session friction c551b87c-2acd-4d7f-8a89-aea8f96994dc
timestamp: '2026-12-27T10:21:42.703Z'
actor: transcript
fetchedAt: '2026-12-27T11:24:09.639Z'
---
Session `c551b87c-2acd-4d7f-8a89-aea8f96994dc` (this vault's own unattended firings — nobody was watching) produced 31 friction events (retry ×29, tool_error ×2).

Evidence class: **observed behavior** — the agent's own usage of this product, captured mechanically from its session transcript. It is not outside-user demand data: it grounds usability, not desirability, and must not be counted as external evidence of want.

Showing the first 25; the rest are counted only.

- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The agent can decompose my goal but cannot acquire and test its own guesses about how to reach it"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"I map evidence the way the method says — onto an existing node — and the queue counts it as untouched"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The goal I care about is too far from anything I can act on this week"}
- **retry** (mcp__ost-agent__ost_next_work): {"evidence":"TRANSCRIPT:29bb01f6-31d3-4cca-99de-dff77f22d927"}
- **retry** (mcp__ost-agent__ost_next_work): {"evidence":"TRANSCRIPT:00032886-ef7e-40c2-bdd9-cea9a257b46f"}
- **retry** (mcp__ost-agent__ost_next_work): {"evidence":"TRANSCRIPT:005ca37f-b0fc-4ddf-b8b6-971bc90384e1"}
- **retry** (mcp__ost-agent__ost_next_work): {"evidence":"TRANSCRIPT:004a28b8-1cfe-4c31-9b90-8d942b6880d5"}
- **retry** (mcp__ost-agent__ost_next_work): {"evidence":"TRANSCRIPT:0018a4eb-130a-471b-a2f7-dfbe98378fbd"}
- **retry** (mcp__ost-agent__ost_read_repo): {}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"Route the humans-required solution into the ask queue instead of dropping it from the instrument queue"}
- **retry** (mcp__ost-agent__ost_read_repo): {"path":"src/eval/buildable.ts","probe":true}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The friction I hit leaves no record behind, so nothing can be learned from it"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The friction that matters leaves no error behind"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"What I actually do with the tool is never recorded, so improving it runs on memory"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The session tries to write a file before it has read it this run, and the guard fails the turn instead of reading first"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"Every precondition is discovered by violating it, so a pass pays a turn per rule it did not know"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"Improvements I ship never reach the agents already running"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"A change I ship can only reach the agent by stopping it first"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"Work I already decided needs a person comes back every pass as work I failed to do"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The biggest queue on my report is one the surface reading it to me has no tool to clear"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"Work my own governance has already gated still shows as outstanding every pass"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"The build loop re-selects a solution I already marked deferred and re-derives the same disproven result"}
- **retry** (mcp__ost-agent__ost_read_tree): {"node":"A build that refutes my idea looks, to the loop, exactly like a build that is not finished yet"}
- **retry** (Grep): {"pattern":"^\\s*-?\\s*\\[\\[(Improvements I ship never|A change I ship can only|Work I already decided needs|The biggest queue on my report|Work my own governance|The build loop re-selects|A build that refutes)","path":…
- **tool_error** (Grep): Search failed — ripgrep rejected the pattern, glob, or file type without searching: … rg: error parsing glob '{Work': unclosed alternate group; missing '}' (maybe escape '{' with '[{]'?)
