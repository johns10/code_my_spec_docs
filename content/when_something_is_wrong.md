---
slug: when-something-is-wrong
type: documentation
title: "When Something Is Wrong"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "When Something Is Wrong"
meta_description: How to find out what the team is doing, report a problem, and what to check when nothing is being built.
og_title: "When Something Is Wrong"
og_description: How to find out what the team is doing, report a problem, and what to check when nothing is being built.
og_image: null
metadata:
  template: tutorial
  category: Guides
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - troubleshooting
  - issues
  - support
---

# When something is wrong

## Find out what is happening

Ask in the chat: "What is running?" Claude asks the project manager and tells you what landed, what stopped and what is waiting on you.

If the team has a question only you can answer, Claude puts it to you. Work that is waiting on your answer does not move until you give one.

## Report a problem

Say what is wrong in your own words. "The invoice total is wrong when there is a discount." Claude records it as an issue and hands it to the team.

Your project's issues page lists every issue. Filter by status, severity and scope, and open one to see its detail.

## Nothing is being built

The agents that build your app run on your machine. Check these in order:

1. **Is your machine awake?** When it is off or asleep, nothing is built.
2. **Is the service running?** Run `brew services restart codemyspec`.
3. **Is it signed in?** Run `workflow sign-in`.
4. **Does Claude Code run?** Open a terminal and run `claude`. The loop uses the Claude Code you installed.

To see what the loop is doing, read its log at `$(brew --prefix)/var/log/codemyspec.log`.

## A change keeps coming back

A piece of work that fails its checks goes back to its engineer. After eight send-backs it stops and waits for you, so it cannot go round forever. Ask what stopped, and either answer its question or change what you asked for.

## The Prototype lost my data

The Prototype keeps its data in your browser, on one device. Clearing your browser data removes it, and it does not follow you to another browser or computer. When the data needs to be kept, move to a [server](/documentation/servers-and-releases).

## Talk to a person

Email [contact@codemyspec.com](mailto:contact@codemyspec.com), or [book a call](https://cal.com/john-s10-davenport).
