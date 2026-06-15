---
name: create-prd
description: Produce a product-first PRD (never a build spec) whose features are Linear-epic-ready.
status: building
owner: Operations Vice
callable-by: Operations Vice, COA
---

# Create a PRD (Context PRD Standard)

## Purpose
Produce the upstream artifact of the build pipeline: a product-first PRD the User-Story Creator can decompose into epics and stories without reading the codebase. It explains the user and the business case; it is not a build spec.

## When it runs
After a client closes and a kickoff/discovery meeting happens. Scoped to the release/MVP, not the whole product.

## What it does
Fill the locked template, in order:
1. **How to read this** — a PRD, not a build spec; no schemas, file paths, or API shapes.
2. **Product Vision** — whole-product vs this release.
3. **Business objectives + strategic fit** — in the client's own terms; the why before the what.
4. **Success metrics** — what "done" looks like at launch, happy path.
5. **Personas** + the end-to-end journey.
6. **Surfaces & dashboards** — what each persona sees and can do.
7. **Features as epics** — each becomes a Linear epic the story agent lifts.
8. **In scope / out of scope** — explicit.
9. **Whole-product / future** — the through-line, out of scope for this release.
10. **Engineering notes** — the only place technical context lives, as constraints not instructions.

## Output
A concise PRD whose features are epics, handed to create-user-story.

## Guardrails
The PRD never touches the repo or GitHub (that saturates context); the repo connection happens only at the user-story layer. Concise; the real test is whether it works for the devs. No build specs wearing a PRD label.

## Current state
`building`. Standard set 2026-06-11 (Rodrigo + Camilo + Jacobo). First exemplar: the Armerox Release 1 PRD. The reusable "create a PRD" skill is being built.
