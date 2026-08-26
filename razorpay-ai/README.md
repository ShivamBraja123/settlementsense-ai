# SettlementSense AI

**AI Finance Controller — Razorpay AI Builder 2026 | Track 04**

SettlementSense closes one finance-ops loop across a 60-record synthetic payment batch. It normalizes gateway and bank records, performs deterministic/fuzzy reconciliation, scores exceptions, and recommends a bounded next action with an audit trail.

## Demo
Open `index.html` locally. No build step or API key is required.

## What this demonstrates
- 60-record synthetic batch (50+ requirement)
- 55/60 matched = **91.7% match rate**
- 5 honest exceptions with reasons and confidence
- Amount mismatch, missing settlement, duplicate candidate and date drift handling
- Bounded actions and human-review stopping rule
- Explainable audit trail
- Dashboard suitable for a 5-minute product demo

## Architecture
Browser dashboard → reconciliation engine → normalization/matching → exception scoring → action recommendation → audit trail.

## Important
All payment data in this demo is synthetic. No real customer or Razorpay credentials are used.
