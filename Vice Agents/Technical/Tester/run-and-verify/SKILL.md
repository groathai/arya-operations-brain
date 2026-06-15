---
name: run-and-verify
description: Run scenarios and the test suite against a reviewed PR; pass/fail on acceptance criteria.
status: building
owner: Technical / Tester
callable-by: Technical Vice
---

# Run and Verify

## Purpose
Confirm a reviewed PR behaves as the story specifies, before the approval gate.

## When it runs
After the Reviewer clears a PR.

## What it does
1. Run the scenarios and test suite in staging.
2. Check behavior and logs against acceptance criteria.
3. Pass a green PR to the Approver; send failures back to the Coder.

## Output
A pass/fail call with evidence.

## Guardrails
Sandbox/staging only, never production. For AI features, test the unpredictable path (input is unconstrained — a client can upload anything), not just the happy path.

## Current state
`building`. QA bot exists; full testing agent + local Playwright harness on the Mac Mini planned to cut API cost.
