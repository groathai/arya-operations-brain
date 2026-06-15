---
name: ai-code-review
description: Review a Coder PR for correctness and scope; surface it for human sign-off.
status: building
owner: Technical / Reviewer
callable-by: Technical Vice
---

# AI Code Review

## Purpose
Review AI-generated code before it advances. AI code that passes tests can still be wrong, so review is mandatory.

## When it runs
On every Coder PR, before testing; plus a daily PR-review pass across active repos.

## What it does
1. Review the diff against the story and the known-misses checklist (logging, security, error messages, loading states).
2. Send findings back to the Coder if not ready.
3. For a ready PR, assemble a tight summary so a human can confirm fast, then pass it to the Tester.

## Output
Review comments, a ready/not-ready call, a human-oversight summary.

## Guardrails
Comments, never merges. **A human reviews AI-generated code even when tests pass** — this assists the human, it does not replace sign-off.

## Current state
`building`. Daily PR review runs; the structured human-oversight workflow is the gap (Chetan's named next challenge).
