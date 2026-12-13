---
title: "Inference Engineering Is the New DevOps. Except It Arrived Top-Down."
description: "Agents now burn 24x the tokens of human requests. A discipline is growing around the invoice: routing, caching, compaction, GPUs. DevOps was a movement; this one arrived with a pricing page."
pubDate: 2026-12-13
category: "AI"
tags: ["ai", "software-engineering", "programming", "devops", "technology"]
heroImage: "./inference-engineering-serving-layer/images/VISUAL_1_cover_1.png"
---

The routing config for my own AI stack has more impact on my monthly bill than anything I write in a prompt. Three models sit behind a fallback chain, ordered by cost. Requests go to one endpoint over another because one provider's API throttles while its coding endpoint answers. Compression runs on a cheaper model than generation, and a context audit decides what every agent loads. None of that is prompting. All of it is engineering. For months I had no name for it.

November handed me two things on the same day: a name and a price war to attach it to.

On November 17, 2026, The Pragmatic Engineer published "Inference engineering for software engineers," by Gergely Orosz and Ivan Klaric. The subtitle asks the question of the moment: "When is the right time to drop APIs provided by the frontier AI labs, and what about choosing models & providers, caching, dedicated GPUs, KV cache concerns, and more?" The same day, OpenAI shipped GPT-6.2 Astra at input and output prices 20% under GPT-6 Astra's, with a 60% cached-input cut, and Microsoft launched MAI Code 2 advertising "96% of Claude Opus 5.5's performance at just 5% of the cost." Pricing and discipline collided on a Tuesday. That collision is the whole story.

![A brass balance scale on dark walnut: the left pan holds one tiny glowing amber cube, the right pan a tall stack of glowing cubes.](./inference-engineering-serving-layer/images/VISUAL_1_cover_1.png)

*The prompt sits on the left. The serving decisions outweigh it.*

## The invoice that compounds

On February 6, agents used more tokens than humans on OpenRouter for the first time. By November, agentic API keys were sending 79% of all tokens, up from 19% the previous December. Agent requests are built differently: the average agentic request carried 86,200 tokens in October, against roughly 3,500 for keys classified as human, a gap of about 24x. Agent conversations run 112 turns; human ones run 6.

Running agents company-wide, Uber's engineering team wrote the mechanism in two sentences: "Every turn re-sends the full conversation history, project context, and tool results. Anything that reduces the per-request payload compounds across the session." Uber also wrote down the cost equation every fleet operator implicitly optimizes: users × sessions per user × turns per session × requests per turn × tokens per request × price per token. Human chat multiplies the first factor. Agent work multiplies the middle. At fixed headcount, the token bill grows superlinearly with agent capability.

Over the same year, the average price per token on OpenRouter fell 84%. Paid tokens grew 52x while spend grew 8.4x. Prices collapse; the invoice climbs anyway, because the middle of that equation grows faster than any discount. You cannot prompt your way out of a multiplication problem. You engineer the multiplicands.

![A night railway where each wagon carries a progressively taller stack of small glowing amber crates, seen from the side.](./inference-engineering-serving-layer/images/VISUAL_2_chart_1.png)

*Every turn re-sends the full history. The payload compounds across the session.*

## The levers, with price tags

The discipline manipulates a short list with numbers on it, as of December 2026; they will move.

Prompt caching is the first lever. On the classic terms, a cached input token costs 0.1x the standard rate. On the newest flagships the floor dropped again: OpenAI reads cache at 0.05x on its GPT-6.x models, "discounted up to 95%," and Anthropic prices cache hits at 0.05x on Opus 5.5 and Sonnet 5.5, and 0.025x on Fable 5.2, a 97.5% discount. Writes carry a premium instead: 1.25x for the short lifetime, 2x for the hour. OpenRouter's platform view says an uncached input token costs "nearly 8× as much" as a cached one, an output token "28× as much."

Run the arithmetic on a typical agentic session; the numbers are mine. A 100,000-token working prefix, re-sent across 100 turns, is 10 million input tokens. Uncached at Sonnet 5.5's $2 per million, that is $20 in input alone. Cached: one write at $2.50 per million, then 99 reads, 9.9 million tokens at $0.10 per million: $1.24. About 94% lower, before touching the model, the prompt, or the task. This is why Orosz's explainer on X says "reading from the KV cache is very cheap": the discount is now deep enough that cache architecture often outweighs model choice.

Model routing is the second lever. The Pragmatic Engineer piece walks a Sonnet 5.5 workload at $5.46 per task against Kimi K3 at $2.00, a 60%+ gap. Uber's finding is sharper: the subagent model default was "the most impactful lever," and the frontier shifts often enough that the assignment is a recurring decision.

The third lever is context discipline; Uber's post is the most specific public example. They cap automatic compaction at 400,000 tokens "even for 1M context window models," balancing model quality against cache bursts and repeated input cost. They found that pre-loading tool schemas for more than 100 installed tools added roughly 50K to 70K tokens to the first prompt of every session. Those tokens were re-sent on every turn. They removed the preload. They tuned cache lifetimes to human behavior: one hour for interactive sessions, because engineers idle past five minutes and shorter caches expired into full-price rebuilds; five minutes for subagents.

The fourth lever is a capital decision wearing the discipline's clothes: dedicated GPUs. A B200 rents for $7.49 to $8.99 per hour on the major clouds as I write, an H100 for about $4.29. That is the hardware side of Orosz's own analogy for all of this, the AI version of the "build vs buy" dilemma.

## What Uber proves, and what it doesn't

Uber is the existence proof that this pays, and the best evidence of where the savings come from. Weekly agentic requests grew 9.4x from February to August. Cost per session fell 52% from its June peak; cost per 1,000 model requests fell almost 34%, with the model held constant. Their own summary of how: by "eliminating wasted, zero-value token consumption" instead of chasing cheaper unit prices or downgraded tooling. The best public cost-engineering result I know of came while still paying per token, on rented models. The savings came from defaults, caching, routing, and compaction, all of which are available on a frontier API.

The Pragmatic Engineer piece gives the wider map, a three-stage path typical for startups: frontier lab API, then an open model on a multi-tenant inference provider, then dedicated GPUs. Gates sit between the stages, and the gates are qualitative; no public threshold exists. "Per-token costs only become important with non-trivial levels of user activity." Moving to dedicated GPUs "implies significant budget commitments." The tell that you have outgrown multi-tenant APIs is a list of symptoms: "Hitting rate limits, performance consistency problems, and overpaying for usage."

![Three brass platforms of increasing size on dark slate, linked by rails, with tiny glowing crates advancing through them.](./inference-engineering-serving-layer/images/VISUAL_3_diagram_1.png)

*Frontier API, multi-tenant open-model API, dedicated GPUs. The gates are qualitative.*

## The analogy, tested

"Inference engineering is the new DevOps" is my phrase. It appears nowhere in the piece's free sections and, as far as I can find, nowhere else before it. I want to use it anyway.

DevOps assembled itself from the bottom. At Agile 2008, Patrick Debois and Andrew Shafer tried to run a birds-of-a-feather session on "Agile Infrastructure" and, in John Willis's telling, "no one came." In June 2009, John Allspaw and Paul Hammond gave the talk that changed the weather: "10+ Deploys Per Day: Dev and Ops Cooperation at Flickr." The talk excited Debois into launching a two-day conference in Ghent that same year. The term DevOps is literally that conference's name, which Willis calls "an accident." Culture, Automation, Measurement, Sharing arrived in 2010, coined by practitioners, for practitioners.

Against inference engineering, it fits in one deep way: both name a layer that becomes real when the old division of labor stops being economical. Deploy frequency made the dev-to-ops handoff the bottleneck; token volume made the prompt-to-serving handoff the bottleneck. Both were practices before they were names; as Kiely puts it, when ChatGPT launched "there were perhaps a few hundred inference engineers in the world, and they didn't call themselves that."

Then it breaks, twice. DevOps was culture-first and bottom-up, a movement of BoFs and unconferences. Inference engineering is capital-first and top-down: its definitive book is written by an engineer at an inference provider, its definitive deepdive interviews three inference providers, incentives nothing like DevOpsDays. A credential is already on the roadmap: CNCF announced a Certified Kubernetes Inference Engineer exam at November's KubeCon, for 2027. DevOps took years to institutionalize. This discipline was born institutionalized.

What survives the test: inference engineering is to token economics what DevOps was to deploy frequency. Same trigger, a discipline condensing around a newly expensive handoff. Different deliverable: DevOps got more deployment from the same people; this gets the same deployment for fewer dollars. One grew from a conference nobody attended; the other arrived with a pricing page.

![A dark night construction site where a tall crane lowers a fully built glowing floor onto the top of a tower.](./inference-engineering-serving-layer/images/VISUAL_4_illustration_1.png)

*DevOps was built bottom-up. This discipline arrives top-down, certified and priced.*

## The honest counter

The strongest case against all of this comes from its own evangelists. Orosz, in March: "the discipline of inference engineering still seems to only make sense for a subset of tech companies. To justify investment in inference engineering, you need to be spending big money on inference from vendors." If your invoice has three zeros instead of seven, the levers that matter are the boring ones: turn on caching, pick a cheaper default model, stop preloading 100,000 tokens of tool schema. That is a checklist. A discipline is judgment that outlives the tooling.

The second counter is that the levers are becoming defaults. OpenAI enables prompt caching by default; Anthropic's managed agents run it "Always on." The platforms are absorbing the engineering as fast as it is named. On Hacker News, under a different inference-engineering guide, a practitioner put the abstraction critique plainly: "A bootstrap agent can do all these by reading the engine-model cookbooks." Manual inference engineering has a short half-life as a differentiator at the API layer.

The third counter is the denominator. API prices fell all year; GPU hours rose. Nebius's October notice was its second hike of 2026, taking an H100 from $3.85 to $4.50 and a B200 from $7.15 to $8.50. And the market's revealed preference is loud: open-weight models handled 73% to 78% of OpenRouter tokens by November, yet closed-weight models still took nearly three-quarters of every dollar. The expensive agentic work still flows to the frontier, and the frontier rents by the token.

## What I run

I do not own a B200, and I am not shopping. What I run is the checklist-plus: the cost-ordered fallback chain, endpoint routing, compression on a cheaper model, the context audit, caching left on. It is the same discipline at a scale where the B200 question never comes up. Uber's cost equation works on mine.

The lever moved this year, and it moved for everyone at once. DevOps asked who owns deploys. Inference engineering asks who owns the multiply: the turns, the retries, the re-sent history, the cache that expires while someone gets coffee. For most of us, owning the multiply will never mean renting GPUs. It will mean knowing, without opening a dashboard, which of Uber's six factors our last architectural decision just increased.
