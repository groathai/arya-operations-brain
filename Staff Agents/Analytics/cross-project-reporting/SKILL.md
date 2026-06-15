---
name: cross-project-reporting
description: Pull and report metrics across projects and channels (web, SEO, ads, delivery).
status: building
owner: Staff / Analytics
callable-by: any Vice
---

# Cross-Project Reporting

## Purpose
Turn raw metrics into legible reports any department can act on, so decisions are data-backed and the same numbers do not get re-pulled by hand each time.

## When it runs
On a cadence (e.g. monthly SEO/ads reports) and on request.

## What it does
1. Pull metrics from the sources: web/SEO (nginx analytics, Ahrefs), paid (Google Ads), delivery (Linear throughput).
2. Normalize and compare against prior periods and targets.
3. Produce a clear report and surface anomalies.

## Output
A metrics report with trends and flags.

## Guardrails
Report values accurately, separate measured from estimated. Revenue/financial figures stay in the finance/ops layer.

## Current state
`building`. SEO/web analytics and ad reporting run today (monthly SEO reports, nginx analytics); automated Google Ads API reporting is queued (AIS-8).
