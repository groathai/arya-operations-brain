---
name: project-control
description: Set pricing and plans, and track per-project profitability and controlling.
status: building
owner: Financial/Admin Vice
callable-by: Financial/Admin Vice, COA
---

# Project Control

## Purpose
Make sure work is priced right and stays profitable: own the plan/pricing model and watch the margin on every engagement so we are never delivering at a loss.

## When it runs
At pricing/scoping (feeds proposal-builder), and on an ongoing basis to track profitability per project.

## What it does
1. Apply the plan model: **Basic = web monitoring only; AI clients default to the middle plan** (AI pipelines are unpredictable and need continuous monitoring + a dedicated maintenance dev). Finalize the 3-tier structure.
2. Price new scope; pass scalable infra cost (Google Cloud) through to the client rather than absorbing it.
3. Track per-project profitability (hours vs fee, unbilled work, server cost owed) and flag where we are over-delivering at a loss.

## Output
A price/plan recommendation for a deal; a profitability read per project.

## Guardrails
Pricing/deal terms never set unattended; a human (Rodrigo/Andres) signs off. All figures stay in the ops channel / this layer, never in project or client channels.

## Current state
`building`. Plan model decided 15 Jun (OPS-45). Profitability tracking is manual today (e.g. flagging VIC's unbilled server + support).
