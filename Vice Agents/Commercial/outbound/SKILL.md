---
name: outbound
description: Find ICP-fit prospects, run outbound sequences, qualify, and hand warm leads to a human.
status: building
owner: Commercial Vice
callable-by: Commercial Vice
---

# Outbound

## Purpose
Fill the top of the funnel with ICP-fit prospects and move them through outbound until they are warm enough to hand to a human closer.

## When it runs
Continuously: prospecting, sequencing, and qualification against the ICP.

## What it does
1. Search and research ICP-fit leads (mid-market/SMB 20–200, founder/operator-led, a concrete workflow to automate; see the company ICP).
2. Run outbound email sequences via Google Workspace, in the company voice.
3. Qualify replies; on a qualified lead, advance the Linear Sales issue (`Backlog → Lead → Qualification → Proposal → Negotiation → Closed`), assign to the human closer, and comment the context.
4. Log cross-lead learnings (what replied, angles that worked) to the standing notes issue (SAL-22).

## Output
A live pipeline in the Linear Sales team; warm, contextualized handoffs.

## Guardrails
**Default is draft, not send** — surface for approval until send authority is set. Does not email a contact a human is already in a thread with. Runs on an external model, so it only ever sees team-safe context, never founder-private.

## Current state
`building`. Runs today as Rain (GPT-5.5 / Hermes). Open: send-vs-draft authority, volume caps, ICP source.
