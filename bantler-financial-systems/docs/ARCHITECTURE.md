# Bantler Financial Systems — Architecture & Implementation Plan

## 1. Workspace Isolation Strategy

The root workspace (`narrative-analytics-enginge-main`) hosts an existing **Narrative Analytics Engine** codebase (React/Vite at root, Python/Flask in `backend/`). To preserve all existing user work untouched, the entire Bantler platform is built under:

```text
bantler-financial-systems/
├── frontend/                 # React 19 + TypeScript (strict) + Vite + Tailwind + Lightweight Charts
├── backend/                  # Java (Spring Boot 3.5 modular monolith, compiled with --release 21 on JDK 26)
├── docs/                     # ARCHITECTURE.md, MARKET_RULES.md, SECURITY.md, API.md, TESTING.md, ROADMAP.md
├── scripts/                  # Local dev, DB reset, and verification helper scripts (Windows PowerShell)
├── tests/                    # End-to-end Playwright specs and integration test fixtures
├── docker-compose.yml        # PostgreSQL 16 + optional app services for Docker-enabled hosts
├── .env.example              # Placeholder-only environment configuration template
├── .gitignore
├── README.md
├── IMPLEMENTATION_STATUS.md
├── SECURITY.md
└── CONTRIBUTING.md
```

---

## 2. System Architecture (Modular Monolith)

```mermaid
flowchart LR
    UI["Bantler Markets Web App (React + TS + Vite)"] -->|HTTP-only Cookie + REST JSON /api/v1| API["Spring Boot API Layer"]
    subgraph Backend ["Bantler Backend (Spring Boot Modular Monolith)"]
        API --> Auth["Auth & Accounts Module (Spring Security + BCrypt)"]
        API --> Market["Instruments & Market Data Module"]
        API --> OrderSvc["Order & Execution Orchestrator (Transactional)"]
        API --> Portfolio["Portfolio & Append-Only Ledger Module"]
        API --> Analytics["Bantler Insights Analytics Module"]
        API --> Sim["Deterministic Market Simulator"]
        OrderSvc --> Core["Bantler Core Matching Engine (Pure Java Domain)"]
        OrderSvc --> Portfolio
        Sim -->|Synthetic Quotes & Liquidity| Core
        Sim -->|Candles & Book Snapshots| Market
    end
    Backend --> DB[("PostgreSQL 16 + Flyway\n(H2 PostgreSQL-mode fallback for local tests)")]
```

### Architectural Boundaries

1. **Bantler Core (`com.bantler.core.matching`) — Pure Domain Layer**
   - Zero Spring/JPA dependencies. Deterministic, unit-testable in milliseconds.
   - Uses `BigDecimal` with instrument-configured `tickSize` and `lotSize` validation (no `float` or `double` anywhere in pricing, quantities, or balances).
   - Implements per-instrument order books (`TreeMap<BigDecimal, ArrayDeque<RestingOrder>>` for asks ascending and bids descending) enforcing **price-time (FIFO) priority**.
   - Supports `LIMIT` and `MARKET` orders (`BUY` / `SELL`), partial fills, multi-level fills, IOC/unfilled market remainder cancellation, duplicate `clientOrderId` protection, and active-order cancellation.
2. **Backend Service & Persistence Layer (`com.bantler.app`)**
   - **Accounts & Auth:** Spring Security with BCrypt password hashing, HTTP-only `SameSite=Lax` cookie session/JWT auth, server-side `@Valid` DTO validation, user-scoped ownership enforcement on all endpoints, and rate limiting on auth/order endpoints.
   - **Transactional Execution & Locking:** Order submission runs inside `@Transactional` with pessimistic/instrument-serialized locking (`SELECT ... FOR UPDATE` on instrument & account rows) so balance checks, matching, execution persistence, ledger entries, and position updates commit atomically without race conditions.
   - **Append-Only Ledger & Portfolio Accounting:**
     - `account_ledger_entries` is append-only (`DEPOSIT`, `ORDER_RESERVE`, `ORDER_RELEASE`, `TRADE_DEBIT`, `TRADE_CREDIT`, `SIMULATION_RESET`).
     - Buying reserves `limitPrice * quantity` (or worst-case market reserve); selling reserves held asset quantity.
     - Fills update weighted average cost basis, realized P&L on position reductions/closures, and mark-to-market unrealized P&L against the latest simulated reference price.
   - **Deterministic Market Simulator (`com.bantler.simulator`)**
     - Seeded PRNG (`SplittableRandom` / `Random(seed)`) driving synthetic OHLCV candles and resting simulated liquidity quotes.
     - Explicit lifecycle states: `RUNNING`, `PAUSED`, `STOPPED`.
     - Strictly separates synthetic market ticks from actual order-matching executions.
3. **Database & Migrations (Flyway + PostgreSQL)**
   - Versioned Flyway migrations (`V1__initial_schema.sql`, `V2__seed_instruments_and_simulator.sql`).
   - Tables: `users`, `accounts`, `instruments`, `watchlists`, `watchlist_items`, `orders`, `order_events`, `trades`, `positions`, `account_ledger_entries`, `market_candles`, `portfolio_snapshots`, `audit_events`, `simulator_state`, `app_settings`.
   - Local compatibility: Primary target is PostgreSQL 16 (`docker-compose.yml` or local Postgres). Because PostgreSQL and Docker are not currently installed on this workstation, a `local-h2` / `test` Spring profile runs the exact same Flyway SQL migrations against H2 in `MODE=PostgreSQL` so backend tests and local startup work immediately.
4. **Frontend (`Bantler Markets` + `Bantler Insights`)**
   - **Design System:** Institutional dark ink (`#0B0F14` canvas, `#111722` elevated panels, `#1E293B` crisp 1px borders), restrained slate/off-white typography (`Plus Jakarta Sans` / `Inter` + tabular `JetBrains Mono` for all prices, quantities, and P&L), muted teal (`#14B8A6`) primary accent, emerald (`#10B981`) bid/gain, coral-red (`#EF4444`) ask/loss. Zero neon clutter, zero fake metrics.
   - **Charting:** `lightweight-charts` (TradingView Lightweight Charts) for real interactive candlestick/area price charts with volume histogram, timeframe toggles, crosshair tooltips, and honest empty/loading/stopped-simulator states.
   - **State & Validation:** `@tanstack/react-query` for bounded polling and cache invalidation, `zod` + `react-hook-form` (or typed validators) for client validation mirroring backend rules, `lucide-react` icons, and Playwright for E2E verification across `1440px`, `1280px`, `1024px`, `768px`, `390px`, and `320px`.

---

## 3. Phased Execution Plan

| Phase | Scope | Verification Gate |
| :--- | :--- | :--- |
| **Phase 0** | Workspace & tool inspection; isolation folder; status & architecture docs | Done (findings verified) |
| **Phase 1** | Repo skeleton, `.env.example`, `docker-compose.yml`, Maven `pom.xml` (`--release 21` on JDK 26), Vite/TS/Tailwind frontend shell, `/api/v1/health` | Frontend `tsc` + `vite build`; backend compiles & `/health` responds |
| **Phase 2** | `bantler-core` matching engine, order state machine, tick/lot validation, FIFO book, portfolio accounting math | Comprehensive JUnit 5 unit & concurrency tests pass |
| **Phase 3** | Flyway migrations, Spring Security cookie auth, REST APIs (`/auth`, `/instruments`, `/watchlists`, `/orders`, `/trades`, `/portfolio`, `/analytics`, `/simulator`), OpenAPI | Spring Boot integration tests + user isolation tests pass |
| **Phase 4** | Public landing page, auth screens, trading terminal dashboard, instrument explorer, order entry, orders/trades history, portfolio, Bantler Insights analytics | Zero TS errors, responsive layout check, live API data |
| **Phase 5** | Seeded deterministic market simulator (`RUNNING`/`PAUSED`/`STOPPED`), liquidity book seeding, OHLCV candle updates | Determinism test (same seed = identical series) + UI status sync |
| **Phase 6** | Full end-to-end integration across frontend, backend, DB, and simulator | All 16 user journeys verified against live backend |
| **Phase 7** | Playwright E2E suite, responsive testing (`1440px` to `320px`), accessibility & second visual polish pass | All unit, integration, build, and E2E checks pass |
| **Phase 8** | Complete `README.md`, `MARKET_RULES.md`, `SECURITY.md`, `API.md`, `TESTING.md`, `ROADMAP.md`, final handoff report | Clean documentation & truthful status audit |
