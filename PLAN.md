# Freight Broker Pipeline — Build Plan

## Overview

A freight brokerage pipeline that automates the full lifecycle of a shipment: receiving load requests, matching carriers by lane/capacity/rate, negotiating rates, booking loads, generating Bills of Lading (BOL), tracking shipments in transit, handling exceptions (delays, damage, refusal), processing settlement/invoicing, and scoring carrier performance.

This example demonstrates AO as a multi-agent orchestration engine for logistics operations — a domain where sequential handoffs, decision routing, rework loops, and scheduled monitoring are critical.

## Agents

| Agent | Model | Role |
|---|---|---|
| **load-intake** | claude-haiku-4-5 | Receives and validates shipment requests — checks origin/destination, commodity, weight, dims, pickup/delivery dates, special requirements |
| **carrier-matcher** | claude-sonnet-4-6 | Matches carriers from the carrier database by lane coverage, equipment type, capacity, rate history, and performance score |
| **rate-negotiator** | claude-sonnet-4-6 | Evaluates carrier bids, negotiates counter-offers, selects best rate considering cost, transit time, and carrier reliability |
| **bol-generator** | claude-haiku-4-5 | Generates a compliant Bill of Lading document with all required FMCSA fields from the booking confirmation |
| **shipment-tracker** | claude-sonnet-4-6 | Monitors shipment status, checks for milestone updates (pickup, in-transit, delivery), flags delays or missed check-ins |
| **exception-handler** | claude-sonnet-4-6 | Handles shipment exceptions — reroute, hold, escalate, file claims for damage/loss/refusal |
| **settlement-agent** | claude-haiku-4-5 | Processes carrier pay, shipper invoicing, margin calculation, and payment reconciliation |
| **carrier-scorer** | claude-haiku-4-5 | Scores carrier performance based on on-time %, damage rate, communication, rate competitiveness |

## Phase Pipeline

```
1. receive-load          (load-intake)       → validate shipment request
2. match-carriers        (carrier-matcher)   → find and rank carrier candidates
3. negotiate-rate        (rate-negotiator)   → evaluate bids, select carrier
   └─ on "rework" → back to match-carriers (no suitable rate)
   └─ on "fail" → cancel-load
4. generate-bol          (bol-generator)     → produce Bill of Lading
5. track-shipment        (shipment-tracker)  → monitor transit milestones
   └─ on "exception" → handle-exception
6. handle-exception      (exception-handler) → reroute/hold/escalate/claim
   └─ on "resolved" → back to track-shipment
   └─ on "escalate" → cancel-load
7. process-settlement    (settlement-agent)  → invoice shipper, pay carrier
8. score-carrier         (carrier-scorer)    → update carrier scorecard
9. cancel-load           (command phase)     → log cancellation
```

## Decision Contracts

### negotiate-rate
- **book** → advance to generate-bol (carrier selected, rate agreed)
- **rework** → back to match-carriers (no acceptable rate from current candidates, need more options)
- **fail** → cancel-load (no viable carriers for this lane/load)

### track-shipment
- **delivered** → advance to process-settlement
- **exception** → route to handle-exception
- **rework** → re-check (still in transit, check again)

### handle-exception
- **resolved** → back to track-shipment (exception handled, resume tracking)
- **escalate** → cancel-load (unrecoverable — total loss, shipper refusal, regulatory hold)

## MCP Servers

- **filesystem** — read/write all data files (load requests, carrier DB, BOLs, invoices, scorecards)
- **sequential-thinking** — structured reasoning for rate negotiation and exception triage

## Data Files

| File | Purpose | Written By | Read By |
|---|---|---|---|
| `data/load-request.json` | Incoming shipment request (origin, destination, commodity, weight, dates, requirements) | Human/external | load-intake |
| `data/validated-load.json` | Validated and enriched load details | load-intake | carrier-matcher, bol-generator |
| `data/carrier-database.json` | Carrier profiles: lanes, equipment, rates, scores, MC numbers | Seed data | carrier-matcher, carrier-scorer |
| `data/carrier-matches.json` | Ranked carrier candidates for this load | carrier-matcher | rate-negotiator |
| `data/rate-bids.json` | Carrier rate bids (simulated) | carrier-matcher | rate-negotiator |
| `data/booking-confirmation.json` | Final booking: selected carrier, agreed rate, pickup/delivery schedule | rate-negotiator | bol-generator, shipment-tracker, settlement-agent |
| `documents/bill-of-lading.md` | Generated BOL with FMCSA-required fields | bol-generator | shipment-tracker |
| `data/shipment-status.json` | Current shipment tracking status and milestone log | shipment-tracker | exception-handler, settlement-agent |
| `data/exception-report.json` | Exception details and resolution actions | exception-handler | shipment-tracker, settlement-agent |
| `data/settlement-record.json` | Invoice to shipper, carrier pay, margin, payment status | settlement-agent | carrier-scorer |
| `data/carrier-scorecard.json` | Updated carrier performance metrics | carrier-scorer | carrier-matcher (future loads) |
| `documents/cancellation-notice.json` | Cancellation log if load is cancelled | cancel-load phase | — |

## Sample Data

Provide realistic seed data:
- **load-request.json**: 42,000 lbs palletized electronics, Los Angeles CA → Dallas TX, dry van, pickup 2026-04-02, deliver by 2026-04-05
- **carrier-database.json**: 5 carriers with varying lane coverage, rates ($1.80-$2.40/mile), equipment types, and performance scores
- **rate-bids.json**: 3 carrier bids at different price points and transit times

## README Outline

1. What this pipeline does (freight brokerage lifecycle)
2. Architecture diagram (agent → phase → data flow)
3. How to run (`ao daemon start`)
4. Data model reference
5. Domain terminology (BOL, MC number, FMCSA, deadhead, linehaul, accessorial)
6. Customization (add carriers, change lanes, adjust scoring weights)

## Key AO Features Demonstrated

- **Multi-agent pipeline** (8 specialized agents across the full lifecycle)
- **Decision contracts** (book/rework/fail on negotiation, delivered/exception on tracking)
- **Phase routing with rework loops** (negotiation ↔ matching, exception ↔ tracking)
- **Command phases** (cancellation logging via Python script)
- **Multi-model routing** (Haiku for fast validation/docs, Sonnet for complex reasoning)
- **Structured output contracts** (JSON data files passed between phases)
- **Domain-specific terminology** (FMCSA compliance, carrier scoring, BOL generation)
