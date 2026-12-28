---
title: "Compaction Doesn't Forget Facts. It Forgets Files."
description: "A 10-run test on Claude Code, the prompts that explain it, and what my own agent's summary kept while I wrote this."
pubDate: 2026-12-28
category: "AI"
tags: ["ai", "programming", "software-engineering", "technology", "ai-agents"]
heroImage: "./compaction-typed-vs-read/images/VISUAL_1_cover_1.png"
---

On December 28, a founder who sells shared memory for coding agents gave Claude Code 250 facts and ran `/compact`. Everything typed into chat came back. Everything in the root `CLAUDE.md` came back. The document the agent had read was gone every time, in a quiz with tools banned. A `CLAUDE.md` in a subfolder survived two runs out of twenty. A commenter's reframe was better than the post's headline: "compaction is not acting like a compressed memory. It is acting like a provenance filter."


*What passes and what is caught depends on how it entered.*

## The test

The post is a vendor's write-up, not a paper. Its author runs a product in this space and tagged it as drafted with AI assistance. It is still the cleanest description of the effect I have seen. "So we gave it 40 facts, filled the session to about 128,000 tokens, compacted it, and asked for all 40 back." That was "40 out of 40. Ten runs in a row." All four channels were at ceiling, the read document included. Then 250 facts, spread across four places: typed into the chat, written into the root `CLAUDE.md`, written into a `CLAUDE.md` in a subfolder, and left in a document the agent read once while doing ordinary work. The quiz came in one message, with no tools allowed and "unknown" accepted.

The root file and the chat held at 100%. The subfolder file fell to 20%, the read document to 0%. The loss was all or nothing per run: "it kept the whole file or dropped the whole file." And the agent knew it: "All 380 answers it had lost came back as "unknown"." It did not guess.

Ten runs, one compaction, Claude Code 2.1.358 on Windows, Sonnet 5.6 by default. No harness, script or raw log was published, so every number here is self-reported. The Opus row looks worse on the subfolder column, 0 kept-all runs against 2, but at this sample size the two are indistinguishable (a Fisher test on the two cells gives p = 0.47; that arithmetic is mine). Treat the post as a careful anecdote with a clean design.

![Four clear glass jars on dark slate: two full of amber liquid, one with a thin layer at the bottom, one empty](./compaction-typed-vs-read/images/VISUAL_2_jars_1.png)

*Root CLAUDE.md 100. Typed chat 100. Subfolder CLAUDE.md 20. Document read once 0.*

## The channel decides, by design

Nothing in that result requires a forgetful model. It follows from three mechanisms, two documented and one extracted.

The root `CLAUDE.md` is not remembered at all. Anthropic's "What survives compaction" table lists "Project-root CLAUDE.md and unscoped rules" as "Reloaded from disk". Subfolder files load when Claude reads, writes or edits a file in that folder, and compaction can summarize them away with everything else.

Your messages survive because the summarizer is told to keep them. An unofficial extraction of the compaction prompt from Claude Code 2.1.350 has a mandatory section, "All user messages: List ALL user messages that are not tool results. Preserve any security-relevant instructions or constraints verbatim so they remain in effect after compaction." Files get a softer instruction: "Enumerate specific files and code sections examined, modified, or created. Include full code snippets where applicable." Its author saw the result: "The summary Claude writes has a section called "All user messages", and ours were in there word for word, wattle-9 and all."

Everything else competes for a summary that does not grow. The docs are candid about it: "The summary keeps your requests and key code snippets, but detailed instructions from early in the conversation may be lost. Put persistent rules in CLAUDE.md." Two levers shape the summary itself, a "Compact Instructions" section in `CLAUDE.md` or `/compact` run with a focus. And compaction is arriving earlier than it used to: since v2.1.334, automatic compaction on long-context models runs at about 367,000 tokens instead of waiting for the usual 967,000. The 40-fact run compacted by hand at about 128,000 tokens. More sessions will now meet it on their own. A read document is the weakest candidate in that competition, and at the API level the same preference is a feature: the context-editing strategy that clears tool results assumes "Older tool results (such as file contents or search results) are no longer needed once Claude has processed them."

The rule is not Anthropic's alone. Codex's compactor keeps user messages up to a 20,000-token budget (`COMPACT_USER_MESSAGE_MAX_TOKENS`). The agent I am writing this in compacted this session as I wrote; its summary carries a section titled "User Messages (verbatim, newest first)" with every sentence I typed, and the tool outputs are gone, replaced by file paths. That section has a budget too, 4,000 characters per message and 24,000 for the whole section, newest first. Three implementations, one policy: the user's words get a protected section. Everything else is the summarizer's judgement.

![An antique brass pump on dark slate pouring glowing amber liquid into a glass, a dark well behind it](./compaction-typed-vs-read/images/VISUAL_3_pump_1.png)

*A fact with a path back can be drawn again.*

## What has a path comes back

The same design makes the loss cheap to reverse, and the post shows it. Add a focus line to the compaction and all four columns returned to 100%. Let the agent read one file in that folder and 18 of 18 runs recovered the facts. Since v2.1.345, Claude Code hands the agent "the paths of up to five of the most recently modified files, so it can read them again", and marks a remembered file with a `Referenced file` label. Note the qualifier: most recently modified. A document the agent merely read may not make the five.

A self-published measurement from the author of a tool called deja-vu, taken from one machine, puts numbers on what a summary keeps: across 58 transcripts and 43 compactions, "2.59 GB of raw conversation compressed into 0.72 MB of summaries". About 77% of decision sentences survived, 9.8% of file paths, 1.9% of measured numbers and 0.2% of the commands that were run. His conclusion matches the recovery results: "lost to compaction" is "a retrieval problem, not a data-loss problem."

Typed is safer than read, and it is not safe. One open issue reports about 8,000 characters of pasted markup summarized down to "user provided DOM markup", and the Hacker News thread that picked it up in February describes the agent "guessing at selectors it had seen 20 minutes earlier" while the original sat on disk as a transcript. Another describes a session that compacted 22 times: the 21st summary kept the user's design decisions word for word, the 22nd was built partly from the 21st and dropped them, and the agent asked the same nine questions again 11 hours later. The test compacted once. A technical report from CtrlB measured four engineers' real sessions and found the post-compaction context held "6% exact answers and 40% gist answers"; agents given only that context scored 22 to 35% on questions about earlier work, 56% with the history since the last compaction, and 90% with search over the full record.

![A brass-bound blank book chained to a dark slate lectern, loose blank pages drifting into blue shadow](./compaction-typed-vs-read/images/VISUAL_4_book_1.png)

*What is bound is re-read. What is loose is read once.*

## What I do with a filter

I put durable rules in the file that is reloaded from disk after each compaction, the root instructions, never in a file the agent reads once on its way to something else. Decisions belong in typed messages, kept short, and repeated in a file if they must survive many compactions. The first instruction after a compaction should be to re-read, by name, the files it lost, before anything else moves. And the transcript stays for 30 days by default, because the record on disk still holds what the summary dropped, and an agent with search over it scored 90% in the CtrlB test.

Compaction is a filter with a whitelist. The whitelist is the files it can re-read and the words you typed. Everything else is a judgement, and a re-read away.
