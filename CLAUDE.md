# Freight Brokerage Pipeline — Agent Context

## What This Repo Does

This is a complete freight brokerage workflow that automates the full load lifecycle:
receiving shipment requests → matching carriers → negotiating rates → generating Bills of Lading
→ tracking shipments in transit → handling exceptions → processing settlement → scoring carrier performance.

## Data Flow

All data flows through JSON files in `data/` and documents in `documents/`:

```
data/load-request.json          (input — provided by shipper or dispatcher)
data/validated-load.json        (written by load-intake)
data/carrier-database.json      (seed data — carrier pool)
data/carrier-matches.json       (written by carrier-matcher)
data/rate-bids.json             (written by carrier-matcher)
data/booking-confirmation.json  (written by rate-negotiator on "book" verdict)
data/bol-record.json            (written by bol-generator)
data/tracking-updates.json      (input — simulated GPS/EDI check-ins)
data/shipment-status.json       (written by shipment-tracker)
data/exception-report.json      (written by exception-handler, if needed)
data/settlement-record.json     (written by settlement-agent)
data/carrier-scorecard.json     (written by carrier-scorer)
documents/bill-of-lading.md     (written by bol-generator)
documents/cancellation-notice.json (written by cancel-load command phase)
```

## Workflow Decision Points

**negotiate-rate** verdict:
- `book` → proceed to BOL generation
- `rework` → back to carrier matching (broaden search)
- `fail` → cancel load

**track-shipment** verdict:
- `delivered` → proceed to settlement
- `exception` → route to exception handler
- `rework` → still in transit, re-check

**handle-exception** verdict:
- `resolved` → resume tracking
- `escalate` → cancel load (unrecoverable)

## Domain Terminology

- **BOL** — Bill of Lading: the contract between shipper, carrier, and consignee
- **MC Number** — FMCSA motor carrier operating authority number
- **DOT Number** — Federal DOT identification number for commercial carriers
- **SCAC** — Standard Carrier Alpha Code (4-letter carrier identifier)
- **NMFC** — National Motor Freight Classification (commodity freight class)
- **Linehaul** — Base transportation rate (rate × miles)
- **Fuel Surcharge (FSC)** — Indexed fuel cost adjustment added to linehaul
- **Accessorials** — Additional charges: liftgate, detention, layover, redelivery
- **Deadhead** — Miles driven empty to reach a load's pickup point
- **Freight Class** — NMFC density/stowability rating (50–500), affects pricing
- **Quick Pay** — Early payment option for carriers at a small discount (Net 7 vs Net 30)

## Running a Load

```bash
# Start the daemon
ao daemon start

# Submit a new load (uses default workflow: freight-brokerage)
ao queue enqueue \
  --title "freight-broker" \
  --description "LA to Dallas, 42k lbs electronics, dry van, Apr 2-5"

# Watch it run
ao daemon stream --pretty
```

## Adding New Carriers

Edit `data/carrier-database.json` and add a carrier object following the existing schema.
Required fields: carrier_id, mc_number, dot_number, authority_status, safety_rating, insurance, equipment, lanes, rate_per_mile_avg, on_time_delivery_pct.

## Customizing Scoring Weights

The carrier-scorer agent uses these weights by default (embedded in system prompt):
- On-time delivery: 40%
- Damage-free: 30%
- Communication: 20%
- Rate competitiveness: 10%

Adjust by editing the `carrier-scorer` system prompt in `.ao/workflows/agents.yaml`.
