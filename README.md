# GTM Engineering Playbook

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Built with Claude Code](https://img.shields.io/badge/built%20with-Claude%20Code-d97757)](https://claude.com/claude-code)

> A field manual for building software around how a company actually sells: twelve chapters on running a modern, AI-assisted go-to-market motion, from the operating principles down to the agent architecture that executes them.

**Status: a frozen snapshot (2026-06-28). Published to be read and cited, not maintained.** Roughly 129,000 words across twelve chapters.

## 💡 Why it exists

Most writing on AI go-to-market is sold by people who also sell the tooling, so near-unanimity in the field is usually one well-resourced ecosystem agreeing with itself rather than independent confirmation. This book is an attempt to write the honest version: to separate the claims that hold up from the ones that are vendor-sourced, to state the mechanism behind each rule, and to grade its own evidence as it goes. Its core bet is stated in the first chapter and recurs throughout: automation amplifies a sales motion that already works, and cannot invent one that does not. Everything else follows from holding that line.

It is written for two readers at once. A person reads it to learn the discipline. An agent ingests it to answer questions about how a particular stage of the motion should be built. The repository is structured so both can find what they need (see [AGENTS.md](AGENTS.md) for the agent's entry point).

## 📦 What you bring / what you get

| You bring | You get |
|---|---|
| A question about a stage of the GTM motion, or an afternoon to read | Twelve chapters (~129,000 words) in reading order, evidence graded inline, readable by a person and by an agent alike |

## 🧾 A sample of the writing

From Chapter 1, §1.0 (The Multiplier Principle), verbatim:

> The single most load-bearing idea in this entire field is also the one most often ignored in practice. **Automation amplifies a sales motion that already works. It does not invent one that does not.**
>
> A working motion has a few definite parts: a known group of buyers, a message that has been tested on them and produces some response, a channel that reaches them, and enough measurement that you can tell a good week from a bad one. When those parts exist, AI and orchestration let you run the motion at a scale, or a depth, that a human team could not afford.

## 📖 What's inside

Read Chapter 1 first; it sets the principles every later chapter applies, and the funnel chapters make sense only against them. After that, read in order or sample by stage, since each chapter names where it connects to the others. An agent should read [AGENTS.md](AGENTS.md), then load only the single chapter a question concerns rather than the whole book.

| # | Chapter | What it covers |
|---|---------|----------------|
| 1 | [Foundations and Operating Principles](chapters/01-foundations.md) | The cross-cutting principles that grade every later chapter. |
| 2 | [Strategy, Offer, and Positioning](chapters/02-strategy-offer-positioning.md) | What to sell and how to frame it before any outreach. |
| 3 | [Targeting and Market Selection](chapters/03-targeting-market-selection.md) | Building the list, because the list is the message. |
| 4 | [Account and Buyer Intelligence](chapters/04-account-buyer-intelligence.md) | The research that changes what you say, and nothing more. |
| 5 | [Messaging and Outreach Craft](chapters/05-messaging-outreach-craft.md) | What a cold message should say, and what the data rewards. |
| 6 | [Channels, Sequencing, and Deliverability](chapters/06-channels-sequencing-deliverability.md) | Reaching the inbox and the feed without burning either. |
| 7 | [Outbound Plays and Motions](chapters/07-outbound-plays-motions.md) | The repeatable motions, composed from the earlier parts. |
| 8 | [Conversion, Pipeline, and Measurement](chapters/08-conversion-pipeline-measurement.md) | The funnel math and the metrics that are not vanity. |
| 9 | [Content, Authorship, and Demand Creation](chapters/09-content-authorship-demand.md) | The inbound bridge that feeds the outbound motion. |
| 10 | [GTM Engineering and Architecture](chapters/10-gtm-engineering-architecture.md) | Wiring the motion into agents and systems that hold up. |
| 11 | [Tooling Landscape and Build-versus-Buy](chapters/11-tooling-landscape-build-vs-buy.md) | A per-layer decision, not one platform bet. |
| 12 | [The State and Future of GTM Engineering](chapters/12-state-future-gtm-engineering.md) | Where the discipline is and where it is heading. |

## 🏗️ How it was made

This is a synthesis, and it says so plainly. It was built from a large body of published research, practitioner writing, and AI-lab engineering posts, cross-read against go-to-market operating experience, then edited to a single house style. The operating judgment in Chapter 1 is first-hand, drawn from running the motion; the stage-by-stage mechanics are synthesized from the cross-read sources and graded as such. Where a number is vendor-sourced or rests on a single origin, the chapter says so and treats the direction as more trustworthy than the figure. The aim was a playbook that states its reasoning and grades its own evidence, not a collection of confident claims. The worked examples are anonymized on purpose: the durable lesson is the pattern, not the brand name.

## 🧠 Design decisions

| Decision | Why | What it costs |
|----------|-----|---------------|
| Anonymized worked examples | Keeps the focus on the transferable pattern and avoids implying endorsements. | Less name-drop credibility than a branded case study. |
| Evidence graded inline, not in footnotes | The reliability of a claim is part of the claim, so it belongs in the sentence. | Heavier prose than a clean assertion. |
| Twelve chapters, no appendices or supplements | The book is the argument; the research scaffolding stays private. | A reader who wants the raw sources cannot follow them here. |
| Published CC BY 4.0 | Maximizes reach and citation; the work earns its keep by being read. | Others may reuse and adapt it, including commercially, with attribution. |

## 🚫 Limitations and non-goals

- The evidence base leans on vendor and practitioner sources, which the book flags throughout; treat magnitudes as directional.
- It is a snapshot of a fast-moving field as of mid-2026. Named tools will shift; the assembly patterns are the durable part.
- It is not a tool, a course, or a consulting offer. It is a book.
- It does not cover enterprise field sales, paid-media performance marketing, or product-led growth except where they touch the outbound motion.

## ❓ FAQ

**Is this generated by a model?** It is a synthesis edited to a deliberate standard, not bulk model output. The prose is held to an anti-AI-writing rule (stated tells removed, certainty calibrated to evidence) and checked mechanically for them.

**Why no sources cited inline?** The reliability caveats are inline; the full source corpus is research scaffolding kept private. The claims are written so the mechanism is checkable on its own terms.

**Can I quote it?** Yes, with attribution, under CC BY 4.0.

## 🗂️ Repository structure

```
gtm-engineering-playbook/
├── README.md            what this is, what it proves, how to read (this file)
├── AGENTS.md            agent entry: how to ingest and answer questions about the book
├── CLAUDE.md            Claude Code adapter: a one-line import of AGENTS.md (cannot drift)
├── repo-manifest.json   machine-readable manifest: identity, maturity, type, entry points
├── LICENSE              CC BY 4.0
├── .gitignore           OS cruft and editor files
└── chapters/            the twelve chapters, in reading order
```

## 📄 License

Copyright 2026 David Nguyen. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may share and adapt the work, including commercially, with attribution.
