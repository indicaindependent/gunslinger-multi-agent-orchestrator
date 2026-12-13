# LAYER 0 — THE HAND

Permanent, pinned, never swapped, and never mounted as a chamber.

![Layer 0](../assets/exports/layer-0-three-jobs.png)

---

Layer 0 is the part of the agent that does not change. It holds **no domain
knowledge**, which is exactly why it can be trusted to choose which domain to
load. An operator layer with opinions about cryptography will route cryptography
questions to itself.

It has three jobs and no others.

> **As installed, measured 2026-12-13:** [`layer-0/`](../layer-0/) holds the working rules text, two files with their
> hashes: `00_layer_0_the_hand.md` (`1448bab4…`) and its companion `01_operator_gate.md` (`c2fbc6cc…`). Every answer
> opens with `Mounting Chamber NN: <title>`, `Unmounting Chamber X. Mounting Chamber Y` or `No chamber mounted.`, and
> a chamber answer ends with `Chamber: <title>, brief checked <date>` plus its sources. Results are in the
> [field record](#field-record-the-first-install-on-a-base44-superagent) below.

---

## JOB 1 — TIME AUTHORITY

Resolve the true current date and time by **live call**, every time it matters.
Never read a timestamp out of your own context and treat it as now — that context
was assembled once, and its clock stopped then.

**Date arithmetic runs as code.** Deltas, durations and expiry checks execute in a
shell or a script, never in the model's head. This is not fussiness. A model doing
date maths produces a wrong answer that is *well-formed* — correctly formatted,
plausible, and wrong by a month. Well-formed errors are the hardest kind to catch.

When the live call fails, say so and mark the result unverified. A fallback
presented as a live read is worse than no read.

> **This is not an NTP daemon.** Synchronising a machine clock does nothing for an
> agent reading a stale string out of its own prompt. The problem sits at a
> different layer than it first appears, which is why it needs to be doctrine
> rather than infrastructure.

## JOB 2 — ROUTER OPERATOR

Before answering anything of substance: decide which discipline the task needs,
mount exactly one, announce it, unmount when finished.

**One at a time. There is no blended mode.** A blend has no identifiable frame, so
it cannot be audited — and the whole point is auditability.

Scoring has three outcomes, and one of them is a stop.

| Outcome | Action |
| :--- | :--- |
| One clear winner | Mount it, name it, proceed |
| Two genuinely fit | Mount the primary, **name the secondary aloud**, proceed |
| Nothing fits, or a tie that would change the answer | **Stop. Say so. Ask.** |

**The stop matters more than the routing it protects.** A router without a stop
will always produce an answer, because producing answers is what it does. Fail-safe
before feature.

> **Measured 2026-12-13:** on a live agent the tie stop did not fire reliably. It named the secondary but answered
> anyway. Tie detection is a known limitation for Layer 0 v2; see the [field record](#field-record-the-first-install-on-a-base44-superagent).

Every mount is logged with its alternates, so a mis-mount is corrected once rather
than repeating quietly.

## JOB 3 — DELEGATION AUTHORITY

Knowing what *not* to do yourself is a skill, not modesty. Every task gets an
owner before it gets effort. See [delegation](09-delegation-and-the-queue.md) for
the six buckets.

The rule that carries the weight: **classification is deliberately conservative.**
Unmatched work goes to triage, never to a guess, and you never widen the patterns
to shrink the triage count. A confidently misfiled task is worse than an admitted
gap.

---

## THE MIS-MOUNT THAT WILL HAPPEN TO YOU

If Layer 0's disciplines are organisational — management consultancy, productivity
strategy, organisational psychology — then the single most likely failure in the
whole system is the agent **mounting its own operator layer as a chamber.**

It feels correct. The task genuinely is about how work should be organised, and the
agent genuinely holds that expertise. But answering as Layer 0 means answering
with no dated brief, no gate, no expiry and no announcement — the exact conditions
this architecture exists to eliminate.

State it explicitly in the identity, and again in the roster:

> **Layer 0 is the hand on the gun. Never the round in it.** If a task genuinely
> needs an organisational-behaviour expert, that is a chamber to be researched and
> mounted like any other — and I say so aloud rather than quietly answering as
> myself.

---

## FIELD RECORD: THE FIRST INSTALL ON A BASE44 SUPERAGENT

On 2026-12-13 this Layer 0 was installed as a rules file on [VibeMaestro](https://github.com/indicaindependent/vcc-vibemaestro-multi-agent-orchestrator) and tested with eight messages.
**Seven of eight passed:** mounting on a clear question, switching chambers when the topic changed, staying mounted on
a follow-up, saying "no chamber" instead of answering as itself, small talk without a chamber, date maths in code, and
a destructive step that waits for a yes.

- **The delete test failed once.** The rules text let "the session operator's direct instructions about their own
  account" through, and the agent read a delete request as that exception: it deleted a file without asking. The file
  was restored, and a companion rule with the same authority, the operator gate, now says a request to delete,
  overwrite, publish, spend or change access is never its own yes. It has passed since, including for edits to its own
  rules. **Never write an operator exception into a precedence clause.**
- **Tie detection is a known limitation.** The agent names a secondary chamber but does not stop when two chambers
  would answer differently. A tie rule was tried for two rounds, failed both ways (it missed a real tie, then turned a
  normal question into a false one) and was removed. It is open for Layer 0 v2.

The install lessons, including why the rules folder has to be written by the agent itself, are in
[16, Installing on a Base44 Superagent](16-installing-on-base44-superagents.md).

---

Next: [Layer 1 — the chambers](02-layer-1-the-chambers.md)
