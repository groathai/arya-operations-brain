---
name: knowledge-routing
description: Decide what stays founder-private (RO vault) vs what is safe for the shared company brain.
status: live
owner: COA (Grove)
callable-by: COA
---

# Knowledge Routing

## Purpose
The gate every ingested item passes through, so privacy never leaks and the company brain stays useful.

## When it runs
On every ingestion, before anything is written.

## What it does
1. Run the gate: would a teammate need it? Is it team-safe (no money, comp, deal terms)? Is it not personal to Rodrigo?
2. All yes → write a team-safe line to the company brain.
3. Any no, or unsure → keep it founder-private. Default to private when uncertain.
4. Money is allowed in the ops channel, never in project/client channels.

## Output
Content routed to the company brain and/or the founder-private vault.

## Guardrails
Founder-private (revenue, deal terms, comp, personnel, client pulse) never reaches the company brain or the agent-facing layer. External-model agents treat their context as externally readable.

## Current state
`live`. Enforced today by Grove on every ingest.
