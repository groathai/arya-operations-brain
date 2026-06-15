---
name: billing-accounting
description: Issue invoices, chase collection, and reconcile payments.
status: building
owner: Financial/Admin Vice
callable-by: Financial/Admin Vice, COA
---

# Billing & Accounting

## Purpose
Get invoices out on time, collected, and reconciled, so cash is predictable and nothing slips.

## When it runs
On the billing cycle (monthly + milestone), and at the accounting session that closes the month.

## What it does
1. Issue invoices per the engagement (one-off, milestone, or subscription) via the billing stack (Mercury, Deel, Stripe).
2. Track what is owed and chase collection (deposits, overdue, unbilled support/server costs).
3. Reconcile payments received against invoices; surface the month's financial view.

## Output
Sent invoices, a collections status, a reconciled monthly picture.

## Guardrails
Stays in the ops/finance layer, never project/client channels. A human approves invoices before they go out.

## Current state
`building` (semi-manual). Andres owns invoicing today; the accounting session reconciles the month. Automating the cycle is the target.
