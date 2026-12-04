---
slug: servers-and-releases
type: documentation
title: "Servers and Releases"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "Servers and Releases"
meta_description: Move your app from your browser to a shared dev server, then to test and production. What each server is for and what it costs.
og_title: "Servers and Releases"
og_description: Move your app from your browser to a shared dev server, then to test and production. What each server is for and what it costs.
og_image: null
metadata:
  template: tutorial
  category: Guides
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - servers
  - environments
  - deploy
  - hosting
---

# Servers and releases

The Prototype in your browser is yours alone. Nobody else can open it. Servers are how other people get in.

## Three environments

| Environment | What it is for |
|---|---|
| **Dev** | The shared copy. You and the people building with you all work against this one. |
| **UAT** | The test copy. A release is tried here before customers see it. |
| **Production** | The real one, for your customers. |

A project's dev server is $25 a month. Adding UAT or production makes the project $100 a month, which covers all three. The page asks you to confirm before a change moves you from $25 to $100.

## The servers page

Your project has one servers page. For each environment it shows its address, the commit it is serving, its health and its server.

From there you can:

- **Add a server** to an environment. Picking one sets it up.
- **Deploy** a commit to an environment.
- **Ship** to production. Production takes the commit that UAT last served, so customers only get what was tried first.
- **Back up** production now.
- **Add a secret** to an environment, such as a key for a service your app calls. Secrets are listed by name only.

Each action shows its newest run and whether it worked.

## Automatic tests on every change

On a hosted project, every change is tested automatically before it can move forward. A change that fails goes back to the engineer with the failing tests.

## Your own servers

You can run on servers you rent yourself from Hetzner. Save your Hetzner key under Integrations in your settings, and the Add server menu offers your own servers as well as ours. You pay Hetzner for the machines and nothing to us for hosting.

## Ask Claude instead

All of this can be done from the chat. Say "deploy this to dev" or "how did the last deploy go?" and Claude does it and reports back.

## Next

- [When something is wrong](/documentation/when-something-is-wrong)
- [Pricing](/pricing)
