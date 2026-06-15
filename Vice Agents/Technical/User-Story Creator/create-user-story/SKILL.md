---
name: create-user-story
description: Decompose a PRD epic into defined Linear stories with acceptance criteria, linked to the repo.
status: building
owner: Technical / User-Story Creator
callable-by: Technical Vice
---

# Create User Story

## Purpose
Convert a PRD epic into clean, defined stories — the tasks the Coder builds. Everything downstream depends on clean requirements.

## When it runs
When Operations hands a PRD to the Technical Vice and an epic is ready to decompose.

## What it does
1. Lift one feature (epic) from the PRD.
2. Decompose it into stories, each with explicit acceptance criteria and a happy-path definition of done.
3. Create them as Linear issues linked to the repo — this is where the repo connection enters the pipeline (the PRD itself never touches GitHub).
4. Flag ambiguity back up; a story without clear criteria is not "ready."

## Output
Ready stories in Linear, linked to the repo, handed to the Coder.

## Guardrails
Never guesses missing requirements; returns them. Reads the repo, does not modify code.

## Current state
`building`. The standardized, airtight skill is the active priority (the clean-requirements gap seen on Entera/Zookio).
