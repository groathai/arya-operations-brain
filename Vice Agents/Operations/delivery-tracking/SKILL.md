---
name: delivery-tracking
description: Maintain a live, honest status of every project across the portfolio.
status: building
owner: Operations Vice
callable-by: Operations Vice, COA
---

# Delivery Tracking

## Purpose
Keep an accurate, current picture of what is in flight, blocked, and shipping across all projects, so nothing stalls silently and any briefing is grounded in reality.

## When it runs
Continuously from Linear + comms; consolidated by the daily ops digest / weekly rollup; refreshed after each call from its recap.

## What it does
1. Read live state (Linear, Slack, call recaps) per project.
2. Derive each project's status: progress, blockers, owner, next step.
3. Surface stale or blocked work and flag what needs a human (weak-node / blocker confirmation).
4. Feed the live-status layer the briefings read from.

## Output
A current per-project status used by briefings, client-reporting, and the morning/afternoon routines.

## Guardrails
Status comes from live sources, not the vault snapshot alone (drafting from stale state gets called out). Money detail stays in the ops channel, never project channels.

## Current state
`building`. Run today through the operations-sweep + morning/afternoon routines; the derived live-status layer (nightly-dream materialized) is the productized target.
