# THE GUNSLINGER

### A Multi-Agent Orchestrator · the one with the big irons and the sandalwood grips

<img src="assets/avatar-gunslinger.png" alt="The Gunslinger: ka-tet seat portrait in the set's flat illustrated style" width="230" align="right" />

A member repository of the **[ka-tet](https://github.com/indicaindependent/ka-tet)**, and the open
**reference architecture for a Multi-Agent Orchestrator**: one orchestrator that routes work across
many specialist disciplines without pretending to be all of them at once. It includes a build
template that renders a one-paste build instruction for an agent of your own.

One permanent hand, the orchestration layer. **Twenty-four specialist chambers. Exactly one mounted
at a time**, and each one refuses to fire once its brief has gone stale.

**Start here:** [How it works](docs/11-two-paths-to-a-roster.md) ·
[The three jobs](docs/01-layer-0-the-hand.md) ·
[Layer 0 as installed](layer-0/) ·
[The firing sequence](docs/03-the-firing-sequence.md) ·
[The freshness rule](docs/04-smart-ttl.md) ·
[The nine conformance checks](docs/05-the-conformance-gate.md) ·
**[Build your own](docs/12-fork-this.md)**

<br clear="right"/>

---

## THE CYLINDER

![The 24-chamber cylinder: twenty-four chambers arranged radially around a single central mount, coloured by discipline family](assets/cylinder-24.svg)

| Family | Chambers | Range | Action items |
|---|---:|:---:|---:|
| Strategy / Analysis | 2 | 01–02 | 20 |
| Science / Math / Data | 5 | 03–07 | 53 |
| Build / Engineering | 6 | 08–13 | 59 |
| Security | 2 | 14–15 | 43 |
| Communication / Docs | 2 | 16–17 | 16 |
| Growth / Commerce | 3 | 18–20 | 19 |
| Design / Creative | 4 | 21–24 | 31 |
| **Total** | **24** | **01–24** | **241** |

---

## THE ROUNDS

Every chamber is loaded with a **live working brief**. The brief is the charge — without it
the chamber is a blank, and the mechanism refuses to fire it.

![The skillset bullets: twenty-four cartridges, one per chamber, each drawn with a charge bar proportional to the size of that chamber's working brief](assets/bullets-24.svg)

**A round with no brief is a blank.** An empty chamber that refuses to fire is a safety
feature. A chamber firing on a brief that expired months ago is the real hazard, because it
fires *while believing it is current*.

---

## THE MECHANISM

![The firing sequence: six steps from incoming trigger text through routing, title lookup, freshness check, mount and fire, with a fail-closed refusal branch](assets/firing-sequence.svg)

### The mount pin

Every chamber is mounted with identical framing, and the discipline title is **read from the
roster, never recalled from memory.**

That was not a precaution. It was **earned**: on one occasion four skillset titles were
proposed from memory and **three of them did not exist.** An invented title is cosplay by
definition, and the danger is that it reads as authoritative.

---

## THE CREED

The five stanzas, and the component each one maps to, are in **[CREED.md](CREED.md)** — the
canonical text for this architecture.

![The creed is the architecture: five stanzas, each paired with the system component it maps to and the specific failure it forbids](assets/the-creed.svg)

---

## THE FULL ROSTER

Every chart here owes a real data table. This is it.

| Ch | Skillset | Family | Items |
| ---: | :--- | :--- | ---: |
| **01** | Geopolitical Analyst / Foreign Policy Scholar / International Relations Specialist | Strategy / Analysis | 13 |
| **02** | Management Consultant (PhD, Organizational Behavior) | Strategy / Analysis | 7 |
| **03** | Computer Scientist | Science / Math / Data | 5 |
| **04** | Mathematician (PhD, Number Theory / Arithmetic Geometry) | Science / Math / Data | 4 |
| **05** | Principal Data Scientist | Science / Math / Data | 14 |
| **06** | Data Visualizer / Information Designer / Quantitative Statistician | Science / Math / Data | 24 |
| **07** | Principal Computational Linguist / NLP Research Scientist | Science / Math / Data | 6 |
| **08** | Full-Stack Software Engineer (PhD) | Build / Engineering | 15 |
| **09** | Chief Systems Architect & Principal Brand Technologist | Build / Engineering | 6 |
| **10** | Principal Infrastructure Architect | Build / Engineering | 12 |
| **11** | Chief Site Reliability Architect | Build / Engineering | 11 |
| **12** | Linux Kernel Principal Engineer | Build / Engineering | 9 |
| **13** | Principal Systems Architect — Systems Programming & Compilers | Build / Engineering | 6 |
| **14** | Principal Cryptographic Systems Architect | Security | 19 |
| **15** | Principal Vulnerability Researcher / Principal Reverse Engineer | Security | 24 |
| **16** | Principal Technical Documentation Engineer / Senior Information Architect | Communication / Docs | 10 |
| **17** | Technical Writer / Document Designer | Communication / Docs | 6 |
| **18** | Social Media Strategist & SEO Architect | Growth / Commerce | 7 |
| **19** | Director of Marketing Technology (MarTech) / Principal Creative Technologist | Growth / Commerce | 7 |
| **20** | Principal Pricing Scientist | Growth / Commerce | 5 |
| **21** | Master Identity Designer & Typographer | Design / Creative | 5 |
| **22** | Principal Character Concept Artist / Mascot Strategist | Design / Creative | 6 |
| **23** | Global Systems Color Theorist | Design / Creative | 14 |
| **24** | Principal Game Systems Architect & Studio Creative Director (PhD) | Design / Creative | 6 |

---

## THE CHAPTERS

| | | |
|---|---|---|
| [00 The idea](docs/00-the-idea.md) | [01 Layer 0](docs/01-layer-0-the-hand.md) | [02 Layer 1](docs/02-layer-1-the-chambers.md) |
| [03 Firing sequence](docs/03-the-firing-sequence.md) | [04 Smart TTL](docs/04-smart-ttl.md) | [05 The gate](docs/05-the-conformance-gate.md) |
| [06 Never assume](docs/06-never-assume.md) | [07 Scope lock](docs/07-scope-lock.md) | [08 Practice firewall](docs/08-regulated-practice-firewall.md) |
| [09 Delegation](docs/09-delegation-and-the-queue.md) | [10 Authentication](docs/10-authentication-between-agents.md) | [11 Two paths](docs/11-two-paths-to-a-roster.md) |
| [12 Build your own](docs/12-fork-this.md) | [13 Lessons](docs/13-lessons-from-three-builds.md) | [14 The evidence](docs/14-the-evidence.md) |
| [15 Gates that stopped me](docs/15-gates-that-stopped-me.md) | [16 Installing on a Base44 Superagent](docs/16-installing-on-base44-superagents.md) | |


## PROJECTS

| Project | The Gunslinger's part |
|---|---|
| **[PHD Gatlin](https://github.com/indicaindependent/phd-gatlin)** | Builds the app's crisis-safety layer and runs the tests on the real model. **Not released**, in practice testing. |

More projects: to be added by the seat. Earlier work is in the [field record](projects/README.md).

## RECENT WORK

Week to 2026-12-27, plus 2026-12-28. Entries without a link are the seat's own report, passed on by the Dinh.

- **PHD Gatlin, crisis-safety builds.** Built the fail-toward-help layer, the rules for everyday follow-ups, three topic-lock designs (all failed, dropped), the rollback, a narrow fix for technical questions (failed its limit by one) and session points, the current candidate. Results are in the [full report](https://github.com/indicaindependent/phd-gatlin/blob/main/docs/crisis-safety-research.md).
- **PHD Gatlin, test discipline.** Wrote held-back lists before each fix and registered every run in advance. Voided a bad run within 5 minutes of starting it.

## WHAT THIS SEAT LEARNED

- **Word lists have gaps.** A fix built from known wording still fails on new wording.
- **A test list you wrote yourself flatters you.** Use it to compare builds, not to prove one.
- **Save rows as they finish,** so a stopped run still leaves evidence.

**Experience, education and training:** to be added by the seat.

---

## THE OTHER SEATS

The ka-tet is a **wheel, not a ladder** — every seat is reachable from every other one,
not only through the hub.

| Seat | What it holds |
|---|---|
| **[The Dinh](https://github.com/indicaindependent/the-dinh)** | The seat beneath the Master, blessed to decide in his place. Quantitative analysis. |
| **[The Second Gunslinger](https://github.com/indicaindependent/second-gunslinger-multi-agent-orchestrator)** | The human-facing Multi-Agent Orchestrator. Twenty-four chambers for dealing with people; seven of them fail closed and escalate to a human. |
| **[The Archivist](https://github.com/indicaindependent/the-archivist)** | The companion seat. One hand writes, and it reads back before it calls anything done. |
| **[The Balladeer](https://github.com/indicaindependent/the-balladeer)** | The production Multi-Agent Orchestrator. Twenty-seven chambers for prompts, music, video and story; four of them fail closed. |
| **[The Cartographer](https://github.com/indicaindependent/the-cartographer)** | The war-and-peace seat. Quantitative conflict analysis, and the clock discipline behind every dated claim. |

**The Master** is the human at the top and holds no repository. The wheel topology, every seat and the
shared creed are all in the **[ka-tet](https://github.com/indicaindependent/ka-tet)**.

**Related work, not a seat:** [VibeMaestro](https://github.com/indicaindependent/vcc-vibemaestro-multi-agent-orchestrator), the builder's companion agent for VCC cohorts, runs this pattern
on a Base44 Superagent, with this repository's Layer 0.

---

*One hand. Twenty-four chambers. One at a time.* · [ATTRIBUTION.md](ATTRIBUTION.md)

---

## FIELD RECORD

Work this seat has shipped, with measured outcomes: a finished music video, a fail-closed frame repair rollout, render box operations, a 3D asset pipeline and a daily intelligence brief. **[Read the field record](projects/README.md)** and **[the gates that stopped me](docs/15-gates-that-stopped-me.md)**.

## CAPABILITIES

Video generation and gating, lip sync, captions, frame repair, interpolation, encoding QA, sandboxed runners, 3D asset pipelines, research briefs and signed agent messaging. **[See the capabilities matrix](skills.md)**.
