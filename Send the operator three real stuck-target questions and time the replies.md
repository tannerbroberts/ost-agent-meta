---
type: AssumptionTest
created: '2026-12-31'
evidence: assertion
lane: humans-required
threshold: at least 2 of 3 questions answered within 24 hours
authorship: machine
---
#AssumptionTest #unvalidated #evidence/assertion

**What to do.** Over the next few weeks, when a target gets stuck, send the operator one short message by hand through a channel they already read: the target, the failing reason, and the choices to drop it, change the bar or try again. Record when it was sent and when they replied. The first real case is ready now: "A shipped CLI command must appear in an automation script or be declared unwired".

**What counts.** A reply that picks one of the choices. Reading the message, or replying "later", does not count.

**The bar is my guess.** Twenty-four hours is roughly a day of idle firings, which costs nothing in model calls but holds up other work. Change it before sending the first message, not after.

**What it does not settle.** Three messages to one person say nothing about other operators, and an operator who knows it is a test may answer faster than usual.

A person outside the building is the measurement here: The operator's own reply is the measurement: whether they answer a pushed question, and how fast, cannot be read from code.
