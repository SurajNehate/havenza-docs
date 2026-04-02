# Prompt 2: Angular Frontend (Deploy on Netlify)

> Copy-paste the entire prompt below into your AI coding assistant to generate the frontend project.

---

## THE PROMPT

```
Generate a production-ready POC e-commerce frontend using Angular 17+ (standalone components).
The app will be deployed on Netlify as a static SPA.
The backend API is a Spring Boot app hosted on Render at a configurable BASE_URL.

This project has TWO portals:
  1. Client Portal — customer-facing storefront
  2. Admin Portal — admin dashboard (accessed via /admin route)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH STACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Angular 17+ (standalone components, signals where appropriate)
- Angular Material (for UI components, theming, icons)
- Angular Router (lazy-loaded routes)
- Angular HttpClient + Interceptors
- RxJS
- SCSS for styles
- Chart.js or ngx-charts (for admin dashboard charts)
- Cloudinary (client-side unsigned upload via REST API — no SDK needed)
- Node 18+

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROJECT STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
src/app/
├── core/
│   ├── interceptors/        # AuthInterceptor (attach JWT), ErrorInterceptor
│   ├── guards/              # AuthGuard, AdminGuard
│   ├── services/            # AuthService, StorageService, CloudinaryService
│   ├── models/              # All TypeScript interfaces/types (User, Product, Cart, Order, etc.)
│   └── constants.ts         # API endpoints as constants
│
├── shared/
│   ├── components/          # HeaderComponent, FooterComponent, LoadingSpinnerComponent,
│   │                        # ConfirmDialogComponent, StarRatingComponent, PaginatorComponent,
│   │                        # ImageUploadComponent (reusable Cloudinary uploader)
│   ├── pipes/               # CurrencyInrPipe, TruncatePipe, TimeAgoPipe
│   └── directives/          # ClickOutsideDirective
│
├── features/
│   ├── auth/
│   │   ├── login/           # LoginComponent (email + password form)
│   │   ├── register/        # RegisterComponent (name, email, phone, password)
│   │   └── auth.routes.ts
│   │
│   ├── home/
│   │   └── HomeComponent    # Hero banner carousel, featured products, categories grid
│   │
│   ├── products/
│   │   ├── product-list/    # ProductListComponent (grid/list toggle, search bar, category filter sidebar,
│   │   │                    #   price range filter, sort dropdown, pagination)
│   │   ├── product-card/    # ProductCardComponent (thumbnail, name, price, rating stars, wishlist icon)
│   │   ├── product-detail/  # ProductDetailComponent (image gallery, variant selector, add-to-cart,
│   │   │                    #   reviews section, related products)
│   │   └── products.routes.ts
│   │
│   ├── cart/
│   │   ├── cart-page/       # CartPageComponent (item list, quantity +/-, remove, coupon input, price summary)
│   │   ├── cart-item/       # CartItemComponent
│   │   └── cart.routes.ts
│   │
│   ├── checkout/
│   │   ├── checkout-page/   # CheckoutPageComponent (address form, payment method select [UPI/Card/COD],
│   │   │                    #   order summary, place order button)
│   │   └── checkout.routes.ts
│   │
│   ├── orders/
│   │   ├── order-list/      # OrderListComponent (order cards with status badge, date, total)
│   │   ├── order-detail/    # OrderDetailComponent (items, status timeline, cancel/return button)
│   │   └── orders.routes.ts
│   │
│   ├── wishlist/
│   │   ├── wishlist-page/   # WishlistPageComponent (product cards with "move to cart" button)
│   │   └── wishlist.routes.ts
│   │
│   ├── profile/
│   │   ├── profile-page/    # ProfilePageComponent (view/edit name, email, phone, avatar)
│   │   └── profile.routes.ts
│   │
│   └── admin/
│       ├── dashboard/       # AdminDashboardComponent (stat cards: orders, revenue, users, products;
│       │                    #   sales chart, recent orders table, orders-by-status pie chart)
│       ├── products/        # AdminProductListComponent (table with search, create/edit dialog/page)
│       │                    # AdminProductFormComponent (name, category, price, variants, images)
│       ├── orders/          # AdminOrderListComponent (table with status filter, update status dropdown)
│       │                    # AdminOrderDetailComponent
│       ├── users/           # AdminUserListComponent (table, role toggle)
│       ├── coupons/         # AdminCouponListComponent, AdminCouponFormComponent
│       ├── reviews/         # AdminReviewListComponent (approve/reject buttons)
│       ├── banners/         # AdminBannerListComponent, AdminBannerFormComponent
│       ├── inventory/       # AdminInventoryComponent (low-stock table, adjust stock dialog)
│       ├── admin-layout/    # AdminLayoutComponent (sidenav + toolbar + router-outlet)
│       └── admin.routes.ts
│
├── layouts/
│   ├── client-layout/       # ClientLayoutComponent (header + router-outlet + footer)
│   └── admin-layout/        # Reuses admin-layout above
│
└── app.routes.ts             # Top-level routes combining all feature routes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ROUTING STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
/                        → HomeComponent (ClientLayout)
/login                   → LoginComponent
/register                → RegisterComponent
/products                → ProductListComponent (ClientLayout)
/products/:slug          → ProductDetailComponent (ClientLayout)
/cart                    → CartPageComponent (ClientLayout, AuthGuard)
/checkout                → CheckoutPageComponent (ClientLayout, AuthGuard)
/orders                  → OrderListComponent (ClientLayout, AuthGuard)
/orders/:id              → OrderDetailComponent (ClientLayout, AuthGuard)
/wishlist                → WishlistPageComponent (ClientLayout, AuthGuard)
/profile                 → ProfilePageComponent (ClientLayout, AuthGuard)

/admin                   → AdminDashboardComponent (AdminLayout, AdminGuard)
/admin/products          → AdminProductListComponent (AdminLayout, AdminGuard)
/admin/orders            → AdminOrderListComponent (AdminLayout, AdminGuard)
/admin/orders/:id        → AdminOrderDetailComponent (AdminLayout, AdminGuard)
/admin/users             → AdminUserListComponent (AdminLayout, AdminGuard)
/admin/coupons           → AdminCouponListComponent (AdminLayout, AdminGuard)
/admin/reviews           → AdminReviewListComponent (AdminLayout, AdminGuard)
/admin/banners           → AdminBannerListComponent (AdminLayout, AdminGuard)
/admin/inventory         → AdminInventoryComponent (AdminLayout, AdminGuard)

All feature routes should be LAZY-LOADED using loadChildren/loadComponent.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CORE SERVICES (src/app/core/services/)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- AuthService: login(), register(), logout(), getMe(), updateProfile(), isLoggedIn(), isAdmin(), currentUser$ signal/observable
- ProductService: getProducts(params), getProductBySlug(slug), getCategories()
- CartService: getCart(), addItem(), updateItem(), removeItem(), clearCart(), cartItemCount$ signal
- OrderService: placeOrder(), getOrders(), getOrderById(), cancelOrder()
- PaymentService: processPayment(), getPaymentStatus()
- ReviewService: getReviews(productId), addReview()
- WishlistService: getWishlist(), addToWishlist(), removeFromWishlist(), isWishlisted() 
- CouponService: validateCoupon()
- BannerService: getBanners()
- AdminService: getDashboardStats(), admin CRUD for products/orders/users/coupons/reviews/banners/inventory
- CloudinaryService: uploadImage(file: File): Observable<string>
    Uploads image directly to Cloudinary via HTTP POST to:
    https://api.cloudinary.com/v1_1/{cloud_name}/image/upload
    with FormData: { file, upload_preset }
    Returns the secure_url string from Cloudinary's response.
- NotificationService: in-app toast notifications using MatSnackBar

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MODELS / INTERFACES (src/app/core/models/)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Define TypeScript interfaces matching the backend DTOs:
User, LoginRequest, RegisterRequest, AuthResponse
Product, ProductDetail, ProductVariant, ProductImage, Category
Cart, CartItem, AddToCartRequest
Order, OrderItem, PlaceOrderRequest, OrderStatus enum
Payment, PaymentStatus enum, PaymentMethod enum
Review, CreateReviewRequest
WishlistItem
Coupon, ValidateCouponRequest
Banner
DashboardStats
ApiResponse<T>, PagedResponse<T>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
UI / DESIGN REQUIREMENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Use Angular Material with a CUSTOM THEME:
   - Primary: Deep Indigo (#3F51B5)
   - Accent: Amber (#FFC107)
   - Warn: Red (#F44336)
   - Use both light and dark theme (toggle button in header)
2. Client header: Logo, search bar, nav links (Home, Products), icons (wishlist, cart with badge, user menu)
3. Admin sidenav: Material sidenav with icons for each section (Dashboard, Products, Orders, Users, Coupons, Reviews, Banners, Inventory)
4. Responsive: Mobile-first. Product grid should be 1 col mobile, 2 col tablet, 3-4 col desktop.
5. Loading states: Show skeleton loaders or mat-progress-bar during API calls.
6. Error states: Show friendly error messages with retry buttons.
7. Toast notifications: MatSnackBar for success/error actions.
8. Smooth page transitions using Angular animations.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AUTH IMPLEMENTATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Store JWT in localStorage
- AuthInterceptor: Attach `Authorization: Bearer <token>` to all API requests
- ErrorInterceptor: On 401 response, clear token and redirect to /login
- AuthGuard: Redirect to /login if not authenticated
- AdminGuard: Redirect to / if user role is not ADMIN
- On app init, call /auth/me to restore session if token exists

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ENVIRONMENT CONFIG
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
environment.ts:
  apiUrl: 'http://localhost:8080/api/v1'
  cloudinary: {
    cloudName: 'YOUR_CLOUD_NAME',       // from Cloudinary dashboard
    uploadPreset: 'YOUR_UPLOAD_PRESET'  // create unsigned preset in Cloudinary Settings → Upload
  }

environment.prod.ts:
  apiUrl: 'https://your-render-app.onrender.com/api/v1'    // placeholder, user will update
  cloudinary: {
    cloudName: 'YOUR_CLOUD_NAME',
    uploadPreset: 'YOUR_UPLOAD_PRESET'
  }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CLOUDINARY IMAGE UPLOAD INTEGRATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Images are uploaded directly from the Angular app to Cloudinary (no backend involved).
The backend only stores and returns Cloudinary URL strings.

Flow:
1. User picks a file in ImageUploadComponent (drag-and-drop or file picker)
2. Angular POSTs the file to: https://api.cloudinary.com/v1_1/{cloudName}/image/upload
   with FormData: { file: selectedFile, upload_preset: uploadPreset }
3. Cloudinary responds with { secure_url: "https://res.cloudinary.com/..." }
4. The component emits the secure_url via @Output()
5. The parent form (e.g., AdminProductForm) captures the URL and includes it
   in the product data sent to the Spring Boot API

ImageUploadComponent (shared/components/image-upload/):
- Input: optional existing imageUrl for edit mode (shows preview)
- Drag-and-drop zone + file picker button
- Shows upload progress bar (mat-progress-bar)
- Shows image preview after upload
- @Output() imageUploaded = new EventEmitter<string>()  // emits Cloudinary URL
- Used in: AdminProductFormComponent (for thumbnail + product images),
  AdminBannerFormComponent (for banner image), ProfilePageComponent (for avatar)

CloudinaryService (core/services/cloudinary.service.ts):
- Inject HttpClient (do NOT attach the AuthInterceptor for Cloudinary calls;
  use HttpBackend to bypass interceptors, since Cloudinary doesn't need JWT)
- uploadImage(file: File): Observable<string> that returns secure_url

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NETLIFY DEPLOYMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Generate a `netlify.toml`:
    [build]
      command = "npm run build"
      publish = "dist/havenza-frontend/browser"
    [[redirects]]
      from = "/*"
      to = "/index.html"
      status = 200
- Also add a `src/_redirects` file:  /*  /index.html  200

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMPONENT BEHAVIOR DETAILS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Home Page
- Banner carousel (auto-scroll, from /banners API)
- "Shop by Category" grid (from /categories API)
- "Featured Products" horizontal scroll (first 8 products)
- "New Arrivals" section (newest 8 products)

### Product List Page
- Left sidebar: category filter checkboxes, price range slider
- Top bar: search input (debounced 300ms), sort dropdown, grid/list view toggle
- Paginated product grid with ProductCards
- Each ProductCard: image, name, price (show variant price range if multiple), star rating, heart icon for wishlist

### Product Detail Page
- Image gallery with thumbnails
- Variant selector (e.g., color/size buttons)
- Price updates based on selected variant
- Quantity selector + "Add to Cart" button
- Tabs: Description | Reviews
- Reviews tab: list with star ratings + add review form (if logged in)
- "Related Products" carousel at bottom

### Cart Page
- Table/list of items: image, name, variant, unit price, quantity stepper, subtotal, remove icon
- Coupon code input + Apply button (shows discount if valid)
- Price summary: Subtotal, Discount, Total
- "Proceed to Checkout" button

### Checkout Page
- Shipping address form (full name, phone, address, city, state, pincode)
- Payment method radio: UPI / Credit-Debit Card / Cash on Delivery
- Order summary (read-only from cart)
- "Place Order" → calls API → on success navigate to /orders/:id

### Order List
- Cards showing: order ID, date, item count, total, status badge (color-coded)
- Click → navigate to detail

### Order Detail
- Status timeline (stepper showing PLACED → CONFIRMED → SHIPPED → DELIVERED)
- Item list
- "Cancel Order" button (only if status is PLACED or CONFIRMED)

### Admin Dashboard
- 4 stat cards: Total Orders, Revenue (₹), Active Users, Products
- Line/bar chart: Sales over last 7 days
- Pie chart: Orders by status
- Recent orders table (last 5)

### Admin Product Management
- Table with columns: Image, Name, Category, Price, Stock, Status, Actions
- "Add Product" button → opens form (dialog or separate page)
- Product form: name, slug (auto-gen), description (textarea), category (select), base price, 
  variants (dynamic form array: name, sku, price, stock, attributes),
  ImageUploadComponent for thumbnail, multiple ImageUploadComponents for product gallery images
  (each uploads to Cloudinary and stores the returned URL)
- Edit/Delete actions per row

### Admin Order Management
- Table: Order ID, Customer, Date, Total, Status, Actions
- Filter by status
- Click row → detail view with "Update Status" dropdown

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUTPUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Generate ALL files with complete, working code. No placeholders, no TODOs.
The project must run with `ng serve` out of the box and display all pages
with mock-friendly empty states (no crash if backend is not running).
Include proper Angular Material module imports in each standalone component.
```

---
