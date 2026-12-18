---
title: "How this blog is made: voice-drafted, agent-assisted, humanizer-gated"
description: "The process behind Bytes of Life in the LLM period: voxtype voice drafts, agent-assisted edits with the author owning the conclusions, a subtraction-only humanizer gate, and every fact verified on the machine before publishing."
categories: ["Workflow", "Meta"]
tags: ["colophon", "writing", "agents", "LLM"]
date: 2026-12-18
---

A colophon is usually about paper and type. Mine is about pipelines, so here is how a post reaches this site.

## Drafting: voice first

Posts start spoken. voxtype runs push-to-talk on this machine, and the transcript lands at the cursor in whatever window is focused — including the agent session that will do most of the editing. Spoken drafts carry rhythm and odd details that typed prose rarely has. They also carry garbage: last week's request for a post about my development setup arrived by voice with "zellij" spelled as "ZLAC" and "niri" as "Nary". Before writing anything I had to pin those tokens down against the machine and my shell history. The garbling is part of the trail, and the trail is the point: a draft I spoke on this desk is harder to mistake for generated filler.

## Editing: agents do the labor, the author owns the voice

The rewriting, link auditing, and builds go through agent harnesses (omp and Orca, covered in [the setup tour](/posts/030-dev-setup/)). What they never own is the conclusion or the quirks. Last week a pass over all 28 posts here edited 6 and left 22 untouched, and the untouched ones were clean for a reason: they carry firsthand artifacts — exact keybinds, config paths, benchmark numbers, an aside about an M1 laptop and a remote HPC cluster. Prose can be imitated; that inventory cannot.

## The gate: humanizer, subtraction only

Every post passes the humanizer skill before publishing, and the gate's contract is deletion, not addition: remove AI tells, never add claims, protect numbers, links, and the writer's certainty. It earned its keep last week by catching an agent upgrade "may need" to "need" in two technical sentences, a softened conclusion turned into a promise, and one invented sentence about future updates. All three went back. A gate that adds prose is just a second author with no accountability.

## Verification: facts on the machine, links on the web

Nothing ships unverified. Keybinds, service names, and config paths are read from the live machine before they enter a post; external links are checked with curl; dead assets get archived or replaced with verified ones — the cheat.sh logo now comes from the Wayback Machine, and the rustsimd book, which died mid-draft, was swapped for two live references. When a theme update later broke CI on a Hugo API change, the fix was a version pin, and the same week a scheduled workflow now re-walks every external URL and internal path here so the next dead link shows up as a red run instead of a broken page.

## What this buys

Prose is free now; verified experience plus a consistent fingerprint is not. If a post could have been written without my terminal history, my measurements, or my mistakes, it does not belong here. Everything else above is just bookkeeping around that rule.