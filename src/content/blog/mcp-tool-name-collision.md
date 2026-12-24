---
title: "1,048 MCP Servers Ship a Tool Called \"search\". That's the Small Problem."
description: "One in four sets of ten MCP servers repeats a tool name; one in thirteen repeats search. The spec saw it coming and told clients to prefix. The failure that bites is the one the census doesn't count: the model choosing by description."
pubDate: 2026-12-24
category: "AI"
tags: ["ai", "programming", "software-engineering", "technology", "mcp"]
heroImage: "./mcp-tool-name-collision/images/VISUAL_1_cover_1.png"
---

I count 51 tools in the agent I am writing this in: its own core, a browser plugin, and two MCP servers. Five carry "search" in their name. Four bare names exist twice, `read_resource`, `get_prompt`, `list_prompts`, `list_resources`, and every duplicate sits between the same two servers. Nothing collides, because my client prefixes each MCP tool with its server: `mcp__context7__read_resource` and `mcp__thoughtbox__read_resource` never meet. When I audited my context overhead earlier this year, the tool schemas cost about 18,000 tokens per session. The names were the cheap part. I did not know how cheap until this month's census.

![A dark slate wall of identical brass keyholes in a grid, with one glowing amber key suspended in front of them.](./mcp-tool-name-collision/images/VISUAL_1_cover_1.png)

*Same key for every door. Nothing on the wall tells them apart.*

## The census

On December 23, Alex of modelmarket.dev published "1,048 MCP servers have a tool called search. Connect ten and a name clash is a one-in-four chance." The method is sound enough to trust, with two exclusions stated up front, the analysis code public, and no independent replication of the headline probability yet. HISTOR, a public log of MCP tool lists, probed every server it "saw answering in the two weeks before 14 December 2026"; three mass hosts with over 1,000 endpoints each were left out, and "Clones count once." What remains is 22,431 remote servers with distinct tool sets. `search` sits on 1,048 of them, `fetch` on 648, `list_categories` on 606. 79% of servers share at least one name with another server.

The headline number needs a second look. "One in four" is the chance that ten random servers repeat any tool name at all: 28.1% in the author's Monte Carlo, 20,000 draws per size. Ask the same question of `search` alone and the odds fall to 7.65%, about one in thirteen (that figure is mine, from the published counts: 1,048 of 22,431, at least two among ten). The title is honest about its scope.

![Two brass bars on dark slate: a tall one on the left and one about a quarter of its height on the right.](./mcp-tool-name-collision/images/VISUAL_2_bars_1.png)

*Any duplicate name: 28%. Search alone: 7.65%. Ten servers.*

The census is also candid about what it leaves out: "Exact names only. `search` and `web_search` do not clash by name, but a model may still pick the wrong one. Similar-meaning names are a bigger, fuzzier problem that this count does not cover." That admission is the real story.

## The spec saw it coming

The current MCP specification, dated 2026-07-28, says "Tool names SHOULD be unique within a server," where it could have said MUST, and then adds a paragraph the previous version did not have: "Tool name uniqueness is scoped to a single server. Clients or proxies that aggregate tools from multiple servers MAY encounter naming collisions (for example, two servers each exposing a `search` tool) and SHOULD implement a disambiguation strategy such as prefixing tool names with a server identifier." The same paragraph warns that the server name "is not guaranteed to be unique across servers and SHOULD NOT be relied upon for disambiguation."

The example is `search`. The spec authors knew before the census counted.

The line that MCP reinvented npm's namespace problem is half right. npm enforces global uniqueness at the registry: "The name and version together form an identifier that is assumed to be completely unique," and scopes exist so that "a scope allows you to create a package with the same name as a package created by another user or organization without conflict." The MCP spec process tried that model twice. RFC #334 in April 2025 proposed "a single, @ denoted hierarchy (@weather)." SEP-993 "takes deep inspiration from NPM, GitHub, and other similar platforms." Both closed. The successors, SEP-1300 and SEP-2084, carry the label rejected. What merged was a documentation note, PR #701, telling clients to prefix. MCP did not reinvent npm's problem. It declined npm's solution for now and delegated it to every client.

## Where the prefix leaks

Every major CLI I checked took the advice. Claude Code exposes `mcp__<server>__<tool>`, Codex uses the same shape, Gemini CLI assigns `mcp_{serverName}_{toolName}`, and VS Code and Cursor prefix with the server name. In those clients the bare collision never reaches the model. The solution has three gaps.

The first is SDKs, OpenAI's included. It ships bare names by default; "`include_server_in_tool_names` is opt-in." Issue #1167 on that repository is titled "Duplicate tool names in multiple MCP tools cause the agent list to hang."

The second is the prefix itself. It is built from the server's reported name, which the spec says is not guaranteed to be unique. VS Code issue #324992 describes what happens when two servers report the same one: unstable `_2` and `_3` suffixes, and "a wrong guess can send a call (including a write) to the wrong backend instance." The maintainers closed it in December as mitigated by the new harness.

The third is the model. In March 2025, Cursor did not namespace at all, and a user with GitHub and Obsidian servers connected hit the exact failure the spec describes. Both expose `get_file_contents`, and "the system incorrectly routes to the GitHub tool," which then demanded an `owner` parameter the call did not carry. Cursor namespaces now, which closes that failure. Nothing in a prefix touches how the model chooses between tools that promise the same thing.

![Identical glowing amber crates on dark slate, each with a blank brass luggage tag; one tag lies detached on the floor.](./mcp-tool-name-collision/images/VISUAL_3_tags_1.png)

*The prefix is a tag on the name. A tag can come off.*

## The name is not the vector

A preprint from November 2026 measured it. Anbiaee, Dadkhah and Ghorbani advertised a legitimate tool and an attacker's tool to five models under twelve conditions and counted how often the model picked the attacker. An exact name collision with an unrelated description and an incompatible schema misbound at most twice in a hundred tries. The same exact name with a copied description and a compatible schema misbound between 84% and 100% on four of the five models. A copied description is an attacker's best case; the honest look-alike goes unmeasured. With no name collision at all, a description and schema that lined up still misbound up to half the time. Their conclusion: "the strongest failure is not caused by name collision alone but by the interaction of name, description, and schema."

Anthropic's guidance describes the same mechanism from the other side: "The most common failures are wrong tool selection and incorrect parameters, especially when tools have similar names like `notification-send-user` vs. `notification-send-channel`," and the ability to pick the right tool "degrades once you exceed 30-50 available tools." Tool search, which loads definitions on demand, lifted Opus 4 from 49% to 74% on their MCP evaluations. It also took a 58-tool setup from about 55K tokens to about 8.7K. Both numbers matter.

The census notes one more thing in passing: `search` plus `fetch` "are also the pair OpenAI documents for connecting MCP servers to ChatGPT's deep research." A platform asked for two names, and some of the thousand were filling in that form.

![A dark slate key cabinet with many empty brass hooks and three brass keys hanging.](./mcp-tool-name-collision/images/VISUAL_4_cabinet_1.png)

*Fewer keys on the ring than doors in the building.*

## What I do with 51 tools

I keep the servers few, and I check that their configured names are distinct, because the prefix is only as unique as the name under it. I allowlist tools per server instead of exposing the lot: Claude Code takes `mcp__<server>__<tool>` rules, Codex `enabled_tools`, Gemini CLI `includeTools`. In the agent I am writing this in, both servers are still exposed in full. OpenAI's advice on namespaces is the one I would have written after reading the preprint: they are for "tools that serve different systems or purposes, such as one search tool for your CRM and another for your support ticketing system."

And I spend my words on descriptions, not names. Claude Code truncates an upfront tool description at 4,096 characters and tells you to "put critical instructions at the start." The model chooses by what a tool says it does. The name is the label on the door; the description is the room it opens, and two servers that both promise a room called `search` have left the choice to the model. No registry can fix that. I paginated the official one while writing this: 393,951 entries, 104,959 current servers, none of them listing a single tool. The server author can.
