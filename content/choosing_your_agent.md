---
slug: choosing-your-agent
type: documentation
title: "Choosing Your Agent"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "Choosing Your Agent"
meta_description: "The loop runs on the Claude Code you already have. You can also give it an API key, and set a different model for each role."
og_title: "Choosing Your Agent"
og_description: "The loop runs on the Claude Code you already have. You can also give it an API key, and set a different model for each role."
og_image: null
metadata:
  template: tutorial
  category: Engineers
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - engineers
  - agents
---

# Choosing your agent

The loop does not sell you tokens. It runs agents on an account you already have, and your requests are never proxied, metered or marked up.

## Providers

| Provider | What it uses | What you give it |
|---|---|---|
| `claude-code` | The `claude` command on your machine, with its own sign-in | Nothing. Run `claude` once to sign in |
| `anthropic` | The Anthropic API | A key |
| `openai` | The OpenAI API | A key and a model |

`claude-code` is the default and the one we run every day. The other two are early.

## Set it for everything

```json
{
  "manager": {
    "agent": {"provider": "claude-code"},
    "repo": "/path/to/repo"
  }
}
```

Add `"model"` to pick a model.

## Set it by role

Each step of a workflow has an actor: `qa`, `coder` or `reviewer`. `"agents"` sets a provider for one role, and the rest use `"agent"`.

```json
{
  "manager": {
    "agent": {"provider": "claude-code"},
    "agents": {
      "reviewer": {"provider": "claude-code", "model": "claude-opus-5-5"}
    },
    "repo": "/path/to/repo"
  }
}
```

A common split is a faster model to write and a stronger one to review.

## Your chat is separate

The chat you talk to is not one of the loop's agents. Any client that speaks MCP can be the chat: Claude, Claude Code, Cursor or Codex. See [Connect your chat](/documentation/stories-mcp-setup).

## Next

- [How the loop works](/documentation/how-the-loop-works)
- [MCP tools](/documentation/mcp-tools)
