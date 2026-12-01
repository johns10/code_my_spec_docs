---
# Metadata for agent_profile_gemini_cli.md

# Required fields
slug: gemini-cli-review-2026
type: blog
title: "Gemini CLI in 2026: Features, Pricing, Benchmarks, and Community Sentiment"

# Publishing control
protected: false
publish_at: 2026-03-28T00:00:00Z
expires_at: null

# SEO Metadata
meta_title: "Gemini CLI Pricing & Free Tier 2026: 1,000 Requests/Day"
meta_description: "Gemini CLI is sunsetting into Antigravity CLI: free tier ended June 18, 2026. What happened, what remains for paid users, and where to go instead."
og_title: "Gemini CLI Pricing & Free Tier in 2026"
og_description: "1,000 free Flash requests per day. Pro models went paid March 25, 2026. What you get free, what costs money, and what the community actually says."
og_image: null

metadata:
  updated: "2026-07-10T00:00:00Z"
  template: article
  author: John Davenport
  category: AI Development
  featured: false

tags:
  - ai
  - ai-coding
  - gemini-cli
  - google
  - cli-agents
  - open-source
  - free-tier
  - review
---

# Gemini CLI in 2026: Features, Pricing, Benchmarks, and Community Sentiment

## Overview

**Updated July 10, 2026: Gemini CLI is sunsetting.** On June 18 Google announced the transition to Antigravity CLI: free and consumer-plan (AI Pro/Ultra) users lose Gemini CLI access, and only paid Cloud, API-key, and Code Assist customers keep full support. The review below documents what Gemini CLI was; if you're arriving fresh, evaluate Antigravity CLI (default model Gemini 3.5 Flash) instead.

Google had already quietly turned Gemini 3 Pro into a paid-only feature on March 25, 2026, making the free tier Flash-only. The June announcement finished the job.

Until June 18, what remained was still the most generous free tier in the category (1,000 Flash requests per day with a personal Google account). Gemini 3.1 Pro is a real upgrade when you pay for it, competitive with Claude on a good day and a coin toss on a bad one. The community is pretty clear: good for free and prototyping, Claude still wins for production.

The rest of the package is solid: Jules for async background work, Conductor for Markdown-based project plans and automated reviews, Plan Mode on by default, native Google Workspace hooks. 102K GitHub stars, 100+ contributors, Apache 2.0. Actually open source, not "source-available open."

## Key Differentiators

- **Biggest free tier in the category** (historical): 1,000 Flash requests/day, no credit card. Ended June 18, 2026 with the Antigravity CLI transition.
- **Jules:** Async agent that clones the repo, works in a VM, submits PRs. Fire-and-forget for bugs and refactors.
- **Conductor:** Markdown plans + specs, automated reviews (guidelines, tests, security). Closest thing to spec-driven workflow in a vendor CLI.
- **1M token context:** Tied for largest in the category.
- **Apache 2.0, actually:** Permissive license, 100+ contributors. Qwen Code CLI forked from it.
- **Plan Mode on by default:** Read-only analysis before it touches your code.

## Pricing

| Plan | Price | Details |
|------|-------|---------|
| Free | $0 | 60 req/min, 1,000 req/day with personal Google account |
| Google AI Pro | Subscription | Higher quotas, bundled with Google One |
| Google AI Ultra | Subscription | Highest quotas |
| Pay-as-you-go | Variable | Via Google AI API pricing |

## Strengths

- Cheapest real path into agentic coding. Nothing else beats 1,000 free Flash requests/day
- Gemini 3.1 Pro is a real step up, competitive with Claude on most tasks
- 1M context handles large codebases without chunking gymnastics
- Jules for background async work
- Conductor for Markdown-driven project management and automated reviews
- Native Google Workspace hooks (Gmail, Drive, Calendar)
- Apache 2.0, active development, multiple releases a month
- gVisor sandboxing by default, experimental LXC

## Weaknesses

- Gemini only, no model swap
- 429s are the top complaint, and the March 25 "paid users get priority" fix hasn't cleaned it up; paying customers are still hitting the same errors
- Quality is inconsistent: "either great or garbage and it's a coin toss"
- Tool-call and formatting errors in agent workflows
- Pricing is a maze: Google One AI Pro, Workspace, API pricing all overlap
- Workspace plan users sometimes can't even access the latest models
- Antigravity IDE is still unstable in preview
- Verdict from the community: fine for free and prototyping, reach for Claude for production

## Community Sentiment

### What People Love

- **The free tier is absurd:** 60 req/min, 1,000 req/day, no card. People cancel competing subscriptions over it.
- **Google One bundle:** 2TB + AI Pro + NotebookLM + Antigravity + Gemini CLI. "I decided to test antigravity with Gemini 3.1 Pro and... it's really good! I would not put it above Opus but... it doesn't need to actually." (u/razer54, r/Bard)
- **Gemini 3.1 Pro quality jump:** Crosses the "good enough" threshold for personal coding (95 upvotes on launch thread).
- **Plan Mode on by default:** Read-only analysis before it touches code.
- **Actually open source:** Apache 2.0, 100+ contributors, Qwen Code CLI forked from it.

### Common Complaints

- **429s everywhere:** "Constant 429s"; "servers are so overloaded that all models are practically not usable" (r/Bard, multiple threads). The top complaint, bar none.
- **Tool calls break:** "Gemini often runs into tool call errors, formatting issues, or retries tasks multiple times" (u/mugeshrao142, r/vibecoding)
- **Coin-toss quality:** "Gemini however is either great or garbage and it's a coin toss" (u/ZeidLovesAI, r/vibecoding)
- **Pricing maze:** "there's so many different ways/plans to pay for gemini it's very confusing" (u/Just_Lingonberry_352, r/Bard)
- **Still behind Claude for agentic work:** "Gemini is good at many things, agentic coding isn't one of them" (u/mxforest, r/Bard)

### Notable Quotes

> "I decided to test antigravity with Gemini 3.1 Pro and... it's really good! I would not put it above Opus but... it doesn't need to actually." (u/razer54, r/Bard, 65 upvotes)

> "Gemini however is either great or garbage and it's a coin toss" (u/ZeidLovesAI, r/vibecoding)

> "I have danced this dance before. You will be back to Claude before your subscription renews. Gemini is good at a lot of things, agentic coding isn't one of them." (u/mxforest, r/Bard)

> "I hope they don't nerf it like they did with 3.0" (u/cryptobrant, r/Bard)

## Performance Notes

**A note on benchmarks:** SWE-bench measures models and their scaffolding, not the CLI tools developers use. Nobody has submitted Gemini CLI as a product to SWE-bench. No widely-adopted benchmark compares coding agents head-to-head.

**Community consensus:** The free tier is the draw. Gemini 3.1 Pro is a real quality jump and crosses the "good enough" bar for personal coding. But quality is inconsistent ("either great or garbage"), and 429s remain the #1 complaint. Good for free and prototyping, Claude for production.

## Recent Changes (2025-2026)

### The big one

- **Pro models went paid-only** (March 25, 2026): Free tier is Flash only now. Gemini 3 Pro / 3.1 Pro require a paid subscription (GitHub Discussion #22970). Paid accounts also got capacity priority, though paid users still report 429s through rollout.

### March-April 2026

- **v0.39.0-preview** (April 14): Unified subagent tooling (single `invoke_subagent` replaces legacy tools); `/memory inbox` for reviewing extracted skills.
- **v0.38.2** (April 17): Context Compression Service, Persistent Policy Approvals (stop confirming the same tool every session), Background Process Monitoring.
- **v0.37.0** (April 8): Dynamic Sandbox Expansion with worktree support on Linux and Windows.
- **v0.36.0** (April 1): Native macOS/Windows sandboxing for subagents; native Git worktree support.
- **v0.35.0** (March 24): SandboxManager (bubblewrap/seccomp on Linux); customizable keybindings (Kitty protocol).
- **v0.34.0-preview.1** (Mar 12): Plan Mode on by default, experimental LXC sandbox, native gVisor.
- **v0.31.0** (Feb 27): Gemini 3.1 Pro Preview support, experimental browser agent.

### Earlier

- **Conductor automated reviews** (Mar 2026): Guideline enforcement, test validation, security scanning.
- **Jules extension:** Async agent delegation for background coding.
- **Gemini 3 Flash in CLI** (late 2025): Brought the free tier up to competitive coding quality.
- **Google Workspace integration:** Gmail, Drive, Calendar natively in CLI.

## Integration Ecosystem

- **MCP:** Full server support, admin allowlisting, Google published Codelab ("Build an MCP Server with Gemini CLI and Go")
- **Extensions:** Conductor (project mgmt + automated reviews), Jules (async agents), Google Workspace, Maestro (community multi-agent orchestration)
- **Extension directory:** [geminicli.com/extensions](https://geminicli.com/extensions/)
- **IDE:** Antigravity (Google's VS Code fork, unstable preview), VS Code integration
- **Context files:** GEMINI.md for directory-specific instructions (analogous to CLAUDE.md)
- **Sandboxing:** Docker with gVisor (runsc), experimental LXC/LXD containers
- **Skills:** Experimental support in recent versions

{{harness_not_model_cta shape="aside" headline="Gemini CLI is sunsetting into Antigravity CLI, and your specs should outlive the tool that read them." sub="Requirements that live only inside a vendor CLI leave with it when the product transitions." body="Specs in CodeMySpec are versioned files any agent reads, the build gates on them, and QA tests the running app." label="See how portable specs work" campaign="gemini-cli-review-2026"}}

## CodeMySpec Integration

Gemini CLI has no dedicated CodeMySpec plugin, but it supports MCP, so it connects to the CodeMySpec MCP server (`https://codemyspec.com/mcp/harness`, streamable HTTP, OAuth sign-in). CodeMySpec does not generate `GEMINI.md`; your specs and rules stay in the repo as ordinary files. Google's newer agent, Antigravity, does have a CodeMySpec plugin that connects to the same local harness, which matters because Gemini CLI is transitioning into it.

- **Context files:** `GEMINI.md` is the native project-context file, same idea as `CLAUDE.md`.
- **MCP support:** Full server support with admin allowlisting. Google even published a Codelab on building MCP servers; the protocol investment is real.
- **Hooks support:** No pre/post hook system. Conductor's automated reviews (guidelines, tests, security) are the closest thing.
- **Subagent support:** Jules handles async autonomous work (clones repo, works in VM, submits PRs). Plan Mode research subagents can analyze a spec before anyone writes code. Thinner than Claude Code's Agent Teams but usable.
- **Skills/commands:** Experimental skills support in recent versions. Conductor's Markdown plans line up philosophically with spec-driven work.
- **Memory/persistence:** No persistent memory. `GEMINI.md` + MCP + Conductor's Markdown plans are your persistence layer.

## Related Articles

- [The Best AI Coding Tools in 2026: CLI Agents, IDEs, and the Great Consolidation](/blog/best-ai-coding-tools-2026)
- [The Best CLI Coding Agents in 2026](/blog/cli-agents-compared-2026)
- [The Rise of CLI Coding Agents](/blog/rise-of-cli-coding-agents)
- [Free and Open Source AI Coding Tools in 2026](/blog/free-open-source-ai-coding-tools-2026)
- [Open Source vs Vendor-Locked AI Coding Tools](/blog/open-source-vs-vendor-locked-ai-coding-tools)

## Sources

- [SWE-bench Leaderboard March 2026](https://www.marc0.dev/en/leaderboard)
- [Gemini 3.1 Pro Review, Medium](https://medium.com/@leucopsis/gemini-3-1-pro-review-1403a8aa1a96)
- [Gemini CLI Release Notes](https://geminicli.com/docs/changelogs/)
- [Gemini CLI Quotas and Pricing](https://geminicli.com/docs/resources/quota-and-pricing/)
- [Claude Code vs Gemini CLI, Shipyard](https://shipyard.build/blog/claude-code-vs-gemini-cli/)
- [Claude Code vs Gemini CLI, Composio](https://composio.dev/content/gemini-cli-vs-claude-code-the-better-coding-agent)
- [Conductor Automated Reviews, InfoQ](https://www.infoq.com/news/2026/03/gemini-cli-conductor-reviews/)
- [Conductor Update, Google Developers Blog](https://developers.googleblog.com/conductor-update-introducing-automated-reviews/)
- [Plan Mode, Google Developers Blog](https://developers.googleblog.com/plan-mode-now-available-in-gemini-cli/)
- [Jules Extension, Google Developers Blog](https://developers.googleblog.com/introducing-the-jules-extension-for-gemini-cli/)
- [MCP Servers with Gemini CLI](https://geminicli.com/docs/tools/mcp-server/)
- [Gemini CLI GitHub Repository](https://github.com/google-gemini/gemini-cli)
- [Gemini CLI Extensions](https://geminicli.com/extensions/)
- [Gemini CLI Sandboxing](https://geminicli.com/docs/cli/sandbox/)
