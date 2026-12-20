---
name: quora-ads-bidding-pacing
description: "Diagnose Quora Ads bids, targets, and pacing, keeping recommendations within the approved budget."
---

# Bidding and pacing

## Inputs

Daily aggregate impressions, spend, clicks, conversions, campaign cap, configured bid mode or target, dates and objective. Use supplied sanitized files or data already made available through an authorized read-only connection. Mark gaps explicitly and never request a password or credential.

## Workflow

1. Check approval, active dates, caps, targeting volume and measurement readiness before interpreting low spend as a bidding problem.
2. Compare mature periods, decomposing cost per qualified outcome into click cost and post-click rate only when numerator definitions match. Compare CPC, CPM or conversion-optimized options only where current eligibility, objective and reliable event data support them.
3. Propose one reversible change and estimate bounded exposure. Preserve total authorized budget, avoid guaranteed CPA estimates and declare a spend/time guardrail for reassessment.

## Deliverable

Pacing timeline, likely cause with evidence, one bid or delivery test, and rollback rule.

Draft and analyze only. Do not sign in to Ads Manager, publish content, change campaign settings, spend money, upload audiences, send tracking events, or claim an action ran.

## Official references

- [Bids](https://quoraadsupport.zendesk.com/hc/en-us/articles/360029218751-Bidding-Types)
- [Volume](https://quoraadsupport.zendesk.com/hc/en-us/articles/360029223091-Impression-Volume)
- [Counts](https://quoraadsupport.zendesk.com/hc/en-us/articles/46220613643789-How-Quora-counts-conversions)
