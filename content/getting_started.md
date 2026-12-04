---
# Metadata for getting_started.md
# This file defines metadata for content that will be synced to the database

# Required fields
slug: getting-started
type: documentation  # Options: blog, page, landing
title: Getting Started with CodeMySpec

# Publishing control
protected: false  # Set to true to require authentication (routes to /private/*)
publish_at: "2025-10-28T00:00:00Z"
expires_at: null  # ISO 8601 datetime or null for never expires

# SEO Metadata
meta_title: "Getting Started with CodeMySpec"
meta_description: Add CodeMySpec to Claude and watch your app run in your browser in about five minutes. Then put the build team on your own machine.
og_title: Getting Started with CodeMySpec
og_description: From adding the connector to a running app, then the build team on your own machine.
og_image: null  # URL to Open Graph image

# Additional metadata (custom key-value pairs)
metadata:
  template: tutorial  # Options: default, article, tutorial
  author: CodeMySpec Team
  category: Getting Started
  featured: true
  updated: "2026-12-04T00:00:00Z"

# Tags (optional, list of tag names)
tags:
  - documentation
  - getting-started
  - setup
  - tutorial
  - phoenix
---

# Getting Started

Getting started takes two steps, and the second is optional. First you add CodeMySpec to Claude and your app runs in your browser. Later, when you want it built properly, you put the build team on your own machine.

Both are free. You pay your own AI provider for what your AI uses, and nothing to us until you want [hosting](/pricing).

## 1. Start in your browser

Nothing to install.

1. Add CodeMySpec to Claude. Use the **Connect Claude** button on the [home page](/), or add the server yourself from the [connect page](/connect). It works in Claude.ai, Claude Desktop, Claude Code, Cursor and Codex.
2. Sign in when the browser window opens. You paste no API key.
3. Tell Claude what you want to build, in a sentence or two.

Claude sets up your account and your project, and your app starts. This is the [Prototype](/prototype): a real application with its own database, running in your browser tab. It is ready about two minutes after your project is named.

While it starts, the team interviews you. It asks who the app is for, what it should do and what it should look like. Claude puts each question to you with a recommended answer, and gives you a link to the page where your answers are kept.

The Prototype has the limits of a browser. Your data stays on your device, one person uses it at a time, and it cannot send email or connect to other services.

## 2. Put the team on your machine

Do this when you want the app built and tested piece by piece. A loop runs on your machine. In it, a project manager takes what you ask for and hands it to agents that write the code, review it, test it and land it.

### What you need

- A Mac with Apple silicon. Windows is not supported yet.
- [Claude Code](https://claude.com/claude-code), installed and signed in. Run `claude` once to sign in.
- The CodeMySpec account and project from step 1.

### Install the loop

```
brew install code-my-spec/tap/codemyspec
workflow init --server https://codemyspec.com --project YOUR-PROJECT-ID
workflow sign-in
brew services start codemyspec
```

Run them in your project's folder. The second line needs your project's id, and `workflow sign-in` only works once that line has run.

The easiest way is to ask Claude: "Set up CodeMySpec on this machine." It gives you each command with your project filled in, one at a time, and checks that the loop is connected when you are done.

### Install the plugin

In Claude Code:

```
/plugin marketplace add Code-My-Spec/plugins
/plugin install codemyspec@codemyspec
```

Codex and Antigravity have plugins too, and both are early. The commands are on the [install page](/install).

Restart Claude Code in your project folder and sign in when it asks.

### Ask for something

Say what you want in your own words. Claude asks questions until it can describe what done looks like, then passes the work to the project manager. Work takes minutes, not seconds.

Ask "what is running?" at any time. Claude tells you what landed, what stopped and what is waiting on you.

The agents run on your machine. When it is off or asleep, nothing is built.

## 3. When other people need in

The app in your browser is yours alone. When a partner, an employee or a customer needs to use it, it moves to a server. A shared dev server is $25 a month. A hosted project, with test and production environments and automatic testing on every change, is $100 a month. See [pricing](/pricing).

## Troubleshooting

**Claude says no loop is connected.** The service is not running or not signed in. Run `brew services restart codemyspec`, then `workflow sign-in`.

**Nothing is being built.** Check that your machine is awake and that `claude` runs in a terminal. The loop uses the Claude Code you installed.

**You want to see what the loop is doing.** It writes a log at `$(brew --prefix)/var/log/codemyspec.log`.

**The sign-in window does not open.** Remove the CodeMySpec server in your client's settings, add it again, and try once more.
