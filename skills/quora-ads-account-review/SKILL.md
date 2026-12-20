---
name: quora-ads-account-review
description: "Audit Quora Ads accounts before reallocating budget, diagnosing underperformance, or onboarding a new advertiser."
---

# Account review

## Inputs

An aggregate export plus stated business goal, reporting window, currency and known changes. Use supplied sanitized files or data already made available through an authorized read-only connection. Mark gaps explicitly and never request a password or credential.

## Workflow

1. Build an account → campaign → ad set → ad inventory. Keep enabled status, objective, spend and measured outcomes distinct; do not double-count levels.
2. Reconcile same-scope totals before ranking. Split by ad format and KPI, label incomplete weeks and missing attribution definitions, and avoid comparing Promoted Answer clicks to landing-page clicks.
3. Sort observed issues by business impact, confidence, reversibility, and whether they block measurement, delivery or conversion. Separate facts from causes to verify.

## Deliverable

Action table: evidence, affected segment, estimated opportunity if supportable, next verification, owner and stop condition.

Draft and analyze only. Do not sign in to Ads Manager, publish content, change campaign settings, spend money, upload audiences, send tracking events, or claim an action ran.

## Official references

- [Manager](https://business.quora.com/resources/quora-ads-manager-explained)
- [Counts](https://quoraadsupport.zendesk.com/hc/en-us/articles/46220613643789-How-Quora-counts-conversions)
