---
# Metadata for stories_mcp_setup.md
# Setup guide for connecting the remote Stories MCP server to Claude Code,
# Claude Desktop, Cursor, and other MCP-capable clients.

# Required fields
slug: stories-mcp-setup
type: documentation
title: "Connect Your Chat to CodeMySpec"

# Publishing control
protected: false
publish_at: "2026-04-20T00:00:00Z"
expires_at: null

# SEO Metadata
meta_title: "Connect Your Chat to CodeMySpec: Claude, Cursor, Codex"
meta_description: Add the CodeMySpec server to Claude, Cursor or Codex with one URL. Sign in with your browser, say what you want built, and the team takes it from there.
og_title: "Connect Your Chat to CodeMySpec"
og_description: One URL for Claude Code, Claude Desktop, Cursor and Codex. Sign in with your browser and say what you want built.
og_image: null

metadata:
  template: tutorial
  category: Getting Started
  updated: "2026-12-04T00:00:00Z"

# Tags
tags:
  - mcp
  - model-context-protocol
  - user-stories
  - claude-code
  - claude-desktop
  - cursor
  - setup
  - tutorial
---

# Connect your chat to CodeMySpec

Point your chat at CodeMySpec's server and say what you want built, with nothing installed on your machine.

## What this gives you

Once connected, your chat is how you talk to the team that builds your app. From the chat you can:

- Start a project and watch its Prototype run in your browser
- Be interviewed about what you want, and answer the team's questions
- Ask what is running, what landed and what is waiting on you
- Report a problem and have it recorded as an issue
- Deploy to an environment and see how the deploy went
- Read your project's mail and leave a draft reply

Planning, questions and the Prototype need nothing on your machine. Having the team write and test code on your own computer needs the loop: follow the [getting started guide](/documentation/getting-started).

## Prerequisites

- A [CodeMySpec account](https://www.codemyspec.com/users/register) with at least one project
- An MCP-capable AI client (Claude Code, Codex, Claude Desktop, Cursor, Gemini CLI, Copilot, etc.)

## Server details

```
URL:       https://codemyspec.com/mcp/harness
Transport: Streamable HTTP
Auth:      OAuth 2.0 (browser-based, handled by your client)
```

On first use, your client opens a browser window for you to sign in. The client caches the token afterward. The endpoint is named `harness` for historical reasons. It doesn't require a local harness.

## Claude Code

One command:

```bash
claude mcp add --transport http codemyspec https://codemyspec.com/mcp/harness
```

Then start Claude Code in any directory and ask it to draft a story. The first tool call triggers the OAuth flow.

To remove it later:

```bash
claude mcp remove codemyspec
```

## Claude Desktop

No config file needed.

1. Open Claude Desktop, then **Settings**, then **Customize**
2. Click **Add Connector**
3. Paste the URL: `https://codemyspec.com/mcp/harness`
4. Sign in when the OAuth window opens

## Cursor

Edit `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "codemyspec": {
      "url": "https://codemyspec.com/mcp/harness"
    }
  }
}
```

Restart Cursor and open Settings, then MCP, to confirm the server is connected.

## How the tools are exposed

The server keeps its tool list short on purpose. A few tools are direct:

- `start_here` explains what the connection is and who does the work
- `health` says whether a team is connected for your project
- `ask_manager` passes your request to the project manager and brings back its replies
- `wait_for_questions` and `answer_questions` carry the team's questions and your answers

Everything else is reached through two more:

- `tool_docs` lists the project tools and the arguments each one takes
- `run_script` runs a short script that calls one or more of them

Your chat does this for you. You ask in plain language. See [progressive tool disclosure](/blog/progressive-disclosure) for why.

## First use

Say what you want:

> "I need to track my jobs and send the invoices."

With no project yet, your chat sets up your account and project and the Prototype starts. Then the team interviews you. See [answer the team's questions](/documentation/the-teams-questions).

To find out where things stand:

> "What is running?"

## Picking an account or project

The server scopes every call to your **active account** and **active project**. Set these once:

1. Sign in at [codemyspec.com](https://www.codemyspec.com)
2. Pick an account
3. Pick a project from the project picker

All MCP calls from your client use those as scope until you change them.

## Troubleshooting

**OAuth window doesn't open.** Check your client's logs. For Claude Desktop, open the Developer pane in Settings and look at the server's stderr.

**"Not authenticated" after signing in.** Your token may be cached against a different account. Revoke and reconnect from your client's MCP settings.

**"No active project."** Sign in to [codemyspec.com](https://www.codemyspec.com) and pick a project before calling tools.

**Tools don't appear in the client.** Confirm the server is listed as connected (hammer icon in Claude Desktop, MCP panel in Cursor). Some clients cache the tool list at connect, so reconnect after any change.
