---
name: delegation-routing
description: Classify incoming intent and invoke the right Vice Agent.
status: building
owner: COA (Grove)
callable-by: COA
---

# Delegation Routing

## Purpose
The COA's core job: take a request and send it to the department that owns it. The only path from the top of the org into the Vice Agents.

## When it runs
On any incoming intent from a human (via their personal agent) or a routine.

## What it does
1. Classify the request by department: Commercial, Operations, Technical, or Financial/Admin.
2. Invoke that Vice Agent with the scoped task.
3. Hold the boundary: the COA delegates, it does not do the department's work itself.

## Output
The task handed to the correct Vice Agent.

## Guardrails
Control flows down only: the COA reaches Vices, Vices reach their own sub-agents. No skipping layers.

## Current state
`building`. Routing happens ad hoc today; this formalizes it as a defined skill.
