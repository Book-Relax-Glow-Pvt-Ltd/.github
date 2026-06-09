# Book. Relax. Glow. &nbsp;✦&nbsp; BRG

> **Nepal's beauty, wellness, and service-business platform** — connecting customers to salons, spas, dental aesthetics, fitness studios, nail bars, and beyond.

---

## Repositories

| Repository | Stack | Purpose |
|---|---|---|
| [`brg-api`](https://github.com/Book-Relax-Glow-Pvt-Ltd/BRG-Backend) | Node.js | Backend — modular monolith. Auth, bookings, businesses, staff, payments, notifications, reports, AI. |
| [`brg-web`](https://github.com/Book-Relax-Glow-Pvt-Ltd/BRG-Frontend) | React | Web apps — Admin panel, Business dashboard, Customer booking. Shared design system and API client live here. |
| [`brg-mobile`](https://github.com/brg/brg-mobile) | React Native | Mobile apps — Business PWA/app for daily operations, Customer app for discovery and booking. |

---

## Why This Structure

- **One backend repo** — NodeJS's module system keeps concerns cleanly separated internally. No need for microservices at this stage; the monolith is designed to be horizontally scalable.
- **One web repo** — Admin, Business, and Customer web apps share a component library, design tokens, and API client. Splitting them into separate repos adds overhead with no real benefit.
- **Separate mobile repo** — React Native has its own build pipeline, release cycle, and native dependencies. It deserves its own space.

---

## Platform Overview

| Product | Repo | Audience | Status |
|---|---|---|---|
| BRG Admin Web | `brg-web` | BRG internal team | 🔨 In Development |
| Business Web Dashboard | `brg-web` | Owners · Managers · Staff | 🔨 In Development |
| Customer Web Booking | `brg-web` | End customers | 🔨 In Development |
| Business Mobile App | `brg-mobile` | Owners · Receptionists · Staff | 📋 Phase 2 |
| Customer Mobile App | `brg-mobile` | End customers | 📋 Phase 3 |
| Packages · Gift Cards · Vouchers | `brg-api` + all clients | Customers · Businesses · HR | 📋 Phase 4 |
| AI Concierge & Smart Insights | `brg-api` + all clients | All users | 📋 Phase 8 |

---

## Roadmap at a Glance

```
Phase 0 ──── Foundation & Architecture        Design system · Data model · Repo setup
Phase 1 ──── MVP                              Admin · Business Web · Customer Web Booking
Phase 2 ──── Business Mobile                  Daily schedule · Booking actions · Staff view
Phase 3 ──── Customer App & Marketplace       Discovery · Search · Profiles · History
Phase 4 ──── Payments & Gifting               Packages · Gift cards · Corporate vouchers · Loyalty
Phase 5 ──── Reports, POS & Growth Tools      Revenue reports · POS billing · Inventory · Offers
Phase 6 ──── Academy & Multi-Branch           Courses · Batches · Branch management
Phase 7 ──── Full Admin Operations            Settlements · Support · Moderation · Audit logs
Phase 8 ──── AI Concierge & Smart Insights    Recommendations · Churn signals · Business insights
Phase 9 ──── Scale & Enterprise Readiness     Performance · Security · Localization · API docs
```

---

## MVP Goal

> Admin verifies business → Owner completes setup → Customer books → Business manages booking → Revenue records correctly.

The first release proves the core end-to-end business flow. Everything else is built on top of a reliable operational foundation.

---

## Architecture Principles

**Backend (`brg-api`)**
- NodeJS modular monolith — each domain (auth, bookings, payments, etc.) is a self-contained module.
- Designed to scale horizontally; multiple instances can run behind a load balancer without changes.
- Tier/subscription limits enforced at the API layer — the frontend only improves the UX.
- Audit logging on all sensitive actions from day one.

**Web (`brg-web`)**
- Three apps (`admin`, `business`, `customer`) sharing one component library and one API client package.
- Internal folder structure keeps apps isolated while sharing what makes sense.

**Mobile (`brg-mobile`)**
- React Native for Business and Customer apps.
- Reuses backend APIs — no separate mobile backend.
- Business app targets daily appointment operations; Customer app targets discovery and booking.

---

## Backend Module Plan

```
brg-api/src/modules/
├── auth/               # Login, sessions, OTP, roles
├── admin/              # BRG internal operations
├── business/           # Business onboarding, profile, settings
├── branch/             # Multi-location support
├── staff/              # Staff management, assignments
├── services/           # Service catalogue, pricing, duration
├── customers/          # Customer profiles, history
├── bookings/           # Booking lifecycle, availability, conflicts
├── payments/           # Payment states, reconciliation
├── packages/           # Prepaid packages, gift cards, vouchers
├── notifications/      # WhatsApp · SMS · Email · Push
├── reports/            # Revenue, performance, exports
└── ai/                 # Concierge, insights, recommendations
```

---

## Web App Structure

```
brg-web/
├── apps/
│   ├── admin/          # BRG internal panel
│   ├── business/       # Business owner & staff dashboard
│   └── customer/       # Public booking experience
└── packages/
    ├── ui/             # Shared component library & design system
    └── api-client/     # Typed API client shared across all apps
```

---

## Core Data Entities

`User` · `Business` · `Branch` · `Staff` · `Service` · `Customer` · `Booking` · `Payment` · `SubscriptionPlan` · `Package` · `GiftCard` · `Voucher` · `Notification`

---

## Roles

| Role | Scope |
|---|---|
| BRG Super Admin | Full platform control |
| BRG Operations | Business verification · Tier management |
| BRG Support / Finance | Tickets · Settlements · Refunds |
| Business Owner | Full business management within tier limits |
| Manager | Daily operations · Staff · Bookings |
| Receptionist | Bookings · Customers · POS |
| Staff | Assigned bookings only |
| Customer | Own bookings · Profile · Discovery |

---

## Market Focus

Nepal — salons · spas · dental aesthetics · makeup studios · nail bars · fitness & wellness centres · and any appointment-based service business.

---

## Contributing

This organization is private. All contributors must have signed the BRG NDA and be granted repository access by the founding team.

Before opening a pull request, read the architecture decision records and branching strategy in each repository's `CONTRIBUTING.md`.

---

## Confidentiality

All repositories in this organization are **internal and confidential**. Code, architecture, and product decisions are covered under the BRG NDA. Do not share repository contents or technical details externally without written approval from BRG leadership.

---

<p align="center">
  <strong>Book. Relax. Glow.</strong><br>
  <sub>Built in Nepal · For Nepal's wellness ecosystem</sub>
</p>
