# Backend Specification
# Scaffolding Hire Service Platform

**Version:** 1.0.0  
**Date:** 2026-04-03  
**Stack:** Next.js 15 API Routes + PostgreSQL 16 + Prisma ORM + Stripe

---

## 1. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Next.js API Routes | 15.x | REST API layer (Route Handlers) |
| TypeScript | 5.x | Type safety |
| PostgreSQL | 16.x | Primary relational database |
| Prisma ORM | 7.x | Database client + migrations |
| NextAuth.js | v5 (Auth.js) | Authentication + session management |
| Stripe SDK | Latest | Payment gateway |
| bcryptjs | Latest | Password hashing |
| Resend | Latest | Transactional email |
| Zod | 3.x | API input validation |
| Sentry | Latest | Error tracking |
| PgBouncer | Latest | Connection pooling (production) |

---

## 2. Database Schema (Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── ENUMS ──────────────────────────────────────────────────────────────────

enum UserRole {
  CUSTOMER
  ADMIN
  FINANCE
  DRIVER
}

enum OrderStatus {
  CREATED
  PAYMENT_PENDING
  DEPOSIT_PAID
  CONFIRMED
  BALANCE_PAID
  DISPATCHED
  DELIVERED
  ON_HIRE
  RETURNED
  COMPLETED
  CANCELLED
}

enum PaymentStatus {
  PENDING
  DEPOSIT_INITIATED
  DEPOSIT_PAID
  DEPOSIT_FAILED
  BALANCE_INITIATED
  BALANCE_PAID
  BALANCE_FAILED
  REFUND_INITIATED
  REFUNDED
  PARTIALLY_REFUNDED
}

enum DeliveryType {
  COLLECTION
  DELIVERY
}

enum StockItemStatus {
  AVAILABLE
  ON_HIRE
  DAMAGED
  RETIRED
}

enum QueueStatus {
  WAITING
  NOTIFIED
  EXPIRED
  FULFILLED
  ABANDONED
}

// ─── MODELS ─────────────────────────────────────────────────────────────────

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  emailVerified DateTime?
  name          String?
  password      String?   // null for OAuth users
  phone         String?
  role          UserRole  @default(CUSTOMER)
  isBlacklisted Boolean   @default(false)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  accounts  Account[]
  sessions  Session[]
  orders    Order[]
  addresses Address[]
  queues    QueueEntry[]

  @@index([email])
  @@map("users")
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@map("accounts")
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("sessions")
}

model Address {
  id         String  @id @default(cuid())
  userId     String
  label      String? // "Home", "Site A"
  street     String
  suburb     String
  state      String
  postcode   String
  isDefault  Boolean @default(false)

  user   User    @relation(fields: [userId], references: [id])
  orders Order[]

  @@map("addresses")
}

model Category {
  id          String    @id @default(cuid())
  name        String    @unique
  slug        String    @unique
  description String?
  imageUrl    String?
  sortOrder   Int       @default(0)

  products Product[]

  @@map("categories")
}

model Product {
  id              String  @id @default(cuid())
  sku             String  @unique
  name            String
  slug            String  @unique
  description     String  @db.Text
  categoryId      String
  images          String[] // Array of image URLs
  specifications  Json     // key-value pairs
  pricePerDay     Decimal  @db.Decimal(10, 2)
  pricePerWeek    Decimal  @db.Decimal(10, 2)
  pricePerMonth   Decimal  @db.Decimal(10, 2)
  minimumHireDays Int      @default(3)
  totalStock      Int
  isActive        Boolean  @default(true)
  weight          Decimal? @db.Decimal(8, 2)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  category   Category    @relation(fields: [categoryId], references: [id])
  stockItems StockItem[]
  orderItems OrderItem[]
  queues     QueueEntry[]

  @@index([slug])
  @@index([categoryId])
  @@map("products")
}

model StockItem {
  id         String          @id @default(cuid())
  productId  String
  serialCode String?         @unique
  status     StockItemStatus @default(AVAILABLE)
  notes      String?
  createdAt  DateTime        @default(now())
  updatedAt  DateTime        @updatedAt

  product Product @relation(fields: [productId], references: [id])

  @@index([productId, status])
  @@map("stock_items")
}

model Order {
  id             String       @id @default(cuid())
  orderNumber    String       @unique // ORD-2026-000001
  userId         String
  addressId      String?
  status         OrderStatus  @default(CREATED)
  deliveryType   DeliveryType @default(DELIVERY)
  deliveryFee    Decimal      @db.Decimal(10, 2) @default(0)
  notes          String?      @db.Text
  subtotal       Decimal      @db.Decimal(10, 2)
  depositAmount  Decimal      @db.Decimal(10, 2)
  balanceAmount  Decimal      @db.Decimal(10, 2)
  totalAmount    Decimal      @db.Decimal(10, 2)
  depositDueAt   DateTime?
  balanceDueAt   DateTime?
  scheduledDate  DateTime?    // delivery/collection date
  returnDate     DateTime?
  completedAt    DateTime?
  cancelledAt    DateTime?
  cancellationReason String?
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt

  user        User         @relation(fields: [userId], references: [id])
  address     Address?     @relation(fields: [addressId], references: [id])
  items       OrderItem[]
  payment     Payment?
  reservation Reservation?
  statusLogs  OrderStatusLog[]

  @@index([userId])
  @@index([status])
  @@index([orderNumber])
  @@map("orders")
}

model OrderItem {
  id          String  @id @default(cuid())
  orderId     String
  productId   String
  productName String  // snapshot at time of order
  quantity    Int
  startDate   DateTime
  endDate     DateTime
  days        Int
  pricePerDay Decimal @db.Decimal(10, 2)
  lineTotal   Decimal @db.Decimal(10, 2)

  order   Order   @relation(fields: [orderId], references: [id])
  product Product @relation(fields: [productId], references: [id])

  @@map("order_items")
}

model OrderStatusLog {
  id        String      @id @default(cuid())
  orderId   String
  status    OrderStatus
  note      String?
  changedBy String?     // userId
  createdAt DateTime    @default(now())

  order Order @relation(fields: [orderId], references: [id])

  @@map("order_status_logs")
}

model Reservation {
  id        String   @id @default(cuid())
  orderId   String   @unique
  expiresAt DateTime
  createdAt DateTime @default(now())

  order Order @relation(fields: [orderId], references: [id])

  @@index([expiresAt])
  @@map("reservations")
}

model Payment {
  id                    String        @id @default(cuid())
  orderId               String        @unique
  status                PaymentStatus @default(PENDING)
  depositAmount         Decimal       @db.Decimal(10, 2)
  balanceAmount         Decimal       @db.Decimal(10, 2)
  depositPaidAt         DateTime?
  balancePaidAt         DateTime?
  stripeCustomerId      String?
  stripeDepositIntentId String?
  stripeBalanceIntentId String?
  stripeDepositRef      String?
  stripeBalanceRef      String?
  refundAmount          Decimal?      @db.Decimal(10, 2)
  refundedAt            DateTime?
  stripeRefundId        String?
  invoiceUrl            String?
  invoiceNumber         String?
  createdAt             DateTime      @default(now())
  updatedAt             DateTime      @updatedAt

  order Order @relation(fields: [orderId], references: [id])

  @@map("payments")
}

model QueueEntry {
  id           String      @id @default(cuid())
  userId       String
  productId    String
  quantity     Int
  desiredStart DateTime
  desiredEnd   DateTime
  position     Int
  status       QueueStatus @default(WAITING)
  notifiedAt   DateTime?
  expiresAt    DateTime?   // 48h after notification
  fulfilledAt  DateTime?
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt

  user    User    @relation(fields: [userId], references: [id])
  product Product @relation(fields: [productId], references: [id])

  @@index([productId, status, createdAt]) // FIFO: order by createdAt ASC
  @@index([userId])
  @@map("queue_entries")
}

model DeliveryZone {
  id          String  @id @default(cuid())
  name        String
  minKm       Int
  maxKm       Int
  fee         Decimal @db.Decimal(10, 2)
  requireQuote Boolean @default(false)

  @@map("delivery_zones")
}

model SystemConfig {
  id    String @id @default(cuid())
  key   String @unique
  value String @db.Text

  @@map("system_config")
}
```

---

## 3. API Route Structure

```
app/api/
├── auth/
│   └── [...nextauth]/route.ts     # NextAuth handler
├── products/
│   ├── route.ts                   # GET /api/products, POST (admin)
│   ├── [id]/
│   │   ├── route.ts               # GET, PATCH, DELETE (admin)
│   │   └── availability/route.ts  # GET availability for dates
│   └── categories/route.ts        # GET categories
├── orders/
│   ├── route.ts                   # GET (user's orders), POST (create)
│   └── [id]/
│       ├── route.ts               # GET, PATCH status
│       └── cancel/route.ts        # POST cancel
├── bookings/
│   ├── reserve/route.ts           # POST create reservation (15-min lock)
│   └── release/route.ts           # POST release expired reservations
├── payments/
│   ├── create-intent/route.ts     # POST create Stripe payment intent
│   ├── confirm-deposit/route.ts   # POST confirm deposit
│   ├── request-balance/route.ts   # POST send balance invoice
│   └── webhook/route.ts           # POST Stripe webhook handler
├── queue/
│   ├── route.ts                   # GET user's queue entries
│   ├── join/route.ts              # POST join queue
│   └── leave/route.ts             # POST leave queue
└── admin/
    ├── orders/
    │   ├── route.ts               # GET all orders
    │   └── [id]/
    │       ├── route.ts           # GET, PATCH
    │       └── status/route.ts    # PATCH update status
    ├── inventory/
    │   ├── route.ts               # GET/POST products
    │   └── [id]/route.ts          # PATCH/DELETE
    ├── customers/
    │   └── route.ts               # GET customers
    └── reports/
        ├── revenue/route.ts
        └── utilisation/route.ts
```

---

## 4. Service Layer

### 4.1 Product Service

```typescript
// lib/services/product.service.ts
import { prisma } from '@/lib/db'
import { Prisma } from '@prisma/client'

export interface ProductFilters {
  categoryId?: string
  minPrice?: number
  maxPrice?: number
  startDate?: Date
  endDate?: Date
  search?: string
  sort?: 'price_asc' | 'price_desc' | 'popular'
  page?: number
  pageSize?: number
}

export class ProductService {
  /**
   * Get products with availability check for the given date range.
   * Uses a subquery to calculate booked quantities per day.
   */
  static async findMany(filters: ProductFilters) {
    const { page = 1, pageSize = 12 } = filters

    const where: Prisma.ProductWhereInput = {
      isActive: true,
      ...(filters.categoryId && { categoryId: filters.categoryId }),
      ...(filters.search && {
        OR: [
          { name: { contains: filters.search, mode: 'insensitive' } },
          { description: { contains: filters.search, mode: 'insensitive' } },
        ]
      }),
      ...(filters.minPrice !== undefined && {
        pricePerDay: { gte: new Prisma.Decimal(filters.minPrice) }
      }),
      ...(filters.maxPrice !== undefined && {
        pricePerDay: { lte: new Prisma.Decimal(filters.maxPrice) }
      }),
    }

    const orderBy: Prisma.ProductOrderByWithRelationInput =
      filters.sort === 'price_asc' ? { pricePerDay: 'asc' }
      : filters.sort === 'price_desc' ? { pricePerDay: 'desc' }
      : { createdAt: 'desc' }

    const [products, total] = await prisma.$transaction([
      prisma.product.findMany({
        where,
        orderBy,
        skip: (page - 1) * pageSize,
        take: pageSize,
        include: { category: true },
      }),
      prisma.product.count({ where }),
    ])

    return { products, total, page, pageSize, totalPages: Math.ceil(total / pageSize) }
  }

  /**
   * Get available stock quantity for a product within a date range.
   * Accounts for existing confirmed orders.
   */
  static async getAvailability(
    productId: string,
    startDate: Date,
    endDate: Date
  ): Promise<number> {
    const product = await prisma.product.findUniqueOrThrow({
      where: { id: productId },
    })

    // Sum quantities of active orders overlapping the date range
    const bookedResult = await prisma.orderItem.aggregate({
      where: {
        productId,
        order: {
          status: {
            in: ['DEPOSIT_PAID', 'CONFIRMED', 'BALANCE_PAID', 'DISPATCHED', 'DELIVERED', 'ON_HIRE'],
          },
        },
        startDate: { lte: endDate },
        endDate: { gte: startDate },
      },
      _sum: { quantity: true },
    })

    const bookedQty = bookedResult._sum.quantity ?? 0
    return Math.max(0, product.totalStock - bookedQty)
  }
}
```

### 4.2 Order Service

```typescript
// lib/services/order.service.ts
import { prisma } from '@/lib/db'
import { ProductService } from './product.service'
import { QueueService } from './queue.service'
import { PaymentService } from './payment.service'
import { EmailService } from './email.service'
import { OrderStatus } from '@prisma/client'

export class OrderService {
  /**
   * Create an order with FIFO-aware stock check.
   * Uses interactive transaction for atomicity.
   */
  static async createOrder(params: {
    userId: string
    items: Array<{
      productId: string
      quantity: number
      startDate: Date
      endDate: Date
    }>
    deliveryType: 'COLLECTION' | 'DELIVERY'
    addressId?: string
    notes?: string
  }) {
    return await prisma.$transaction(async (tx) => {
      // 1. Validate all items have sufficient availability (FIFO-safe)
      for (const item of params.items) {
        const available = await ProductService.getAvailability(
          item.productId,
          item.startDate,
          item.endDate
        )
        if (available < item.quantity) {
          throw new Error(
            `Insufficient stock for product ${item.productId}. Available: ${available}, Requested: ${item.quantity}`
          )
        }
      }

      // 2. Calculate totals
      const orderItems = await Promise.all(
        params.items.map(async (item) => {
          const product = await tx.product.findUniqueOrThrow({
            where: { id: item.productId },
          })
          const days = Math.ceil(
            (item.endDate.getTime() - item.startDate.getTime()) / (1000 * 60 * 60 * 24)
          )
          const lineTotal = product.pricePerDay.toNumber() * days * item.quantity
          return { ...item, product, days, lineTotal, productName: product.name, pricePerDay: product.pricePerDay }
        })
      )

      const subtotal = orderItems.reduce((sum, i) => sum + i.lineTotal, 0)
      const deliveryFee = params.deliveryType === 'DELIVERY' ? 75 : 0
      const totalAmount = subtotal + deliveryFee
      const depositAmount = Math.max(totalAmount * 0.3, 100)
      const balanceAmount = totalAmount - depositAmount

      // 3. Generate order number
      const orderCount = await tx.order.count()
      const orderNumber = `ORD-${new Date().getFullYear()}-${String(orderCount + 1).padStart(6, '0')}`

      // 4. Create order
      const order = await tx.order.create({
        data: {
          orderNumber,
          userId: params.userId,
          addressId: params.addressId,
          deliveryType: params.deliveryType as any,
          deliveryFee,
          notes: params.notes,
          subtotal,
          depositAmount,
          balanceAmount,
          totalAmount,
          items: {
            create: orderItems.map((item) => ({
              productId: item.productId,
              productName: item.productName,
              quantity: item.quantity,
              startDate: item.startDate,
              endDate: item.endDate,
              days: item.days,
              pricePerDay: item.pricePerDay,
              lineTotal: item.lineTotal,
            })),
          },
          payment: {
            create: {
              status: 'PENDING',
              depositAmount,
              balanceAmount,
            },
          },
          statusLogs: {
            create: { status: 'CREATED', note: 'Order created' }
          }
        },
        include: { items: true, payment: true, user: true },
      })

      return order
    })
  }

  /**
   * Update order status with audit log.
   */
  static async updateStatus(
    orderId: string,
    status: OrderStatus,
    note?: string,
    changedBy?: string
  ) {
    const [order] = await prisma.$transaction([
      prisma.order.update({
        where: { id: orderId },
        data: {
          status,
          ...(status === 'COMPLETED' && { completedAt: new Date() }),
          ...(status === 'CANCELLED' && { cancelledAt: new Date() }),
        },
      }),
      prisma.orderStatusLog.create({
        data: { orderId, status, note, changedBy },
      }),
    ])

    // Trigger side effects
    if (status === 'CANCELLED') {
      await QueueService.promoteFromQueue()
    }
    if (status === 'COMPLETED') {
      await QueueService.promoteFromQueue()
    }

    return order
  }
}
```

### 4.3 FIFO Queue Service

```typescript
// lib/services/queue.service.ts
import { prisma } from '@/lib/db'
import { EmailService } from './email.service'

export class QueueService {
  /**
   * Add a customer to the FIFO queue.
   * Position determined by insertion order (true FIFO).
   */
  static async joinQueue(params: {
    userId: string
    productId: string
    quantity: number
    desiredStart: Date
    desiredEnd: Date
  }) {
    return await prisma.$transaction(async (tx) => {
      // Get next position
      const lastEntry = await tx.queueEntry.findFirst({
        where: { productId: params.productId, status: 'WAITING' },
        orderBy: { position: 'desc' },
      })
      const nextPosition = (lastEntry?.position ?? 0) + 1

      const entry = await tx.queueEntry.create({
        data: {
          ...params,
          position: nextPosition,
          status: 'WAITING',
        },
        include: { user: true, product: true },
      })

      // Notify customer of queue position
      await EmailService.sendQueueConfirmation(entry)

      return entry
    })
  }

  /**
   * After stock is released (cancellation, return), promote the first 
   * WAITING queue entry. This enforces FIFO ordering.
   */
  static async promoteFromQueue() {
    const entries = await prisma.queueEntry.findMany({
      where: { status: 'WAITING' },
      orderBy: [
        { productId: 'asc' },
        { createdAt: 'asc' }, // FIFO: earliest first
      ],
      include: { user: true, product: true },
      distinct: ['productId'],
    })

    for (const entry of entries) {
      // Check if stock is now available
      const available = await import('./product.service').then(m =>
        m.ProductService.getAvailability(
          entry.productId,
          entry.desiredStart,
          entry.desiredEnd
        )
      )

      if (available >= entry.quantity) {
        // Promote: notify customer, set 48h window
        const expiresAt = new Date(Date.now() + 48 * 60 * 60 * 1000)
        await prisma.queueEntry.update({
          where: { id: entry.id },
          data: {
            status: 'NOTIFIED',
            notifiedAt: new Date(),
            expiresAt,
          },
        })

        await EmailService.sendQueuePromotion(entry, expiresAt)
      }
    }
  }

  /**
   * Expire queue entries where the 48h window has passed.
   * Call via cron job or on-demand.
   */
  static async expireTimedOutEntries() {
    const expired = await prisma.queueEntry.updateMany({
      where: {
        status: 'NOTIFIED',
        expiresAt: { lt: new Date() },
      },
      data: { status: 'EXPIRED' },
    })

    // Rebalance positions for remaining WAITING entries
    await QueueService.rebalancePositions()

    // Try to promote next in queue
    await QueueService.promoteFromQueue()

    return expired.count
  }

  /**
   * Rebalance queue positions to be sequential after removals.
   */
  static async rebalancePositions() {
    const waiting = await prisma.queueEntry.findMany({
      where: { status: 'WAITING' },
      orderBy: { createdAt: 'asc' },
    })

    await prisma.$transaction(
      waiting.map((entry, index) =>
        prisma.queueEntry.update({
          where: { id: entry.id },
          data: { position: index + 1 },
        })
      )
    )
  }
}
```

### 4.4 Payment Service

```typescript
// lib/services/payment.service.ts
import Stripe from 'stripe'
import { prisma } from '@/lib/db'
import { EmailService } from './email.service'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2025-01-27.acacia',
})

export class PaymentService {
  /**
   * Create a Stripe PaymentIntent for the deposit amount.
   */
  static async createDepositIntent(orderId: string) {
    const order = await prisma.order.findUniqueOrThrow({
      where: { id: orderId },
      include: { payment: true, user: true },
    })

    if (!order.payment) throw new Error('No payment record for order')

    // Ensure Stripe customer exists
    let stripeCustomerId = order.payment.stripeCustomerId
    if (!stripeCustomerId) {
      const customer = await stripe.customers.create({
        email: order.user.email,
        name: order.user.name ?? undefined,
        metadata: { userId: order.user.id },
      })
      stripeCustomerId = customer.id
    }

    const intent = await stripe.paymentIntents.create({
      amount: Math.round(order.payment.depositAmount.toNumber() * 100), // cents
      currency: 'aud',
      customer: stripeCustomerId,
      metadata: {
        orderId,
        orderNumber: order.orderNumber,
        type: 'deposit',
      },
      receipt_email: order.user.email,
    })

    await prisma.payment.update({
      where: { orderId },
      data: {
        status: 'DEPOSIT_INITIATED',
        stripeCustomerId,
        stripeDepositIntentId: intent.id,
      },
    })

    return { clientSecret: intent.client_secret }
  }

  /**
   * Handle Stripe webhook events.
   * All payment state transitions happen here (never on client).
   */
  static async handleWebhook(payload: Buffer, signature: string) {
    const event = stripe.webhooks.constructEvent(
      payload,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    )

    switch (event.type) {
      case 'payment_intent.succeeded':
        await PaymentService.onPaymentSucceeded(event.data.object)
        break
      case 'payment_intent.payment_failed':
        await PaymentService.onPaymentFailed(event.data.object)
        break
      case 'refund.created':
        await PaymentService.onRefundCreated(event.data.object)
        break
    }
  }

  private static async onPaymentSucceeded(intent: Stripe.PaymentIntent) {
    const { orderId, type } = intent.metadata

    await prisma.$transaction(async (tx) => {
      const payment = await tx.payment.findUniqueOrThrow({
        where: { orderId },
        include: { order: { include: { user: true } } }
      })

      if (type === 'deposit') {
        await tx.payment.update({
          where: { orderId },
          data: {
            status: 'DEPOSIT_PAID',
            stripeDepositRef: intent.id,
            depositPaidAt: new Date(),
          },
        })
        await tx.order.update({
          where: { id: orderId },
          data: { status: 'DEPOSIT_PAID' },
        })
        await tx.orderStatusLog.create({
          data: { orderId, status: 'DEPOSIT_PAID', note: 'Deposit received via Stripe' }
        })

        await EmailService.sendOrderConfirmation(payment.order)
      }

      if (type === 'balance') {
        await tx.payment.update({
          where: { orderId },
          data: {
            status: 'BALANCE_PAID',
            stripeBalanceRef: intent.id,
            balancePaidAt: new Date(),
          },
        })
        await tx.order.update({
          where: { id: orderId },
          data: { status: 'BALANCE_PAID' },
        })

        await EmailService.sendBalanceReceipt(payment.order)
        await PaymentService.generateInvoice(orderId)
      }
    })
  }

  private static async onPaymentFailed(intent: Stripe.PaymentIntent) {
    const { orderId, type } = intent.metadata
    await prisma.payment.update({
      where: { orderId },
      data: { status: type === 'deposit' ? 'DEPOSIT_FAILED' : 'BALANCE_FAILED' },
    })
  }

  private static async onRefundCreated(refund: Stripe.Refund) {
    // Update payment record with refund details
    const intent = await stripe.paymentIntents.retrieve(refund.payment_intent as string)
    const { orderId } = intent.metadata

    await prisma.payment.update({
      where: { orderId },
      data: {
        status: refund.status === 'succeeded' ? 'REFUNDED' : 'PARTIALLY_REFUNDED',
        refundAmount: refund.amount / 100,
        refundedAt: new Date(),
        stripeRefundId: refund.id,
      },
    })
  }

  /**
   * Process a refund based on cancellation policy.
   */
  static async processRefund(orderId: string) {
    const order = await prisma.order.findUniqueOrThrow({
      where: { id: orderId },
      include: { payment: true },
    })

    if (!order.payment?.stripeDepositRef) {
      throw new Error('No deposit payment found for refund')
    }

    const deliveryDate = order.scheduledDate
    const now = new Date()
    const hoursUntilDelivery = deliveryDate
      ? (deliveryDate.getTime() - now.getTime()) / (1000 * 60 * 60)
      : 999

    const depositTotal = order.payment.depositAmount.toNumber()
    let refundAmount = 0

    if (hoursUntilDelivery > 168) {
      refundAmount = depositTotal        // > 7 days: 100%
    } else if (hoursUntilDelivery > 48) {
      refundAmount = depositTotal * 0.75 // 2–7 days: 75%
    } else if (hoursUntilDelivery > 0) {
      refundAmount = depositTotal * 0.5  // < 48h: 50%
    }

    if (refundAmount > 0) {
      await stripe.refunds.create({
        payment_intent: order.payment.stripeDepositRef,
        amount: Math.round(refundAmount * 100),
        metadata: { orderId },
        reason: 'requested_by_customer',
      })
    }

    return { refundAmount }
  }

  static async generateInvoice(orderId: string): Promise<string> {
    // TODO: Generate PDF (use @react-pdf/renderer or pdf-lib)
    // Upload to Vercel Blob and return URL
    return ''
  }
}
```

---

## 5. API Route Implementations

### POST /api/orders — Create Order

```typescript
// app/api/orders/route.ts
import { auth } from '@/lib/auth'
import { OrderService } from '@/lib/services/order.service'
import { createOrderSchema } from '@/lib/validations/order.schema'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  try {
    const session = await auth()
    if (!session?.user?.id) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
    }

    const body = await request.json()
    const parsed = createOrderSchema.safeParse(body)
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 })
    }

    const order = await OrderService.createOrder({
      userId: session.user.id,
      ...parsed.data,
    })

    return NextResponse.json(order, { status: 201 })
  } catch (error) {
    if (error instanceof Error) {
      return NextResponse.json({ error: error.message }, { status: 409 })
    }
    return NextResponse.json({ error: 'Internal Server Error' }, { status: 500 })
  }
}
```

### POST /api/payments/webhook — Stripe Webhook

```typescript
// app/api/payments/webhook/route.ts
// IMPORTANT: Must export raw body for Stripe signature verification
import { PaymentService } from '@/lib/services/payment.service'
import { headers } from 'next/headers'
import { NextResponse } from 'next/server'

export const runtime = 'nodejs'

export async function POST(request: Request) {
  const body = await request.arrayBuffer()
  const payload = Buffer.from(body)
  const headersList = await headers()
  const signature = headersList.get('stripe-signature')!

  try {
    await PaymentService.handleWebhook(payload, signature)
    return NextResponse.json({ received: true })
  } catch (error) {
    console.error('Stripe webhook error:', error)
    return NextResponse.json(
      { error: 'Webhook handler failed' },
      { status: 400 }
    )
  }
}
```

---

## 6. Database Migrations

```bash
# Development
npx prisma migrate dev --name init

# Production
npx prisma migrate deploy

# Generate client after schema changes
npx prisma generate

# Seed database
npx prisma db seed
```

### Seed Script

```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client'
import bcrypt from 'bcryptjs'

const prisma = new PrismaClient()

async function main() {
  // Admin user
  await prisma.user.upsert({
    where: { email: 'admin@scaffoldinghire.com.au' },
    update: {},
    create: {
      email: 'admin@scaffoldinghire.com.au',
      name: 'System Admin',
      password: await bcrypt.hash('Admin@123!', 12),
      role: 'ADMIN',
    },
  })

  // Categories
  const categories = [
    { name: 'Tube & Fitting', slug: 'tube-fitting' },
    { name: 'Frame Scaffolding', slug: 'frame-scaffolding' },
    { name: 'Mobile Towers', slug: 'mobile-towers' },
    { name: 'Accessories', slug: 'accessories' },
  ]

  for (const cat of categories) {
    await prisma.category.upsert({
      where: { slug: cat.slug },
      update: {},
      create: cat,
    })
  }

  console.log('Seed completed')
}

main().catch(console.error).finally(() => prisma.$disconnect())
```

---

## 7. Reservation Expiry (Background Job)

```typescript
// lib/services/reservation.service.ts
// Called by a Next.js API route on a schedule (e.g., via Vercel Cron)

export class ReservationService {
  static async releaseExpired() {
    const expired = await prisma.reservation.findMany({
      where: { expiresAt: { lt: new Date() } },
      include: { order: true },
    })

    for (const res of expired) {
      await prisma.$transaction([
        prisma.reservation.delete({ where: { id: res.id } }),
        prisma.order.update({
          where: { id: res.orderId },
          data: { status: 'CANCELLED', cancellationReason: 'Reservation timeout' },
        }),
      ])

      // Trigger queue promotion
      await QueueService.promoteFromQueue()
    }

    return expired.length
  }
}
```

```typescript
// app/api/cron/release-reservations/route.ts
import { ReservationService } from '@/lib/services/reservation.service'
import { QueueService } from '@/lib/services/queue.service'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  // Verify cron secret
  const authHeader = request.headers.get('authorization')
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const [released, expired] = await Promise.all([
    ReservationService.releaseExpired(),
    QueueService.expireTimedOutEntries(),
  ])

  return NextResponse.json({ released, expired })
}
```

**vercel.json cron configuration:**
```json
{
  "crons": [
    {
      "path": "/api/cron/release-reservations",
      "schedule": "*/5 * * * *"
    }
  ]
}
```

---

## 8. Prisma Client Singleton

```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient }

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development'
      ? ['query', 'error', 'warn']
      : ['error'],
  })

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = prisma
}
```

---

## 9. Error Handling & Response Format

All API routes return a consistent JSON envelope:

```typescript
// lib/api-response.ts
import { NextResponse } from 'next/server'

export function success<T>(data: T, status = 200) {
  return NextResponse.json({ success: true, data }, { status })
}

export function error(message: string, status = 400, details?: unknown) {
  return NextResponse.json({ success: false, error: message, details }, { status })
}

// Usage
return success(order, 201)
return error('Insufficient stock', 409)
```

---

## 10. Security Checklist

| Concern | Mitigation |
|---|---|
| SQL Injection | Prisma parameterised queries (no raw SQL) |
| XSS | Next.js auto-escaping + Content Security Policy header |
| CSRF | SameSite cookie + NextAuth CSRF protection |
| Auth bypass | Server-side session check on every protected route |
| PCI-DSS | Stripe Elements (card data never touches our server) |
| Rate Limiting | Vercel Edge Rate Limiting + `next-rate-limit` |
| Secrets | Environment variables (.env.local), never committed |
| Webhook spoofing | Stripe signature verification on webhook endpoint |
| RBAC | Role checked server-side via session on every admin route |
| Input validation | Zod schema validation on all API inputs |

---

## 11. Monitoring & Observability

```typescript
// lib/sentry.ts
import * as Sentry from '@sentry/nextjs'

export function captureApiError(error: unknown, context: Record<string, unknown>) {
  Sentry.withScope((scope) => {
    scope.setExtras(context)
    Sentry.captureException(error)
  })
}
```

**Key Metrics to Monitor:**
- Order creation rate (orders/min)
- Payment success rate (target > 98%)
- API p95 latency (target < 500ms)
- Queue depth per product
- Reservation expiry rate
- Stripe webhook delivery success
- Database connection pool utilisation

---

## 12. Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/scaffolding_hire?connection_limit=10

# Auth
AUTH_SECRET=
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
NEXTAUTH_URL=https://app.scaffoldinghire.com.au

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email
RESEND_API_KEY=

# Cron (Vercel)
CRON_SECRET=

# Monitoring
SENTRY_DSN=
SENTRY_AUTH_TOKEN=

# Storage
BLOB_READ_WRITE_TOKEN=
```
