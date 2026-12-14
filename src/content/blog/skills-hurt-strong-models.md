---
title: "CLAUDE.md Is Not Configuration"
description: "A 337,000-star plugin cost the strongest model in the test 10.7 points and nearly tripled its cost, while helping the weakest. Rules that must hold belong in an exit code. And the code still wins."
pubDate: 2026-12-14
category: "AI"
tags: ["ai", "programming", "software-engineering", "artificial-intelligence", "technology"]
heroImage: "./skills-hurt-strong-models/images/VISUAL_1_cover_2.png"
---

I maintain dozens of skills for the agents I run. When I audited my own context overhead this year, the descriptions of those skills alone cost about 4,800 tokens per session before anyone typed a word, on top of roughly 18,000 tokens of tool schemas. I had never re-tested a single one of them after a model upgrade. I kept them because they used to help.

Then four days in December produced three posts that explain why "used to" is the only honest tense.

![A heavy dark walnut door with a solid brass deadbolt engaged, beside an open instruction manual with softly lit blank pages.](./skills-hurt-strong-models/images/VISUAL_1_cover_2.png)

*The manual is advice. The bolt is enforcement.*

## The 432-run benchmark

On December 12, Randal Olson published "The Superpowers plugin is probably making your AI coding agent worse." Superpowers, maintained by Jesse Vincent, has 337,504 GitHub stars and encodes a development process in prose: write a specification, write a plan, then code. Olson, whose byline reads Applied AI Engineer at OpenAI, ran 42 real coding issues through Codex CLI 0.174.0 on GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna, with and without Superpowers version 7.0.2. That is 432 scored runs, and "every patch had to pass all the required checks to count as a solve."

Pooled solve rates, plain to Superpowers: Sol fell from 65.5% to 54.8%. Terra fell from 56.0% to 53.6%. Luna, the weakest model, rose from 27.4% to 34.5%, and all three ran slower with the plugin. The cost moved the wrong way: "With Sol, median estimated token cost per issue rose from $0.75 to $2.19."

His own summary, after years of holding the opposite belief: "I long believed that the rigorous development practices enabled my coding agent to build better software, even if it took longer and cost more. That no longer seems to be the case with frontier coding models."

Be as careful with this benchmark as he is. It prints no confidence intervals, it covers one plugin, one harness, one vendor's models, and the person who ran it is employed by that vendor. Hacker News gave it nine points, and no replication has surfaced. Olson himself writes, "I haven't tested each step on its own, so I can't say which ones account for the slowdown or the drop in Sol's solve rate."

![Three rows of two brass bars on dark slate: the right bar is shorter in the top row, nearly equal in the middle, taller at the bottom.](./skills-hurt-strong-models/images/VISUAL_2_bars_1.png)

*Same plugin, three models. Sol drops, Terra holds, Luna climbs.*

## What it doesn't say

It does not say skills are bad. On the weakest model the same plugin gained 7.1 points, and Olson's reading is plain: "Superpowers might be better suited for smaller, less performant AI coding models." Anthropic describes "hundreds of them in active use", with "Verification skills" having "the most measurable impact on Claude's output quality internally." OpenAI recommends skills as progressive disclosure.

And prose can fix what prose breaks. The same day Olson's post went up, Superpowers shipped version 7.1.0 with revised instructions. In Cursor CLI, the agent had deleted uncommitted notes and a scratch script in 24 of 24 runs on 7.0.2. With the revised instructions alone: none of 9.

What the benchmark does say is narrower, and worse for how most of us work. The value of a set of instructions depends on the model reading it. A process that rescues a weak model can micromanage a strong one. Constraint research points the same way, with one caveat: it counts constraints, while a plugin prescribes steps, and it involves no coding. Across 15 models, "Reliable instruction following breaks down beyond 5-6 simultaneous constraints," and the strongest drops below 50% once seven are in play. Olson's guess is that part of the plugin tells stronger models "how to do things they can already decide for themselves." Anthropic reached the same conclusion about its own system prompt: "We removed over 80% of Claude Code's system prompt for models like Claude Opus 5 and Claude Fable 5 with no measurable loss on our coding evaluations." They "were overconstraining Claude Code, both through our system prompt and in our CLAUDE.md files and skills."

Your skills carry no version number for the model they were written against.

## Rules that must hold

Performance is one problem; compliance is another, and two field reports landed the same week.

On December 13, Ajay Chavda, who ships an open source CMS called Hatamoto with a Superpowers-style skill set on the Pi harness, published the number Olson's benchmark could not give me: how often written rules fail in production. "Since 26 October a small extension has logged every tool call it blocked, and the count reached 3,787 by 13 December." Every one of those blocks "was a model breaking a rule already written in the skill text." A reviewer tried to edit code it was supposed to only read, and an orchestrator pushed a branch it was told to hand to a gate runner. The number is his own, with no logs published, and it cuts both ways: 3,787 times the prose did not hold, and 3,787 times the gate did.

What he trusts is the gate. "The ship gate decides by exit code: tests green, a review file present, zero open P0 or P1 findings, screenshots that match the agreed mockup. It approved 869 runs for shipping with no person signing off."

Three days earlier, Spotify measured the same failure and found the deeper cause: their Android codebase is mid-migration from RxJava to Kotlin coroutines, the repo's AGENTS.md says not to add new RxJava, and two small tasks, run by three models with the same prompt, never mentioned the migration. "On the pre-migration code, 73 of 88 attempts added new RxJava. That's 83%." Every model finished the task every time, yet "On the migrated code, 0 of 85 did. Not fewer. Zero." Their reading: "The agents weren't choosing the legacy pattern. They were inheriting it." And when docs and code disagree, "the code wins."

Finishing the migration also made the work 24% cheaper on average across twelve randomized pairs, with a 95% confidence interval of 11% to 35%. Their conclusion about the layer most of us rely on: "written instructions like AGENTS.md are the weakest control."

![A dark stone wall in three layers: a solid brick foundation, a locked brass gate in the middle, a blank paper sign taped on top.](./skills-hurt-strong-models/images/VISUAL_3_layers_1.png)

*The code is the foundation. The gate is enforcement. The sign is advice.*

## Three layers, weakest last

Layer one is the code. A half-migrated module, in Spotify's words, "doesn't just keep its old code. It actively teaches every future agent to write more of it." No rule survives a codebase that contradicts it, so fix the code, keep a lint on the boundary so the pattern cannot creep back, and only then spend words on telling the agent what you want.

Layer two is the exit code. Claude Code's documentation says it outright: "Claude treats CLAUDE.md files as context, not enforced configuration," and "Use settings for technical enforcement and CLAUDE.md for behavioral guidance." A PreToolUse hook that exits with code 2 blocks the action. Codex and Cursor accept the same exit code for the same purpose.

OpenAI's own guidance pairs the two: "Pair AGENTS.md with infrastructure that enforces those rules: pre-commit hooks, linters, and type checkers." On Chavda's Hacker News thread, a reader put the divide in one line: "Anything in AGENTS.md, skills, prompts is merely a suggestion." Spotify's routing plugin works this way: its first version was rules in CLAUDE.md, and "The rules were advisory, not enforced. Claude could ignore them." The current version is a hook that blocks, by default, any read over 350 lines and redirects the agent to a cheaper reader.

The gate has its own cracks: all three vendors' hooks fail open by default when the hook errors, and Cursor's docs list "Hook failed, action proceeds" as the expected outcome. A gate that crashes is a gate that isn't there, so set the failure mode to block where the harness supports it. Another reader put the limit well: "Deterministic gates are, ultimately, just part of the prompt and therefore can get ignored too." Not when the harness blocks the action. An exit code is a floor, and floors need inspecting too.

Prose comes last, and it still earns its place, because it carries what the model cannot derive: the gotchas, the conventions, the definition of done. Anthropic's own test for a skill: "A skill that restates what Claude would do by default adds context without adding value."

![A brass turnstile on dark slate: small glowing amber crates pass through its arms while one oversized crate is stopped flat.](./skills-hurt-strong-models/images/VISUAL_4_turnstile_1.png)

*The hook lets small reads through and stops the expensive one.*

## What I do now

Every skill I keep gets sorted into one of three piles. Knowledge the model cannot invent stays and grows. Process the model already chooses gets deleted, or shrunk to what the task needs and what "good" looks like, which is Olson's own advice: "If your instructions lock in how the AI agent solves a problem, you leave little room for the AI agent to find better solutions in the future." Rules with a checkable condition move to a gate, the cheapest being a lint in CI; my hook for oversized reads is still a to-do, the audit is done.

And after every model upgrade, I run a handful of my own tasks with and without each skill that survived the cut, because the only benchmark that predicts whether a skill helps my work on the next model is my work on the next model. Olson's benchmark repository ships instructions to rerun his comparison. The habit matters more than his numbers, which will age the moment the next model ships.

"A skill is a bet about a specific model." The summary is mine. His is shorter: "When you upgrade your model, don't assume the instructions and skills you relied on still help. Test them again."
