# TAO Router — Bittensor Subnet Health & Cost Router

Route Bittensor subnet requests to the healthiest, cheapest subnet that meets your latency target.

**Builder:** Drake (@drakegmi) · Bittensor Global Hackathon · Developer Tools & Infrastructure / Build with Bittensor Subnets

## Problem
128 subnets, different jobs, prices, health and latency. Developers hard-code one subnet and eat outages or overpay. There is no single place to ask: *which subnet should take this request right now?*

## What it does
- **Overview** — network health KPIs, 24h health chart, cheapest-healthy-routes leaderboard, recommended route, alerts feed
- **Router** — set task, budget per 1k, p95 latency target and quality weight; candidates re-rank instantly with a fallback chain and a terminal decision trace
- **Subnet detail** — per-subnet health, latency, cost breakdown, regional probes, event log, pin-as-primary

## Run it
Static site, no build step:
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
GitHub Pages ready: publish this folder / repo root.

## Data honesty
Telemetry in this prototype is **labeled sample data** for demonstration — not live network claims. Production path: metagraph indexer for subnet registry/prices, regional probe workers for health/latency/error scoring, then the same ranking engine (`score()` in `index.html`) over live inputs.

## Ranking engine
Health-gated first, then weighted: health 55%, cost vs budget, latency vs target, quality weight shifts cost/latency balance, task match, pin override. Every route emits a fallback chain and an auditable decision trace.

## Licence
MIT
