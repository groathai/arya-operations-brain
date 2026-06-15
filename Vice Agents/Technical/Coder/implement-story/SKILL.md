---
name: implement-story
description: Build one defined story as code on a branch and open a PR.
status: building
owner: Technical / Coder
callable-by: Technical Vice
---

# Implement Story

## Purpose
Turn one ready story into a working implementation and a PR.

## When it runs
On a story the User-Story Creator marked ready.

## What it does
1. Read the story's acceptance criteria.
2. Implement on a branch.
3. Open a PR for the Reviewer.

## Output
A PR implementing the story.

## Guardrails
Branch only, never merges to main — the Approver gate and a human hold the merge. If the story is ambiguous it returns it rather than improvising scope.

## Current state
`building`. Auto-build of clear tasks partially live; target ~50% of tasks AI-built within a month.
