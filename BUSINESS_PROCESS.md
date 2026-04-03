# Business Process Document
# Scaffolding Hire Service Platform

**Version:** 1.0.0  
**Date:** 2026-04-03  

---

## 1. Overview

This document defines the end-to-end business processes for the Scaffolding Hire Service, covering the customer booking journey, inventory management, payment lifecycle, FIFO queue management, and administrative workflows.

---

## 2. Core Business Processes

### BP-01: Customer Booking Flow

```
[Customer Visits Site]
        │
        ▼
[Browse Catalogue]
        │
        ▼
[Select Product + Quantity + Dates]
        │
        ▼
[Availability Check] ──── UNAVAILABLE ──── [Join FIFO Queue]
        │                                          │
      AVAILABLE                         [Queue Position Shown]
        │                                          │
        ▼                               [Notified When Available]
[Add to Cart / Reserve (15 min lock)]
        │
        ▼
[Enter Delivery Details]
        │
        ▼
[Order Review & Confirm]
        │
        ▼
[Payment – Deposit]
        │
        ▼
[Order Confirmed] ──────────────────────────── [Email Confirmation Sent]
        │
        ▼
[Admin Reviews & Confirms]
        │
        ▼
[Balance Payment Collected] ──── [Invoice Generated & Sent]
        │
        ▼
[Equipment Dispatched]
        │
        ▼
[Equipment Delivered] ──────────────────────── [Delivery Confirmation SMS/Email]
        │
        ▼
[Hire Period Active]
        │
        ▼
[Return Reminder Sent (48h before)]
        │
        ▼
[Equipment Returned]
        │
        ▼
[Inspection & Stock Released]
        │
        ▼
[Order Completed] ──────────────────────────── [Final Receipt Sent]
```

---

### BP-02: Order Status Lifecycle

```
CREATED ──► PAYMENT_PENDING ──► DEPOSIT_PAID ──► CONFIRMED
                                                      │
                                              ┌───────┼────────┐
                                              ▼       │        ▼
                                         CANCELLED  BALANCE   DISPATCHED
                                              │     PAID           │
                                              │       │            ▼
                                              │       │       DELIVERED
                                              │       │            │
                                              │       │            ▼
                                              │       └──────► ON_HIRE
                                              │                    │
                                              │                    ▼
                                              └──────────────► RETURNED
                                                                   │
                                                                   ▼
                                                              COMPLETED
```

**Order Status Definitions:**

| Status | Description |
|---|---|
| `CREATED` | Order created, payment not yet submitted |
| `PAYMENT_PENDING` | Customer in checkout, stock reserved (15-min lock) |
| `DEPOSIT_PAID` | Deposit payment successful, awaiting admin confirmation |
| `CONFIRMED` | Admin confirmed, scheduled for dispatch |
| `BALANCE_PAID` | Full balance collected, ready for dispatch |
| `DISPATCHED` | Equipment left depot, en route to customer |
| `DELIVERED` | Equipment delivered and received by customer |
| `ON_HIRE` | Active hire period |
| `RETURNED` | Equipment received back at depot |
| `COMPLETED` | Inspection done, deposit refunded (if applicable), order closed |
| `CANCELLED` | Order cancelled by customer or admin |

---

### BP-03: Payment Lifecycle

```
[Checkout Initiated]
        │
        ▼
[Stripe Checkout Session Created]
        │
        ▼
[Deposit Payment]
   │          │
SUCCESS     FAILED
   │          │
   ▼          ▼
[deposit_paid]  [payment_failed → Retry or Cancel]
   │
   ▼
[Admin Confirms Order]
   │
   ▼
[Balance Invoice Sent]
   │
   ▼
[Balance Payment]
   │          │
SUCCESS     FAILED
   │          │
   ▼          ▼
[balance_paid]  [Follow Up / Manual Collection]
   │
   ▼
[Order Dispatched]
   │
   ▼
[Order Completed]
   │
   ▼
[Deposit Refund Assessed]
   │               │
NO DAMAGE        DAMAGED
   │               │
   ▼               ▼
[Full Deposit    [Partial / No
 Refunded]        Refund]
```

**Payment State Machine:**

| State | Trigger | Next State |
|---|---|---|
| `PENDING` | Order created | `PENDING` |
| `DEPOSIT_INITIATED` | Checkout started | - |
| `DEPOSIT_PAID` | Stripe webhook `payment_intent.succeeded` | - |
| `DEPOSIT_FAILED` | Stripe webhook `payment_intent.payment_failed` | `PENDING` |
| `BALANCE_PAID` | Balance payment webhook | - |
| `REFUND_INITIATED` | Admin triggers refund | - |
| `REFUNDED` | Stripe refund confirmed | `COMPLETED` |
| `PARTIALLY_REFUNDED` | Partial refund applied | `COMPLETED` |

---

### BP-04: FIFO Queue Process

The FIFO (First In, First Out) queue ensures fair order of service when stock is depleted.

```
[Customer Requests Booking]
        │
        ▼
[System Checks Available Stock for Date Range]
        │
        ├─── AVAILABLE ──────────────────────► [Proceed to Checkout]
        │
        └─── UNAVAILABLE
                   │
                   ▼
        [Customer Offered Queue Position]
                   │
             AGREE TO QUEUE?
                   │
          YES ─────┼─────── NO (Exit)
                   │
                   ▼
        [Queue Entry Created with timestamp]
        [Queue Position = next FIFO position]
                   │
                   ▼
        [Queue Confirmation Email Sent]
        [Position in Queue Displayed]
                   │
                   ▼
        [BACKGROUND: Monitor Stock Releases]
                   │
         STOCK RELEASED?
                   │
                   ▼
        [First Queue Entry Promoted]
        [Customer Notified via Email]
        [48-hour window to complete booking]
                   │
             BOOKS IN TIME?
                   │
          YES ─────┼─────── NO (Return to back of queue or remove)
                   │
                   ▼
        [Normal Booking Flow Continues]
```

**Queue Rules:**
1. Queue entries are sorted strictly by `created_at` ASC (true FIFO)
2. When stock is released (cancellation, return), the system checks the queue automatically
3. Customers at position #1 receive a notification and have **48 hours** to complete payment
4. If customer does not complete in 48h, they lose their position
5. Queue position is always shown to customer in their account

---

### BP-05: Inventory Management Process

```
[New Equipment Added to System]
        │
        ▼
[Set: SKU, Name, Stock Qty, Rate, Min Hire Period]
        │
        ▼
[Equipment is AVAILABLE]
        │
        ▼
[Booking Locks Units] ──► [Stock: Available - Reserved]
        │
        ▼
[Order Dispatched] ──► [Stock: On Hire]
        │
        ▼
[Equipment Returned] ──► [Inspection]
                              │
                    ┌─────────┼─────────┐
                    │         │         │
                  GOOD     MINOR      MAJOR
                    │      DAMAGE    DAMAGE
                    │         │         │
                    ▼         ▼         ▼
               [AVAILABLE] [Clean &  [Mark DAMAGED
                           Repair]    / RETIRED]
                              │
                              ▼
                         [AVAILABLE]
```

---

### BP-06: Cancellation Process

```
[Customer Requests Cancellation]
        │
        ▼
[System Checks Cancellation Window]
        │
   ┌────┴────────────────────────────┐
   │                                 │
> 48h BEFORE DELIVERY         < 48h BEFORE DELIVERY
   │                                 │
   ▼                                 ▼
[Full Deposit Refund]          [50% Deposit Refund]
   │                                 │
   ▼                                 ▼
[Stock Released]               [Stock Released]
   │                                 │
   ▼                                 ▼
[FIFO Queue Checked]          [FIFO Queue Checked]
   │                                 │
   ▼                                 ▼
[Cancellation Confirmation     [Cancellation Confirmation
 Email Sent]                    Email Sent]
```

---

## 3. Role & Permission Matrix

| Action | Customer | Depot Admin | Finance | Super Admin |
|---|---|---|---|---|
| Browse Catalogue | ✅ | ✅ | ✅ | ✅ |
| Create Booking | ✅ | ✅ | ❌ | ✅ |
| Cancel Own Order | ✅ | ❌ | ❌ | ✅ |
| Cancel Any Order | ❌ | ✅ | ❌ | ✅ |
| Manage Inventory | ❌ | ✅ | ❌ | ✅ |
| View All Orders | ❌ | ✅ | ✅ | ✅ |
| Process Refunds | ❌ | ❌ | ✅ | ✅ |
| View Reports | ❌ | ❌ | ✅ | ✅ |
| Manage Users | ❌ | ❌ | ❌ | ✅ |
| System Configuration | ❌ | ❌ | ❌ | ✅ |

---

## 4. Business Rules

### Booking Rules
- Minimum hire period: **3 days** (configurable per product)
- Maximum advance booking: **180 days**
- Booking reservation lock expires: **15 minutes**
- Queue promotion window: **48 hours**
- Maximum quantity per single order: **50 units**

### Pricing Rules
- Base rate is per day (with weekly/monthly discount tiers)
- Delivery fee is charged based on distance zones:
  - Zone 1 (0–20km): $0 free
  - Zone 2 (20–50km): $75 flat
  - Zone 3 (50–100km): $150 flat
  - > 100km: Quote required
- Deposit: **30% of total hire value** (minimum $100)
- Balance: Due **72 hours before delivery**

### Cancellation Policy
| Cancellation Timing | Refund |
|---|---|
| > 7 days before delivery | 100% of deposit |
| 2–7 days before delivery | 75% of deposit |
| < 48h before delivery | 50% of deposit |
| Day of delivery | No refund |

---

## 5. Integration Points

| System | Purpose | Trigger |
|---|---|---|
| **Stripe** | Payment processing, refunds, webhooks | Checkout, cancellations |
| **Resend** | Transactional emails | Order events |
| **Twilio (v1.1)** | SMS notifications | Delivery reminders |
| **Vercel Blob** | Invoice PDF storage | Payment confirmed |
| **Sentry** | Error monitoring | Runtime exceptions |
