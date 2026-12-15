<div align="center">

# Vigilo

**Resilience-Aware Humanitarian Logistics Engine**

*Crisis-zone surplus routing, cold-chain preservation, and autonomous self-healing recovery under compounding disruptions.*

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Capacitor](https://img.shields.io/badge/Android-Capacitor_8-119EFF?style=flat-square&logo=capacitor&logoColor=white)](https://capacitorjs.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_%2F_Supabase-336791?style=flat-square&logo=postgresql&logoColor=white)](https://supabase.com/)

[Overview](#overview) · [Web Platform](#web-platform) · [Courier App Asset](#field-courier-app-asset) · [Architecture](#architecture--invariants) · [API](#api-overview) · [Structure](#repository-structure)

</div>

---

## Overview

Vigilo coordinates perishable food, medical cold-chain cargo, and emergency rations between donors, volunteer couriers, and shelters when infrastructure degrades. Rather than treating dispatch as a one-shot assignment, the engine enforces conservation-of-mass inventory accounting, tracks biological safety windows with a Last-Safe-Decision clock, and autonomously reroutes active deliveries when shelters close or transit corridors flood.

---

## Web Platform

### Operations Portal & Submerged Mission Control

Unified landing workspace with live network telemetry, biological deadline tracking, and direct navigation across Data Overview, Live Fleet Map, Key Alerts, Insights, Executions, and Courier App views.

![Vigilo Landing & Operations Portal](docs/assets/web-landing.jpg)

### Mission Control & Telemetry Bento Grid

Real-time orbital incident stage (`Dynamic View`) paired with live dispatch feeds, one-click autonomous reroute recovery, inventory batch splitting (`Sources`), prerequisite dependency guards (`Alerts`), recovery playbooks (`Automation`), and courier fleet status (`Assets`).

![Vigilo Mission Control Dashboard](docs/assets/web-mission-control.jpg)

---

## Field Courier App (Asset)

Vigilo includes a dedicated field-courier companion app built with React and packaged natively for Android via Capacitor (`com.vigilio.partner`).

| Asset / Surface | Location | Details |
|---|---|---|
| **Android APK (Release Asset)** | `apps/web/android/app/build/outputs/apk/debug/app-debug.apk` | Native Android Gradle build (`~4.65 MB`) intended for distribution via GitHub Releases |
| **Android Gradle Project** | [apps/web/android](apps/web/android) | Capacitor 8 wrapper with geolocation and bundled offline web assets |
| **Web Courier Mode (PWA)** | `/?view=mobile` or `/app` | Responsive mobile viewport directly accessible from the web navbar |

**Courier Modules (`apps/web/src/mobile-app`):**
- **Active Run:** Live delivery leg, biological window ring countdown, and one-tap shelter rerouting
- **Dispatch Queue:** Available surplus batches locked against vehicle capacity and storage rules
- **Custody Scan:** Swipe-to-confirm handoff verification protecting in-transit physical custody
- **Shelter Directory:** Open receiving hours, remaining capacity, and turn-by-turn targeting
- **Rider Profile:** Online/offline telemetry status and incident escalation

> Build and asset packaging notes are documented in [docs/android.md](docs/android.md).

---

## Architecture & Invariants

1. **Immutable Double-Entry Inventory Ledger**
   Every unit of intake is conserved across states:
   ```text
   available + reserved + picked_up + delivered + spoiled == original_quantity
   ```
   Concurrent claims are serialized with atomic leases; once picked up, cargo enters physical transit custody and cannot be silently cancelled back into available stock.

2. **Last-Safe-Decision Clock & Constraint Engine**
   Evaluates hard feasibility constraints—courier weight/volume capacity, ambient vs. cold-chain storage (`2°–8°C`), shelter receiving hours, clean-water prerequisites, travel time, and flood corridor passability—before safe-handling windows expire.

3. **Autonomous Recovery & Sweep Workers**
   - **Lease Expiration Sweeper:** Reclaims unacknowledged expired reservations and restores unpicked inventory before spoilage.
   - **Heartbeat Monitor:** Detects silent courier drop-offs and escalates stalled legs to operational incidents.
   - **Cascading Shelter Closure:** Releases unpicked allocations and scores backup shelters for in-transit deliveries.

4. **Simulation Studio & Chaos Lab**
   Runs isolated, deterministic crisis scenarios with failure injection, full event replay, and side-by-side benchmarking against a naive greedy dispatcher.

### Chaos Lab Scenarios

| Scenario ID | Focus |
|---|---|
| `oversized_donation_split` | Splits a 180 kg batch across multiple couriers and shelters without exceeding capacity |
| `ghost_reservation` | Recovers unacknowledged expired leases before cargo spoilage |
| `in_transit_shelter_closure` | Reroutes active cold-chain antibiotics when a destination shelter loses power |
| `cascading_flood_disruption` | Re-evaluates flooded corridors and closes affected shelters with zero cargo loss |

---

## API Overview

| Domain | Endpoints |
|---|---|
| **Health & Telemetry** | `GET /v1/health`, `GET /v1/ready`, `GET /v1/metrics`, `GET /v1/events` |
| **Dispatch & Custody** | `POST /v1/dispatch/preview`, `POST /v1/dispatch/commit`, `POST /v1/allocations/{id}/acknowledge`, `POST /v1/allocations/{id}/pickup`, `POST /v1/allocations/{id}/cancel`, `POST /v1/deliveries/{id}/deliver` |
| **Recovery & Workers** | `POST /v1/shelters/{id}/close`, `POST /v1/deliveries/{id}/reroute/preview`, `POST /v1/deliveries/{id}/reroute/commit`, `POST /v1/workers/run-sweeps`, `POST /v1/incidents/{id}/resolve` |
| **Simulation & Replay** | `GET /v1/scenarios/presets`, `POST /v1/scenarios`, `POST /v1/scenarios/{id}/advance-time`, `POST /v1/scenarios/{id}/inject-failure`, `GET /v1/scenarios/{id}/replay`, `POST /v1/scenarios/{id}/compare-baseline` |
| **Audit & Overrides** | `GET /v1/audit/decisions/{id}`, `GET /v1/audit/inventory/{batch_id}`, `POST /v1/emergency/override` |

---

## Repository Structure

```text
Vigilo/
├── apps/
│   ├── api/                 # FastAPI domain engine, ledger, recovery workers, and simulation API
│   └── web/                 # React + Vite dashboard, Leaflet fleet map, and Capacitor Android app
├── database/                # PostgreSQL / Supabase schema migrations and seed data
├── docs/                    # Technical documentation and visual assets
├── tests/                   # Backend unit, integration, concurrency, and property-based tests
├── .env.example             # Environment variable template
├── netlify.toml             # Web deployment configuration
└── pyproject.toml           # Python package metadata and test configuration
```
