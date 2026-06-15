# Arya Operations Brain — Skill Library

The skill library for Groath's agent org. The **folder tree is the org chart**, and skills are the leaves.

```
COA/                          the orchestrator — its skills nested directly inside
  <skill>/SKILL.md
Vice Agents/                  one folder per department
  <Vice>/
    <Sub-agent>/
      <skill>/SKILL.md
Staff Agents/                 horizontal capabilities any Vice can call
  <Staff>/
    <skill>/SKILL.md
```

## The org

- **COA (Grove)** — router; the only agent that reaches the Vice Agents. Owns orchestration + ingestion skills.
- **Vice Agents** — Commercial · Operations/PM · Technical/Eng · Financial/Admin. One per department.
- **Sub-agents** — functional units inside a Vice, reachable only by their parent.
- **Staff Agents** — Research · Legal/Contracts · Design/Brand · Analytics. Callable by any Vice.

## Convention

- **A skill is a folder** containing `SKILL.md` (and any assets it needs). The folder name is the skill.
- **An agent is a folder** that holds skills. Each agent folder has a `README.md` saying what it is.
- **Skills directly vs sub-agents:** a department exposes its skills directly under the Vice when it is a set of capabilities (Commercial, Operations, Financial/Admin). It uses sub-agent folders only when it runs a true pipeline of distinct roles — that is **Technical** (the per-user-story build loop). Staff agents each hold their own skills.
- **Status** on every skill: `live` (running today) · `building` (in progress) · `planned` (designed, not built).

## Status (build-out)

Fully populated (v1).

- ✅ **COA** — ingestion, knowledge-routing, operations-sweep, delegation-routing.
- ✅ **Commercial** — demand-gen, outbound, website, first-contact-chatbot, proposal-builder (de-personalized).
- ✅ **Operations** — create-prd, delivery-tracking, client-reporting.
- ✅ **Technical** — the build loop (User-Story Creator → Coder → Reviewer → Tester → Approver) + generate-documentation.
- ✅ **Financial/Admin** — project-control, billing-accounting, admin-contracts.
- ✅ **Staff** — Research, Legal/Contracts, Design/Brand, Analytics.

Every skill carries a status and a "current state" line, so `live` vs `building` vs `planned` is explicit throughout.
