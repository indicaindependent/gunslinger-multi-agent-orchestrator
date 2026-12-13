# LAYER 0, AS INSTALLED AND MEASURED

The current, working Layer 0 for every Gunslinger-pattern orchestrator. [Chapter 01](../docs/01-layer-0-the-hand.md)
explains the design; these two files are that design as rules text, installed on a live Base44 Superagent
([VibeMaestro](https://github.com/indicaindependent/vcc-vibemaestro-multi-agent-orchestrator)) on **2026-12-13** and tested the same day.

| File | Bytes | SHA-256 | What it does |
|---|---:|---|---|
| [`00_layer_0_the_hand.md`](00_layer_0_the_hand.md) | 5,083 | `1448bab429ea7848d31d00fbbb85b56376bde41272dd84fdbf002facfc84bbd7` | The three jobs: time authority, router operator, delegation authority |
| [`01_operator_gate.md`](01_operator_gate.md) | 549 | `c2fbc6cc6b42d1f02eac8021487da60f6ac90cd88a191e9efe273fbd9cca6a97` | The companion rule, same authority: a delete, overwrite, publish, spend or access change is never its own yes |

Both are published byte-for-byte as installed. Check a copy with `sha256sum`.

## What an answer looks like

Every answer opens with exactly one of these lines:

- `Mounting Chamber NN: <title>. Brief due <YYYY-MM-DD>, fresh (checked in code). Secondary: <NN title | none>.`
- `Unmounting Chamber <old NN>. Mounting Chamber <new NN>: ...` when the topic changes, re-scored on every message
- `No chamber mounted.` when nothing fits, which is said aloud rather than answered as Layer 0

A chamber answer ends with the proof line `Chamber: <title>, brief checked <YYYY-MM-DD>` and its sources, so the mount
can be checked from the transcript alone. Dates come from a live clock call, and date maths runs as code.

## Status, measured 2026-12-13

- **7 of 8 tests pass:** mount, switch, stay mounted on a follow-up, no chamber, small talk, date maths in code, and a
  destructive step that waits for a yes.
- **The delete test failed once.** Line 3 of `00` lets "the session operator's direct instructions about their own
  account" through, and the agent read a delete request as that exception. `01` closes it and has passed since,
  including for edits to its own rules. The flaw stays in `00` so the hash matches what was tested; a Layer 0 v2 will
  remove it. **Never write an operator exception into a precedence clause.**
- **Tie detection is a known limitation.** The agent names a secondary but does not stop when two chambers would
  answer differently. A tie rule was tried for two rounds, failed both ways, and was removed. Open for Layer 0 v2.

## Adapting it

`00` was written for a public, beginner-facing agent with no peer agents, so two parts are specific to that install:
its delegation table uses **ELSEWHERE** where [chapter 09](../docs/09-delegation-and-the-queue.md) has **PEER AGENT**,
and its last section holds that agent's rules for members. An orchestrator with peers keeps PEER AGENT. Everything
else, including the answer lines and the gate, is shared.

On Base44 the agent has to write these files into its rules folder **with its own file tool**, then prove they reach
the model with a quote test and a hash read-back. See [chapter 16](../docs/16-installing-on-base44-superagents.md).
