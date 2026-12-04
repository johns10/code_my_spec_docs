---
slug: decide-how-it-looks
type: documentation
title: "Decide How It Looks"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "Decide How It Looks"
meta_description: The design work asks what look you want, writes it down once, and shows it to you as colours, type and components to approve or send back.
og_title: "Decide How It Looks"
og_description: The design work asks what look you want, writes it down once, and shows it to you as colours, type and components to approve or send back.
og_image: null
metadata:
  template: tutorial
  category: Guides
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - design
  - design-system
---

# Decide how it looks

An app built without a decision about its look comes out looking like every other app. The design work gets that decision from you once, writes it down, and every page built afterwards follows it.

## Start it

The design work starts once your personas are done. Ask in the chat: "Start the design work."

It asks you about the look you want before anything is written. It starts from what you already have: a design file, a design system in your repository, or the styles of an app that is already built. Where your answers differ from how the app looks now, it shows you what would change, and your answers win.

## See it

When the work is done, Claude gives you a link to your project's design page. The page shows:

- the look your app has now, as colour swatches, type specimens and a few components
- the look the design agent proposes, marked as not yet approved

## Approve it or send it back

On that page you approve the proposal, or you reject it and say why in your own words. A rejection goes back to the design agent with your note, and it hands in again.

Once approved, the look is on your main branch and new pages are built to it.

## Where it is kept

The decision is a file named `DESIGN.md` at the top of your repository. The design agent writes it. If a design system is already there, the agent revises it in place and does not start over unless you say so.

## Next

- [Approve a journey](/documentation/journeys-and-approval)
