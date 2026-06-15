# Technical / Engineering — Vice Agent

Turns defined scope into shipped, reviewed, tested code. Runs a **build loop, once per user story**. Invoked only by the COA. Consumes the context PRD from Operations; it builds scope, it does not set it.

```
Context PRD (from Operations)
   └─► User-Story Creator ─► Coder ─► Reviewer ─► Tester ─► Approver ─► next story
                                                              (recommends; human signs off)
```

**Access:** per-project repos only; cross-client access denied by default.
**Today:** runs as Arya (OpenClaw + Codex) in #groath-automation; doc generation live, auto-build + daily PR review partially live.

## Sub-agents (in loop order)
- [`User-Story Creator/`](User-Story%20Creator/README.md)
- [`Coder/`](Coder/README.md)
- [`Reviewer/`](Reviewer/README.md)
- [`Tester/`](Tester/README.md)
- [`Approver/`](Approver/README.md)

## Shared
- [`_shared/generate-documentation/`](_shared/generate-documentation/SKILL.md) — `live` — 3 docs per commit, posted to the project channel
