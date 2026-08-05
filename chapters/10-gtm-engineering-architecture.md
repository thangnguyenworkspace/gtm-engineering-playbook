---
title: "Chapter 10: GTM Engineering and Architecture"
audience: both
summary: "How the machine is built, for when a question concerns GTM engineering architecture."
contents:
  - "buy-the-commodity-build-the-context"
  - "the coding-agent substrate"
  - "MCP as a primitive with its human gate"
  - "the context-OS as moat asset"
  - "file-based state"
  - "agent role-splits"
  - "open and closed agents"
  - "hooks versus instructions and the send-gate"
  - "the eval and glass-box quality layer"
  - "the primitive/skill/play library grammar"
  - "the write-back loop"
  - "per-layer build-versus-buy"
tier: 1
status: stable
last_updated: 2026-06-28
tags: [gtm, playbook, gtm-engineering, architecture, context-os, evals, build-vs-buy]
---

# Chapter 10: GTM Engineering and Architecture

Earlier chapters described what a go-to-market motion has to do: choose accounts, learn about them, write to them, deliver the message, handle the reply, measure the outcome. This chapter is about the machine that does those things. It covers how you actually build a GTM system out of an AI agent, the tools it calls, and the files it reads, and how you keep that system honest enough to put in front of real prospects.

The central question of the discipline is not which tool to use. It is what to build versus what to rent, and how to wire the two together so the result is reliable. Most of what follows is an answer to that question. The tool market, meaning which vendors exist in each category, what they cost, and how their pricing models work, belongs to Chapter 11; here we treat tools as interchangeable parts and concentrate on the architecture that arranges them. Where a specific vendor appears below, it appears as an example of a class, not as a recommendation.

**The executive summary.** This chapter is the machine: how you build a reliable GTM system out of an agent, the tools it calls, and the files it reads. Eight ideas carry it, and they compose from the bottom up, a substrate underneath, a moat of context and orchestration on top of it, and a set of gates that keep the whole thing honest:

| Idea | The one-line version |
|---|---|
| 🏗️ **The Thesis** | Buy the commodity execution layer, build the context and orchestration layer, because only the built layer compounds. |
| 🤖 **The Substrate** | A command-line coding agent in a project folder, writing its own integration code rather than leaning on pre-built connectors. |
| 🧠 **The Context-OS** | A versioned, machine-readable store of your judgment that every skill reads first; the single most defensible thing you build. |
| 💾 **File-Based State** | Durable run progress lives on disk, so a crash resumes instead of re-paying, and where there is an event stream the append-only log is the source of truth. |
| 🧩 **Orchestration** | Split the work into scoped agents, keep open exploratory work separate from closed scheduled work, and put code where checkable and models where fuzzy. |
| 🚧 **The Gates** | A hook is a hard deterministic gate and an instruction is only a suggestion, so the send, the grounding check, and the eval layer are hooks. |
| 🔁 **Compounding** | Compose primitives into skills into plays, and close the write-back loop so every outcome feeds the next batch. |
| ⚖️ **Build vs Buy** | A per-layer question settled by who owns the failures: build the judgment layer, buy the data and the send. |

> ⚠️ **A warning about the evidence before we start.** Much of the published material on GTM architecture comes from people who sell GTM tooling, and a large share of the loudest practitioner voices belong to a single commercial ecosystem. That does not make their architecture wrong, but it means near-unanimity should be read as one well-resourced school agreeing with itself, not as independent confirmation. Chapter 1 develops that evidence discipline as a principle; what matters here is that the parts of this chapter which hold up best are the ones where the AI labs, writing about their own engineering with no GTM product to sell, and the practitioners independently arrive at the same place. Those convergences are flagged as they come up, and they are not evenly distributed: some architectural claims rest on genuine cross-validation, and others rest mostly on the ecosystem repeating itself.

## 1.0 The Architecture Thesis: Buy the Commodity, Build the Context and Orchestration

The single most repeated and most cross-validated finding in the whole field is a division of labor. The parts of a GTM system that everyone can buy off the shelf are not where your advantage lives. The parts you assemble yourself, around your own knowledge and your own judgment, are.

Put plainly: buy the commodity execution layer, build the context and orchestration layer. The things to buy are the ones that are thin, swappable, and price-competitive: contact data, the email sender, the CRM, deliverability infrastructure, enrichment lookups. The things to build are the ones that compound and that nobody can sell you because they are specific to your business: a machine-readable store of who you sell to and why, the logic that decides which account matters and what to say to it, and the checks that keep the output from embarrassing you.

The reason this holds is that the model itself is now a commodity. Every competitor can call the same frontier model with the same prompt and get roughly the same average answer. What differs between them is the context they feed it.

> 💡 **The compounding-data test.** Jordan Crawford's question is worth keeping as a standing filter: what data compounds with every customer such that even a smarter model could not replace your product? If the answer is none, you are renting your whole advantage. The model is a commodity every competitor can call, so the context you feed it is the only part that is yours, which is why a limited agent that knows your business cold beats a brilliant one that knows nothing about it. Raw intelligence without context is just confident guessing.

This is worth holding next to a tempting alternative that the evidence rejects.

> ⚠️ **Just because you can vibe-code a CRM does not mean you should.** It is now technically easy to build your own CRM, sequencer, or data layer, and the discipline says do not. A custom-built CRM fails for reasons that have nothing to do with whether you can build it: nobody owns its maintenance, your team already knows the standard tools and not your homegrown one, and your other tools will not integrate with it. Custom code belongs in extending, customizing, and connecting the platforms you bought, not replacing them. Your context store is the blessed build-it-yourself layer; your CRM is not.

There is a friendly amendment to make here, because the buy-the-commodity rule can read as merely cost discipline. The deeper point is that the built layer is the actual product. The orchestration that connects your bought tools, reads your context, and applies your judgment is not plumbing between the interesting parts; it is the interesting part. The named failure mode, slop at scale, is exactly what you get when you run the execution tools without the built context layer: plausible-sounding, strategically incoherent output, produced faster than ever and worth less than nothing.

> 💭 **The fully-rented stack.** Picture an operator who buys a best-in-class sequencer, a top contact database, and a frontier model, wires them together with the vendor's default prompts, and sends ten thousand messages a week. Every competitor can assemble the exact same stack, feed it the same generic prompt, and get the same average output, so the machine produces plausible, strategically incoherent slop at impressive speed. Nothing in the stack encodes who this company sells to or why, which is exactly the part no vendor can sell, so the whole motion has no advantage to defend and the volume just burns the market faster.

```mermaid
flowchart TB
    CTX["CONTEXT / INTELLIGENCE (built, the moat)<br/>ICP · positioning · exclusions · voice ·<br/>signal weights, as versioned machine-readable files"]
    ORC["ORCHESTRATION (built)<br/>the agent loop that reads context and calls APIs,<br/>plus the eval / glass-box layer that watches it"]
    EXE["COMMODITY EXECUTION (bought)<br/>sender · contact data · CRM ·<br/>deliverability · enrichment"]
    CTX -->|"context flows down before any tool is called"| ORC
    ORC --> EXE
    EXE -->|"outcomes flow back up into context"| CTX
```
*The advantage lives in the top two layers; the bottom layer is interchangeable, and the arrow that closes outcomes back into context is what makes the system compound rather than merely run.*

### 1.1 The Senior Competency Bar: Taste Plus Systems Thinking

If the built layer is the advantage, the question becomes what kind of person builds it well, and the answer the field converges on is a two-axis one: taste plus systems thinking. Taste is the editorial and contextual judgment to know what is worth generating, what good output looks like, which account actually matters and why now. Systems thinking is the engineering discipline to compose tools into a reliable pipeline that does not silently break. The scarce operator has both. Generation has become free, so the scarce input is knowing what is worth generating, and that is a judgment problem, not a generation problem.

This matters for architecture because it tells you where to spend your effort. Engineering depth can increasingly be bought, borrowed from a coding agent, or commoditized. Judgment cannot. So the architecture you build should externalize and protect the judgment, putting it in files you own and version, and treat the engineering as the relatively cheap connective tissue around it.

> 🔑 **Section takeaway.** The model is a commodity, so the advantage lives in the two layers you build: a context store that encodes your judgment and the orchestration that applies it. Buy the thin, swappable execution tools, and spend your effort on the part that compounds and that no vendor can sell you, because raw generation is now free and the scarce inputs are taste, knowing what is worth generating, and the systems thinking to wire it together so it does not silently break.

## 2.0 The Agent Substrate

For most of this discipline's short history the orchestration layer meant a no-code or low-code tool: a spreadsheet-style enrichment surface, or a visual node canvas wiring API calls together. Those still work and still have a place. But the substrate that has become the credible default for an engineer-built GTM system is a command-line coding agent operating out of a project folder. The clearest single signal of this shift was a vendor renaming: what had been positioned as an interactive coding co-pilot was re-released as an agent software development kit, the same agent loop and tool set exposed as a library, with the vendor noting it had come to power almost all of its own major agent loops. When the people who build the agent harness start running their own production work on it, the improvised pattern has crystallized into architecture.

It helps to see the substrate as a small ladder of capability tiers, because the field's advice is consistent about which rung to stand on.

| Tier | What it is | Verdict |
|---|---|---|
| Saved-prompt templates | UI-native reusable prompts, no code | Reads as no-code; insufficient for production work |
| Coding agent / agent SDK | A command-line agent calling APIs from a project folder, with file-backed memory and tool integration | The credibility sweet spot; the target tier |
| Full multi-agent harness | Sub-agents, a database for memory, continuous-integration eval pipelines | Over-built for a solo operator; adds complexity before tests prove the need |

The lesson under the table is a general one about engineering discipline: default to the simplest path that works, and add the heavier machinery only when real load proves you need it. The AI labs say the same thing about agents in general: find the simplest solution possible and increase complexity only when needed, which might mean not building an agentic system at all. A full database-and-continuous-integration harness reads as scope a single operator cannot run and burns build budget that would be better spent on context and copy. Stand on the middle rung.

> 💭 **The harness nobody needed yet.** Imagine a solo operator who, before sending a single message, stands up sub-agents, a database for memory, and a continuous-integration eval pipeline, because that is what a real system is supposed to have. Weeks go into wiring the harness, the context store and the copy stay empty, and the machine still has nothing intelligent to say. The middle rung, a coding agent in a project folder with file-backed memory, would have shipped in days and could grow the heavier machinery later, only once real load proved it was needed.

A few properties of this substrate are load-bearing enough to name.

It runs the same way interactively and non-interactively. The same agent runtime you drive by hand in a session can run headless from a script, taking an allowed-tools list and emitting structured output. This headless mode is the hinge that turns an interactive helper into a repeatable production job: you develop a workflow by hand, then schedule it.

It is not a persistent daemon. The agent executes a task and exits. Anything that needs to run on a schedule, a daily signal pull or a weekly review, needs an external scheduler triggering the agent as a subprocess. This is a small fact with a large consequence for how you design: the agent does work in bounded runs, and durable state has to live outside the run, in files.

It connects to new data sources cheaply. In the most honest published end-to-end account, a new data provider was wired in by dropping an API key into an environment file and handing the agent a link to the provider's documentation. No official connector, no marketplace install, no setup flow. Adding a source costs roughly the time to read one documentation page. This is why the build-versus-buy line can sit where it does: integrating a bought tool is no longer the hard part.

This last property changes how the agent uses tools at all, and it is worth stating precisely because it inverts the obvious approach. The mature practice is not to lean on pre-built integrations for everything. Eric Nowoslawski reports using a tool's integration server only so the agent understands the shape of the provider's API, not to do the actual work through it; Michel Lieben describes the same move as feeding the agent your app's API documentation and letting it figure out the connection on its own. One operator stopped logging into a visual-workflow tool entirely for months, having moved to a coding agent that writes its own integration code.

> 💡 **The connector teaches; the agent writes the code.** The substrate is less an agent that calls connectors and more an agent that writes the connective software, with the connectors serving only as documentation for the API's shape. The integration is a teaching aid, and the durable artifact is the code the agent generates against the real API, which you then keep and version like any other part of the system.

```mermaid
flowchart LR
    DOC["Provider API docs<br/>(or an integration server<br/>used only to teach the API shape)"] --> AGENT["The coding agent<br/>reads the shape, writes real code"]
    AGENT --> CODE["Durable integration code<br/>(the artifact you keep and version)"]
    AGENT -.->|"the brittle exception"| SCRAPE["Browser-style scraping<br/>spot-check only, never primary enrichment:<br/>brittle and token-hungry"]
```
*The connector teaches the API and the agent writes the durable code; the one integration class that stays brittle is scraping, which belongs in spot-check skills rather than as a primary enrichment path.*

That brittleness caveat is the one boundary worth drawing on this pattern. Real APIs make durable, regenerable integration code; browser-style scraping does not. Scraping as a primary enrichment path is brittle and burns tokens, so the disciplined split is to put genuine enrichment behind a data API or MCP and reserve scraping for spot-checks where no clean source exists.

> 🔑 **Section takeaway.** The credible default substrate is a command-line coding agent in a project folder, driven interactively to develop a workflow and run headless to schedule it. Stand on the middle rung, a file-backed agent rather than a full multi-agent harness you cannot staff, and let the agent write its own integration code against real APIs, treating connectors as documentation and reserving brittle scraping for spot-checks. Adding a bought tool is no longer the hard part, which is exactly why the advantage has to live in the layers above it.

## 3.0 MCP as a Primitive, and the Human Gate Built Into It

The protocol that lets an AI application talk to external tools and data in a standard way deserves attention not just as plumbing but for a design choice baked into it. It is an open standard with a host-client-server shape: the AI application is the host, it instantiates one client per server it connects to, and servers run either locally or remotely. The standard defines three kinds of thing a server can expose: tools, which are functions the model can decide to call; resources, which are read-only data the application supplies; and prompts, which are templates the user invokes.

The detail that matters for GTM architecture is the trust-and-safety design. Tool calls are described as actions that may require user consent before they execute, and the protocol ships with approval dialogs, pre-approval settings, and activity logs as first-class mechanisms.

> 💡 **The human gate is in the protocol, not bolted on.** Tool calls are defined as actions that may require user consent, and the standard ships approval dialogs, pre-approval settings, and activity logs as first-class mechanisms. The human sitting between the model deciding to act and the action happening is part of the design, not a safety feature you add afterward. An architecture that strips that gate is fighting the grain of the substrate it is built on.

```mermaid
flowchart TB
    HOST["Host (the AI application)"] --> CLIENT["One client per server"]
    CLIENT --> SERVER["MCP server (local or remote)"]
    SERVER --> TOOLS["Tools<br/>functions the model may call"]
    SERVER --> RES["Resources<br/>read-only data supplied"]
    SERVER --> PROMPTS["Prompts<br/>user-invoked templates"]
    TOOLS --> GATE{"Consent gate<br/>(approval dialogs, pre-approval, logs)<br/>built into the protocol"}
    GATE -->|"approved"| ACT["The action executes"]
    GATE -->|"held"| STOP["The human decides"]
```
*The consent gate sits inside the protocol, not on top of it; an autonomous design that strips it is working against the substrate rather than with it.*

This connects to a broader and rapidly crystallizing idea: the surfaces an agent operates against are themselves being redesigned for agents. The argument, made most forcefully by Dharmesh Shah and others building the platforms GTM agents call into, is that every business tool now needs not just a good human experience but a good agentic experience, and that wrapping existing APIs in an integration server and calling it done is not enough. The destination is full parity between what a human can do in the interface and what an agent can do through code and integrations, so that agents can both run on the platform and run the platform. This is upstream context for the build-versus-buy decision rather than something you build, but it has a practical edge: when you choose what to buy, the quality of a tool's agentic interface, not just whether an API exists, is becoming a real selection criterion, because your whole system is an agent operating those interfaces. The buy-side treatment of that criterion belongs to Chapter 11.

> 🔑 **Section takeaway.** Treat MCP as the standard primitive for connecting an agent to tools and data, with its host-client-server shape exposing tools, resources, and prompts. Its load-bearing design choice is the consent gate built into the protocol, so the human in the loop is the grain of the substrate rather than an afterthought. As tools are redesigned for agents, the quality of a tool's agentic interface, not merely whether an API exists, becomes a real buy criterion, because your whole system is an agent operating those interfaces.

## 4.0 The Context-OS: The Moat Asset

The built layer's heart is a versioned, machine-readable store of your GTM knowledge that the agent reads before it does anything else. Call it the context-OS. Chapter 1 names it as the moat in principle; what belongs here is how it is built. It is the single most defensible thing you make, because it is the encoding of judgment that took years to acquire and that walks out the door when the person who holds it leaves. Captured as files, it becomes infrastructure that compounds.

> 💭 **The judgment that used to walk out the door.** Imagine the best rep on a team, the one who knows which accounts are worth chasing, which objections are fatal, and exactly how to frame the offer for a hospital versus a bank. When that person leaves, all of it leaves with them, and the next hire rebuilds it by trial and error over a year. The context-OS is that rep's judgment written down as files the agent reads before every action, so it stops being a person you can lose and becomes infrastructure that compounds.

What goes in it is consistent across every serious account of the pattern:

- **ICP definitions**, who you target, broken down by sub-vertical. Operators running this at scale carry dozens of sub-vertical breakdowns, not one blanket profile.
- **Value propositions**, per persona and per sub-vertical, not one generic pitch.
- **Exclusion rules**, the explicit do-not-target rules, which are as load-bearing as the inclusion rules.
- **Competitive opinions**, what your offering does that competitors do not.
- **Voice and tone**, encoded as rules, treated in detail in Chapter 5; here it is one component of the store rather than its own subject.
- **Signal weights and scoring weights**, which signals matter for this ICP and how much.
- **Outcome history**, response patterns, conversion rates, and what worked, fed back from real runs.

A few design principles separate a context-OS that works from a pile of notes.

**It is upstream of execution.** The agent reads the context before it calls any tool. That ordering is what makes the system a multiplier rather than a fancier prompt. The context is a substrate that every layer reads, not a parameter passed into one step.

> 💡 **Judgment is configuration, not capability.** The sharpest organizing rule in the field is to separate judgment from execution. The ICP, the positioning, and the signal and scoring weights are config that lives in the context store and gets read by the skills; they are not baked into the skill code. The execution, meaning research, enrichment, personalization, sequencing, and tracking, is the capability. This separation is what lets you change who you target without rewriting how you target.

**It is files in version control, not a notebook.** The pattern that won is plain files, markdown or structured data, tracked in a repository, abandoning a wiki-style notebook specifically for versioning and for being queryable by the agent. Code, not content, is the instinct: you want diffs, history, and the ability for the agent to read exactly the files it needs. Michel Lieben's compression of this is that your folder structure becomes your GTM brain. There is a quiet validation of the choice from an unexpected direction: exposing business context through a filesystem, rather than through retrieval-augmented generation or an integration server, is being explored by platform builders as the cleaner architecture, which is exactly the files-in-a-repo shape.

**Keep the core instruction file small, and let it cascade.** The single configuration file that holds the agent's standing rules, its priorities, its hard nevers, and pointers to where the rest of the context lives, must stay tight. A bloated instruction surface measurably degrades the model's ability to select the right tool. One operator's discipline is a rules file under sixty lines; the wider rule of thumb is to keep the core file under a few thousand tokens and push examples and detail into per-skill files that load only when needed. This is independently endorsed by the AI labs, who treat curated, lean context as the central lever and warn that an overloaded instruction surface hurts tool selection. The mechanism that makes this load-bearing rather than tidy is the cascade: Kieran Flanagan describes a shared set of foundation files, an audience profile, a creator style, a positioning map, a customer journey, that sit under every skill, where each skill auto-loads only the foundation files it needs, and updating one foundation file improves every skill that reads it. The framing that follows is that the orchestrator is the product and the skills are just the engine: you build context, rules, and reach, then compose skills rather than prompts. The skill that needs a file auto-loads only that file; fixing one file in the store raises the floor under every skill downstream of it.

**Separate the human-owned layer from the agent-maintained layer.** A clean store has two halves: a static foundation that only humans edit, meaning voice, positioning, audience definition, and banned words, and a dynamic layer the agent can grow over time, meaning compiled notes on what worked and cross-referenced records of outcomes. The hard rule on the static half is that humans never let an AI write the positioning, because if an AI writes your positioning you do not have positioning, you have the average of the model's training set. This is the same single-writer discipline that good systems apply to any shared source of truth.

```mermaid
flowchart TB
    subgraph STATIC["Static foundation (humans only write)"]
        VOICE["voice · positioning ·<br/>audience definition · banned words"]
    end
    subgraph DYNAMIC["Dynamic layer (the agent grows)"]
        NOTES["compiled what-worked notes ·<br/>cross-referenced outcome records"]
    end
    INGEST["/ingest<br/>routing table + human approval:<br/>nothing enters without sign-off"] --> DYNAMIC
    LINT["/lint<br/>periodic integrity pass:<br/>contradictions, stale claims,<br/>unsourced data, orphaned files"] --> DYNAMIC
    STATIC --> READS["Every skill reads from the store"]
    DYNAMIC --> READS
```
*The static half is protected by the rule that humans own positioning; the dynamic half grows safely only because a gated write on the way in and an integrity pass over the whole store keep it from rotting.*

> ⚠️ **An ungated, unlinted store rots, and a rotting store poisons everything downstream.** The two-layer split generalizes into a governance practice that per-output quality checks do not cover, with a write side and a read side. On the write side, a weekly ingest with a routing table and human approval lets nothing touch the store without sign-off, the single-writer and human-consent discipline applied to the dynamic layer. On the read side, the store accumulates contradictions, stale claims, unsourced assertions, and orphaned files as it grows, so a periodic integrity pass, a lint that catches those across files and sources every claim back to its origin document, is a distinct primitive from grading any single message. The store is a living system; skip either the gate or the lint and it quietly corrupts every skill that reads it.

There is a real tension to hold here rather than resolve, and it bears on where the store lives. For a solo operator, the operator is the team, so the agent's instance and the operator's workspace are the same place and there is no problem. But the moment the work is done for clients, a context store that lives only inside the builder's private agent instance recreates the dependency it was meant to remove. Jaleh Rezaei states the liability concretely: a coding-agent instance is never going to be a place a client's reps actually live, so the ABM templates and context locked inside it cannot be accessed or edited by the client's sales team, which she calls a huge disadvantage. The point is sharper than visibility: the operating surface itself is the wrong home for a team. The files-in-a-repo design, owned and versioned by the client, is the answer to the objection, but the objection is worth keeping in view because it decides where the store lives, not just what is in it. This is the artifact-locality tension Chapter 1 flags, and it does not resolve cleanly for the agency or multi-client case: there, each client gets its own isolated context, memory, and tools, because one agent carrying every client's data, every tool, and every permission loses the scoping that keeps the system safe and keeps one client's context from bleeding into another's.

> 🔑 **Section takeaway.** The context-OS is the moat: a versioned, machine-readable store of ICP, positioning, exclusions, voice, and signal weights that every skill reads before it acts. Build it as plain files in version control, keep the core instruction file lean and let foundation files cascade, separate the human-owned static layer from the agent-grown dynamic one, and govern the dynamic half with a gated ingest and a periodic lint. Where the work serves clients, the store lives in the client's own repository rather than inside your agent instance, or it recreates the very dependency it was meant to remove.

## 5.0 File-Based State: The Second Invariant

The context-OS holds durable knowledge. A second, separate kind of file holds the progress of a run, and getting this right is the difference between a system that survives interruption and one that does not.

> 💭 **The crash that bills you twice.** Picture an enrichment job halfway through a few thousand records when a rate limit kills the run. Without a record of what is already done, the restart begins at the top and re-enriches every record you already paid for, so the second attempt spends real money redoing finished work. With a handoff file written at every step, the restart skips straight to the unfinished records and the interruption costs nothing but time. The difference between those two outcomes is one small file.

Because the agent works in bounded runs and is not a persistent process, a long job has to externalize its progress to disk: a record of which records are enriched, which failed, and where the run currently is. Without it, a crash re-enriches records you already paid for, and crashes are not rare. In one honest teardown, four rate-limit interruptions stretched a structured workflow into a week-long project, and the thing that made resumption possible was a handoff file written at every step.

> 💡 **Cache, state, and a test gate, always together.** The invariant the field converges on is three things insisted on at once: a cache of what has been done, file-based state tracking the run's position, and an explicit test gate before any live run that spends money. The accuracy number any given provider claims is contested everywhere; this discipline is not.

This run-state file has a sibling pattern worth naming, because the same file-as-truth instinct produces it. Where a motion generates a stream of events, the durable form is an append-only log, and any status or summary is computed from that log rather than stored as its own source of truth. The conversion motion is the worked instance of this: its event ledger and the rule that the status column is a derived snapshot of the ledger, never the other way around, are owned by Chapter 8. What belongs here is the architectural shape behind it, that durable state lives in files, and where there is an event stream the append-only log is the source and every derived view is recomputed, which is the same single-writer discipline that keeps a shared record from tearing.

There is a cost reason for the test gate beyond resumability. Metered tools bill per action, and an agent acting at machine speed can run up a bill no human told it to stop accruing. The economic shift underneath this is real: an agent can perform the actions of a large team while occupying a single seat, which is precisely why several tool vendors moved from seat-based to usage-based pricing (the market trajectory is Chapter 11's). The architectural consequence is to score and shortlist before you pay to enrich, and to put a hard test gate, a diverse-sample dry run that proves the cache and the fallback work, in front of any full run.

> 📊 **Score before you pay.** One build cut a two-thousand-contact list to a four-hundred-contact shortlist with a free scoring script before spending a single paid enrichment credit, saving an estimated quarter of the credit budget. The free deterministic step justifies why a paid call is needed before the paid call ever runs.

```mermaid
flowchart LR
    RUN["A long run begins"] --> STATE["File-based state + cache<br/>(what is done, where we are)"]
    STATE --> CRASH{"Interrupted?"}
    CRASH -->|"yes"| RESUME["Resume from the handoff file,<br/>no re-paying for done work"]
    CRASH -->|"no"| GATE{"Test gate before<br/>any paid / live action"}
    GATE -->|"diverse-sample dry run passes"| LIVE["Run at full volume"]
    GATE -->|"fails"| FIX["Fix before spending"]
    SCORE["Free deterministic scoring<br/>shortlists before enrichment"] --> GATE
```
*Durable run state makes a crash recoverable rather than expensive, and the test gate plus a free scoring pass keep a machine-speed agent from spending money no human approved.*

Above a few thousand records, flat files start to strain and a lightweight local database earns its place. Below that, files are correct. This is the same defer-complexity rule from the substrate discussion: do not reach for the database until the record count proves you need it.

> 🔑 **Section takeaway.** Because the agent runs in bounded runs, durable state lives in files: a cache, a run-position record, and an explicit test gate before anything that spends money, so a crash resumes instead of re-paying. Where a motion generates events, the append-only log is the source of truth and every status is a derived snapshot. Score and shortlist with free deterministic code before paying to enrich, and do not reach for a database until the record count actually strains the files.

## 6.0 Agent Role-Splits and Orchestration

A single prompt asked to research, qualify, and write at once does all three poorly. The hard invariant the practitioner field arrives at, and which the AI labs' own multi-agent guidance echoes, is to split the work into separately scoped agents.

> 💭 **The agent that does everything and verifies nowhere.** Imagine one prompt told to research an account, qualify it, and write the message in a single pass. The research, the judgment call, and the copy all blur into one output, so when the message is wrong you cannot tell whether the research was thin, the qualification was off, or the writing missed. Split the same work into a researcher, a writer, and a reviewer, and each hands off a checkable artifact: the research against its sources, the draft against the rubric, the verdict against a spot-check. The split is what makes the work auditable at every seam.

The canonical split is researcher, writer, and quality reviewer. A researcher gathers account and signal context into a structured context file, reading dozens of pages without polluting the writer's working window. A writer drafts the message from that file. An optional read-only reviewer grades the draft against the rules in the context store before anything is sent. The mechanics matter: each sub-agent runs in its own fresh context, so the researcher's page-reading does not crowd out the writer's attention, and each is restricted to specific tools, so the researcher gets read-only data tools and only the writer gets file-write and send access. In the agent SDK this maps onto a sub-agent definition carrying a description, a system prompt, a tool allow-list, and an optional per-sub-agent model override, which lets a high-volume research sub-agent run on a cheaper model than the writer that needs taste.

```mermaid
flowchart LR
    ORCH["Orchestrator"] --> R["Researcher<br/>fresh context · read-only data tools<br/>(cheaper model)"]
    R --> CF["Structured context file"]
    CF --> W["Writer<br/>fresh context · file-write access<br/>(stronger model for taste)"]
    W --> DRAFT["Draft"]
    DRAFT --> REV["Reviewer (read-only)<br/>grades against the context-store rules"]
    REV --> CHECK{"Verifiable at each seam"}
```
*Each role runs in its own context with its own tool scope, which is what keeps the work checkable at every seam; a single do-everything agent produces output that cannot be cleanly verified anywhere.*

The reason the split is not optional is the bottleneck it addresses.

> 💡 **The bottleneck is verification, not generation.** The constraint on a GTM system is rarely the model's capacity to do work; it is the operator's capacity to verify it. As Eric Nowoslawski puts it, he feels bottlenecked only by what AI work he can verify, not by what the model can produce. Scoping each agent narrowly is what makes verification tractable, a researcher checked against sources, a writer against the rubric, a reviewer against a small human spot-check, which is why role-splitting holds as a mechanism independent of which ecosystem asserts it.

There is an orchestration refinement beyond the linear chain worth carrying. Jordan Crawford describes fanning out to parallel sub-agents and then treating patterns that appear independently across several of them as high-confidence findings, gated by a mandatory auditor that cross-checks for fabrication. Convergence across independent sub-agents becomes a confidence signal, and a dedicated grounding-auditor role guards against the failure mode that convergence alone would miss, which is several agents confidently agreeing on the same hallucination.

This connects to a sharp idea about how an agent's loop is supervised, drawn from the difference between coding work and marketing work. A coding loop has a hard external signal: tests pass, the build succeeds, the benchmark improves, and the environment stops the agent when it is wrong. A marketing loop has no such signal. A weak landing page still loads; a generic email still sends; a bland message still publishes. Nothing in the environment stops it. The consequence is that a marketing loop needs a judgment gate before it gets more autonomy, not after. Where a coding loop can end at tests passed, a GTM loop should end at this is worth a human decision. As Shann Holmberg frames it, some loops improve by optimizing against a score and others improve only through judgment, and the whole difference is whether the environment can tell good from bad on its own. In GTM it usually cannot.

> 🔑 **Section takeaway.** Split the work into separately scoped agents, a researcher, a writer, and a reviewer, each in its own fresh context with its own tool allow-list, because the binding constraint is the operator's capacity to verify, not the model's capacity to produce, and narrow scopes make every seam checkable. Treat convergence across parallel sub-agents as a confidence signal, but guard it with a grounding auditor, since several agents can confidently agree on the same hallucination. And because a marketing loop returns no hard pass-or-fail signal the way a coding loop does, it needs a judgment gate before more autonomy, not after.

## 7.0 Open and Closed Agents

A useful operating distinction running through the practitioner material splits agents by whether the human is in the loop and how much room the agent has to explore.

An open agent is exploratory. You are in the loop, it has broad tools, it runs on the strongest available model, and it is pointed at taste, judgment, and research work. The cost is real: an open loop with genuine room to explore burns a large amount of compute, and pointed at a project with a loose standard it turns into a slop machine. Open agents are for the work where you cannot specify in advance what good looks like.

A closed agent does one job. It is narrow and scheduled, it runs an eval at each step with a human sign-off at the end, and it can use a cheap model for throughput and a stronger one for review. It gets better each run because every pass feeds the next. Closed agents are for the work where good is verifiable and the shape is repeatable.

```mermaid
flowchart TB
    OPEN["OPEN agent<br/>exploratory · human in loop ·<br/>broad tools · strongest model ·<br/>taste and research work"]
    CLOSED["CLOSED agent<br/>one job · scheduled · eval each step ·<br/>human sign-off · cheap model for throughput"]
    OPEN -->|"graduates after ~8+ trusted runs:<br/>predictable inputs, verifiable output,<br/>no mid-run taste call"| CLOSED
    CLOSED -.->|"never graduate exploratory,<br/>creative, or taste-dependent work"| OPEN
```
*Most work starts open while you are still learning its shape, and the parts that prove stable harden into closed scheduled runs; the graduation test is what decides which parts may cross.*

The movement between the two columns is governed by a graduation test, and it is the practical heart of how a small operator runs a fleet. Chapter 1 states the maturity principle; the architectural form is this: promote a hand-driven workflow to a closed, scheduled one only when you have run the same shape of work many times, with Shann Holmberg's threshold around eight or more, the inputs are predictable, the output is verifiable, the workflow needs no taste decision mid-run, and you catch yourself typing the same setup every time. Never graduate work that is exploratory, creative, or taste-dependent. Most work starts open while you are still learning its shape, and the parts that prove stable get hardened into closed runs, which frees your attention for the open work that still needs it. The contrarian and well-supported claim is that this does not hollow out the human's role; it removes the coordination tax and concentrates the human where judgment actually decides the outcome.

> 💭 **When a workflow earns its graduation.** Suppose you have hand-run the same account-scoring pass a dozen times: the inputs are always the same shape, you can tell a good score from a bad one at a glance, no mid-run taste call is needed, and you notice you are typing the identical setup every morning. That is the signal to harden it into a closed, scheduled run. Now contrast a first-touch message to a marquee account, where what good looks like depends on the specific situation every time. That one never graduates, however often you do it, because the taste call is the work.

The open-and-closed frame also resolves where autonomy genuinely belongs, which is the architectural face of the autonomy tension Chapter 1 owns. Fully autonomous outbound messaging is the anti-pattern, because the environment returns no signal that the message was right until the damage is done, so a closed outbound agent would be hardening a loop that cannot grade itself. But paid-channel optimization is the case where a closed, autonomous agent genuinely works, and the reason is structural rather than a matter of appetite for risk.

> 📊 **Where autonomy already works: paid channels.** Cody Schneider describes a Facebook-ads agent self-optimizing unattended over a weekend, driving lead cost from roughly seventeen dollars down to about three; Michel Lieben reports, on his own numbers, running the large majority of ad operations through a coding agent at a return on ad spend above fourfold, while outbound stays in draft mode. Read the figures as operator self-report; the structural reason they are believable is that the ad platform returns a fast, hard, numeric conversion signal, exactly the judgment the outbound case lacks.

> 💡 **A closed autonomous agent is safe only where the environment grades the work.** The line is where the judgment lives. On the paid-ads side the platform supplies the signal, so the agent hill-climbs against a real objective; on the cold-outbound side nothing grades the message until the damage is done, so the same autonomy would be hardening a loop that cannot grade itself. Autonomy is not a matter of nerve; it is a property of whether the environment can tell good from bad.

> 🔑 **Section takeaway.** Open agents are exploratory, human-in-the-loop, broad-tooled, and pointed at taste and research; closed agents do one verifiable job, scheduled, with an eval each step and a human sign-off. Work starts open while you are learning its shape and graduates to closed only when it has run many times with predictable inputs, verifiable output, and no mid-run taste call. Never graduate exploratory or taste-dependent work, and grant a closed agent full autonomy only on the side of the line where the environment grades the work, which is why paid-channel optimization can run unattended and cold outbound cannot.

## 8.0 Applying the Grain Rule: Code Where Checkable, Models Where Fuzzy

Underneath the whole architecture sits the grain rule, which decides which steps should be ordinary code and which should be a language model. Chapter 1 states it as a principle; what belongs here is how it shapes the build, because the default mistake is to use a model for everything and the architecture pays for that mistake in cost and reliability.

The application is direct. Deterministic code carries anything where correctness is checkable and repeatability matters: routing, scheduling, record lookup, deduplication, and write-back to the CRM. A language model carries genuinely fuzzy judgment: scraping unstructured pages, scoring fit, and mid-funnel personalization. A model is never the sole author of high-stakes copy on enterprise or top accounts, and never the thing that has to find a specific record repeatably, because models are non-deterministic by nature and a record lookup that varies between runs is broken. The AI labs frame the same line as deterministic-code-where-checkable versus model-only-where-fuzzy and make it a central architecture principle rather than a footnote, which is the genuine cross-validation behind it.

There is a production-reliability argument for the rule that matters as much as the cost one.

> 💭 **Would you bet the quarterly report on it?** Dharmesh Shah's test: if you ask an agent how many calls your SDR made yesterday, are you going to bet your quarterly report on its answer, or open the CRM and read the actual number? A model gives you a confident figure either way, and that is exactly the problem, because the arena is production, marked by retries and rate limits, not the demo where a plausible answer looks good enough.

> 💡 **Do not infer with AI what can be queried without it.** A great many use cases handed to a model are faster, cheaper, and more predictable as a structured query. The build discipline that follows is that every paid API call and every model call in a pipeline should justify why a free deterministic step could not do it first, and most cannot: they were added because that is the default everyone copies.

```mermaid
flowchart TB
    CALL["A step in the pipeline"] --> Q{"Can a free deterministic<br/>step do this first?"}
    Q -->|"yes"| DET["Use code<br/>routing · lookups · dedup · write-back ·<br/>threshold checks (repeatable, cheap)"]
    Q -->|"no, it needs judgment"| ROW{"Can you judge the output<br/>deterministically at the row level?"}
    ROW -->|"yes"| AI["Use a model<br/>scraping · scoring · personalization"]
    ROW -->|"no"| HUMAN["Not ready to automate:<br/>constrain the problem first"]
```
*Every model and paid call has to justify why a deterministic step could not run first; and a step is ready for a model only when you can tell good from bad at the level of a single row.*

There is a test buried in the rule that is more useful than the rule itself. A problem is a good fit for a model when you can observe the outcome at the row level and judge it deterministically, even though producing it required imagination. The work is to constrain the problem so that what great looks like is obvious for a single row, and to spend most of the effort on choosing what to do, which is judgment, and little on the how, which is execution. When you cannot tell good from bad at the row level, you are not ready to hand the step to a model.

> 🔑 **Section takeaway.** The grain rule decides each step: deterministic code where correctness is checkable and repeatability matters, routing, lookups, dedup, and write-back, and a model only for genuinely fuzzy judgment like scraping, scoring, and personalization. Do not infer with AI what can be queried without it, and never let a model be the sole author of high-stakes copy or the thing that has to find a record repeatably. The test buried in the rule is sharper than the rule itself: a step is ready for a model only when you can judge its output deterministically at the level of a single row.

## 9.0 Hooks versus Instructions, and the Send-Gate

This is where the grain rule meets safety, and it is the canonical home for the distinction. There is a precise difference in the agent substrate between two ways of constraining an agent, and confusing them is a common and consequential error.

> 💡 **An instruction is a suggestion; a hook is a gate.** An instruction lives in the context the model reads, and the model may or may not follow it. A hook is deterministic code that runs around a tool call and can block the action regardless of what the model decided. So to block an action no matter how the model behaves, use a pre-tool hook, not an instruction. Your standing rules and your context files are context, not enforcement; only a hook is enforcement.

The action this distinction exists to govern is the send.

> ⚠️ **The agent prepares; the human or the platform sends.** The terminal action you scope the agent to is a draft, never an autonomous send. The send is the highest-judgment step in the whole motion, the point where stale facts, role mismatches, and call-to-action fit are all live judgment calls, and they get harder to catch the more realistic the generated message looks. The rule recurs across builds, stated almost identically by operators who otherwise lean toward autonomy: always create drafts, never send automatically.

At higher volume the send itself is handed to a sequencing platform that carries deliverability infrastructure the agent does not replicate, but the boundary is the same: the agent owns judgment, the platform owns execution.

```mermaid
flowchart TB
    PREP["The agent prepares<br/>list · draft · cadence"] --> GATE["Pre-tool HOOK on the send<br/>(deterministic, not an instruction)"]
    GATE --> G1{"Grounded in the evidence pack?"}
    G1 -->|"any unverified claim"| BLOCK["Block"]
    G1 -->|"clean"| G2{"Address verified?"}
    G2 -->|"no"| BLOCK
    G2 -->|"yes"| G3{"Within the ramp curve,<br/>under the warn threshold?"}
    G3 -->|"warn / hard-pause tripped"| BLOCK
    G3 -->|"clean"| HUMAN["Human approves the send"]
```
*A soft instruction not to send is exactly the kind of thing a model occasionally ignores; the send, the grounding check, the verification check, and the ramp check are all hooks because each has a consequence too expensive to leave to a probabilistic system.*

> 💭 **The one time the model ignores the instruction.** Suppose your standing rules say never send without approval, and the agent honors that ninety-nine times. On the hundredth run it reads an ambiguous instruction, decides the batch looks ready, and sends two thousand unreviewed messages. One bad automated batch can suppress a domain's deliverability for weeks, so the ninety-nine successes do not save you. A soft rule that fails one time in a hundred is no safeguard for an action this expensive; only a deterministic hook that cannot be reasoned around is.

The same logic extends to a grounding-block, which refuses to send a draft whose claims are not supported by the evidence pack, and to the send-cadence rule, where the hook should enforce a consistent ramp curve and a bounded daily increase rather than a flat cap, and should be a two-tier gate that warns at one threshold and hard-pauses at another rather than a single cap-and-stop. These are deterministic constraints with consequences too expensive to leave to a probabilistic system. The deliverability thresholds and mechanics those hooks enforce, the actual ramp shape and the warn-and-pause numbers, live in Chapter 6; what belongs here is that they are hooks, not advice.

It is worth being honest that building the gate is not free, and skipping it is precisely how systems fail silently.

> 📊 **Fast by default, broken by default.** In one candid account of migrating a scoring pipeline from a no-code tool to a coding agent, the operator rebuilt in hours what had taken weeks, and also broke everything: seven thousand prospects scored zero from a single regular-expression error, and a campaign reported as sent forty leads that went nowhere. The no-code tool was auditable by default; the coding agent was fast by default.

The lesson is the load-bearing one for this chapter: the operator who puts an audit layer on the fast agent wins. The send-gate, the file-based state, and the eval layer that follows are that audit layer, the machinery that makes a fast system a reliable one rather than a faster way to fail unnoticed.

> 🔑 **Section takeaway.** Only a hook enforces; an instruction merely suggests, so any action with a consequence too expensive to leave to a probabilistic system, the send above all, belongs behind a deterministic pre-tool hook. The agent prepares and a human or a sending platform sends, with grounding, address verification, and a two-tier ramp gate all enforced as hooks rather than advice. Building that audit layer is not free, but a fast agent without it is just a faster way to fail unnoticed.

## 10.0 The Eval and Glass-Box Quality Layer

The eval layer decides whether the agent's output is good before a prospect ever sees it, and it is the part of the architecture most often skipped and most consequential to get right.

> 💡 **Build the eval first, not last.** Setting up evaluations from the start rather than retrofitting them is repeatedly named, by the AI labs and practitioners alike, as the difference between a system that holds up in production and one that quietly degrades. Before any prompt engineering you need a clear definition of success and a way to test it, and if you lack both, the first thing to build is the criteria and the eval, not the feature.

There is a reliability ordering for how you grade output, and it is the same ordering the AI labs publish: rules-based assertions are more reliable than visual feedback, which is more reliable than a language model acting as judge. Favor the deterministic assertion wherever the thing you care about is checkable.

```mermaid
flowchart TB
    RULES["Rules-based assertions<br/>deterministic checks on tool calls and output<br/>(most reliable, cheapest, many should be hooks)"]
    VISION["Visual / vision-model feedback<br/>for designed artifacts"]
    JUDGE["Model-as-judge<br/>for open-ended text<br/>(least reliable, scales furthest)"]
    RULES --> VISION --> JUDGE
    JUDGE --> SPOT["Human spot-check 5-10% of verdicts<br/>(more when the judge's task is new)"]
```
*The grain rule applied to grading: prefer the deterministic check wherever the property is checkable, and reserve the model-judge for the open-ended text that nothing cheaper can grade, with a human never fully out of the loop.*

**Rules-based assertions** are the floor and the cheapest gate. They are deterministic checks on the agent's tool calls and output: did the agent call the CRM with a valid account ID, did it write a contact owned by the right user, did the copy reference the persona's actual title, did it skip the excluded sub-verticals, did it stay under the per-day send cap. These map directly onto the hook discipline, and many of them should be hooks. They catch the failures that have a right answer.

**The glass-box channel** is the human-in-the-loop layer for everything the assertions cannot catch. Every agent decision posts to a shared channel with the account name, the action taken, the reasoning, and links to the artifacts, and the operator reviews asynchronously, so failures get caught before they reach prospects. The glass-box has a second function beyond quality: when the work is done for a client, the channel is a trust surface, letting the client watch the agent work and approve or edit before anything ships. For a solo operator at low volume, the glass-box plus rules-based assertions is the right weight of eval; the heavy continuous-integration eval pipeline is over-built until real volume proves otherwise.

**The model-as-judge** is the scaling step for grading open-ended text, where the classic overlap metrics that only measure word-level similarity to a reference are useless. A judge is given a rubric and a draft and asked to reason through its assessment before emitting a verdict, and the human never fully leaves the loop: spot-check five to ten percent of the judge's verdicts against your own judgment, more when the judge's task is new.

> ⚠️ **The judge's 85 percent is reported, and its biases are a design requirement.** A circulating figure puts a model judge's agreement with human reviewers around eighty-five percent, sometimes quoted as higher than two humans agree with each other, and it is the usual justification for letting a judge grade more output than a human can read. Treat it as a number to calibrate against your own data, not an established basis, since it traces to general benchmarks rather than the bespoke-outbound use case and at least one practitioner restates it as received wisdom rather than his own measurement. The judge's known biases are not optional to handle: it favors the response shown first or last, favors longer responses, agrees with a belief planted in its prompt, and prefers its own style. Mitigate with fixed rubrics, swapped ordering checked across both orders, chain-of-thought reasoning, a few in-context examples, and repeated judgments aggregated.

A subtle point sharpens what the judge should encode. Marketing quality resists measurement precisely because most practitioners cannot articulate what makes output good versus bad; Kieran Flanagan estimates that fewer than a fifth could state the criteria cleanly. That difficulty is the reason the human-judgment layer is defensible against autonomous agents, and it is the reason your judge must encode your taste, captured as a specific rubric, rather than a generic quality model.

> 💭 **The flattering judge versus the useful one.** Picture two graders pointed at the same cold email. The first is asked is this copy good? and returns warm, generic praise, because that is what an open-ended quality question elicits. The second is required to quote the exact line that carries the value, or to state plainly that it cannot find one. The first makes you feel better and teaches you nothing; the second either points at the working line or exposes that there is not one. The rubric, not the model, is what makes the difference.

### 10.1 The Grounding Gate and the Novelty Gate

Two eval gates are important enough to call out by name, because they run without a human in the inner loop and because skipping either produces a characteristic, expensive failure.

The grounding gate verifies that every claim in a draft is supported by a real evidence pack, not by the model's general knowledge. The warning that makes it non-negotiable is that a quality check scoring a draft against the model's general knowledge will hallucinate its own validations, so both the generation and the evaluation must be tied to a concrete evidence pack, and the check must refuse rather than guess when the evidence is missing. Models over-confabulate exactly the facts a cold message leans on, funding rounds, headcounts, titles, so the default is strict: one unverified claim trips a block. This is not polish. Its load-bearing reason connects to the funnel evidence owned by Chapters 5 and 8, that an inaccurate personalized message can perform worse than a generic one, because a wrong fact actively destroys trust. The grounding gate is the architecture that enforces be right over be deep.

The novelty gate catches repeated, machine-sounding output before it ships. The interpretable version combines three signals: surface repetition, meaning how much of the phrasing is reused n-grams; lexical quality, meaning vocabulary richness and readability; and semantic novelty, meaning how far the draft sits by embedding distance from a library of your prior sends and approved templates, where low distance means boilerplate. The diagnostic re-frame matters more than the thresholds: if everything comes back too similar, the real problem is usually a rigid generation prompt producing structurally identical output, not a broken checker. The strongest move is to feed the existing library into generation as a negative constraint, so the model steers away from duplication before it writes rather than only catching it after.

```mermaid
flowchart TB
    DRAFT["A generated draft"] --> GROUND{"Grounding gate:<br/>every claim in the evidence pack?"}
    GROUND -->|"any unverified claim"| REFUSE["Refuse (do not guess)"]
    GROUND -->|"all supported"| NOV{"Novelty gate:<br/>repetition · lexical quality ·<br/>distance from prior sends"}
    NOV -->|"too close to boilerplate"| BACK["Diagnose the rigid prompt,<br/>feed the library back as a negative constraint"]
    NOV -->|"clears"| PASS["Eligible to ship"]
```
*Both gates run without a human in the inner loop: the grounding gate refuses rather than fabricates when evidence is missing, and the novelty gate treats uniform output as a generation-prompt problem rather than only a detection problem.*

The eval mechanics here, the judge-bias taxonomy, the grounding and novelty gates, and the reliability ordering, are the canonical home for evaluation in this book. The criteria a specific message must satisfy, what makes a subject line or an opener good, are referenced from Chapter 5; the ROI and reporting framing of measurement lives in Chapter 8. What belongs here is how the grading machinery is built and wired into the agent loop.

There is one more genre of eval worth noting because it generalizes the layer beyond text. Where the output is a designed artifact rather than a paragraph, a deck, a one-page asset, a landing page, the eval becomes a vision-model judge scoring brand alignment, typography, color, imagery, and layout, run against candidate models to pick the one that clears the bar. The principle is identical, build the eval first, define what good looks like, grade against it; only the modality of the grader changes. If a GTM system produces designed artifacts, its eval layer needs a visual scorer, not just a text one.

### 10.2 The Acceptance-Gate Pattern

A concrete and transferable instance of eval-driven development shows how the grading layer governs the building of the system, not just its output. Rather than hand-write the prompt that qualifies an account, you tell the agent the input and the desired output, feed it human-verified examples, and refuse to run the prompt on the full dataset until it produces a run of clean results against the sample. One operator's gate is ten companies scored with zero edits, three times in a row, where a single edit resets the counter. A second version runs the candidate prompt against ten manually verified records, has the model review its own accuracy against them, edit the prompt, and repeat until it hits the bar on the sample. This is the model-as-judge spot-checked against human ratings, applied to the qualification prompt itself, and it is the practical shape of build the eval first.

The same acceptance discipline applies to the smaller unit of work the system is decomposed into. Jordan Crawford's cleanest published account specifies an atomic unit of work by seven things: its inputs and where they come from, its expected outputs, a definition of what counts as accept, reject, or maybe, how a human defines those, how the maybes get evaluated, how human review gets added, and how the model improves on the next pass. The reason to size a unit this way is that it has to be big enough to make a dent but small enough to actually run quality assurance against, and the accept-reject-maybe trichotomy is sharper than a binary pass or fail because the maybe band is where human judgment concentrates and where the next iteration's improvement comes from. A bad output flagged by hand should be written back into the test suite as a new case, so the suite hardens on its own and the floor rises over time.

> 🔑 **Section takeaway.** Build the eval before the feature, and grade in reliability order: deterministic rules-based assertions first, then visual feedback, then a model-as-judge for the open-ended text nothing cheaper can grade, with a human spot-checking five to ten percent of verdicts. The judge must encode your taste as a specific rubric that forces it to cite the working line rather than return flattery, and its 85 percent agreement figure and its known biases are design constraints, not settled facts. Two gates run without a human in the inner loop, a grounding gate that refuses rather than fabricates when evidence is missing and a novelty gate that treats uniform output as a rigid-prompt problem, and the acceptance-gate pattern turns the same grading discipline back on the prompt that builds the system.

## 11.0 The Library Grammar: Primitives, Skills, and Plays

Everything above composes into a layered library, and the grammar of that library is worth stating precisely because it is what keeps the system from collapsing into one tangled mega-prompt. As Jordan Crawford puts it, the megaprompt era is over, and the era of workflow is giving way to the era of context, tools, and judgment composed into named units.

> 💭 **The mega-prompt that nobody can debug.** Imagine the whole motion crammed into one enormous prompt: find the accounts, research them, score them, write the message, and check it, all in a single instruction block. It works in a demo, then a result comes back wrong and there is no seam to inspect, no unit to test, no piece to reuse in the next motion. Break the same work into named primitives, skills, and plays, and each piece becomes separately testable, separately fixable, and reusable across motions. The library is what makes the system debuggable; the mega-prompt is what makes it a black box.

The grain rule for the library has three levels:

- A **primitive** is one API call or one atomic judgment: find an email, verify an email, fetch a signal, search for a company, extract from a crawl, score with a model, personalize with a model, assert an eval, send, write to the CRM.
- A **skill** composes primitives into a named capability: an enrichment waterfall, account research, scoring and prioritization, signal detection, message generation, a pre-send quality check. A skill is a repeatable hire that compounds every time you run it; a prompt is a conversation, a skill is a system.
- A **play** composes skills end to end to an outcome: run an outbound campaign, build account intelligence, augment a researcher's prep.

Beneath the primitives sit thin adapters, the wrappers around each bought tool's API, and beneath everything sits the context substrate that all layers read.

> 💡 **A prompt is a conversation; a skill is a system.** The megaprompt era is over: the grammar replaces one-off prompting with named, reusable units that compose upward, primitive to skill to play. A prompt is gone the moment the conversation ends, while a skill is a repeatable hire that compounds every time you run it, which is why the library, not any single prompt, is the thing you are actually building.

```mermaid
flowchart TB
    OUT["BUSINESS OUTCOME<br/>meetings · pipeline · a hire"]
    PLAYS["PLAYS<br/>run-outbound-campaign · account-intelligence"]
    SKILLS["SKILLS<br/>enrich-waterfall · account-research · score-and-prioritize ·<br/>detect-signals · generate-message · qa-pre-send"]
    PRIM["PRIMITIVES<br/>find-email · verify-email · signal-fetch · company-search ·<br/>crawl-extract · llm-score · llm-personalize · eval-assert · send · crm-upsert"]
    ADAPT["ADAPTERS<br/>thin API / MCP wrappers per tool"]
    CTXRAIL["CONTEXT SUBSTRATE: ICP · positioning · exclusions · voice · signal weights"]
    OUT --> PLAYS --> SKILLS --> PRIM --> ADAPT
    CTXRAIL -.->|"every layer reads from it"| PLAYS
    CTXRAIL -.-> SKILLS
    CTXRAIL -.-> PRIM
```
*The library composes upward from thin adapters to primitives to skills to plays, and the context substrate is a side rail every layer reads from rather than a step in the chain.*

Two patterns recur as the most reused units in this grammar.

The waterfall is a general three-layer pattern, not just a contact-data trick. You see it in TAM construction, pulling a broad universe and qualifying it down; in contact enrichment, chaining providers so a miss on one is caught by the next; and in inference routing.

> 📊 **Why you chain providers: coverage.** The waterfall's defining move is to never trust one provider and to second-source every load-bearing fact, and chaining is what pushes single-source coverage of roughly thirty to sixty percent up toward eighty-plus. The waterfall plus a verification pass and a cache is the single most-encoded skill in the field, often written directly into the agent's standing rules.

The enrich-score-route spine is the most reused unit across every motion: the same orchestration logic, gather context, score it, decide what to do next, pointed at different lifecycle events. It is the same shape whether the trigger is a cold prospect, an inbound lead, or a churn signal, which is why it is the highest-priority thing to build well once.

Two build disciplines round out the grammar. Build the eval first, before the capability, so you know what good looks like before you optimize toward it. And extract, do not only design: harden a capability into a library skill when it shows up in a second real use, rather than speculatively building a generic toolkit you might need. The library grows by promotion from real runs, not by upfront architecture.

> 🔑 **Section takeaway.** The library composes upward from thin adapters to primitives, to skills that name a capability, to plays that compose skills to an outcome, with the context substrate as a side rail every layer reads. Two units recur most: the waterfall that second-sources every load-bearing fact, and the enrich-score-route spine that is the same shape whether the trigger is a cold prospect, an inbound lead, or a churn signal, which is why it is the highest-priority thing to build well once. Build the eval before the capability, and extract a skill from a second real use rather than designing a generic toolkit speculatively.

## 12.0 The Closed Loop: Write-Back and Compounding

A machine that fires messages but never records what came back cannot learn; it runs the same campaign at the same hit rate forever. The single most-named omission in how the field describes the GTM machine is the loop that closes back to the system of record, and it is the component most builds neglect precisely because it is the unglamorous last step. The canonical job definition of the discipline ends with the clause that gets skipped: a system that identifies matching accounts, enriches them, routes them, generates messages, and feeds outcomes back into the customer-relationship system automatically.

> 💭 **The campaign stuck at the same hit rate forever.** Picture a machine that sends ten thousand messages a month, beautifully researched and grounded, and records nothing about which ones got replies. Month after month it runs the same plays at the same response rate, because nothing about the misses or the wins ever flows back to shape the next batch. A competitor whose machine is half as sophisticated but closes the loop passes it within a year, because their system is learning and this one is only repeating.

> 💡 **The write-back is what makes the system compound.** The machine does not end at the send or the draft. Its terminal component is a write-back step that records the outcome of every touch and feeds it back into the context-OS, so the next batch is built on what the last one learned. As Dharmesh Shah frames it, what beats a closed-won deal is using its context to close the loop so the system gets smarter and sparks the next one: cognition plus accumulated context is what compounds, and the feedback arrow from outcomes back into context is the whole difference between a system that compounds and one that merely repeats.

```mermaid
flowchart LR
    SEND["Send / draft"] --> OUT["Outcome<br/>reply · silence · meeting"]
    OUT --> WB["Deterministic write-back<br/>to the system of record<br/>(repeatable, not a model call)"]
    WB --> CTX["Context-OS updated<br/>outcome history · what worked"]
    CTX --> NEXT["Next batch, smarter"]
    NEXT --> SEND
```
*The write-back is the terminal architectural component, and it is deterministic code rather than a model call; the worked conversion ledger and the win-notes discipline it feeds are owned by Chapter 8.*

Two architectural disciplines govern this component, and both point elsewhere for their worked detail. First, the write-back is deterministic code, not a model call, because syncing a specific record has to be repeatable and a write-back that hallucinates is worse than none: if you cannot bet a quarterly number on the agent's answer, the answer has to come from a deterministic query against the real record. Second, the outcome record itself is the conversion motion's append-only ledger, whose format, the trigger class on every row, the status-as-derived-snapshot rule, and the win-notes loop that mutates the playbook before the next batch, is owned by Chapter 8. What belongs to architecture is the insistence that the loop exists at all and is wired as a real, queryable, deterministic component of the machine, because without it none of the layers above can compound.

> 🔑 **Section takeaway.** The machine's terminal component is a write-back step that records the outcome of every touch and feeds it into the context-OS, so the next batch is built on what the last one learned. Without it the system runs the same campaign at the same hit rate forever; with it, cognition plus accumulated context compounds. The write-back is deterministic code rather than a model call, and the outcome record is the conversion motion's append-only ledger owned by Chapter 8, but the architectural insistence is simply that the loop exists and is wired as a real, queryable component.

## 13.0 The Build-versus-Buy Philosophy

This chapter opened with the architecture thesis; it closes the build question by stating the philosophy precisely, because the line between build and buy is the decision the whole discipline turns on. The market you buy from, the categories, the vendors, and the ledger of which specific layer to build versus buy, belongs to Chapter 11; what belongs here is the principle that decides where the line sits.

Build-versus-buy is a per-layer question, not a single choice. Stacked from the bottom, there is a data-infrastructure layer, the providers that own the records; a workflow-platform layer, the orchestrators that arrange without owning data; and an agent layer, the coding agent that can build the workflow layer itself. The binding constraint across all of them is access to high-quality data, not automation cleverness, which is why the data layer is bought and the cleverness is built.

```mermaid
flowchart TB
    AGENT["Agent layer<br/>the coding agent that builds the workflow layer<br/>→ BUILD (this is the cleverness)"]
    WORK["Workflow / orchestration layer<br/>arranges tools, reads context, applies judgment<br/>→ BUILD (the product)"]
    DATA["Data-infrastructure layer<br/>the providers that own the records<br/>→ BUY (the binding constraint is access, not cleverness)"]
    AGENT --> WORK --> DATA
    OWN{"When a layer is genuinely contestable,<br/>the deciding question is OWNERSHIP:<br/>who picks providers, reviews failed rows,<br/>owns rate limits and retries?"}
    OWN -->|"a technical owner who wants control"| B["Build it in code"]
    OWN -->|"a non-technical operator who needs<br/>a visible, auditable surface"| BUY["Buy the packaged tool"]
```
*Build-versus-buy resolves per layer, and where a layer is contestable the tiebreaker is who owns the failures: the same layer builds for a technical operator and buys for a non-technical one.*

> 💡 **When a layer is contestable, ownership decides.** The deciding question for a layer that could go either way is who owns the failures: who chooses the providers, reviews the failed rows, and owns the rate limits and retries. A technical owner who wants that control builds it in code; a non-technical operator who needs a visible, auditable surface buys the packaged tool. The same layer resolves differently depending on who runs it, and for a solo technical operator the honest answer is usually to build the orchestration and buy the data and the send.

> 💭 **The same layer, two right answers.** Take the scoring-and-routing layer. A technical founder who lives in code wants to own the providers, see every failed row, and tune the retries, so for them the right move is to build it. A non-technical revenue lead at the same stage needs a screen they can open, audit, and hand to a teammate, so for them the right move is to buy the packaged tool that does the same job. Neither is wrong; the layer did not decide, the owner did.

A useful lens for the line is the distinction between a system of data and a system of action. The system of action, the fast, opinionated execution surface, is the commodity end you rent. The system of data and total control and reuse is what you rebuild as the context-OS plus orchestration. They serve different masters and will not fully converge.

> ⚠️ **Two cautions keep the philosophy honest.** First, the build-versus-buy line moves as you scale: what a small company hand-rolls, a larger one re-vendors, so build the judgment layer is durable for the foundational substrate but not a permanent verdict on every layer. Second, even the people who run the build at scale concede where the buy wins, because the packaged tool offers a visible, auditable, team-reviewable surface that a code pipeline has to recreate deliberately.

The build buys you reasoning across data rather than mere routing, since deciding whether funding plus a hiring spike plus a technographic change is a high-priority trigger is a native reasoning step rather than a brittle branching graph, and it buys you ownership; it costs you the auditability and legibility that a bought surface gives for free. The audit layer you build back, the glass-box, the file-state, the eval gates, is the price of building rather than buying, and paying it is what separates a fast system from a reliable one.

> 🔑 **Section takeaway.** Build-versus-buy is a per-layer question, not a single choice: buy the data infrastructure, because the binding constraint is access to quality data rather than automation cleverness, and build the orchestration where the cleverness lives. Where a layer is genuinely contestable, the tiebreaker is who owns the failures, so the same layer builds for a technical operator and buys for a non-technical one. The build buys reasoning across data and ownership; it costs the auditability a bought surface gives for free, which is the audit layer you then have to build back.

## 14.0 What the Architecture Is For

A closing frame, because the machine is not the point. The architecture exists to do one thing: amplify a motion that already works. Chapter 1 states the multiplier principle; the architectural reading of it is that none of the layers in this chapter can create a working sales motion, they can only scale or sharpen one that exists, and pointed at a motion that does not work they fail at higher volume, burning prospects faster than before.

> 🔑 **Section takeaway.** The architecture is a multiplier, not a foundation, so it can only sharpen a motion that already works and will scale a broken one's failures faster. As the line Sam Fowler coined and Dharmesh Shah amplified puts it, AI does not fix broken revenue systems, it amplifies them, so if the lifecycle definitions are muddy, AI scales the mud. Put positively, AI either is the product or it is theatre, and a sound architecture is what keeps it the former.

## 15.0 Where This Chapter Connects

This chapter treated tools as interchangeable parts and concentrated on how to arrange them. Most of its cross-references are embedded inline; what remains is where the book goes from here.

| This chapter's frame | Connects to |
|---|---|
| The market the bought parts come from, which vendors fill each layer, what they cost, and the build-versus-buy ledger category by category | **Chapter 11** (the tooling landscape and build-versus-buy). |
| What GTM engineering is becoming as a discipline, and how the buyer it serves is changing | **Chapter 12** (the state and future of GTM engineering). |

The most independent confirmation comes from an operator running many production agents who states it plainly: founders assume AI agents can figure out what their human team never could, and it does not work that way; every use case that works starts with something the team had already figured out, and the fix was to stop treating the AI like software and start treating it like a new hire, cloning the best human and reviewing the first thousand outputs by hand. That is the right note to end on. The substrate, the context-OS, the role-splits, the hooks, the eval layer, and the write-back loop are all in service of taking a motion a human has already validated and running it with more reach, more consistency, and more researched-per-touch judgment than the human could sustain alone. The architecture concentrates the human at the points where judgment decides the outcome, who to contact, why now, whether the message is grounded, whether to send, and automates the work between those points.

A useful amendment keeps the multiplier framing from sounding merely conservative. The multiplier can unlock a motion that was previously uneconomic, not only scale an existing one. When the cost of researching and writing a genuinely tailored touch collapses, a one-to-one treatment that the unit economics never allowed, a bespoke artifact for every account at every stage, becomes possible for the first time. So the architecture does not just do more of the same motion faster; applied to a real, validated motion, it can make a qualitatively different one economic. That is the upside of multiplier, not foundation, and it is the reason the architecture is worth building well.

> 🔑 **The one idea to carry out of this chapter.** Buy the commodity, build the context and orchestration, and wrap the whole thing in an audit layer, the hooks, the file-state, and the eval gates, because that is what turns a fast system into a reliable one. Every layer here exists to take a motion a human has already validated and run it with more reach, more consistency, and more researched judgment per touch than the human could sustain alone, concentrating the human where judgment decides the outcome and automating the work between those points. Done well, the multiplier does not merely run the same motion faster; it can make a one-to-one motion the unit economics never allowed economic for the first time.
