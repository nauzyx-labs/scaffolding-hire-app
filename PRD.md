# Product Requirements Document (PRD)
# Scaffolding Hire Service Platform

**Version:** 1.0.0  
**Date:** 2026-04-03  
**Status:** Draft  
**Owner:** Nauzyx Labs

---

## 1. Executive Summary

The **Scaffolding Hire Service Platform** is a full-stack web application that enables customers to browse, book, and pay for scaffolding equipment rentals online. The platform manages the full lifecycle of a hire order — from browsing equipment availability to scheduling delivery, payment processing, and returns — with an internal admin dashboard for operations management.

---

## 2. Goals & Objectives

| Goal | Success Metric |
|---|---|
| Reduce manual booking time by 70% | Average booking time < 5 mins |
| Increase order throughput | Support 500+ concurrent bookings |
| Achieve payment success rate | > 98% successful transaction rate |
| Improve customer satisfaction | NPS score > 50 |
| Automate FIFO scheduling | Zero scheduling conflicts |

---

## 3. Target Users

### 3.1 Primary Users
- **Contractors & Construction Companies** — Hire scaffolding for project sites
- **Individual DIY Customers** — Short-term residential scaffolding hires

### 3.2 Secondary Users
- **Depot Administrators** — Manage inventory and order fulfillment
- **Finance Team** — Monitor transactions, invoices, and payment gateway reconciliation
- **Delivery Drivers** — View scheduled deliveries and returns

### 3.3 User Personas

**Persona A — Mark (Contractor)**  
- Age: 38 | Runs a 20-person construction firm  
- Needs: Quick booking, bulk orders, invoicing, reliable availability info  
- Pain Points: Double-bookings, manual calls, no visibility on hire dates  

**Persona B — Sandra (Depot Admin)**  
- Age: 45 | Manages stock and logistics  
- Needs: Real-time inventory dashboard, order queue management (FIFO)  
- Pain Points: Overbooking, scattered spreadsheets  

---

## 4. Product Scope

### 4.1 In Scope

| Module | Description |
|---|---|
| **Customer Portal** | Browse catalogue, book hire, manage account, view order history |
| **Booking Engine** | Real-time availability, FIFO queue, date range selection |
| **Payment Gateway** | Secure checkout, deposit/balance payments, invoice generation |
| **Admin Dashboard** | Order management, inventory control, customer management |
| **Notification System** | Email/SMS confirmation, delivery reminders, return alerts |
| **Reporting** | Revenue reports, utilisation rates, payment reconciliation |

### 4.2 Out of Scope (v1.0)
- Mobile native apps (iOS/Android)
- Multi-depot management
- Third-party inventory integrations
- AI-based demand forecasting

---

## 5. Functional Requirements

### 5.1 Customer Portal

#### FR-CP-01: Product Catalogue
- Display scaffolding equipment with images, descriptions, specs, and pricing
- Filter by category (tube, frame, mobile tower, accessories)
- Show real-time availability calendar per product
- Display minimum hire period and price per day/week

#### FR-CP-02: Booking Flow
- Select product, quantity, hire start date, hire end date
- Real-time price calculation (quantity × days × rate)
- Add delivery address and contact information
- Choose delivery/collection option
- Optional notes field for special requirements
- Review & confirm order summary

#### FR-CP-03: Customer Accounts
- Register/Login via email + password or OAuth (Google)
- View active hires and their statuses
- View order history with receipts
- Manage saved addresses
- Update profile and notification preferences

#### FR-CP-04: Notifications
- Booking confirmation email with order details
- Delivery reminder (24h before scheduled delivery)
- Return reminder (48h before due return date)
- Payment receipt via email

### 5.2 Booking Engine & FIFO Queue

#### FR-BE-01: Availability Management
- Each product has a defined stock quantity
- System tracks availability per day in real-time
- Customers cannot book quantities exceeding available stock for the requested dates

#### FR-BE-02: FIFO Queue Processing
- Orders placed first are fulfilled first (First In, First Out)
- When stock is temporarily unavailable, customers can join a waitlist queue
- Queue position is displayed to customers
- Automatic promotion off queue when stock becomes available

#### FR-BE-03: Reservation Lock
- Cart reservation holds stock for 15 minutes during checkout
- Released automatically on timeout or order cancellation

### 5.3 Payment Gateway

#### FR-PG-01: Payment Processing
- Support credit/debit card payments (Visa, MasterCard, AMEX)
- Support digital wallets (optional: v1.1)
- Collect a refundable deposit (configurable %) at booking
- Collect balance before delivery

#### FR-PG-02: Payment States
- `PENDING` → `DEPOSIT_PAID` → `BALANCE_PAID` → `COMPLETED`
- `FAILED`, `REFUNDED`, `PARTIALLY_REFUNDED`

#### FR-PG-03: Invoicing
- Auto-generate PDF invoice upon payment
- Invoice includes: customer details, equipment list, hire period, deposit, balance, total
- Invoice sent via email and available for download

#### FR-PG-04: Refunds
- Cancellation policy: full refund if cancelled > 48h before delivery
- Partial refund (50% deposit) if cancelled < 48h
- No refund if cancelled on day of delivery

### 5.4 Admin Dashboard

#### FR-AD-01: Order Management
- View all orders with filter/sort/search
- Update order status (confirm, dispatch, delivered, returned, complete)
- Manual override for scheduling

#### FR-AD-02: Inventory Management
- Add, edit, deactivate equipment items
- Set stock quantities per item
- Track individual item status (in-stock, on-hire, damaged, retired)

#### FR-AD-03: Customer Management
- View customer profiles and order history
- Flag accounts (blacklist, VIP, etc.)
- Manual account creation

#### FR-AD-04: Financial Reporting
- Daily/weekly/monthly revenue summaries
- Outstanding balances report
- Payment gateway reconciliation

---

## 6. Non-Functional Requirements

### 6.1 Performance
- Page load time < 2 seconds (LCP) on 4G
- API response time < 500ms (p95)
- Support 500 concurrent users without degradation

### 6.2 Security
- All data encrypted in transit (TLS 1.3)
- PCI-DSS compliant payment handling via gateway tokenisation
- OWASP Top 10 mitigations applied
- Role-based access control (RBAC)
- JWT with short-lived access tokens + refresh token rotation

### 6.3 Availability
- 99.9% uptime SLA
- Graceful degradation when payment gateway is unavailable
- Database connection pooling (Prisma + PgBouncer)

### 6.4 Scalability
- Stateless API layer, horizontally scalable
- CDN-served static assets
- Database read replicas for reporting queries

### 6.5 Accessibility
- WCAG 2.1 AA compliant
- Keyboard navigable
- Screen reader compatible

---

## 7. Technology Stack

| Layer | Technology |
|---|---|
| **Framework** | Next.js 15 (App Router + API Routes) |
| **Language** | TypeScript 5.x |
| **UI Library** | Shadcn/ui + Tailwind CSS v4 |
| **Database** | PostgreSQL 16 |
| **ORM** | Prisma ORM (latest) |
| **Authentication** | NextAuth.js v5 (Auth.js) |
| **Payment Gateway** | Stripe (primary) |
| **Email** | Resend + React Email |
| **File Storage** | Vercel Blob / AWS S3 |
| **Hosting** | Vercel (Edge Functions) |
| **Monitoring** | Sentry + Vercel Analytics |
| **CI/CD** | GitHub Actions |

---

## 8. Constraints & Assumptions

- Payment gateway is Stripe; no other gateway in v1.0
- All prices are in AUD (configurable for multi-currency in v2)
- Delivery scheduling is managed manually by admin in v1.0
- SMS notifications require Twilio integration (v1.1)
- Business operates in a single timezone (AEST) for v1.0

---

## 9. Milestones & Timeline

| Milestone | Target Date | Deliverable |
|---|---|---|
| M1 – Design & Architecture | Week 1–2 | Wireframes, DB schema, API spec |
| M2 – Core Backend | Week 3–5 | Auth, Product, Booking APIs |
| M3 – Payment Integration | Week 5–6 | Stripe checkout, invoicing |
| M4 – Frontend MVP | Week 4–7 | Catalogue, booking flow, account |
| M5 – Admin Dashboard | Week 7–9 | Order mgmt, inventory, reports |
| M6 – QA & UAT | Week 9–10 | Bug fixes, performance testing |
| M7 – Production Launch | Week 11 | Go-live |

---

## 10. Success Criteria

- All functional requirements implemented and tested
- Performance benchmarks met (Lighthouse score > 90)
- Security audit passed
- Payment gateway integration certified
- End-to-end test coverage > 80%
- Zero P0 bugs at launch
