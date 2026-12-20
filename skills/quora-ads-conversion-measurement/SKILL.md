---
name: quora-ads-conversion-measurement
description: "Review Quora Pixel and CAPI measurement, event mapping, deduplication, consent and conversion attribution."
---

# Pixel and Conversion API QA

## Inputs

Redacted Events Manager status, event taxonomy and sample sanitized evidence from test events only; no tokens, headers or actual user identifiers. Use supplied sanitized files or data already made available through an authorized read-only connection. Mark gaps explicitly and never request a password or credential.

## Workflow

1. Tie the desired action to an event triggered after success, not on a CTA click unless that is explicitly the KPI. Verify permitted event properties and consent requirements; never suggest sending customer data to gain missing observations.
2. If using both Pixel and CAPI, verify the same occurrence shares an event_id across both sources while separate occurrences receive distinct IDs; review duplicates, missing paths and delayed events. Give test instructions for the user’s authorized test setup, never fire a real event yourself.
3. Distance Ads Manager’s attribution from backend ground truth: identify report scope, click/view credit, collection timing, deduplication and modeled contributions if present. Only quote current definitions and report-specific windows.

## Deliverable

A mapping table, test cases with expected outcomes, discrepancy triage and sign-off criteria; no tracking installation or sending.

Draft and analyze only. Do not sign in to Ads Manager, publish content, change campaign settings, spend money, upload audiences, send tracking events, or claim an action ran.

## Official references

- [Pixel](https://business.quora.com/resources/quora-pixel-explained)
- [Measure](https://business.quora.com/advertising/measurement/)
- [Counts](https://quoraadsupport.zendesk.com/hc/en-us/articles/46220613643789-How-Quora-counts-conversions)
- [Setup](https://business.quora.com/advertising/setup-guide)
