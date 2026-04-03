# Frontend Specification
# Scaffolding Hire Service Platform

**Version:** 1.0.0  
**Date:** 2026-04-03  
**Stack:** Next.js 15 (App Router) + Shadcn/ui + Tailwind CSS v4 + TypeScript

---

## 1. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Next.js | 15.x (App Router) | Full-stack framework |
| React | 19.x | UI rendering (RSC + Client Components) |
| TypeScript | 5.x | Type safety |
| Shadcn/ui | Latest (shadcn@2.x) | UI component library |
| Tailwind CSS | v4 | Utility-first styling |
| Lucide React | Latest | Icon library |
| React Hook Form | 7.x | Form state management |
| Zod | 3.x | Schema validation |
| TanStack Query | 5.x | Server state & caching |
| TanStack Table | 8.x | Data tables |
| Recharts | 2.x | Data visualisation |
| React DnD / @dnd-kit | Latest | Drag-drop (admin) |
| next-themes | Latest | Dark mode support |
| date-fns | 3.x | Date utilities |
| react-day-picker | 8.x | Calendar component |

---

## 2. Project Structure

```
scaffolding-hire-app/
├── app/                          # Next.js App Router
│   ├── (public)/                 # Public layout group
│   │   ├── page.tsx              # Homepage
│   │   ├── products/
│   │   │   ├── page.tsx          # Product catalogue
│   │   │   └── [slug]/page.tsx   # Product detail
│   │   ├── about/page.tsx
│   │   └── contact/page.tsx
│   ├── (auth)/                   # Auth layout group
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── forgot-password/page.tsx
│   ├── (checkout)/               # Checkout flow group
│   │   ├── checkout/page.tsx     # Cart review
│   │   ├── checkout/payment/page.tsx
│   │   └── checkout/confirmation/page.tsx
│   ├── dashboard/                # Customer dashboard
│   │   ├── layout.tsx
│   │   ├── page.tsx              # Dashboard home
│   │   ├── orders/page.tsx
│   │   ├── orders/[id]/page.tsx
│   │   ├── queue/page.tsx
│   │   ├── profile/page.tsx
│   │   └── addresses/page.tsx
│   ├── admin/                    # Admin dashboard
│   │   ├── layout.tsx
│   │   ├── page.tsx              # Admin overview
│   │   ├── orders/page.tsx
│   │   ├── orders/[id]/page.tsx
│   │   ├── inventory/page.tsx
│   │   ├── inventory/[id]/page.tsx
│   │   ├── customers/page.tsx
│   │   ├── payments/page.tsx
│   │   └── reports/page.tsx
│   ├── api/                      # API Route Handlers
│   │   ├── auth/[...nextauth]/route.ts
│   │   ├── products/route.ts
│   │   ├── products/[id]/route.ts
│   │   ├── orders/route.ts
│   │   ├── orders/[id]/route.ts
│   │   ├── bookings/route.ts
│   │   ├── payments/route.ts
│   │   ├── payments/webhook/route.ts  # Stripe webhook
│   │   ├── queue/route.ts
│   │   └── admin/
│   │       ├── reports/route.ts
│   │       └── inventory/route.ts
│   ├── layout.tsx                # Root layout
│   ├── globals.css               # Global styles
│   └── not-found.tsx
├── components/
│   ├── ui/                       # Shadcn/ui components (auto-generated)
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── AdminSidebar.tsx
│   │   └── DashboardSidebar.tsx
│   ├── products/
│   │   ├── ProductCard.tsx
│   │   ├── ProductGrid.tsx
│   │   ├── ProductFilters.tsx
│   │   ├── ProductDetail.tsx
│   │   ├── ImageGallery.tsx
│   │   ├── AvailabilityCalendar.tsx
│   │   └── PriceCalculator.tsx
│   ├── booking/
│   │   ├── BookingForm.tsx
│   │   ├── CartDrawer.tsx
│   │   ├── CartItem.tsx
│   │   ├── DeliverySelector.tsx
│   │   └── OrderSummaryCard.tsx
│   ├── checkout/
│   │   ├── CheckoutSteps.tsx
│   │   ├── CustomerForm.tsx
│   │   ├── StripePaymentForm.tsx
│   │   └── ConfirmationScreen.tsx
│   ├── dashboard/
│   │   ├── OrderTable.tsx
│   │   ├── OrderStatusBadge.tsx
│   │   ├── QueueStatusCard.tsx
│   │   └── OrderDetailDrawer.tsx
│   ├── admin/
│   │   ├── KPICard.tsx
│   │   ├── RevenueChart.tsx
│   │   ├── AdminOrderTable.tsx
│   │   ├── InventoryCard.tsx
│   │   ├── ProductFormDrawer.tsx
│   │   └── TransactionTable.tsx
│   └── common/
│       ├── LoadingSpinner.tsx
│       ├── EmptyState.tsx
│       ├── ErrorBoundary.tsx
│       ├── ConfirmDialog.tsx
│       └── DateRangePicker.tsx
├── lib/
│   ├── db.ts                     # Prisma client singleton
│   ├── auth.ts                   # NextAuth configuration
│   ├── stripe.ts                 # Stripe client
│   ├── validations/
│   │   ├── booking.schema.ts
│   │   ├── product.schema.ts
│   │   └── user.schema.ts
│   ├── utils.ts                  # Utility functions
│   └── constants.ts              # App constants
├── hooks/
│   ├── useCart.ts
│   ├── useProducts.ts
│   ├── useOrders.ts
│   └── useAvailability.ts
├── stores/
│   └── cart.store.ts             # Zustand cart store
├── types/
│   ├── index.ts
│   └── api.ts
├── middleware.ts                  # Auth middleware
├── next.config.ts
├── tailwind.config.ts
├── components.json               # Shadcn config
└── tsconfig.json
```

---

## 3. Shadcn/ui Component Usage

### Installation

```bash
npx shadcn@latest init -t next
```

### Core Components Required

```bash
# Layout & Navigation
npx shadcn@latest add navigation-menu
npx shadcn@latest add dropdown-menu
npx shadcn@latest add sheet         # Mobile sidebar drawer
npx shadcn@latest add breadcrumb

# Forms & Inputs
npx shadcn@latest add form
npx shadcn@latest add input
npx shadcn@latest add select
npx shadcn@latest add checkbox
npx shadcn@latest add radio-group
npx shadcn@latest add textarea
npx shadcn@latest add calendar
npx shadcn@latest add date-picker   # composed from calendar + popover
npx shadcn@latest add slider

# Feedback & Display
npx shadcn@latest add card
npx shadcn@latest add badge
npx shadcn@latest add alert
npx shadcn@latest add toast         # Sonner
npx shadcn@latest add skeleton
npx shadcn@latest add progress
npx shadcn@latest add separator
npx shadcn@latest add avatar

# Overlays
npx shadcn@latest add dialog
npx shadcn@latest add alert-dialog  # Confirm destructive actions
npx shadcn@latest add drawer        # Mobile bottom drawer
npx shadcn@latest add popover
npx shadcn@latest add tooltip

# Data Display
npx shadcn@latest add table
npx shadcn@latest add tabs
npx shadcn@latest add collapsible

# Actions
npx shadcn@latest add button
npx shadcn@latest add command       # Search/filter
```

### components.json Configuration

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "app/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "iconLibrary": "lucide"
}
```

---

## 4. Page-by-Page Component Breakdown

### 4.1 Homepage (`/`)

```tsx
// app/(public)/page.tsx
// Server Component - SEO optimised

import { HeroBanner } from '@/components/layout/HeroBanner'
import { FeatureStrip } from '@/components/common/FeatureStrip'
import { CategoryGrid } from '@/components/products/CategoryGrid'
import { TestimonialSection } from '@/components/common/TestimonialSection'
import { TrustBadges } from '@/components/common/TrustBadges'

export const metadata = {
  title: 'Scaffolding Hire — Fast, Reliable, Professional',
  description: 'Book scaffolding for your construction project. Flexible hire periods, professional delivery.',
}

export default async function HomePage() {
  const categories = await getProductCategories() // server-side fetch
  return (
    <main>
      <HeroBanner />
      <FeatureStrip />
      <CategoryGrid categories={categories} />
      <TestimonialSection />
      <TrustBadges />
    </main>
  )
}
```

### 4.2 Product Catalogue (`/products`)

```tsx
// Uses React Server Components for initial data
// Client-side filtering with useSearchParams + router.push

'use server'
import { Suspense } from 'react'
import { ProductGrid } from '@/components/products/ProductGrid'
import { ProductFilters } from '@/components/products/ProductFilters'

interface SearchParams {
  category?: string
  minPrice?: string
  maxPrice?: string
  startDate?: string
  endDate?: string
  sort?: string
  page?: string
}

export default async function ProductsPage({
  searchParams
}: {
  searchParams: SearchParams
}) {
  const products = await getProducts(searchParams)
  return (
    <div className="container mx-auto flex gap-8 py-8">
      <aside className="w-64 shrink-0">
        <ProductFilters />
      </aside>
      <main className="flex-1">
        <Suspense fallback={<ProductGridSkeleton />}>
          <ProductGrid products={products} />
        </Suspense>
      </main>
    </div>
  )
}
```

### 4.3 Checkout Flow

```tsx
// Checkout uses a multi-step wizard pattern
// State persisted in Zustand store (cart) + URL params (step)

// Step 1: Cart Review
// Step 2: Customer Details + Stripe Payment Element
// Step 3: Confirmation

// StripePaymentForm.tsx — Client Component
'use client'
import { loadStripe } from '@stripe/stripe-js'
import { Elements, PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js'

const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!)

export function StripePaymentForm({ clientSecret }: { clientSecret: string }) {
  return (
    <Elements stripe={stripePromise} options={{ clientSecret }}>
      <CheckoutForm />
    </Elements>
  )
}
```

---

## 5. State Management Strategy

| State Type | Tool | Examples |
|---|---|---|
| **Server state** | TanStack Query | Products list, order details, availability |
| **Client/UI state** | Zustand | Cart items, UI modals, sidebar open |
| **Form state** | React Hook Form + Zod | All forms |
| **URL state** | `useSearchParams` | Filters, pagination, sort |
| **Auth state** | NextAuth `useSession` | Current user |

### Cart Store (Zustand)

```typescript
// stores/cart.store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface CartItem {
  productId: string
  productName: string
  quantity: number
  startDate: Date
  endDate: Date
  pricePerDay: number
  totalDays: number
  lineTotal: number
}

interface CartStore {
  items: CartItem[]
  deliveryType: 'collection' | 'delivery'
  deliveryAddress?: string
  addItem: (item: CartItem) => void
  removeItem: (productId: string) => void
  updateQuantity: (productId: string, quantity: number) => void
  clearCart: () => void
  subtotal: () => number
  depositAmount: () => number
}

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      deliveryType: 'delivery',
      addItem: (item) => set((state) => ({
        items: [...state.items.filter(i => i.productId !== item.productId), item]
      })),
      removeItem: (productId) => set((state) => ({
        items: state.items.filter(i => i.productId !== productId)
      })),
      updateQuantity: (productId, quantity) => set((state) => ({
        items: state.items.map(i => i.productId === productId ? { ...i, quantity } : i)
      })),
      clearCart: () => set({ items: [] }),
      subtotal: () => get().items.reduce((sum, i) => sum + i.lineTotal, 0),
      depositAmount: () => Math.max(get().subtotal() * 0.3, 100),
    }),
    { name: 'cart-storage' }
  )
)
```

---

## 6. Authentication (NextAuth.js v5)

```typescript
// lib/auth.ts
import NextAuth from 'next-auth'
import { PrismaAdapter } from '@auth/prisma-adapter'
import Google from 'next-auth/providers/google'
import Credentials from 'next-auth/providers/credentials'
import { prisma } from '@/lib/db'
import bcrypt from 'bcryptjs'

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  providers: [
    Google,
    Credentials({
      credentials: {
        email: { type: 'email' },
        password: { type: 'password' },
      },
      async authorize(credentials) {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email as string }
        })
        if (!user || !user.password) return null
        const valid = await bcrypt.compare(credentials.password as string, user.password)
        return valid ? user : null
      }
    })
  ],
  callbacks: {
    session({ session, user }) {
      session.user.id = user.id
      session.user.role = user.role
      return session
    }
  }
})
```

### Middleware (Route Protection)

```typescript
// middleware.ts
import { auth } from '@/lib/auth'

export default auth((req) => {
  const { pathname } = req.nextUrl
  const session = req.auth

  if (pathname.startsWith('/dashboard') && !session) {
    return Response.redirect(new URL('/login', req.url))
  }

  if (pathname.startsWith('/admin')) {
    if (!session || session.user.role !== 'ADMIN') {
      return Response.redirect(new URL('/login', req.url))
    }
  }
})

export const config = {
  matcher: ['/dashboard/:path*', '/admin/:path*', '/checkout/:path*'],
}
```

---

## 7. Form Patterns (React Hook Form + Zod)

```typescript
// lib/validations/booking.schema.ts
import { z } from 'zod'

export const bookingFormSchema = z.object({
  productId: z.string().uuid(),
  quantity: z.number().int().min(1).max(50),
  startDate: z.date().min(new Date()),
  endDate: z.date(),
  deliveryType: z.enum(['collection', 'delivery']),
  deliveryAddress: z.string().optional(),
  notes: z.string().max(500).optional(),
}).refine(data => data.endDate > data.startDate, {
  message: 'End date must be after start date',
  path: ['endDate'],
})

export type BookingFormData = z.infer<typeof bookingFormSchema>
```

```tsx
// Example form usage with Shadcn Form
'use client'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { bookingFormSchema, BookingFormData } from '@/lib/validations/booking.schema'

export function BookingForm() {
  const form = useForm<BookingFormData>({
    resolver: zodResolver(bookingFormSchema),
    defaultValues: { quantity: 1, deliveryType: 'delivery' }
  })

  async function onSubmit(data: BookingFormData) {
    // Call server action or API
    await createBookingAction(data)
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="quantity"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Quantity</FormLabel>
              <FormControl>
                <Input type="number" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? 'Booking...' : 'Book Now'}
        </Button>
      </form>
    </Form>
  )
}
```

---

## 8. Error Handling

```tsx
// app/error.tsx — Global error boundary
'use client'
import { Button } from '@/components/ui/button'

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div className="flex flex-col items-center justify-center min-h-[400px] gap-4">
      <h2 className="text-2xl font-bold">Something went wrong</h2>
      <p className="text-muted-foreground">{error.message}</p>
      <Button onClick={reset}>Try again</Button>
    </div>
  )
}
```

---

## 9. Performance Optimisations

### Image Optimisation
```tsx
import Image from 'next/image'

<Image
  src={product.imageUrl}
  alt={product.name}
  width={600}
  height={400}
  priority={isAboveFold}  // LCP images
  placeholder="blur"
  blurDataURL={product.blurDataURL}
  className="rounded-lg object-cover"
/>
```

### Data Fetching Patterns
```tsx
// Parallel data fetching in Server Components
const [products, categories] = await Promise.all([
  getProducts(params),
  getCategories(),
])

// Streaming with Suspense
<Suspense fallback={<ProductGridSkeleton />}>
  <ProductGrid products={products} />
</Suspense>
```

### Caching Strategy
```tsx
// Revalidation tags
export async function getProduct(slug: string) {
  return await fetch(`/api/products/${slug}`, {
    next: { revalidate: 3600, tags: [`product-${slug}`] }
  })
}

// On-demand revalidation after update
import { revalidateTag } from 'next/cache'
revalidateTag(`product-${slug}`)
```

---

## 10. Environment Variables

```bash
# .env.local

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/scaffolding_hire

# Auth
AUTH_SECRET=your-auth-secret-32-chars-min
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email (Resend)
RESEND_API_KEY=re_...
EMAIL_FROM=noreply@scaffoldinghire.com.au

# Storage
BLOB_READ_WRITE_TOKEN=vercel_blob_...

# Monitoring
NEXT_PUBLIC_SENTRY_DSN=
SENTRY_AUTH_TOKEN=
```

---

## 11. Accessibility Standards

- All interactive elements have descriptive `aria-label` attributes
- Focus management on modal open/close
- Keyboard navigation for calendar, dropdown, table
- Color contrast ratio minimum 4.5:1 for text
- `role` attributes on custom interactive elements
- Loading states announced via `aria-live="polite"`
- Error messages linked to inputs via `aria-describedby`

---

## 12. Testing Strategy

```bash
# Unit & Integration
npx vitest                        # Component unit tests
npx vitest --coverage             # Coverage report

# E2E
npx playwright test               # Full user flows
npx playwright test --ui          # Visual test runner
```

**Coverage Targets:**
- Unit tests: 80% coverage on utility functions and hooks
- Integration: All API routes tested with MSW
- E2E: Critical paths (booking flow, checkout, payment)
