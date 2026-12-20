---
name: quora-ads-performance-reporting
description: "Analyze Quora Ads aggregate reports and reconcile Meta/Google/analytics/CRM comparisons without confusing platform-attributed results with causal lift."
---

# Reporting and attribution

## Inputs

Time-bounded aggregate export with measure definitions, account time zone and currency, and an optional first-party comparator. Use supplied sanitized files or data already made available through an authorized read-only connection. Mark gaps explicitly and never request a password or credential.

## Workflow

1. Establish grain, de-duplicate overlapping rows, use sums before computing rates (CTR = clicks/impressions; CPA = spend/attributed actions); mark zero denominators as unavailable.
2. Separate formats and engagement definitions; show paid impressions, preview clicks, site visits and platform-attributed outcomes as different stages. Document click/view/modeled windows or inclusion, lag and conversion event definitions before comparisons.
3. Use comparable windows and decompose changes into volume, mix and efficiency when data permits. Treat cross-channel overlap, modeled attribution and small counts as uncertainty, not as deduplicated revenue or lift.

## Deliverable

One short scorecard, an explainable delta table, attribution caveats, and the next useful export.

Draft and analyze only. Do not sign in to Ads Manager, publish content, change campaign settings, spend money, upload audiences, send tracking events, or claim an action ran.

## Official references

- [Manager](https://business.quora.com/resources/quora-ads-manager-explained)
- [Counts](https://quoraadsupport.zendesk.com/hc/en-us/articles/46220613643789-How-Quora-counts-conversions)
- [Answer metrics](https://quoraadsupport.zendesk.com/hc/en-us/articles/360020281151-Tracking-Promoted-Answers-Metrics)
