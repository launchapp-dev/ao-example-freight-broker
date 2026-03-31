# Freight Brokerage Pipeline

Automates the full freight brokerage lifecycle — from load intake through carrier matching, rate negotiation, BOL generation, shipment tracking, exception handling, settlement, and carrier performance scoring.

## Workflow Diagram

```
                      ┌─────────────────────────────────────┐
                      │         FREIGHT BROKERAGE            │
                      │           PIPELINE                   │
                      └─────────────────────────────────────┘

  [Load Request JSON]
         │
         ▼
  ┌─────────────┐  needs info   ┌──────────────────┐
  │ receive-    │──────────────▶│  receive-load    │
  │   load      │◀──────────────│  (rework loop)   │
  │ (load-      │               └──────────────────┘
  │  intake)    │  invalid
  └──────┬──────┘──────────────────────────────────▶ cancel-load
         │ valid
         ▼
  ┌──────────────┐
  │ match-       │  writes: carrier-matches.json
  │  carriers    │           rate-bids.json
  │ (carrier-    │
  │  matcher)    │
  └──────┬───────┘
         │                ┌─────────────────────┐
         ▼                │                     │
  ┌──────────────┐ rework │   match-carriers    │
  │ negotiate-   │────────▶   (broaden search)  │
  │   rate       │        └─────────────────────┘
  │ (rate-       │
  │  negotiator) │ fail ──────────────────────────▶ cancel-load
  └──────┬───────┘
         │ book
         ▼
  ┌──────────────┐
  │ generate-    │  writes: bill-of-lading.md
  │    bol       │           bol-record.json
  │ (bol-        │
  │  generator)  │
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐ rework  ┌──────────────────────┐
  │  track-      │────────▶│   (re-check later)   │
  │  shipment    │◀────────┘                       │
  │ (shipment-   │                                 │
  │  tracker)    │ exception                       │
  └──────┬───────┘──────────┐                      │
         │ delivered        ▼                      │
         │          ┌──────────────┐               │
         │          │  handle-     │ resolved ─────┘
         │          │  exception   │
         │          │ (exception-  │ escalate ──────▶ cancel-load
         │          │  handler)    │
         │          └──────────────┘
         ▼
  ┌──────────────┐
  │  process-    │  writes: settlement-record.json
  │  settlement  │           (shipper invoice + carrier pay)
  │ (settlement- │
  │   agent)     │
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │  score-      │  writes: carrier-scorecard.json
  │  carrier     │           (updates rolling metrics)
  │ (carrier-    │
  │  scorer)     │
  └──────────────┘
         │
    ✅ COMPLETE
```

## Quick Start

```bash
cd examples/freight-broker
ao daemon start

# Submit a load using the sample data already in data/load-request.json
ao queue enqueue \
  --title "freight-broker" \
  --description "LA to Dallas, 42k lbs electronics, dry van, Apr 2-5"

# Watch the pipeline run
ao daemon stream --pretty

# Check status
ao status
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **load-intake** | claude-haiku-4-5 | Validates shipment requests — checks fields, classifies commodity, calculates feasibility |
| **carrier-matcher** | claude-sonnet-4-6 | Matches carriers by lane/equipment/capacity, ranks by score, generates rate bids |
| **rate-negotiator** | claude-sonnet-4-6 | Evaluates bids vs. market benchmarks, negotiates counter-offers, books or reworks |
| **bol-generator** | claude-haiku-4-5 | Generates FMCSA-compliant Bill of Lading document |
| **shipment-tracker** | claude-sonnet-4-6 | Monitors transit milestones, flags delays, missed check-ins, delivery exceptions |
| **exception-handler** | claude-sonnet-4-6 | Triages exceptions — minor delays, damage claims, delivery refusals, total loss |
| **settlement-agent** | claude-haiku-4-5 | Calculates carrier pay, shipper invoice, broker margin, generates settlement record |
| **carrier-scorer** | claude-haiku-4-5 | Updates carrier performance scorecard — on-time %, damage rate, communication score |

## AO Features Demonstrated

| Feature | Where Used |
|---|---|
| **Multi-agent pipeline** | 8 specialized agents across the full load lifecycle |
| **Decision contracts** | negotiate-rate (book/rework/fail), track-shipment (delivered/exception/rework), handle-exception (resolved/escalate) |
| **Rework loops** | negotiation ↔ carrier matching (no acceptable rate → broaden search) |
| **Phase routing** | Exception routing: track → handle-exception → back to track |
| **Command phases** | `cancel-load` — Python script writes cancellation notice JSON |
| **Scheduled workflows** | Daily load board scan (weekday mornings) + weekly carrier performance review |
| **Multi-model routing** | Haiku for fast validation/docs (intake, BOL, settlement, scoring); Sonnet for complex reasoning (matching, negotiation, tracking, exceptions) |
| **Structured output contracts** | JSON files passed between phases as structured handoffs |
| **max_rework_attempts** | Prevents infinite loops on negotiation (max 3) and tracking (max 5) |

## Data Files

| File | Written By | Read By | Purpose |
|---|---|---|---|
| `data/load-request.json` | Dispatcher (input) | load-intake | Raw shipment request |
| `data/validated-load.json` | load-intake | carrier-matcher, bol-generator, settlement-agent | Enriched, validated load details |
| `data/carrier-database.json` | Seed data | carrier-matcher, carrier-scorer | Carrier pool with profiles and scores |
| `data/carrier-matches.json` | carrier-matcher | rate-negotiator | Ranked carrier candidates |
| `data/rate-bids.json` | carrier-matcher | rate-negotiator | Carrier rate bids |
| `data/booking-confirmation.json` | rate-negotiator | bol-generator, shipment-tracker, settlement-agent | Carrier booking details and agreed rates |
| `data/tracking-updates.json` | Seed/simulated | shipment-tracker | GPS/EDI check-in events |
| `data/shipment-status.json` | shipment-tracker | exception-handler, settlement-agent, carrier-scorer | Current shipment state and milestones |
| `data/exception-report.json` | exception-handler | shipment-tracker, settlement-agent, carrier-scorer | Exception details and resolution |
| `data/settlement-record.json` | settlement-agent | carrier-scorer | Invoice and carrier pay breakdown |
| `data/carrier-scorecard.json` | carrier-scorer | — | Updated carrier performance metrics |
| `documents/bill-of-lading.md` | bol-generator | — | FMCSA-compliant BOL document |

## Sample Load

The included `data/load-request.json` represents:
- **Commodity**: 42,000 lbs palletized consumer electronics (laptops, monitors, peripherals)
- **Lane**: Los Angeles, CA → Dallas, TX (~1,430 miles)
- **Equipment**: Dry van
- **Dates**: Pickup April 2, 2026 / Deliver by April 5, 2026
- **Declared value**: $285,000
- **Special requirements**: No-touch freight, appointment required at delivery, team drivers preferred

## Requirements

### API Keys / Env Vars
None required for the sample run — the pipeline uses filesystem MCP for all I/O and simulated carrier data.

### MCP Servers
| Server | Package | Purpose |
|---|---|---|
| filesystem | `@modelcontextprotocol/server-filesystem` | Read/write all data and document files |
| sequential-thinking | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for negotiation, matching, and exception triage |

### Dependencies
- Node.js 18+ (for MCP servers via npx)
- Python 3 (for cancel-load command phase)

## Domain Reference

| Term | Definition |
|---|---|
| **BOL** | Bill of Lading — contract between shipper, carrier, and consignee |
| **MC Number** | FMCSA motor carrier operating authority number |
| **DOT Number** | Federal DOT identification for commercial carriers |
| **SCAC** | Standard Carrier Alpha Code — 4-letter carrier identifier |
| **NMFC** | National Motor Freight Classification — commodity freight class (50–500) |
| **Linehaul** | Base transportation rate (rate/mile × miles) |
| **FSC** | Fuel Surcharge — indexed adjustment added to linehaul |
| **Accessorials** | Add-on charges: liftgate, detention, layover, redelivery |
| **Deadhead** | Empty miles to reach a load's origin |
| **Quick Pay** | Early carrier payment at slight discount (Net 7 vs. Net 30) |
