---
name: first-contact-chatbot
description: On-site chatbot that captures a visitor, answers first questions, qualifies, and routes.
status: building
owner: Commercial Vice
callable-by: Commercial Vice
---

# First-Contact Chatbot

## Purpose
Turn a website visitor into a captured, qualified contact without a human in the loop for first touch. The same pattern Groath sells to clients (the A+B "Claudia" / Growth OS chatbot).

## When it runs
On the site, on visitor interaction.

## What it does
1. Greet and capture the visitor (visual chat + iframe embed, simple knowledge base).
2. Answer first questions from the KB in the company voice.
3. Qualify intent and route: hand a hot lead to outbound/the closer, log the contact.

## Output
A captured, qualified contact and a routed handoff.

## Guardrails
Stays on-brand and on-script for first contact; escalates anything it cannot answer rather than guessing. Client-facing instances are scoped per client (RBAC, their KB only).

## Current state
`building`. The A+B Chatbot V1 (ANS-10, functional version targeted ~29 Jun) is the first build; it doubles as Groath's own first-contact bot.
