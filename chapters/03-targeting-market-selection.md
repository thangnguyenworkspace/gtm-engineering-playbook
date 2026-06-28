---
title: "Chapter 3: Targeting and Market Selection"
audience: both
summary: "Chapter 03 of the GTM Engineering Playbook, the worked mechanics of building and ranking the account set: ICP versus TAM, define-do-not-filter, segmenting by who a company sells to, sourcing by merging cheap disjoint sources, signals as a prioritization input, the fit-times-intent scoring model with auditable output, the score-before-you-pay cost gate, tiering as the contact decision, and the economics that keep the list deliberately small."
status: stable
version: 1.0
chapter: 03
tags: [gtm, playbook, targeting, market-selection, icp, tam]
last_updated: 2026-06-28
---

# Chapter 3: Targeting and Market Selection

Most outbound that fails is fixed in the wrong place. A program with thin replies gets a new opening line, a fresh subject test, a personalization tool, another sequence rewrite. The copy keeps changing and the numbers do not move, because the problem was never the words. It was who the words were sent to. This chapter is about that decision: how you build the set of accounts you are going to contact, and how you rank them so the few you can genuinely afford to research get reached first.

Chapter 1 states the principle that governs this work: selection beats wording, the list is the message. This chapter is where that principle gets earned in practice, so it is worth being precise about how strong the evidence actually is. The direction of the finding, that who you contact matters more than what you say to them, is the most broadly agreed claim in the discipline, and it is held independently by operators with different commercial interests: Eric Nowoslawski, who runs cold email at agency scale, Jordan Crawford, who builds targeting systems, and Michel Lieben, who scaled an outbound agency. They do not all sell the same tool, and they converge on the same ranking. The specific magnitude is shakier, and the diagram below is the reason to trust the ordering rather than the exact multiple.

```mermaid
flowchart TB
    T0["Drivers of reply-rate variance, largest first<br/>(one Unify analysis: magnitudes indicative, ordering robust)"]
    A["(1) Audience / the list   ~3 to 4x"]
    B["(2) Research depth   ~1.5x"]
    C["(3) CTA framing   ~1.3x"]
    T0 --> A --> B --> C
```
*The lever most operators obsess over, the wording, is the weakest of the three. The lever most rush through, the list, is by far the strongest.*

**The executive summary.** Targeting is the highest-leverage and least glamorous work in the funnel, because selection leads wording by a wide margin and the ranked list is where most of the outcome is already decided. The chapter is a pipeline, and each stage rations the one resource that actually binds, your capacity to research and reach a small number of well-chosen accounts.

| Stage | The decision it makes |
|---|---|
| 🎯 **ICP versus TAM** | A profile is a hypothesis you hold as a range. The named universe is what you pour through it. |
| ✍️ **Define, do not filter** | Qualify each company against a written definition, because database tags both over-include and under-include. |
| 🪞 **Segment by who they sell to** | Split a campaign only on a fact that changes what you say. |
| 🧩 **Source by merging** | No single source is the whole TAM, so merge cheap, disjoint pulls and dedupe. |
| ⏱️ **Signals as a prioritization input** | Fit gets an account onto the list, and a fresh signal decides where on it the account sits. |
| 📐 **Score fit times intent** | One model at two grains, emitting a number, a tier, and a human-readable explanation. |
| 💸 **Score before you pay** | Prioritize on free attributes before spending a single enrichment credit. |
| 🪜 **Tier into a roster** | The tier boundary is the contact decision, not a label. |
| 📉 **Keep the list small** | List size and the depth you can give each account are the same constraint. |

> ⚠️ **Two cautions before we start.** First, the magnitudes here are softer than the mechanics. The headline that audience choice drives three to four times the reply-rate variance comes from one analysis (Unify) inside the commercial ecosystem Chapter 1 warns about, so trust the ordering, audience first by a wide margin, and treat the exact multiples as indicative. The signal-stacking numbers later carry the same caveat. Second, targeting borders several neighboring chapters, and this one owns only how you build and rank the account set. The detection and freshness of signals, the provider comparison, and customer-exclusion live in Chapter 4, downstream conversion economics in Chapter 8, and the cadence consequence of a stale signal in Chapter 6. Where those topics touch the ranking, they appear here as pointers, not full treatments.

Crawford compresses the whole point into four words that recur throughout this discipline: the list is the message. A struggling outbound program, he argues, is almost always solving a targeting problem with copy. Chapter 5 covers what a single message says and how it reads. This chapter decides who deserves one at all, and in what order.

## 1.0 ICP and TAM: The Difference That Decides Everything

Two terms anchor this whole discipline, and they are routinely confused.

Your ICP, the ideal customer profile, is a description, not a list. It is the archetype of the company most likely to buy, succeed, and stay: a set of attributes, expressed as a hypothesis about who you serve. Your TAM, the total addressable market, is the actual population of named companies that could plausibly fit that profile. The ICP is the filter you hold in your head, and the TAM is the universe you pour through it. One is a definition, the other is a set of rows.

The reason the distinction matters operationally is that an ICP is necessarily a hypothesis, and a fairly imperfect one at first. Companies routinely get their own ICP wrong early and converge on roughly three genuinely defining attributes only over time. If even an insider running their own go-to-market needs months to discover which three attributes actually predict a good customer, then an external operator inferring a target's profile from the outside should hold that inference as a range, not a point estimate. This is not a counsel of vagueness. It is a counsel of calibration: you commit to a working ICP, you act on it, and you let real outcomes correct it, rather than treating your first guess as ground truth.

A useful layered model for building the ICP, which the practice keeps returning to, works from the most stable attributes to the least.

```mermaid
flowchart TB
    F["Firmographics (slow, structural)<br/>industry, size, revenue band, geography<br/>anchor on these"]
    T["Technographics (budget + integration signal)<br/>the tools a company runs<br/>hold loosely: detection data lags real usage"]
    B["Behavioral / intent (what they are doing now)<br/>enters here only as a prioritization input<br/>the detection craft is Chapter 4"]
    F --> T --> B
```
*The order tells you which attributes to anchor on and which to hold as confidence-weighted guesses. A targeting decision built mostly on technographic inference sits on sand.*

Firmographics come first because they are the slow-moving structural facts. Technographics, the tools a company runs, signal both budget and integration needs, but they carry the sharpest accuracy limit, because tool-detection data often reflects software a company stopped using. Treat any technographic inference as a hypothesis, never a fact. Behavioral and intent attributes sit on top, and they are where Chapter 4's signal craft lives. Here they enter only to reorder a list, as the prioritization section below develops.

> 💭 **The ICP you discover, not the one you guess.** Suppose you launch convinced your ideal customer is "mid-market operations teams," and you write the whole campaign around that. Forty deals later, the pattern in who actually bought, stayed, and expanded is narrower and stranger than your guess: it turns out to be companies that added a second operations hire in the last six months, regardless of size. The attribute that actually predicted a good customer was never in your original profile. This is why an ICP is a hypothesis you hold as a range and correct against outcomes, not a fact you commit to on day one, and why an operator inferring a target's profile from the outside should hold that inference even more loosely.

### 1.1 The Narrow-Universe Case

There is a specific and increasingly common situation where the ICP is so tight that the TAM is genuinely small, perhaps a couple of hundred companies in the entire world that could ever buy. This is often a deliberate consequence of the market choice made upstream in Chapter 2, where choosing a high-value, narrow market is what produces a small, named universe in the first place. It sounds like a constraint and is actually a structural advantage, because it is exactly the condition under which deep, named-account treatment becomes the only sensible option rather than a luxury. When the universe is large, you are forced into volume and shallow touches. When it is two hundred companies, you can afford to know each one. Much of the strategy in this chapter is sharpest at that narrow end and weakens as the universe grows, so keep your own TAM size in mind as you read, because it changes which tactics are economic.

> 🔑 **Section takeaway.** An ICP is a written hypothesis about who buys, and the TAM is the named universe you test it against, so anchor the profile on slow firmographics, hold technographic and behavioral inferences as confidence-weighted guesses, and let real outcomes correct the definition. A deliberately narrow universe is an advantage, not a constraint, because it is the condition under which knowing each account deeply is affordable.

## 2.0 Define, Do Not Filter

The most important and least obvious craft principle in sourcing is that you cannot reliably filter your way to a segment from a database. You have to define the segment in words and then qualify companies into it.

The mechanism behind this is mundane and decisive: companies mislabel themselves. Nowoslawski's example is blunt. There is no such thing as a clean "B2B SaaS" filter, because if you pull on the "financial services" industry tag you will miss every bank that filed under a different category, and you will catch a spirits company that happened to tag itself "beverage manufacturing" rather than "retail." Industry tags on professional networks and databases are self-reported, inconsistent, and frequently wrong, so any filter built on them silently both over-includes and under-includes. The fix is to pull broadly and then run every candidate company against a written definition of the segment: "Banks count as financial services here. Fintech does not." The definition is a piece of judgment, encoded in plain language, that a human or a language model can apply consistently across thousands of rows in a way a category dropdown cannot.

```mermaid
flowchart TB
    DB["Broad pull from a database"]
    subgraph FILTER["FILTER on an industry tag"]
      X1["bank tagged 'holding company' falls through (missed)"]
      X2["spirits co tagged 'beverage mfg' slips in (wrong)"]
    end
    subgraph DEFINE["DEFINE, then qualify each candidate"]
      D1["written rule: 'banks count, fintech does not'<br/>applied row by row by a model"]
    end
    DB --> FILTER --> LEAK["a leaky, mislabeled segment"]
    DB --> DEFINE --> CLEAN["a clean segment the tag could not produce"]
```
*Self-reported tags both over-include and under-include. A plain-language definition catches what the dropdown misses.*

> 💭 **The tag that lies in both directions.** Imagine you sell software built specifically for dental clinics, so you filter a database on the "healthcare" industry tag. The pull hands you hospital networks and insurance giants that will never buy, and it quietly omits the dental-software startups that tagged themselves "software" or "SaaS" instead. You now hold a list that is both polluted and incomplete, and no rewrite of the email fixes either problem. Define the segment in a sentence instead, "independent dental practices and the vendors that serve them, not hospital systems," qualify each candidate against it, and you get the clean segment the dropdown could never assemble.

This generalizes into a buildable pattern. When a segment is hard to define, do not guess at the attribute that identifies it. Go find the exact language the right companies already use, and match on that instead. Nowoslawski's worked case: to separate in-network from independent UK financial-advice firms, where no clean attribute existed, he found that firms in a particular network all carried the same compliance disclaimer copy-pasted verbatim into their website footers, and matched on that string. The principle travels. The precise, idiosyncratic language a category uses about itself is often a far cleaner discriminator than any structured field.

Define-do-not-filter is also why a language model is now genuinely useful at this stage in a way a spreadsheet filter never was. The judgment "is this company actually the kind of firm I mean" is exactly the fuzzy, definition-against-instance task a model does well, and exactly the kind of task a deterministic filter does badly. The grain rule from Chapter 1 applies: use a written definition plus a model for the fuzzy classification, and reserve deterministic logic for the genuinely mechanical cuts, such as headcount above or below a threshold or founded after a certain year.

> 🔑 **Section takeaway.** You cannot reliably filter your way to a segment, because self-reported database tags both over-include and under-include, so pull broad and qualify every candidate against a plain-language definition. When no clean attribute exists, match on the precise language the right companies use about themselves, and let a model apply the fuzzy definition while deterministic logic handles the mechanical cuts.

## 3.0 Segment by Who They Sell To

Once you have a segment, the next decision is how to split it into campaigns, because the message you can credibly write changes depending on the split. The sharpest framing here, more precise than the usual firmographic instinct, comes again from Nowoslawski: split a campaign only on a data point that would change what you say. If knowing the attribute would change the message, it is a reason to make a separate campaign. If it would not, do not split.

Applied to real attributes, this produces a counter-intuitive ranking. Founder versus CEO usually does not change what you say to a company, so it is a poor split. Industry often does not change it either, at least not at the level most people split on. What does reliably change the message is who the prospect sells to. A company that sells to enterprise security teams faces a completely different world from one that sells to individual developers, and a message that lands for one is incoherent for the other. So the durable segmentation axis is not what the target is, it is what the target's own customers are.

```mermaid
flowchart TB
    Q{"Would knowing this attribute<br/>change what you say?"}
    Q -->|"Founder vs CEO: usually no"| SKIP["Do not split on it"]
    Q -->|"Industry (often): no"| SKIP
    Q -->|"Who they sell to: almost always yes"| SPLIT["Split the campaign on it<br/>(the durable segmentation axis)"]
```
*The test is not "is this attribute true," it is "does this attribute change the message." Most enrichment fields fail it.*

> 💭 **One product, two incompatible pitches.** Suppose you sell an analytics platform, and your list holds two accounts that look identical on every firmographic field: same size, same revenue band, same software category. One of them sells to hospitals, the other sells to e-commerce brands. The proof a hospital-facing buyer needs, around compliance, audit trails, and slow procurement, is irrelevant to the e-commerce buyer, who cares about conversion and speed. The same analytics pitch cannot land for both, so "who they sell to" splits them into two campaigns even though no firmographic field would. That is the axis that changes what you say, which is the only axis worth splitting on.

This connects to a deeper move that runs through the whole discipline: reading a company's own ICP off its public surfaces. The same surfaces that tell you who a company sells to, its case studies, its customer logo wall, the wording on its homepage, the roles it is hiring for, are the raw material for both segmenting it and, later, for writing something that proves you understand its business. A homepage that says "built for enterprise security teams" is a committed segment bet you can read directly. A logo wall is the company's own curated statement of who it considers its best and most representative customers, which is the single highest-signal surface for inferring an ICP, though a curated and lagging one that over-represents marquee names. The full craft of inferring an ICP from public surfaces, and the related discipline of detecting a target's existing customers so you never recommend them back, both belong to Chapter 4. Here the point is narrower: who-they-sell-to is your primary message-splitting axis, and it is readable from the outside.

There is one fit-screen worth naming at the targeting stage because it is cheap to check and expensive to miss: the ICP conflict. If a candidate account's own product overlaps with what you would pitch, contacting them risks recommending their own product back to them. An operator who sells signal-based outbound is a near-disqualifying target for someone pitching outbound craft, because almost anything you say is something they already sell. Screen for this when you build the list, not after you have written the message. Note that the prior question, which segment can actually afford you, is offer-and-positioning territory rather than targeting. Ability-to-pay as an ICP dimension is developed in Chapter 2. This chapter assumes the segment can pay and asks which accounts within it to rank.

> 🔑 **Section takeaway.** Split a campaign only on a fact that would change what you say, which rules out founder-versus-CEO and usually industry, and rules in who the prospect's own customers are. That axis is readable straight off a company's public surfaces, the same surfaces you will later mine to prove you understand its business, and it is also where you screen out the ICP conflict of pitching someone what they already sell.

## 4.0 Sourcing the TAM: Merge Cheap, Disjoint Sources

Sourcing is the act of turning your ICP definition into an actual population of named companies. The core engineering insight is that you almost never get a complete, accurate universe from a single source, so the practical job is to assemble one from several cheap sources that each cover a different slice, then merge and dedupe.

> 📊 **The two-source merge, costed.** One operator targeting small AI-native companies built a TAM from two near-disjoint sources. A structured pull against the Y Combinator company index returned clean records for the six-person, founded-last-year companies that the large commercial databases systematically under-index, with the exact fields the funnel needed inline (team size, cohort, founding year, category tags, a hiring flag, website, stage), but it was blind by construction to every company that did not go through that accelerator. A category-lookalike search on Exa, roughly eight to twelve varied semantic queries each angled at a different sub-segment, reached the non-accelerator long tail. A probe of four such queries returned sixty results with zero overlap, the overwhelming majority inside the target size band. Merged and deduplicated on domain, the two sources became about 287 unique companies with a single overlap, for under a dollar. No single source was the whole TAM, and the assembly pattern outlives the particular tools.

```mermaid
flowchart TB
    S1["Structured directory pull (YC index)<br/>covers six-person, last-year companies<br/>blind to non-accelerator firms"]
    S2["Category lookalike (Exa, ~8 to 12 queries)<br/>reaches the non-accelerator long tail<br/>some agencies / stale entities to qualify"]
    S3["Seed lookalike (off a named customer<br/>or a competitor's audience)<br/>'find 20 lookalikes of this customer'"]
    M["Merge + dedupe on domain<br/>~287 unique, 1 overlap, under $1"]
    S1 --> M
    S2 --> M
    S3 --> M
```
*No single source is the whole TAM. Each covers a different slice, and the assembly pattern is durable even as the named tools change.*

That third source, which the worked example did not use but which belongs in the toolkit, is a seed-based lookalike: instead of angling queries at a category, you seed the search off a named entity. Roman Czerny describes pasting one customer's profile URL into an agent and having it return twenty lookalikes in the same niche with the same behavior and intent signals, and separately pulling the entire follower list of a competitor's company page as a prospect pool. The same idea appears as standing, self-updating lists in tools like Exa Websets and as the AI lookalike-company filters in Ocean.io. This is an honest adaptation of the long-standing "seed lookalikes from your closed-won deals" practice: the companies that already bought are the cleanest possible description of who else will. Category-query lookalikes and seed-based lookalikes are different shapes, and a thorough sourcing pass uses both.

There is also an entirely different assembly shape worth knowing: expressing the whole ICP as a single structured query rather than merging several pulls. Crustdata exposes several hundred filter dimensions, enough that a precise ICP can be written as one query, for instance US companies at seed or pre-seed stage, in AI, with six-month headcount growth above twenty percent, returning on the order of a hundred and fifty enriched companies for roughly thirty dollars. Where the merge-and-dedupe pattern assembles coverage from disjoint cheap sources, the single-query pattern trades a small fee for the convenience of stating the ICP once. The two are alternatives, not rivals, and the per-tool wiring depth behind either belongs to the tooling chapter (Chapter 11) and the tool-fluency surface, not here.

One emerging shortcut deserves a flag. A primitive has appeared in practice that takes a single company URL plus some ICP context and returns a target market list, orchestrated through a coding agent against a flat-priced leads API. This is genuinely useful and worth knowing about, but it is unproven on the dimension that matters most for sourcing, which is coverage and accuracy on the hardest, youngest companies. Treat it as a candidate to test against the merge-several-sources pattern, not a replacement for it.

### 4.1 The Coverage Gap at the Bottom of the Band

There is one honest limit to sourcing that no tool fully resolves: the smallest companies, those under perhaps twenty people, are exactly where every data source is thinnest. Their employees are under-indexed on professional networks, their domains are freshly registered, and no provider credibly claims a distinct edge on this band. The implication is that, for a TAM weighted toward very small companies, you cannot know your real reachability until you run a batch.

> 💭 **The reachability you cannot know until you run it.** Picture a TAM weighted toward companies under twenty people. Their employees are barely indexed, their domains were registered months ago, and no provider has a real edge on this band. You can build the cleanest list in the world and still not know how many of these you can find verified contact data for until you try to send. So treat the first run as a coverage experiment, not just an outreach campaign: the question is not only who you want to reach, but who you can actually find and verify, and only the run answers the second one.

There is, however, a partial mitigation, and it is a sourcing method rather than a purchase. The premium early-stage indexers do not have secret data, they have a reproducible recipe. A tool like Harmonic flags companies six to twelve months before they raise by combining hiring velocity, fresh domain registrations, product launches, and GitHub or founder activity. None of those inputs is proprietary. You can assemble the same signal recipe yourself, hiring plus new domains plus founder moves, to surface early-stage companies before they appear in the commercial databases, rather than paying for the index. This is the sourcing-coverage answer to the bottom-of-band gap: when no source covers the youngest companies, build the coverage from the public signals the paid indexers are themselves reading.

> 🔑 **Section takeaway.** No single source is the whole TAM, so assemble one by merging cheap, near-disjoint pulls, a structured index for coverage of the youngest companies and a semantic or seed-based lookalike for the long tail, deduplicated on domain. At the bottom of the size band where every source thins out, build the coverage yourself from the same public signals the premium indexers read, and treat the first run as a coverage experiment rather than assuming you can reach everyone you can name.

## 5.0 Signals as a Prioritization Input

The default that displaced fit-only targeting is signal-based outbound: reach out on a real, recent, specific event that gives a credible reason to make contact, rather than on the fact that a company matches a profile on paper. The framing that recurs across operators is that signals gate who gets contacted, not the reverse. Czerny states the practitioner thesis directly: stop treating ICP fit like buying intent, because thousands of companies match your ICP on paper and that does not mean they care this week. The targeting consequence is that fit gets you onto the list and a signal decides where on the list you sit.

The reason timing matters this much is on the buyer's side. By the time a buyer begins a formal evaluation, the shortlist is largely set. Buyer-research findings, which come from inside the same commercial ecosystem and should be read as sourced operator claims rather than independent fact, hold that the large majority of buying groups rank their preferred vendors before any first contact, and that the pre-engagement favorite wins most deals. Even discounted, the direction is clear enough to be load-bearing: outbound that interrupts an already-shortlisted buyer is structurally late. The targeting job is to be the relevant, known name before the evaluation window opens, which means reaching the right account at the moment something has changed for them. The fuller treatment of buyer psychology and what happens after the evaluation starts belongs to Chapter 8. Here it is only the rationale for why a signal moves an account up the list.

This chapter owns signal-stacking only as it bears on the ranking decision. The detection of signals, their freshness-decay windows, and the providers that surface them all belong to Chapter 4. The cadence consequence of a stale signal, that you act within roughly twenty-four to forty-eight hours, belongs to Chapter 6. Per-signal conversion economics belong to Chapter 8. Here the question is narrower: how do signals change the order in which you contact a fit-qualified list?

The working rule is that a single signal is a data point and two corroborating signals from different categories are a diagnosis. This is the better-evidenced half of the stacking story, and it is worth stating with its support. Campaign analyses outside any single vendor, including one across several hundred campaigns, find that one signal alone behaves close to a coin flip on whether an account is genuinely in-market, while two independent signals from different categories raise that hit rate substantially, on the order of three times. Apollo's guidance to wait for two independent signals before automated outreach points the same way. All of these still carry an ecosystem bias and should be held as a strong heuristic rather than a measured constant, but the two-signal threshold is corroborated across more than one source, which is more than can be said for the headline number below.

```mermaid
flowchart TB
    ONE["One signal<br/>(a data point)<br/>near coin-flip on real intent"]
    TWO["Two signals, different categories<br/>(a diagnosis)<br/>~3x the hit rate of either alone"]
    STACK["Account that fits AND just did something<br/>moves up the contact order"]
    ONE --> STACK
    TWO --> STACK
```
*Fresh, corroborating signals from different categories are the prioritization heuristic. The multiplier is a strong directional finding, not a calibrated parameter.*

> 💭 **Two equally good accounts, one moment apart.** Suppose two companies sit on your fit-qualified list with identical profiles. Last week, one of them lost its VP of Engineering and the founder posted asking for hiring help, while the other did nothing at all. Both still fit equally on paper, but only one just gave you a specific, recent, credible reason to reach out this week. The signal does not change the fit, it changes the order: the account that fits and just did something moves to the top of the contact queue, and the quiet one waits on the watchlist until its own moment arrives.

Czerny's own signal vocabulary, drawn from running this motion on his own company, is concrete and worth holding: job changes, hiring activity, recent funding, competitor engagement, posts about a relevant problem, and market expansion. He singles out one as the highest-value he tracks: people who fit the ICP engaging with a competitor, captured while the context is fresh. A company that matches your profile and just did something is a sharper target than one that merely matches.

### 5.1 A Caution About the Headline Number

> ⚠️ **The four-signals figure is not a constant.** A number circulates widely: that accounts carrying four or more concurrent buying signals convert to opportunity at roughly forty-two percent, against roughly three percent for accounts with zero or one signal. It is the single most-repeated stacking statistic, and it should be handled with care. When an independent re-sourcing effort tried to corroborate that exact pair from outside the commercially aligned ecosystem that produced it, the closest match it found (a vendor citing about forty-one percent for four-plus signals against about six percent for a single one) turned out to sit inside that same ecosystem. That is the same vote counted twice, not an independent confirmation. The qualitative claim, that more concurrent fresh signals indicate higher intent, is intuitive and broadly held. The specific multiplier is not established, so treat signal-stacking as a heuristic that orders your list, not a constant you can forecast pipeline against.

This connects to a live tension worth preserving rather than resolving. The body of writing that carries the four-signals figure treats signal value as roughly fixed and knowable in advance. Experienced operators push back hard. Nowoslawski's stance is that the predictive signal must be discovered empirically per client through multi-armed testing: run a baseline campaign, run one campaign per candidate signal, run a trigger-based campaign simultaneously, then take every account that responded positively and back-test which signals they actually shared. Sometimes, he notes, you genuinely cannot tell why someone responded. The detection-side counterpart, that a popular signal source can simply fail to carry usable signal and so must be validated on a sample with a kill criterion before you build on it, is developed with its worked case in Chapter 4. The reconciliation: signal-stacking is real and it is the right way to order a list, but which signals predict for your ICP is an empirical question you answer by running the motion, not a number you import.

> 🔑 **Section takeaway.** Fit gets an account onto the list, and a fresh, specific signal decides where on the list it sits, with two corroborating signals from different categories far more diagnostic than one. Hold the stacking magnitudes as strong heuristics rather than constants, and remember that which signals actually predict for your ICP is an empirical question you answer by running the motion, not a number you import.

## 6.0 Fit, Intent, and the Scoring Model

Underneath the ranking sits a scoring model, and the durable insight is that the three things people commonly treat as separate capabilities are one. ICP matching, lead scoring, and account prioritization are not three engines. They are one scoring concept at two grains. The grain is the only real difference: a lead score is fit times intent computed for an individual person, an account score is the same computed for a company. Collapse them into a single model with two facets, fit and intent, and a composite that feeds a single prioritization output.

The canonical model is a two-by-two of fit against intent.

```mermaid
flowchart TB
    HH["High fit, high intent<br/>ACT NOW (Tier 1)"]
    HL["High fit, low intent<br/>WATCHLIST (Tier 2)<br/>contact the moment a trigger fires"]
    LH["Low fit, high intent<br/>mostly off the list"]
    LL["Low fit, low intent<br/>off the list"]
    HH --- HL
    LH --- LL
```
*Only a small fraction of any ICP, perhaps five to ten percent, is genuinely in-market at any moment. The model exists to find that fraction, not to treat the whole fit-qualified universe as equally reachable today.*

High fit and high intent is where you act now. High fit and low intent is a watchlist: a company you would love to reach that has not yet done anything to reach out about, which you contact the moment a trigger fires. Low fit, regardless of intent, mostly stays off the list. The rationale for prioritization existing at all is that only a small fraction of any ICP is ready to buy at any given moment, so the entire discipline is about finding that fraction.

A practical refinement on the output of scoring, from Everett Berry, who helped define the GTM-engineer role, is that a score should emit three things, not one: a numeric value for stack-ranking, a tier for grouping and for business-rule overrides, and a human-readable explanation of why the model rated the account as it did. The numeric score lets you sort. The tier lets you apply rules on top of the model, such as a hard floor that any account in a strategic category is at least tier two regardless of what the model scored, which is a deterministic override the model should not be trusted to make on its own. The explanation matters most of the three and is the one people skip, because it makes the score debuggable and trustable: it lets you see why the system thinks an account is good, and it lets you catch the model rating something highly for a reason you disagree with before that account gets a touch.

> ⚠️ **A score with no explanation fails silently.** Garrett Wolfe's cautionary cases are why the explanation is not a nicety. In one build, seven thousand prospects scored zero because of a single regex miss in the scoring logic, and nothing surfaced the error until someone went looking. In another, a campaign reported that it had sent to forty leads that in fact went nowhere. A score without a visible reason, and a pipeline without an audit trail, will produce confident, wrong output and give you no way to notice. A system that is auditable by default beats one that is merely fast by default, because the fast one quietly accumulates errors you cannot see.

> 💭 **The 95 that should have been a zero.** Imagine your scorer rates an account 95 out of 100 and you ship it straight to a touch. Now imagine the same score arrives with one line of explanation: "high score, hiring fifty SDRs this quarter." That detail tells you the account is an outbound agency that sells the exact service you pitch, an ICP conflict that disqualifies it, and the bare number would have let the message go anyway. The explanation is not decoration. It is the difference between catching the mis-score before it costs you an account and finding out after.

At solo scale, the tier-as-territory-split use disappears, because you have no reps to carve territory between. Berry's team-scale heuristic, that each rep should carry something like twenty percent tier-one, thirty percent tier-two, and fifty percent tier-three accounts, is a load-balancing rule for a sales team rather than a solo operator's concern. But the numeric-plus-tier-plus-explanation triple survives at any scale as a scoring-debug and learning artifact.

The judgment that drives this model, the ICP definition itself, the weights on each signal, the scoring weights, the positioning, is configuration, not capability. It is the thing that makes the system yours, and it belongs in a versioned, machine-readable store that every part of the targeting machine reads, rather than baked into the scoring code. Without that store, every execution tool produces, in the recurring phrase, slop at scale: plausible-looking output that is strategically incoherent because nothing told it what good looks like for your business. Chapter 10 covers how that store is built and where it lives. The point for targeting is that the ICP, the signal weights, and the scoring weights are the inputs you tune, and they live in one place.

> 🔑 **Section takeaway.** ICP matching, lead scoring, and account prioritization are one model of fit times intent at two grains, and a good score emits three things, a number to rank on, a tier for rule-based overrides, and a human-readable explanation that makes it debuggable. Keep the explanation visible so silent mis-scores surface before an account gets touched, and keep the ICP, signal weights, and scoring weights as versioned configuration rather than logic baked into the code.

## 7.0 Score Before You Pay: The Cost Gate

Here is the operational reason the scoring model runs in the order it does, and it is easy to miss: prioritization runs before paid enrichment, not after. Researching a single company's website to understand who it sells to runs roughly fifteen to twenty minutes. Across a two-hundred-account territory that is fifty-plus hours of human time, and that is before any per-record charge for verified contact data. Both the human-attention cost and the API cost are real, and you ration them with the score.

```mermaid
flowchart LR
    PULL["Merged TAM<br/>(287 unscored)"] --> PRE["Prescore on FREE attributes<br/>headcount fit, segment fit,<br/>hiring activity, cohort freshness"]
    PRE --> CUT["Hard-cut obvious misses<br/>(9 dropped: solo founders, over ceiling)"]
    CUT --> GATE>"$ spent only past this line"]
    GATE --> ENR["Enrich + verify the 278 survivors"]
```
*The order is load-bearing. Spend the enrichment budget on the full unscored pull and you burn a month of credits on companies you were never going to contact.*

The discipline is to mechanically pre-score the merged TAM on cheap-to-compute attributes and hard-cut the obvious misses before spending a credit. In the worked example, the 287-company merged pull was mechanically prescored on a small set of free attributes (headcount fit, segment fit, hiring activity, and cohort freshness), and the obvious misses were cut deterministically: nine companies dropped for being solo founders or over the size ceiling, leaving 278 to hand-review down to a final roster. The sub-ceiling rule was applied as a hard cut, not a soft penalty, while larger-but-still-in-band companies scored lower rather than being excluded outright. A separate build cut a list of just over two thousand contacts to a 433-contact shortlist with a scoring script before any paid enrichment, on the explicit logic that ICP-gating before enrichment saves a meaningful fraction of credit spend.

> 💭 **Paying to enrich the accounts you will never contact.** Suppose your merged pull is 287 companies and you send all of them straight to a paid enrichment step at a per-record charge. Only afterward do you score them and find that nine were solo founders with no team to sell into and dozens more sat over your size ceiling. You paid to enrich every one of those, accounts you were never going to contact, because you spent before you sorted. Prescore on the free attributes first, hard-cut the obvious misses, and the credits land only on the survivors.

There is a sharper economic reason this gate matters more now than it used to. As Michel Lieben observes, an agent can perform the work of many seats while you are charged for one, and a coding agent let loose on metered APIs can spend hundreds of dollars in credits with no one telling it to stop. The score-before-you-pay gate is therefore not merely an efficiency nicety. At agent scale it is budget survival. The order is the discipline: define the segment, source broadly and cheaply, prescore mechanically, hard-cut the obvious misses, and only then spend money to enrich and verify the survivors.

> 🔑 **Section takeaway.** Prioritization runs before paid enrichment, not after, because both human research time and per-record API spend are real and you ration them with the score. Mechanically prescore the merged pull on free attributes, hard-cut the obvious misses, and only then spend to enrich the survivors, a discipline that turns from efficiency nicety into budget survival the moment an agent can burn metered credits unattended.

## 8.0 Tiering: The Cut That Is the Decision

The output of scoring is a tiered roster, and the tier boundary is not a label, it is the decision about who gets your scarce attention. The widely used pattern is three tiers. Tier one is strong fit and a live signal: reach out now. Tier two is strong fit with no signal yet: a watchlist, contacted the moment a trigger fires. Tier three is adjacent or horizon fit, including companies that are technically over your size ceiling or sit in a crowded funnel where a referral path would beat a cold reach: a holding list, not a contact list today.

In the worked example the 278-survivor pool became a 32-row roster of fourteen tier-one, twelve tier-two, and six tier-three accounts. The tiers were provisional in a specific and important way: they were assigned on fit at scoring time, but the live-signal trigger that promotes a company to "reach out now" was pulled close to send time, not at scoring time.

```mermaid
flowchart TB
    FIT["FIT pull (early, can be done in advance)<br/>278 survivors scored on fit<br/>provisional tiers assigned"]
    TRIG["TRIGGER pull (late, tight window before send)<br/>fresh signals checked<br/>watchlist accounts promoted to 'reach out now'"]
    SEND["Pull, build, and send in one compressed window<br/>so the triggers stay fresh"]
    FIT --> TRIG --> SEND
```
*Your list is stale the day you pull it. Separating the early fit pull from the last-minute trigger pull is what keeps signals fresh at the moment of contact.*

This separation exists because of the staleness rule, one of the load-bearing operational disciplines in this whole chapter: your list is stale the day you pull it. A signal referenced weeks after it fired does not merely fail to help, it actively backfires, because it tells the recipient you found their news on a delayed feed and did not act on it. So the targeting machine deliberately separates the fit pull, which can be done early, from the trigger enrichment, which is done in a tight window right before send, and pulls, builds, and sends in one compressed window so the triggers stay fresh.

Two tiering disciplines are worth stating as rules. First, the tier-two watchlist is never cut. A strong-fit company with no current signal is not a reject, it is a company you have not yet caught at the right moment, and the trigger you are waiting for is itself useful method-state. Second, excluded companies are recorded with their exclusion reason rather than deleted, because the reasoning behind an exclusion is data you will want when you re-cut the pool later. A targeting system that throws away its own decisions cannot learn from them.

> 💭 **Same firmographics, different story.** Picture two accounts that tie on every scored attribute. For the first, you happen to be a genuine power user of their product and can name a specific thing their team is clearly struggling with, an angle only you could write. For the second, you have nothing specific to say beyond that they fit the profile. They are not equal targets. The first earns a top tier and the second drops one, not because the firmographics differ, but because a real reason to reach this account is itself a targeting input. Story-fit is decided when you build the list, not when you write the copy.

There is a story-fit axis that sits alongside firmographic fit in the tiering, and it is more decisive than its informality suggests. Beyond whether a company matches the profile, the question is whether you have an authentic, credible reason to reach this account specifically, a genuine angle that only you could write. In the worked roster, accounts were annotated and tiered partly on whether the operator had a real fit story: a power-user relationship with the product, overlapping domain experience, a credible reason the message could only be about them. One account was demoted to tier three specifically for lacking a story edge despite acceptable firmographic fit. Crawford's whole doctrine elevates this above a tiebreaker: the durable edge is having an insight matched to public data about why this prospect is in a particular situation, and that is a targeting decision made when you build the list, not a copywriting decision made later. Story-fit is why a smaller, sharper list beats a larger, blander one even when both match the profile on paper.

> 🔑 **Section takeaway.** The tier boundary is the contact decision, not a label, so tier one is strong fit plus a live signal, tier two is strong fit waiting on a trigger, and tier three is a holding list. Never cut the tier-two watchlist, record every exclusion with its reason so the pool can learn, separate the early fit pull from the last-minute trigger pull so signals stay fresh, and let story-fit, a credible reason only you could write, move accounts up or down.

## 9.0 The Economics of a Small List

The narrow-universe logic returns here as the constraint that makes everything in this chapter coherent, and it is grounded in a consistent body of evidence about list size and depth.

Smaller, tighter lists outperform broad blasts on reply rate, repeatedly and across independent datasets. Campaigns under fifty prospects reply at materially higher rates than campaigns over a thousand. Contacting one or two people per company outperforms blasting ten or more at the same company, and sequences targeting a few dozen recipients outperform sequences targeting hundreds. The direction is unambiguous even though the exact magnitudes vary by source. The mechanism is partly selection, because a tight list is a better-targeted list, and partly that a small list is the only one you can afford to research deeply.

```mermaid
flowchart LR
    SMALL["Small, tight list<br/>(< 50 prospects, 1 to 2 per company)"] --> DEPTH["affordable per-account depth"]
    DEPTH --> REPLY["higher reply + more decisive replies"]
    BIG["Broad blast<br/>(1000+, 10+ per company)"] --> SHALLOW["forced shallow touches"]
    SHALLOW --> NOISE["lower reply, mostly noise"]
```
*List size and per-account depth are the same constraint seen from two sides. The cost collapse of research is not permission to scale. Scale the list and the depth that made it work dissolves.*

> 💭 **The temptation to go wide.** Suppose the cost of researching an account drops from thirty minutes to a few seconds. The obvious move feels like scale: if each account is nearly free to research, why not take the list from two hundred to two thousand? Run that and the per-account depth that made the small list work dissolves, because two thousand accounts is more than one person can genuinely serve, and you are back to shallow, templated touches. The cheap research did not earn you a bigger list. It earned you the ability to go deeper on the same two hundred than was ever previously economic, which is the version that compounds.

This is where a friendly amendment to the no-scaling rule matters, because it sharpens rather than weakens it. The collapse in the cost of research does not only let you research the same small list faster. It makes a depth of treatment economical that never was. Jaleh Rezaei's point is the general case: you could not previously produce a genuinely tailored piece of content for every customer, in every deal, at every stage, because the unit economics never worked when a person had to make each one. When the research and synthesis behind each touch falls from twenty or thirty minutes to seconds, that constraint lifts, and the same two-hundred-account list can now carry per-account treatment that used to be affordable only for a handful of strategic accounts. So the amendment is not "you can now make the list bigger." It is "you can now go deeper on the same small list than was ever previously economic." The brake still holds: the moment you treat the cost collapse as permission to expand the list, the per-account depth that made the small list work dissolves, and you are back to volume.

There is a hard upper bound on how large a deeply researched list one operator can carry, and it is smaller than it feels. A mature, deeply worked named-account list of roughly a couple of hundred accounts is, in the account-based marketing literature, the workload of a small team, not a solo operator. Below ten accounts you are simply doing enterprise selling. Above roughly fifty, genuine one-to-one treatment cannot be maintained by one person. So the deliberately narrow universe is not only a strategic choice, it is what keeps the list a size the operator can actually serve at the depth the strategy requires. The bespoke nature of the work is itself the governor: a genuinely tailored, per-account deliverable is far harder to mass-produce than a personalized opener, so it self-limits the list to a size the channel can still tolerate. Targeting and capacity are the same constraint viewed from two sides.

A note on what good looks like in the numbers, because it shapes how you set targets when you act on a tight founder-weighted list. Senior people at small companies are a low-reply, high-value segment: they reply less often in raw terms, with founders, like other senior buyers, often replying under two percent on normal lists, but the replies they do give are more decisive and more valuable. So a tightly targeted list aimed at founders should expect low gross reply even when the targeting is working, with success showing up as opportunity value rather than reply volume. This is why reply rate alone is a poor scorecard for a targeting decision, and the full measurement treatment is Chapter 8. For targeting, the takeaway is to score and rank on fit, story, and signal, and to resist judging a sharply aimed small list against the gross-reply expectations of a blast.

> 🔑 **Section takeaway.** Small, tight lists outperform broad blasts on reply rate across independent datasets, because list size and the depth you can give each account are the same constraint seen from two sides. The collapse in research cost is permission to go deeper on the same small list, never license to scale it, and a founder-weighted list should expect low gross reply by design, with success showing up as opportunity value rather than reply volume.

## 10.0 The Targeting Machine, End to End

Pulling the pieces together, the spine of building and ranking an account set runs as a sequence, and the order is itself the discipline.

1. Define the ICP as a written hypothesis, layered firmographics then technographics then behavior, held as a range you will correct against outcomes.
2. Source the TAM by merging two or more cheap, near-disjoint sources, a structured source for coverage of the youngest companies and a semantic or seed-based lookalike for the long tail, deduplicated on domain.
3. Define, do not filter your way into the segment: pull broad, then qualify every candidate against a plain-language definition, matching on the precise language the right companies use about themselves.
4. Prescore mechanically on cheap attributes and hard-cut the obvious misses, before spending any enrichment budget.
5. Score on fit and intent at two grains, emitting a numeric value, a tier, and a human-readable explanation, with deterministic floors layered on top and the explanation kept visible so silent mis-scores surface before an account gets a touch.
6. Tier into a roster where the tier boundary is the contact decision, never cutting the tier-two watchlist and recording every exclusion with its reason.
7. Pull the trigger enrichment close to send time, separating the early fit pull from the last-minute signal pull so the triggers stay fresh, and promoting watchlist accounts to "reach out now" only when a fresh signal fires.

```mermaid
flowchart TB
    A["(1) Define ICP<br/>(written hypothesis, layered, held as a range)"]
    B["(2) Source the TAM<br/>(merge structured + lookalike + seed, dedupe on domain)"]
    C["(3) Define, do not filter<br/>(qualify against a plain-language definition)"]
    D["(4) Prescore + hard-cut<br/>($ spent only past here)"]
    E["(5) Score on fit x intent<br/>(numeric + tier + visible explanation)"]
    F["(6) Tier into a roster<br/>(the tier boundary is the contact decision)"]
    G["(7) Trigger enrichment at send time<br/>(pull, build, send in one tight window)"]
    A --> B --> C --> D --> E --> F --> G
    M["287 merged → 278 survive the hard-cut → 32-row roster → 14 contacted now"]
    G -.-> M
```
*Each step rations the one resource that actually binds: your capacity to genuinely research and reach a small number of well-chosen accounts.*

> 🔑 **Section takeaway.** The spine runs in a fixed order, define, source, qualify, prescore, score, tier, then trigger, and the order is itself the discipline, because each step rations your scarce capacity to research and reach a few well-chosen accounts before the next step spends it. Everything downstream, the message, the channel, the cadence, the measurement, sits on this list, and none of it can rescue a list built badly.

## 11.0 Where This Chapter Connects

The work of this chapter is unglamorous and decisive. It produces no copy and books no meetings directly, it produces a ranked list and the reasoning behind it. But because selection leads wording by a wide margin, the ranked list is where most of the outcome is already determined. Build it from defined segments rather than filtered tags, source it from merged cheap sources rather than one expensive one, rank it on fit and fresh signals rather than fit alone, keep the scoring auditable so its mistakes are visible, and ration your attention with a score before you spend a dollar. Then keep the list deliberately small, because its size and the depth you can give each account are the same constraint.

That ranked list is also the hand-off, the input every later discipline consumes.

| What this chapter produces | Becomes, downstream |
|---|---|
| A ranked, deduplicated account roster | The input Chapter 4 turns into a specific, verified reason to reach each account. |
| The who-they-sell-to segmentation and the story-fit angle | The raw material Chapter 5 turns into a message that proves you understand the business. |
| Fit-qualified accounts plus the signals that prioritize them | The named outbound plays Chapter 7 composes from list, reason, and message. |
| The staleness rule and the trigger-at-send-time discipline | The cadence and timing mechanics Chapter 6 develops, and the conversion economics Chapter 8 measures. |

> 🔑 **The one idea to carry out of this chapter.** When outbound is not working, look at the list before you touch the words. Build it from defined segments rather than filtered tags, source it by merging cheap disjoint pulls, rank it on fit and fresh signals with an auditable score, ration your attention with that score before you spend a dollar, and keep the list deliberately small, because its size and the depth you can give each account are one constraint. The ranked list is where most of the outcome is already determined, and every later chapter either inherits its quality or starves for the lack of it.
