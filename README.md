# stellar-defi-analytics-dashboard


> A real-time, open-source DeFi analytics dashboard for the Stellar
> ecosystem — tracking AMM pool TVL, swap volumes, liquidity depth,
> and wallet P&L across Soroban protocols.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Next.js](https://img.shields.io/badge/Next.js-14-black)](https://nextjs.org)
[![TimescaleDB](https://img.shields.io/badge/TimescaleDB-time--series-orange)](https://timescale.com)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

The Stellar DeFi ecosystem lacks a unified, open-source analytics layer.
`stellar-defi-analytics-dashboard` fills that gap — a community-built,
self-hostable alternative to proprietary analytics tools:

- 📈 **Live TVL tracking** across all indexed AMM pools
- 🔄 **Swap volume charts** with 1H / 24H / 7D / 30D granularity
- 💧 **Liquidity depth visualization** per pool and asset pair
- 👛 **Wallet P&L calculator** — enter any Stellar address to see
  realized and unrealized gains across DeFi positions
- 🏛️ **Protocol overview cards** — aggregate stats per Soroban protocol

---

## Technical Architecture

### Data Flow
```
Horizon API + Soroban RPC
        │
        ▼
┌──────────────────────┐
│  Indexer Service     │  ← Fetches pools, trades, liquidity events
│  (Node.js/TS)        │    every 30s via cron
└────────┬─────────────┘
         │ Normalize + aggregate
         ▼
┌──────────────────────┐
│  TimescaleDB         │  ← Time-series data: OHLCV, TVL snapshots,
│  (PostgreSQL ext.)   │    volume summaries, wallet history
└────────┬─────────────┘
         │ REST API (Fastify)
         ▼
┌──────────────────────┐
│  Next.js Frontend    │  ← SWR polling, Recharts visualizations
│  (Dark-mode UI)      │
└──────────────────────┘
```

### Dashboard Pages

| Route | Content |
|---|---|
| `/pools` | All AMM pools sorted by TVL with 24h change |
| `/tokens` | Token rankings by volume, price, market cap |
| `/wallets/[address]` | Per-wallet DeFi position history + P&L |
| `/protocol/[name]` | Protocol-level aggregate metrics |

### Key Components

- **`<TVLChart />`** — Area chart of total value locked over time
  (Recharts + TimescaleDB continuous aggregates)
- **`<VolumeBar />`** — Stacked bar chart of daily swap volume by
  asset pair
- **`<PoolTable />`** — Sortable, paginated table of all pools with
  TVL, APR, and 24h volume columns
- **`<WalletPnL />`** — Enter any address → see entry prices, current
  value, and realized gains per position
- **`<MetricsHeader />`** — Protocol-wide KPI strip: Total TVL, 24h
  Volume, Active Wallets, Total Pools

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — an initiative that
pays contributors in crypto for solving scoped, well-defined issues.

### How to Participate

1. **Find an Issue**
   Check the [Issues tab](../../issues) for reward labels:
   - 🟢 `drips:trivial` — Fix chart tooltip formatting, improve
     responsive layout, add loading states (~1–2 hrs)
   - 🟡 `drips:medium` — New chart component, additional Horizon
     data fetcher, TimescaleDB migration, wallet address ENS
     resolution (~4–8 hrs)
   - 🔴 `drips:high` — Wallet P&L engine, protocol adapter
     abstraction for new DEX, CSV data export feature (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet
   - Search for **`stellar-defi-analytics-dashboard`** under "Explore"

3. **Claim an Issue**
   - Comment: `"Claiming via Drips Wave — ETA [X days]"`
   - Maintainer assigns you and registers the bounty on Drips

4. **Submit Your PR**
   - New chart components must include a screenshot in the PR description
   - Indexer changes must include a migration file and unit test
   - Run `npm run lint && npm test` before opening the PR

5. **Get Paid**
   Rewards in USDC/DAI auto-release on merge. Amounts posted per issue.

---

## Project Structure
```
stellar-defi-analytics-dashboard/
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── pools/            # AMM pool rankings + detail pages
│   │   │   ├── tokens/           # Token analytics pages
│   │   │   ├── wallets/          # Wallet P&L calculator
│   │   │   └── protocol/         # Protocol-level overview
│   │   ├── components/
│   │   │   ├── TVLChart/         # Time-series TVL area chart
│   │   │   ├── VolumeBar/        # Daily volume stacked bar chart
│   │   │   ├── PoolTable/        # Sortable pool data table
│   │   │   ├── WalletPnL/        # Position history + gains
│   │   │   ├── ProtocolCard/     # Protocol summary card
│   │   │   └── MetricsHeader/    # Global KPI strip
│   │   ├── hooks/                # usePools, useToken, useWalletPnL
│   │   ├── lib/                  # Horizon client, API helpers
│   │   └── types/                # Shared TypeScript interfaces
│   └── public/                   # Static assets, icons
├── indexer/
│   ├── src/
│   │   ├── fetchers/             # Horizon + Soroban RPC data fetchers
│   │   ├── transformers/         # Raw data → normalized domain objects
│   │   ├── models/               # Pool, Trade, TVLSnapshot DB models
│   │   └── utils/                # Retry logic, logging, config
│   └── migrations/               # TimescaleDB schema migrations
├── tests/
│   ├── frontend/                 # Component + hook tests (Vitest)
│   └── indexer/                  # Fetcher and transformer unit tests
├── scripts/                      # Backfill, aggregation cron jobs
├── docs/                         # Architecture diagrams, data models
├── docker-compose.yml            # TimescaleDB + indexer + frontend
└── .env.example
```

---

## Quick Start
```bash
# 1. Configure environment
cp .env.example .env
# Set HORIZON_URL, DATABASE_URL, SOROBAN_RPC_URL

# 2. Start full stack (DB + indexer + frontend)
docker-compose up -d

# 3. Seed historical data (last 30 days)
cd indexer && npx ts-node scripts/backfill.ts --days 30

# 4. Open dashboard
open http://localhost:3000
```

---

## License

MIT © waveforge-lab contributors
