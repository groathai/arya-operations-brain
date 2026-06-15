---
name: generate-documentation
description: On every commit, produce technical, functionality, and client-ready docs and post them to the project channel.
status: live
owner: Technical (shared)
callable-by: any Vice
---

# Generate Documentation

## Purpose
Keep every project documented automatically, so knowledge never lives only in one person's head and clients can be updated without a manual write-up.

## When it runs
On every commit to main, plus a weekly Sunday→Monday consolidation. On demand it returns the latest version, not the last weekly one.

## What it does
1. Scan the repo's changed areas (or full generation).
2. Produce three docs: **technical** (dev team), **functionality** (what the system does), **client-ready** (branded, internal detail stripped), plus a **project-memory** file.
3. Commit to `project-docs/`, post the links (incl. a client-ready Word doc) to the project's Slack channel. Update-in-place; export a fresh copy to send.

## Output
`project-docs/` docs + a Slack post in `#proj-<name>`.

## Guardrails
Client-ready doc strips internal/technical detail, keeps the client's branding. **Auto-generation is not auto-send** — a human confirms the version before anything reaches a client.

## Current state
`live`. Running today in #proj-entera and #proj-armerox.
