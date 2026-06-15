---
name: ingestion
description: Pull org activity (email, meetings, Slack, WhatsApp, Linear) into the brain on a schedule.
status: building
owner: COA (Grove)
callable-by: COA
---

# Ingestion

## Purpose
Feed the brain continuously so context is never lost. Sources are scraped on a schedule (no per-item human gate, or it recreates the bottleneck), formatted, classified, and stored.

## When it runs
Hourly per source; internal agent activity rolls up (sub-agents → Vices → COA curates what persists).

## What it does
1. Scrape sources (email · meetings · Slack · WhatsApp · Linear) into raw staging.
2. An AI pass formats, classifies type + **sensitivity** (commercial / restricted / founder-only), adds contextual-retrieval context to each chunk, tags source + document ID + project link.
3. Store as chunks/embeddings plus a graph (nodes for client/person/project, edges with confidence).

## Output
New, classified, linked memory in the store, ready for retrieval.

## Guardrails
Sensitivity classified at ingest; founder-private never crosses into team-safe surfaces. Runs the knowledge-routing gate.

## Current state
Pipeline is Chetan's build (Supabase pgvector + graph, nightly dream rebuild). `building`.
