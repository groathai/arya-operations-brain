---
name: client-reporting
description: Turn delivery status and docs into clean, client-facing updates.
status: building
owner: Operations Vice
callable-by: Operations Vice, COA
---

# Client Reporting

## Purpose
Keep clients informed with clear, on-brand updates without a manual write-up each time, using the delivery status and the auto-generated docs.

## When it runs
On a cadence per client (e.g. a Monday update) and around milestones/meetings.

## What it does
1. Pull the project's current status (delivery-tracking) and the latest client-ready doc (generate-documentation).
2. Compose a client-facing update in plain language and the company voice (not the repo-literal version).
3. Deliver via the client's preferred channel (Slack project channel, email, WhatsApp nudge), with demo videos where useful.

## Output
A client-facing status update / report.

## Guardrails
**Never auto-send to a client** — a human confirms the exact version first (auto-generation is not auto-send). Strip internal/technical detail; keep it at the client's level. No money detail unless it belongs in that channel.

## Current state
`building`. Done manually today (e.g. the Spotted Around Monday update, per-project channel updates); the client-ready doc input is `live`.
