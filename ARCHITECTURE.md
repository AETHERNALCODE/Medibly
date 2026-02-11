## Medibly Architecture Overview

Medibly is a B2B healthcare logistics and inventory SaaS platform that connects hospitals and medical suppliers across Africa. The architecture is designed to be:

- **Modular**: clear separation between presentation, domain flows, and integration layers.
- **Composable**: reusable UI primitives and context hooks for cross‑cutting concerns.
- **API‑driven**: React frontend talking to a Django REST API, with room for future services.

---

## High‑Level System Diagram

At a high level, the system consists of:

- **Web Frontend (`medibly/`)**
  - Vite + React + TypeScript SPA.
  - Tailwind CSS + shadcn‑ui + custom components.
  - React Router for multi‑tenant routing (hospital vs supplier views).
  - Context providers for cart, currency, theme, glass UI effects, and suppliers.
- **Backend API (`medibly_api/`)**
  - Django + Django REST Framework.
  - Custom `User` model in `core` app for multi‑role authentication.
  - JWT authentication (SimpleJWT) and CORS enabled for the SPA.
  - Channels/ASGI ready for real‑time and async features.

The frontend talks to the backend over HTTPS/JSON. State that matters to business logic (users, suppliers, orders, inventory) lives in the Django database; the React app focuses on UX, orchestration, and rich dashboards.

---

## Frontend Architecture (`medibly/`)

### Tech Stack

- **Build tool**: Vite
- **Language**: TypeScript
- **UI library**: React 18+/19
- **Styling**: Tailwind CSS
- **Design system**: shadcn‑ui components with custom wrappers
- **Routing**: React Router

### Project Structure (simplified)

- `src/`
  - `main.tsx` — React + router bootstrap.
  - `App.tsx` — Top‑level app layout and route composition.
  - `index.css`, `App.css` — global styles and theme tokens.
  - `components/`
    - `layout/` — `DashboardLayout`, shared shell used across dashboards.
    - `navigation/` — `Header`, `Sidebar`, navigation + user menus.
    - `ai/` — `MediblyAISearch` for AI‑assisted supply search and insights.
    - `cart/` — `CartDropdown` for order/cart state.
    - `delivery/` — `DeliveryTracker` for live delivery status views.
    - `sections/` — marketing/landing sections like FAQ and Trusted Partners.
    - `shared/` — cross‑cutting widgets:
      - `ActivityTimeline`, `ActivityTimelineSimple`
      - `MessagingInterface`
      - `PaymentMethodManager`
      - `ProfilePopup`
      - `StatCard`
      - `TeamManagement`
    - `ui/` — shadcn‑style primitives (accordion, button, card, dialog, sheet, sidebar, table, tabs, toast, tooltip, etc.) and premium icon set.
  - `pages/`
    - `LandingPage`, `Index`, `Welcome` — marketing and onboarding flows.
    - `Auth`, `AuthCallback`, `Logout`, `Register` — authentication lifecycle.
    - `HospitalDashboard` + hospital sub‑pages:
      - `hospital/ActivityLogs`, `Billing`, `BrowseSupplies`, `Checkout`,
        `Deliveries`, `EmergencyOrders`, `InventoryTrack`, `Messages`,
        `MyOrders`, `Reports`, `Settings`, `Suppliers`.
    - `SupplierDashboard` + supplier sub‑pages:
      - `supplier/ActivityLogs`, `Analytics`, `Billing`, `Customers`,
        `Inventory`, `Messages`, `Orders`, `Products`, `Reports`, `Settings`.
    - `PrivacyPolicy`, `TermsOfService`, `NotFound`.
  - `contexts/`
    - `CartContext` — global cart and order draft state.
    - `CurrencyContext` — currency selection + `formatCurrency` utility.
    - `GlassUIContext` — glassmorphism toggles for dashboard visuals.
    - `SupplierContext` — supplier lists, filters, and selections.
    - `ThemeContext` — light/dark/system theme preferences.
  - `hooks/`
    - `use-mobile` — responsive behavior and mobile breakpoints.
    - `use-toast` — typed toast helpers for app‑wide notifications.
  - `integrations/supabase/client.ts` — ready‑made Supabase client (for auth or analytics).
  - `lib/utils.ts` — utilities like `cn` (className merging) and formatting helpers.

This structure keeps:

- **Pages**: route‑level, orchestrating contexts and components.
- **Components**: reusable building blocks that don’t know about routing.
- **Contexts/hooks**: cross‑cutting concerns (theme, currency, cart).

---

## Backend Architecture (`medibly_api/`)

### Tech Stack

- **Framework**: Django 5.x
- **API**: Django REST Framework
- **Auth**: SimpleJWT (JWT‑based API auth)
- **Docs**: drf‑spectacular (OpenAPI schema generation)
- **CORS**: django‑cors‑headers
- **Filters**: django‑filter
- **Async**: Django Channels (ASGI)
- **Database**: SQLite for local/dev (pluggable to Postgres in production)

### Project Structure (simplified)

- `medibly_api/`
  - `settings.py` — environment‑agnostic settings for dev; CORS + DRF + JWT wired here.
  - `urls.py` — root router, includes `core.urls` for versioned API endpoints.
  - `asgi.py`, `wsgi.py` — app entrypoints.
- `core/`
  - `models.py` — core domain models including custom `User` with typed roles.
  - `serializers.py` — DRF serializers for users and domain data.
  - `views.py` — API views and viewsets for authentication and resource access.
  - `urls.py` — versioned API paths (e.g. `/api/v1/...`).
  - `migrations/` — schema history for repeatable environment setup.

### Key Backend Concerns

- **Custom User Model**
  - Central place to differentiate hospitals, suppliers, and internal users.
  - Extensible for future permissions, billing, and onboarding states.
- **JWT Authentication**
  - SPA can store short‑lived access tokens and refresh tokens.
  - Fits well with mobile and future partner integrations.
- **API‑First Design**
  - All front‑facing functionality exposed via JSON APIs.
  - Enables future mobile apps, partner dashboards, or third‑party integrations without re‑architecting.

---

## Cross‑Cutting Design Decisions

- **Role‑Based Dashboards**
  - Hospital and supplier experiences share the same core UI primitives but diverge in pages and flows.
  - This keeps UX consistent while allowing role‑specific analytics and actions.

- **Composable UI**
  - Use of shadcn‑ui primitives with custom wrappers lets us:
    - Keep a consistent design language.
    - Swap themes or brands for future white‑labeling.

- **Scalability Path**
  - Frontend: code‑splitting via Vite and React Router, componentized dashboards.
  - Backend: DRF viewsets, filters, and schema generation enable easy endpoint expansion.
  - Infra: designed to move from SQLite to Postgres, from local dev to containerized deployments.

---

## Future Extensions

The current architecture is intentionally over‑provisioned for a prototype so it can grow into:

- **Real‑time delivery tracking** via Channels and WebSockets.
- **Embedded financing** flows leveraging the same user and order models.
- **Multi‑tenant support** with per‑hospital and per‑supplier data isolation.
- **Auditability** with activity logs surfaced via `ActivityTimeline` components.

These capabilities can be activated incrementally without a rewrite thanks to the current layering of React + DRF + Django Channels.
