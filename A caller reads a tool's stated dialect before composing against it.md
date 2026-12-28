---
type: Assumption
source: 'TRANSCRIPT:9c00df65-1c8d-4171-a870-22efc103d834'
created: '2026-09-03'
evidence: assertion
authorship: machine
---
#Assumption #unvalidated #evidence/assertion
[[Add the dialect sentence, then count unsupported-construct refusals over the following twenty sessions]]

**Risk category: usability.** Stated so it could be false: descriptions are read once, at the moment the surface is first encountered, and composed against many times afterwards from memory. A sentence naming absent constructs may be read and not retained, or never reached at all in a long description.

This is the belief the whole candidate rests on, because the candidate builds no mechanism. If callers do not read the description before composing, the sentence is true, cheap and worth nothing — the refusal still teaches the boundary, one construct at a time, exactly as it does today. Everything else about this candidate is favourable, which is why the one unfavourable possibility deserves the test.

**Not settleable from this repository.** The question is what a reader does before composing, and no exit code observes that. This is the assumption that separates the cheap candidate from the built ones, and it is the one that costs a person's time.

## 2026-12-28: a caller had the engine named in its context and still composed the unsupported construct

**What was observed.** This firing's own Grep tool description says "Rust regex syntax" and "Ripgrep, not grep". With that text in context, this firing composed a pattern containing a negative look-ahead, `(?!retry)`, and was refused: "look-around, including look-ahead and look-behind, is not supported". The description names the engine. It does not say look-around is absent.

**It is not a one-off.** Seven harvested records hold a Grep refusal ending "PCRE2 cannot be turned on here: write the pattern without backreferences and look-around". Five were opened by line match: `TRANSCRIPT:25ca0609-8874-4836-9401-e6ec0cef613b` (session dated 2026-12-23), `TRANSCRIPT:3fdad057-db9f-497d-9874-e50295079d6e` (12-26), and `TRANSCRIPT:f7275c01-93ba-4dd8-a22b-3175ad604fd4`, `TRANSCRIPT:89dda4d2-fed2-43aa-b790-f68c91122249` (both 12-27) and `TRANSCRIPT:74123904-02a8-46ac-8200-ba13ceddd8d4` (12-28). Four of those five also show a Grep call containing `(?!x)`.

**What it suggests.** Naming the engine is not enough for this caller. That leaves two explanations this evidence cannot separate: the description was not consulted at the moment of composing, or it was, and the caller did not connect "Rust regex" with "no look-around". Only the second is helped by a sentence that lists the absent constructs, which is what the candidate above this belief proposes.

**A cleaner comparison for the test below.** For the pattern argument the listing sentence is still missing, so the refusals above are a "before" sample. The glob argument already has its sentence (recorded 2026-12-24 on "Name the engine's published dialect in the tool description and build no validator of our own"), so its "before" period is over. Count the two separately.

**Limits.** What was in context is known first-hand only for this firing; the other sessions' tool descriptions were not checked. Some of the `(?!x)` calls look like deliberate probes of the refusal or attempts at a pattern that never matches, so seven is not a count of honest mistakes. Records hold friction only, so there is no denominator. One agent, one vault: usability evidence, not demand. No result was recorded and no instrument, lane, rung or status changed. `ost_check` is withheld here, so this write is unverified.
