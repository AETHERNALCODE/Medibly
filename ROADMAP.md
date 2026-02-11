## Medibly Roadmap

This roadmap focuses on turning Medibly from a production‑ready prototype into a scalable, revenue‑generating healthcare logistics platform. Timelines are indicative and can be adapted based on funding and partnerships.

---

## Phase 0 — Foundation (DONE / CURRENT)

**Goal:** Establish a working end‑to‑end prototype for hospital and supplier workflows.

- **Product**
  - Hospital dashboard with:
    - Inventory overview and low‑stock alerts.
    - Emergency orders and standard order flows.
    - Delivery tracking, activity logs, and messaging.
  - Supplier dashboard with:
    - Product catalog and inventory views.
    - Orders, billing, and basic analytics.
  - Shared components for:
    - Messaging, team management, profile management.
    - AI‑assisted search (`MediblyAISearch`) for supplies.
- **Tech**
  - React + Vite + TypeScript SPA with shadcn‑ui + Tailwind.
  - Django + DRF backend with custom user model and JWT.
  - Local SQLite database, ready to swap to Postgres.
  - CORS, filters, and OpenAPI schema via drf‑spectacular.

**Outcome:** Demonstrable product that can be shown to hospitals, suppliers, and investors as a working UX and architecture baseline.

---

## Phase 1 — Pilot‑Ready Platform

**Goal:** Make Medibly stable and compliant enough for a small number of real hospital + supplier pilots.

- **Core Work**
  - Harden authentication & sessions:
    - Refresh token rotation, stricter password and MFA options.
    - Role‑based access control for hospital vs supplier vs internal staff.
  - Stabilize order & inventory domain models:
    - Normalize units of measure and SKU definitions.
    - Explicit states for orders (draft, submitted, accepted, in transit, delivered, cancelled).
    - Inventory reconciliation flows between hospital stock and supplier records.
  - Delivery and logistics flows:
    - Basic integration points for couriers or in‑house fleets.
    - Delivery events surfaced into `DeliveryTracker` and activity timelines.
- **Ops & Infra**
  - Move from SQLite to Postgres for persistence.
  - Containerize backend + frontend for reproducible deployments.
  - Basic monitoring and error tracking (e.g. Sentry, structured logs).

**Success Criteria:**

- 1–3 hospitals and 1–3 suppliers able to run a limited pilot with real orders.
- No critical data loss or auth issues during pilot window.

---

## Phase 2 — Payments & Financing

**Goal:** Layer in embedded payments and financing rails that align with African healthcare realities.

- **Payments**
  - Integrate with one or more payment providers (card, bank transfer, mobile money).
  - Implement payment states mapped to orders and invoices.
  - Add settlement views for suppliers and finance teams.
- **Financing**
  - Add configurable payment terms (NET‑30, NET‑60, etc.).
  - Support simple credit lines and escrow‑like flows between hospitals, suppliers, and financiers.
  - Risk and exposure dashboards for internal admins.
- **Compliance & Security**
  - Strengthen audit logging across all critical flows.
  - Document data retention and access control policies.

**Success Criteria:**

- At least one pilot running end‑to‑end with real money flows.
- Clear separation between operational data and financial events.

---

## Phase 3 — Scale & Multi‑Region

**Goal:** Evolve Medibly into a platform that can serve multiple regions and a larger customer base.

- **Product**
  - Multi‑tenant architecture:
    - Tenant‑scoped data for hospitals, supplier networks, and regions.
    - Configurable currencies and tax rules.
  - Advanced analytics:
    - Supply chain performance metrics (lead times, fill rates, stockout risk).
    - Financial analytics (DSO, supplier performance, cash conversion cycles).
  - Deeper AI assistance:
    - Demand forecasting and reorder suggestions.
    - Risk scoring for critical stockouts.
- **Tech & Infra**
  - Horizontal scaling of API and frontend.
  - Background workers for heavy jobs (report generation, large imports).
  - Robust observability: metrics, traces, and logs.

**Success Criteria:**

- Can reliably onboard multiple hospital groups and supplier networks.
- System can handle increased order and inventory volumes without major rewrites.

---

## Phase 4 — Ecosystem & Integrations

**Goal:** Position Medibly as a healthcare logistics and financing hub with third‑party integrations.

- **External Integrations**
  - Hospital information systems (HIS) and EMRs for automated ordering.
  - Supplier ERPs for real‑time stock and pricing.
  - Potential integrations with financing platforms and insurers.
- **Developer & Partner Experience**
  - Public API documentation and developer portal.
  - Partner sandbox environments.
  - Webhooks and event feeds for third‑party workflows.

**Success Criteria:**

- Third‑party systems can reliably build on top of Medibly’s APIs.
- Medibly becomes part of the broader healthcare infrastructure stack, not just a standalone app.

---

## Notes on Funding & Execution

- The current codebase is intentionally focused on **framework and architecture** rather than fully built‑out business logic, making it ideal for:
  - Investor and stakeholder demos.
  - Design and technical due diligence.
  - Fast iteration once funding or partnerships are secured.
- Each phase above can be scoped into discrete milestones based on capital, team size, and regulatory requirements in the target markets.
