---
name: approval-summary
description: Assemble the build-loop output into a sign-off-ready summary and recommend approval.
status: planned
owner: Technical / Approver
callable-by: Technical Vice
---

# Approval Summary

## Purpose
Give a human everything needed to sign off on a story fast, and recommend approval.

## When it runs
After the Tester passes a PR.

## What it does
1. Gather what the Coder built, the Reviewer found, and the Tester verified.
2. Produce a concise, sign-off-ready summary and recommend approval.
3. On human approval, signal the Vice to start the next story.

## Output
A sign-off summary and an approval recommendation.

## Guardrails
**Human-in-the-loop is mandatory.** The agent recommends; it never self-approves to production. This is the explicit sign-off gate of the build loop.

## Current state
`planned`. The gate exists as a rule today (humans approve all automations); this makes it an agent step.
