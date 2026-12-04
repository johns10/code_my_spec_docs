---
slug: mcp-tools
type: documentation
title: "MCP Tools"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "MCP Tools"
meta_description: "The tools the CodeMySpec server gives your chat: eight you call directly, and a set of script tools you reach through run_script."
og_title: "MCP Tools"
og_description: "The tools the CodeMySpec server gives your chat: eight you call directly, and a set of script tools you reach through run_script."
og_image: null
metadata:
  template: tutorial
  category: Engineers
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - engineers
  - mcp
---

# MCP tools

The CodeMySpec server is one MCP endpoint:

```text
https://codemyspec.com/mcp/harness
```

How to add it to your client is in [Connect your chat](/documentation/stories-mcp-setup). This page lists what it offers.

## Tools you call directly

| Tool | What it does |
|---|---|
| `start_here` | Explains the connection and who does the work. Call it first |
| `health` | Says whether a loop is connected for the project, and what to do when none is |
| `ask_manager` | Passes one request to the project manager, in the person's words. Also asks what is running, waiting, done or stopped |
| `wait_for_questions` | Waits for the team's next round of questions |
| `answer_questions` | Sends the person's answers for a round |
| `list_questions` | Lists the rounds that are open |
| `tool_docs` | Returns the documentation for the script tools |
| `run_script` | Runs one or more script tools in a single call |

## Script tools

Everything else is a script tool, called through `run_script`. They cover:

- projects: list them, create one, choose the active one
- issues
- files in the project
- CI runs
- deploys and environments
- mail

The list changes as the server does, so it is not copied here. Call `tool_docs` for the current names and inputs.

## The loop's own endpoints

The loop on your machine serves MCP too, on `127.0.0.1:4010`.

- `POST /mcp` is for a chat. It offers `say` and `inbox`.
- `POST /mcp/manager` is for whoever acts as the manager. It offers `hand_in`, `decide`, `look`, `tell`, `stop` and `message_chat`, plus `say` and `inbox`.

A project added beside the first is served under `/p/<name>/`.

## Next

- [How the loop works](/documentation/how-the-loop-works)
- [Connect your chat](/documentation/stories-mcp-setup)
