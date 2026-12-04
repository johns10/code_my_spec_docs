---
slug: journeys-and-approval
type: documentation
title: "Approve a Journey"
protected: false
publish_at: "2026-12-04T00:00:00Z"
expires_at: null
meta_title: "Approve a Journey"
meta_description: See each journey through your app as screenshots of every stage, approve it or reject it with a note, and follow the work through the pipeline.
og_title: "Approve a Journey"
og_description: See each journey through your app as screenshots of every stage, approve it or reject it with a note, and follow the work through the pipeline.
og_image: null
metadata:
  template: tutorial
  category: Guides
  updated: "2026-12-04T00:00:00Z"
tags:
  - documentation
  - journeys
  - pipeline
  - qa
---

# Approve a journey

A journey is one job a person does in your app, from start to finish. When the team has built one, it shows you the result as pictures and waits for your word before the work lands.

## The journeys page

Your project's journeys page lists every journey, with:

- the journeys it comes after
- how many stages and stories it has
- its latest verify result

With more than one journey, the page also draws a map of how they follow one another.

## One journey

Open a journey to see it in full.

- **The demo.** Slides from the newest demo the team made, one screenshot for each stage.
- **Stages.** Each stage with what marks it done, the stories in it, and whether it is passing, failing, flaky or not walked yet.
- **Stories.** Each story with how many of its rules pass, for example 4 of 5. These results come from the automatic tests on a named commit.
- **Work in progress.** If the journey has open work, its chart shows which step the work is at.

## Approve or reject

When a journey's work reaches its approve step, the page asks for your decision.

- **Approve** and the work goes on to land.
- **Reject** and say what must change. The work goes back to the team with your note.

A journey's work does not land without your approval.

## The pipeline page

The pipeline page shows where everything is:

- your main branch, commit by commit, newest first
- which environment (dev, test or production) is serving which commit
- the work that is running, and the queue behind it

Open any piece of work to see its steps and its record.

## Next

- [Servers and releases](/documentation/servers-and-releases)
