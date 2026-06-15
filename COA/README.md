# COA — Chief Orchestrator Agent (Grove)

The router and chief of staff for the whole org. Receives intent, classifies it, dispatches to the right Vice Agent. The only agent that reaches the Vice Agents, and the curator of what persists into the brain.

**Runtime:** Claude, on the VPS. **Access:** full — reads across all connectors, routes to the Vices.

Unlike a Vice Agent, the COA has no sub-agents. Its skills sit directly under this folder.

## Skills
- [`ingestion/`](ingestion/SKILL.md) — `building` — pull sources into the brain
- [`knowledge-routing/`](knowledge-routing/SKILL.md) — `live` — founder-private vs team-safe gate
- [`operations-sweep/`](operations-sweep/SKILL.md) — `live` — comms/calls → tracked work + briefing
- [`delegation-routing/`](delegation-routing/SKILL.md) — `building` — classify intent, invoke the right Vice
