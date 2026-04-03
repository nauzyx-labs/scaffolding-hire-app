# Wireframe Document
# Scaffolding Hire Service Platform
# Google Stitch Compatible Format

**Version:** 1.0.0  
**Date:** 2026-04-03  
**Format:** Annotated wireframe descriptions optimised for Google Stitch AI generation

---

> **Google Stitch Instructions:** Each screen below is described with layout, components, content hierarchy, and interaction notes. Use these descriptions as prompts for Stitch screen generation. Each `## Screen` section = one Stitch screen.

---

## Screen 01: Homepage (Public)

**Device:** Desktop + Mobile responsive  
**Route:** `/`  
**Stitch Prompt:**
> Clean modern homepage for a scaffolding hire company. White background with a bold navy blue and orange accent brand color. Top navigation bar with logo left, nav links center (Products, How It Works, About, Contact), and Login/Get Quote buttons right. Hero section with large full-width background image of scaffolding on a building, with headline text "Professional Scaffolding Hire — Delivered to Your Site" and a prominent orange CTA button "Get a Quote Now". Below hero: 3-column feature highlights (icons + text) for Fast Delivery, Flexible Hire Periods, Expert Support. Below that: Product category cards in a 3-column grid showing Tube & Fitting, Frame Scaffolding, Mobile Towers. Footer with links and contact info.

**Components:**
- `Navbar`: Logo | Nav Links | Auth Buttons
- `HeroBanner`: Background image, Headline H1, Subheadline, CTA Button
- `FeatureStrip`: 3x icons + short text  
- `CategoryGrid`: 3x product category cards with image + name + CTA
- `TrustBadges`: Logos of certifications
- `Footer`: Links, contact, social

**Interactions:**
- CTA "Get a Quote Now" → `/products`
- Nav: Products → `/products`, Login → `/login`

---

## Screen 02: Products Catalogue

**Device:** Desktop + Mobile  
**Route:** `/products`  
**Stitch Prompt:**
> Products catalogue page for scaffolding hire. Left sidebar with filter panel: Category checkboxes (Tube & Fitting, Frame, Mobile Tower, Accessories), Price range slider, Availability date picker (start date + end date). Right main area shows product cards in a 3-column grid. Each card has: product image top, product name bold, short description, price per day badge in orange, minimum hire period label, and a blue "Book Now" button. Top of main area has a results count, sort dropdown (Price Low-High, Most Popular), and a search bar. Pagination at bottom.

**Components:**
- `FilterSidebar`: Category checkboxes, price range, date range picker
- `SearchBar`: Text input with magnifier icon
- `SortDropdown`: Select control
- `ProductCard`: Image, name, description, price badge, book button
- `Pagination`: Page numbers + prev/next

**Interactions:**
- Filter changes → rerenders product grid (no page reload)
- "Book Now" on card → `/products/[slug]`

---

## Screen 03: Product Detail Page

**Device:** Desktop + Mobile  
**Route:** `/products/[slug]`  
**Stitch Prompt:**
> Product detail page for scaffolding hire. Left column 60%: Large product image gallery with thumbnail strip below. Right column 40%: Product name as H1, star rating + review count, price per day and price per week in bold, description paragraph, specification table (dimensions, weight, load capacity, material). Below specs: Availability calendar widget showing booked dates in red and available in green. Quantity selector with plus/minus buttons. Hire date range picker (start and end date). Estimated total price calculator that updates live. Large orange "Add to Cart" button. Breadcrumb at top. Similar Products row at bottom.

**Components:**
- `ImageGallery`: Main image + thumbnail strip
- `ProductInfo`: Name (H1), rating, price tiers
- `SpecTable`: Key-value rows
- `AvailabilityCalendar`: Interactive calendar with color-coded dates
- `QuantitySelector`: Inc/dec numeric input
- `DateRangePicker`: Start + end date
- `PriceCalculator`: Live updating total
- `AddToCartButton`: Primary CTA
- `RelatedProducts`: Horizontal scroll row

**Interactions:**
- Date/Quantity changes → price updates live
- "Add to Cart" → opens cart drawer or → `/checkout`

---

## Screen 04: Cart / Checkout Step 1 – Review Cart

**Device:** Desktop  
**Route:** `/checkout`  
**Stitch Prompt:**
> Two-column checkout page. Left column 65%: Cart item list with product thumbnail, name, hire dates, quantity, unit price, line total, and remove button for each item. Delivery type selector: two cards side-by-side: "Depot Collection (Free)" and "Delivery to Site ($75)" with radio selection. Order notes text area. Right column 35%: Order summary card with white background and subtle shadow. Shows subtotal, delivery fee, deposit amount (30%), total today (deposit), and full amount. A prominent orange "Proceed to Payment" button. Trust badges below (SSL Secure, Stripe Powered).

**Components:**
- `CartItemRow`: Thumbnail, name, dates, qty, price, remove
- `DeliverySelector`: Radio cards
- `OrderNotes`: Textarea
- `OrderSummaryCard`: Price breakdown, deposit callout, CTA

**Interactions:**
- Remove item → cart updates
- "Proceed to Payment" → `/checkout/payment`

---

## Screen 05: Checkout Step 2 – Payment

**Device:** Desktop  
**Route:** `/checkout/payment`  
**Stitch Prompt:**
> Payment checkout screen. Left: Customer details form (First Name, Last Name, Email, Phone, Delivery Address fields). Below form: Card payment section powered by Stripe Elements showing card number, expiry, CVC fields inside a clean bordered box with Stripe logo. Right: Order summary card (same as Step 1 but condensed). A prominent orange "Pay Deposit $___" button at bottom. Breadcrumb steps at top showing: 1. Cart → 2. Details → 3. Payment → 4. Confirmation. Current step 3 highlighted.

**Components:**
- `ProgressSteps`: 4-step breadcrumb
- `CustomerForm`: Personal detail fields
- `StripePaymentElement`: Card fields (Stripe embedded)
- `OrderSummaryCard`: Condensed summary
- `PayButton`: Primary CTA with deposit amount

**Interactions:**
- Form validation on submit
- Stripe handles card tokenisation
- Success → `/checkout/confirmation`

---

## Screen 06: Order Confirmation

**Device:** Desktop + Mobile  
**Route:** `/checkout/confirmation`  
**Stitch Prompt:**
> Order confirmation page with a large green checkmark icon at top center. Order reference number displayed prominently. "Thank You, [Customer Name]!" headline. Two info boxes side by side: Order Details (hire dates, equipment, quantity) and Delivery Details (address, scheduled date). A "What Happens Next" timeline with 3 steps: 1 We confirm your order, 2 Balance payment due 72hrs before delivery, 3 Equipment delivered to site. Two action buttons: "View My Orders" and "Download Receipt". Friendly email reminder notice at bottom.

**Components:**
- `SuccessIcon`: Green checkmark animated
- `OrderReference`: Bold order number
- `OrderInfoGrid`: 2-column details cards
- `NextStepsTimeline`: Vertical 3-step process
- `ActionButtons`: View Orders + Download Receipt

---

## Screen 07: Customer Dashboard – My Orders

**Device:** Desktop  
**Route:** `/dashboard/orders`  
**Stitch Prompt:**
> Customer account dashboard. Left sidebar navigation with: My Orders (active), My Profile, Saved Addresses, Notifications, Help. Main area shows an order list table with columns: Order #, Equipment, Hire Period, Status, Total, Actions. Status is shown as colored badges (green=Active, blue=Confirmed, orange=Deposit Paid, grey=Completed, red=Cancelled). Actions column has "View Details" link. At top: filter tabs: All, Active, Upcoming, Completed, Cancelled. Empty state illustration if no orders.

**Components:**
- `DashboardSidebar`: Account nav links
- `OrderFilterTabs`: Tab navigation
- `OrderTable`: Data table with status badges and action links
- `EmptyState`: Illustration + message when no orders

---

## Screen 08: FIFO Queue Status Page

**Device:** Desktop + Mobile  
**Route:** `/dashboard/queue`  
**Stitch Prompt:**
> Queue status page for a customer waiting for equipment. Top section: Info banner in amber/yellow showing "You are in the waitlist queue for [Product Name]". Below: Large queue position number displayed prominently "Your Position: #3". Estimated wait note. Timeline showing queue history: when they joined, when they'll be notified. Below: Waitlisted Item card with product image, name, quantity, desired dates. Two buttons: "Keep My Spot" and "Leave Queue". Smaller text: queue rules explanation.

**Components:**
- `QueueInfoBanner`: Amber alert with position
- `QueuePositionBadge`: Large number display
- `WaitlistItemCard`: Product info
- `QueueActions`: Keep/Leave buttons

---

## Screen 09: Admin Dashboard – Overview

**Device:** Desktop Only  
**Route:** `/admin`  
**Stitch Prompt:**
> Admin dashboard overview. Dark navy sidebar with admin navigation: Dashboard, Orders, Inventory, Customers, Payments, Reports, Settings. Main content area: Top row 4 KPI cards: Total Orders Today, Revenue Today, Active Hires, Items Out of Stock. Each card has icon, number, and trend indicator. Below: Two columns: Left is a Recent Orders table showing last 10 orders with status badges. Right is a Revenue Line Chart (last 30 days). Bottom: Low Stock Alerts list and Upcoming Deliveries today list.

**Components:**
- `AdminSidebar`: Dark nav with icons
- `KPICard` x4: Icon + metric + trend
- `RecentOrdersTable`: Mini order list
- `RevenueChart`: Line chart (30 days)
- `AlertList`: Low stock items
- `UpcomingDeliveries`: Today's dispatches

---

## Screen 10: Admin – Order Management

**Device:** Desktop Only  
**Route:** `/admin/orders`  
**Stitch Prompt:**
> Admin order management page. Full-width table listing all orders. Columns: Order #, Customer Name, Product(s), Hire Dates, Status, Deposit, Balance, Total, Created At, Actions. Status column shows colored pill badges. Actions column: "View", "Update Status", "Refund". Top toolbar: search input, status filter dropdown, date range filter, export CSV button. Pagination at bottom. Clicking a row expands inline detail panel showing full order info, customer address, payment history, and admin action buttons: Confirm, Dispatch, Mark Delivered, Mark Returned, Cancel.

**Components:**
- `OrdersTable`: Full data table with sortable columns
- `OrderFiltersBar`: Search, status, date, export
- `InlineDetailPanel`: Expandable row details
- `AdminActionButtons`: Confirm, Dispatch, etc.
- `Pagination`

---

## Screen 11: Admin – Inventory Management

**Device:** Desktop Only  
**Route:** `/admin/inventory`  
**Stitch Prompt:**
> Admin inventory management page. Grid of product cards, each showing: product image, name, SKU code, total stock quantity, available units (green), on-hire units (blue), damaged units (red). "Edit" and "Manage Stock" buttons on each card. Top toolbar: Add New Product button (primary orange), search bar, category filter. Clicking "Add New Product" opens a right-side drawer with a form: product name, SKU, category, description, images upload, specifications key-value pairs, pricing (day/week/month rates), stock quantity, minimum hire period.

**Components:**
- `ProductInventoryCard`: Stock breakdown by status
- `AddProductButton`: Opens form drawer
- `ProductFormDrawer`: Full product create/edit form
- `ImageUploader`: Drag-drop image upload

---

## Screen 12: Admin – Financial Reports

**Device:** Desktop Only  
**Route:** `/admin/reports`  
**Stitch Prompt:**
> Admin financial reports page. Top: Date range selector (preset: Today, 7 Days, 30 Days, Custom). Three summary tiles: Total Revenue, Total Refunds, Net Revenue. Below: Two charts side by side: Revenue bar chart by day, and Payment Status pie chart (Completed, Pending, Failed). Below charts: Full payment transactions table with columns: Transaction ID, Customer, Order #, Amount, Status, Gateway Reference, Date. Export to CSV and Export to PDF buttons.

**Components:**
- `DateRangeSelector`: Preset + custom
- `RevenueTiles` x3: Summary metrics
- `RevenueBarChart`: Daily revenue
- `PaymentStatusPie`: Donut chart
- `TransactionTable`: Filterable data table
- `ExportButtons`: CSV + PDF

---

## Design System Tokens for Google Stitch

### Colors
```
Primary:    #003366  (Navy Blue)
Accent:     #FF6B00  (Orange)
Success:    #22C55E  (Green)
Warning:    #F59E0B  (Amber)
Danger:     #EF4444  (Red)
Background: #F8FAFC  (Light Grey)
Surface:    #FFFFFF  (White)
Text:       #1E293B  (Dark Slate)
Muted:      #64748B  (Slate 500)
Border:     #E2E8F0  (Slate 200)
```

### Typography
```
Font Family: Inter (Google Fonts)
H1: 48px / 700 weight
H2: 36px / 700 weight
H3: 24px / 600 weight
H4: 20px / 600 weight
Body: 16px / 400 weight
Small: 14px / 400 weight
Caption: 12px / 400 weight
```

### Spacing
```
Base unit: 4px
xs:  4px
sm:  8px
md:  16px
lg:  24px
xl:  32px
2xl: 48px
3xl: 64px
```

### Border Radius
```
sm:  4px
md:  8px
lg:  12px
xl:  16px
full: 9999px
```

### Shadows
```
card:    0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06)
modal:   0 20px 60px rgba(0,0,0,0.2)
action:  0 4px 14px rgba(255,107,0,0.3)
```
