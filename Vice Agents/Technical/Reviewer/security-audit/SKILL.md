---
name: security-audit
description: Check a PR for the recurring security gaps before it advances.
status: building
owner: Technical / Reviewer
callable-by: Technical Vice
---

# Security Audit

## Purpose
Catch the security misses that keep recurring (role/data exposure, storage policies) before code moves toward production.

## When it runs
Alongside ai-code-review, on the Coder's PR.

## What it does
1. Scan the diff for role checks, data exposure, and storage-policy gaps.
2. Flag findings on the PR; does not fix silently.

## Output
Security findings on the PR.

## Guardrails
Flags and explains; a human decides the fix. Never weakens auth to make a test pass.

## Current state
`building`. Tracked as the security-auditor work in the Groath Automation team.
