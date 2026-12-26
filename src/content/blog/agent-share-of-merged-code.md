---
title: "Claude Writes Nearly 100% of Anthropic's Code. My Repositories Say 66%, 14.5% and 40%."
description: "Anthropic's number cannot be checked from outside. Mine is a floor: agent-authored share across eleven repositories, measured from commit metadata."
pubDate: 2026-12-26
category: "AI"
tags: ["ai", "programming", "software-engineering", "technology", "ai-agents"]
heroImage: "./agent-share-of-merged-code/images/VISUAL_1_cover_1.png"
---

Boris Cherny created Claude Code. On December 21 he wrote, "Today it's nearly 100%, and I haven't written a line by hand in over a year." I run agents on everything I build, so I counted what they wrote for me. Across four personal repositories, 66% of the commits that reached the default branch this year carry an agent's name or trailer. Across the seven work repositories I have checked out, the same count gives 14.5%. Add one bot account that signs nothing and it is 40%. One method, three numbers, and none of them is nearly 100%.

![A brass balance scale on a dark slate table, a tall stack of glowing amber cards on the left pan, a few brass weights on the right, the beam level.](./agent-share-of-merged-code/images/VISUAL_1_cover_1.png)

*The claim is tall. The weights are few. The beam is level.*

## Three scopes, three numbers

The essay is called "We are entering the software singularity," which Cherny defines as "the point at which software becomes faster to build than to plan." The trajectory is the part everyone quotes: "When Claude Code launched in February 2025, Claude wrote a low single-digit percentage of the code merged at Anthropic. Fifteen months later, it wrote more than 80%." Hacker News gave it 906 points and 1,331 comments as of December 26; one of the top replies called it a "sales pitch from the token salesman"; on Lobsters it sat at minus four.

The essay never says what a unit of code is. Lines, commits, changes and pull requests would each give a different number. Anthropic's research team published a post the same day that does define the unit, and it is a different claim. It counts the "daily share of changes merged into our main codebase" by the company's internal agents, "rising from 0% in February 2026 to 96.4% on November 30." That curve starts at zero in February 2026, a year after the essay's Claude had already been writing code. On Lex Fridman's podcast Cherny gave a third number, 100% "for about a year," for the Claude Code repository alone. Three scopes, three numbers, no shared denominator, and all three are the company grading its own work. None of that makes the numbers false; it makes them a disclosure, the way a company's earnings are a disclosure: precise, dated, and produced by the people it describes. Precise is not the same as checked.

## Nobody can check it from outside

The public numbers measure something else. GitHub's Octoverse reports that "developers start more than 40% of pull requests with an agent," which counts pull requests started and claims nothing about who wrote the code inside them. GitHub's merge data does say that pull requests agents start are merged within two weeks about as often as everyone else's, 90% against roughly 86%, which tells you something about whether the work lands and nothing about who wrote it. Sundar Pichai said in April that 75% of Google's new code is AI-generated, a share that had tripled in about a year and a half. Microsoft's Satya Nadella said a year earlier: "maybe 20 to 30 percent of the code that is inside of our repos today in some of our projects." TechCrunch noted that it is unclear how either company decides what counts.

The only method an outsider has is commit metadata. Claude Code appends `Co-Authored-By: Claude <noreply@anthropic.com>` by default. Codex CLI enforces its own trailer in source. Copilot's arrived as a VS Code setting this year, and Gemini CLI has no default at all. Trailers vanish in squash merges, users ask for opt-outs, and some projects strip them in CI. The deepest problem is quieter. A June preprint that scanned 180 million repositories found 850,157 Claude Code commits by combining several signals, of which the bot-account lookup that most adoption studies rely on recovers 3.3%, a 30-fold gap. Many agent commits, the authors write, are "entirely 'silent,' modifying code under the developer's own identity with no distinguishing marker."

![A tall glass jar on dark slate filled with brass coins, with many more brass coins scattered on the slate outside the jar.](./agent-share-of-merged-code/images/VISUAL_3_jar_1.png)

*The jar is what the count sees.*

## What I measured

So I measured the only thing I can defend: my own history, with the classification rule fixed before I looked at the result. For each repository I took the default branch and read every commit's author, committer and message. A commit counts as agent work if an identity matches an agent name or if the message carries a co-author trailer naming a model. The trailers in my history name a dozen model variants, the most common of them Claude Sonnet 4.6.

The personal repositories come to 1,239 of 1,937 commits, 64%, and 66% for 2026 alone. The work repositories come to 274 of 1,892, which is 14.5%. In one of those, 441 of 1,411 commits came from a bot account that leaves no trailer at all; count that account and the work share is 40%. I left out the repository where an hourly job commits on the agent's behalf, because 371 commits at 100% would say more about the cron than about me.

Month by month, the share across all eleven repositories went from 18% in April to 74% in July and 91% in August, then 100% from September to November. September was 57 commits, October 26, November 88. The number describes the volume as much as the habit, because 57 commits in a month is quiet for one person and an agent. In December it dropped to 37%, because 165 commits landed under my name with no trailer in a single work repository. The metadata cannot tell you what wrote them. That is what a floor is.

Every figure here is a floor. The count misses any bot identity I did not think of, any agent that signs nothing, and anything on a branch that never merged. A trailer proves that a model was involved; it does not prove the model wrote every line.

![Three brass bars on dark slate: tall on the left, about a fifth of it in the middle, about two thirds of it on the right.](./agent-share-of-merged-code/images/VISUAL_2_bars_1.png)

*Personal 66%. Work 14.5%. Work with one bot account 40%. All floors.*

## The part that holds

The half of Cherny's essay that survives contact with my repositories is the planning half. "We have since given up on long-term roadmapping," he writes, "and instead focus on improving our process for iterating and figuring out what to build next." And later: "most of the work it takes to build software is no longer the coding; rather, it is articulating what should be built: the product problem, the high level system design, the process for verifying assumptions."

Anthropic's own data, which nobody can check either, backs the direction. In October, about "75% of analysis and building tasks" ran at autonomy level four or above, "compared with only 14% of deciding tasks, like choosing what to work on next." Building is nearly automated. Deciding is not. That matches my week. I write the problem, the constraints and the checks, the agent executes, and my corrections tend to go to the specification rather than the code.

## Review is what does not scale

The essay's most alarming sentence is not the one everyone quotes. in March Cherny shipped a bug that made Claude forgetful for two weeks, "a change that made it past every human and automated check we had." On the podcast he described the end state plainly. Code review, then the decision to merge: "This is now fully automated."

The Claude Code team's own review write-up sets rules I would keep. "An agent's approval never counts as a person's." "Whoever prompted the change is on the hook for it." Most of their pull requests "merge with at most one human in the loop, who can be the author." METR's audit of Anthropic's controls, published the day after the essay, shows what one human in the loop is up against: of 861 attack trajectories injected into the production monitoring pipeline, classifiers blocked 15%, human reviewers saw 2%, and none were escalated. The attackers had advantages no real insider would have, including prior knowledge of the vulnerabilities, so read the unblocked share as a worst case. Sloppy attacks fared worse: of 781 injected, 45% were blocked and five were flagged by a person. What lands is changing: GitClear's 2026 analysis of 623 million changed lines found refactoring down 70%, copy-paste within commits up 41% and duplicated blocks up 81%; DORA's 2024 report tied a 25% rise in AI adoption to a 7.2% drop in delivery stability.

![A brass drafting compass on dark slate drawing a glowing amber arc across a blank sheet, finished brass gears at the edge.](./agent-share-of-merged-code/images/VISUAL_4_compass_1.png)

*The work that remains is deciding.*

## What I do with a floor

I measure monthly, with the same command I used here, and I read the result as a floor. I leave the trailers on. I hold one rule above the share: a person signs for each change, and that person is whoever prompted it, because an agent's approval, however well reasoned, carries no one's accountability. My working hours go into the specification, the decomposition and the checks, which is the part of the essay I recognise.

A number nobody can check is a slogan. A floor you measured yourself is a plan.
