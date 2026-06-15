---
name: operations-sweep
description: Turn a call/meeting/comms batch into tracked Linear work, fresh statuses, and a briefing.
status: live
owner: COA (Grove)
callable-by: COA
---

# Operations Sweep

## Purpose
Close the gap between "we discussed it" and "it is in the system." Turns an unstructured input into assigned work and an honest status picture, then briefs the team.

## When it runs
After an ops huddle or client call (the recap is the canonical source of what was said), or on request.

## What it does
1. Read the input end to end; pull live Linear state for the affected teams so nothing duplicates.
2. Map decisions/asks to concrete Linear writes (create/update/move/assign), grounded in real issue IDs.
3. Apply per project: status changes, new issues, due dates, blockers.
4. Route knowledge (knowledge-routing) and post a project-by-project briefing.
5. Log the session.

## Output
Linear updated, statuses current, a briefing in the right channel.

## Guardrails
Money stays in the ops channel. Never auto-sends outbound. Confirm scope before large batches of writes.

## Current state
`live` (run manually today, e.g. the Jun 15 ops call → ~31 Linear writes + briefings). Being hardened into a routine.
