# 5-minute pitch — SettlementSense AI

## 0:00–0:30 — Problem
Finance teams reconcile payment gateway records with bank settlements manually. A small mismatch can delay closing, hide a failed settlement, or create duplicate handling.

## 0:30–1:10 — Product
SettlementSense is an AI Finance Controller. It takes a batch of payment and settlement records, normalizes them, reconciles them, identifies exceptions, and recommends the next bounded action.

## 1:10–2:20 — Demo
Open Overview. Show 60 records, 91.7% match rate and 5 exceptions. Click Reconciliation. Explain the four stages: normalize, match, score, review. Open Exceptions and show the evidence, confidence and bounded action for an amount mismatch and missing settlement.

## 2:20–3:20 — AI/control layer
The controller does not blindly automate money movement. Low-confidence cases stop for human review. Each decision has evidence, confidence and a specific next action. This makes the workflow explainable and auditable.

## 3:20–4:10 — Metrics
The demo evaluates a complete 60-record synthetic batch: 55 matched, 5 exceptions, 91.7% match rate and 94.2% average confidence on classified exceptions. The exceptions are deliberately retained instead of hiding them.

## 4:10–5:00 — Why it matters
The product closes one finance-ops loop instead of being another chatbot. The next version would connect Razorpay test-mode settlement exports, learn merchant-specific settlement patterns, and measure exception resolution time and recovered leakage.
