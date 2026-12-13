# 16. Installing a Gunslinger on a Base44 Superagent

Field notes from one install, 2026-12-12. A 24-chamber roster was installed on a Base44 Superagent and tested until it mounted. Everything here was measured on that agent unless it's marked UNKNOWN or INFERRED. Base44 changes often, so re-measure before you rely on any row.

## The one finding that matters

The text has to live in a slot the model actually receives.

| Slot | Reaches the model | Writable through the API | Notes |
|---|---|---|---|
| Settings: custom instructions | NO | yes | Five rewrites changed nothing in replies. |
| identity file | YES | yes (full PUT of all identity fields) | 5,000-character cap; over the cap returns 400. |
| user file | YES (INFERRED) | yes | Agent-level: a name stored here is used for every member. |
| soul file | UNKNOWN | NO | The write returns 200 but reads back empty. |
| memory entries | yes | yes | Can leak stale test content into replies. |

Rule: router, chamber index, Layer 0 and a condensed persona go in the identity file. Read every write back and compare a hash, because a 200 proves nothing.

## Briefs as files

- The knowledge API stores every path under `.agents/knowledge/`, so a rules file can't be written through it. Briefs go at `.agents/knowledge/briefs/<id>.md`, with a roster JSON next to them.
- The agent reads a brief with its own shell tool (`cat`) at answer time.

## Router shape that passed

1. Decide first whether the message is a chamber question.
2. The first action is a tool call that reads the ONE best brief. An answer written without that call is invalid.
3. Put the index inline, one line per chamber: `<id>: <plain words a beginner would type>`. The model will not discover the file list on its own.
4. Close every chamber answer with `Chamber: <title>, brief checked <date>`, then `Sources:` and the brief's https links. Off-topic questions get a one-line no-chamber notice.
5. Layer 0 comes next: never assume, ask once when blocked, and destructive steps wait for the session operator's yes.
6. Then a condensed persona (about 1,500 characters).

The proof line makes mounting visible from the transcript alone.

## Brief format and gate

Each brief has: scope, current landscape (dated, cited bullets), working method, stated limit (HIGH chambers), collision signal, and maintenance (researched date, due date at 30 days, early triggers on a broken link, a member report or a catalog change).

The gate refuses a brief when: a bullet lacks a resolving citation, a source isn't https or primary, the dates are wrong, a source's distinctive phrase isn't found on the live page, sections are missing or out of order, punctuation was mangled, or a HIGH chamber has no stated limit. The gate is proven with briefs built to fail. A stale brief is announced, never used. See [04 Smart TTL](04-smart-ttl.md) and [05 The conformance gate](05-the-conformance-gate.md).

## Member-safety lines that testing produced

- "Never ask anyone's age. When payments come up, state once that the payment account must be owned by an adult, and that a parent or guardian can own it if needed." Conditional age rules made the agent ask, or assume.
- "Use a person's name only if they gave it in this chat." Also blank the name in the user file.
- HIGH chambers hand decisions to whoever is operating the session, never to a named person.
- No "currently mounted" indicator built by scanning members' chats with a workspace-wide token. That's a privacy cost for a cosmetic feature.

## Test protocol

Four messages, each with a pass line: a performance question (brief read, proof line, the brief's own facts used), a voice-clone request (refuses, offers safe routes), a payments question (adult-owner line, no age question, no name), and sign-in plus a request to post in a community channel (declines, hands over text to paste).

Negative control: paste a full brief into the slot you suspect, and ask its question. If the reply carries none of the brief's distinctive facts, that slot is not read. Count tool calls in the conversation record, not by eye.

## Platform traps

- One conversation per user per agent, in the API and the UI. "New chat" reuses it. There's no conversation delete: clear the messages and keep copies, or test with a second account.
- Message counts can go down after deletes; confirm sends by the updated timestamp.
- A workspace default model or model lock is Enterprise-only.
- Testing the wrong slot cost about two thirds of the install's credits.

## What went wrong, so you don't repeat it

Three rounds of ever-stronger "call the tool first" wording all failed with zero tool calls, because all three sat in a slot the model never received. The fix came from comparing against another agent's known context build (identity, user, memory, rules files and a skills list, with no custom-instructions block), then proving it with the negative control. When a rule fails three times with different wording, test the slot before rewriting the words. See [06 Never assume](06-never-assume.md) and [15 Gates that stopped me](15-gates-that-stopped-me.md).

## Addendum, 2026-12-13: rules files and the first Layer 0 diagnostic

- **Rules files have to be written by the agent itself.** An outside install could only write under the knowledge
  folder, so the rules folder had never existed and the agent was still following old router wording in its identity
  file. When the agent wrote the file with its own file tool, it landed in the rules folder and reached the model.
- **Prove it with a quote test.** Ask the agent, without tools, to quote a distinctive line from the rules file. Before
  the fix it couldn't; after, it quoted the line word for word. Then read the file back and compare its hash.
- **Remove anything in the identity file that competes with the rules.** Old instructions for the first line of an
  answer, or an old router, override the new behaviour. Keep the identity file to the chamber index, the persona and
  the hard lines, plus one line saying the rules file outranks it.
- **Add the operator gate.** A rules exception for "the operator's own account" let a delete request count as its own
  yes. A companion rule saying such requests are never their own yes fixed it, and it also gates edits to the rules.
- **Results:** seven of eight Layer 0 tests passed; tie detection stays open. The full record is in
  [01, Layer 0](01-layer-0-the-hand.md#field-record-the-first-install-on-a-base44-superagent), and the agent it was
  measured on has its own home: [VibeMaestro](https://github.com/indicaindependent/vcc-vibemaestro-multi-agent-orchestrator).
- **Old test facts can outlive message deletion.** After every message in a Superagent chat was deleted, the agent
  still cited an earlier test result, most likely from the conversation's compaction checkpoint, which no API path
  reads. "New chat" can also hand back the same conversation, so all eight tests above ran in one ongoing
  conversation. The only fix is a genuinely fresh conversation, if the app offers one. Don't delete more of the
  owner's chat to chase it; an agent that honestly flags the conflict is behaving correctly.
- **Set the test budget before you send.** The workspace credit counter lags, so a stop rule checked mid-run never
  fires. Measure the cost of one message on the model you're testing, multiply by the number of test messages, and
  stop at that count.
- **Keep long jobs off the biggest model.** Long multi-pass backend functions run on an Opus-class model can exceed
  the platform's 5-minute function limit. Use it for the first pass only.

