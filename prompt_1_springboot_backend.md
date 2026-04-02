# Prompt 1: Spring Boot Backend (Deploy on Render + Neon PostgreSQL)

> Copy-paste the entire prompt below into your AI coding assistant to generate the backend project.

---

## THE PROMPT

```
Generate a production-ready POC e-commerce backend using Spring Boot 3 + Java 17.
The app will be deployed on Render (as a Docker web service) connected to a Neon PostgreSQL database.

Keep it as a MONOLITHIC Spring Boot app (not microservices) since this is a POC,
but organize code into clean domain packages that mirror a microservice boundary
so it can be split later.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH STACK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Java 17, Spring Boot 3.2+
- Spring Data JPA (Hibernate)
- Spring Security + JWT (jjwt library)
- PostgreSQL (Neon-compatible, standard JDBC)
- Redis (Spring Data Redis) for session/cache — optional, stub it if not available
- Springdoc OpenAPI (Swagger UI) for API docs
- Lombok
- Maven
- Docker (Dockerfile + docker-compose.yml for local dev)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROJECT STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
com.havenza.ecommerce
├── config/            # SecurityConfig, CorsConfig, RedisConfig, SwaggerConfig
├── common/            # GlobalExceptionHandler, ApiResponse<T>, PagedResponse<T>, constants
├── auth/              # AuthController, AuthService, JwtUtil, UserEntity, UserRepo, DTOs, Role enum
├── product/           # ProductController, ProductService, ProductEntity, CategoryEntity, VariantEntity, Repos, DTOs
├── cart/              # CartController, CartService, CartEntity, CartItemEntity, Repos, DTOs
├── order/             # OrderController, OrderService, OrderEntity, OrderItemEntity, OrderStatus enum, Repos, DTOs
├── payment/           # PaymentController, PaymentService, PaymentEntity, PaymentStatus/PaymentMethod enums, DTOs
├── inventory/         # InventoryService, InventoryEntity, Repo (no separate controller—called internally by product/order)
├── review/            # ReviewController, ReviewService, ReviewEntity, Repo, DTOs
├── wishlist/          # WishlistController, WishlistService, WishlistEntity, Repo, DTOs
├── coupon/            # CouponController, CouponService, CouponEntity, Repo, DTOs
├── notification/      # NotificationService (stub — logs to console, email/SMS ready interface)
├── admin/             # AdminController (dashboard stats endpoint), AdminService
└── banner/            # BannerController, BannerService, BannerEntity, Repo, DTOs

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DATABASE SCHEMA (PostgreSQL)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Generate JPA entities with proper relationships. Also generate a schema.sql file.

NOTE ON IMAGES: All image fields (avatar_url, image_url, thumbnail_url) store
Cloudinary URLs (e.g., https://res.cloudinary.com/CLOUD_NAME/image/upload/v123/products/abc.jpg).
The Angular frontend uploads images directly to Cloudinary and sends the returned
URL to the backend. The backend NEVER handles file uploads — it only stores/returns
URL strings. For seed data, use picsum.photos placeholder URLs.

users (id, email, password_hash, full_name, phone, role[CUSTOMER|ADMIN], avatar_url, created_at, updated_at)
categories (id, name, slug, description, image_url, parent_id FK->categories, created_at)
products (id, name, slug, description, base_price, category_id FK, thumbnail_url, is_active, created_at, updated_at)
product_variants (id, product_id FK, sku, name, price, stock_quantity, attributes JSONB, image_url, created_at)
product_images (id, product_id FK, image_url, sort_order)
cart (id, user_id FK, created_at, updated_at)
cart_items (id, cart_id FK, variant_id FK, quantity)
orders (id, user_id FK, status[PLACED|CONFIRMED|SHIPPED|DELIVERED|CANCELLED|RETURNED], total_amount, discount_amount, shipping_address TEXT, payment_method, coupon_id FK nullable, created_at, updated_at)
order_items (id, order_id FK, variant_id FK, quantity, unit_price)
payments (id, order_id FK, method[UPI|CARD|COD], status[PENDING|SUCCESS|FAILED|REFUNDED], transaction_id, amount, created_at)
reviews (id, user_id FK, product_id FK, rating 1-5, comment, is_approved, created_at)
wishlists (id, user_id FK, product_id FK, created_at) — unique(user_id, product_id)
coupons (id, code unique, discount_type[PERCENTAGE|FIXED], discount_value, min_order_amount, max_uses, current_uses, valid_from, valid_until, is_active, created_at)
inventory_log (id, variant_id FK, change_qty, reason, created_at)
banners (id, title, image_url, link_url, sort_order, is_active, created_at)
notifications (id, user_id FK, type, title, message, is_read, created_at)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
API ENDPOINTS (REST, prefix /api/v1)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Auth
POST   /auth/register          — Register (returns JWT)
POST   /auth/login             — Login (returns JWT)
GET    /auth/me                — Get current user profile
PUT    /auth/me                — Update profile

### Products (public)
GET    /products               — List (paginated, ?search=, ?category=, ?sort=price_asc|price_desc|newest, ?minPrice=, ?maxPrice=)
GET    /products/{slug}        — Product detail with variants, images, avg rating
GET    /categories             — List all categories (tree)

### Cart (authenticated)
GET    /cart                   — Get user's cart
POST   /cart/items             — Add item {variantId, quantity}
PUT    /cart/items/{id}        — Update quantity
DELETE /cart/items/{id}        — Remove item
DELETE /cart                   — Clear cart

### Orders (authenticated)
POST   /orders                 — Place order {shippingAddress, paymentMethod, couponCode?}
GET    /orders                 — List user's orders (paginated)
GET    /orders/{id}            — Order detail
PUT    /orders/{id}/cancel     — Cancel order

### Payments (authenticated)
POST   /payments/{orderId}     — Simulate payment (for POC: auto-succeed UPI/CARD, COD stays pending)
GET    /payments/{orderId}     — Payment status

### Reviews (authenticated to write, public to read)
GET    /products/{id}/reviews  — List reviews (paginated)
POST   /products/{id}/reviews  — Add review {rating, comment}

### Wishlist (authenticated)
GET    /wishlist               — List
POST   /wishlist/{productId}   — Add
DELETE /wishlist/{productId}   — Remove

### Coupons
POST   /coupons/validate       — Validate coupon {code, cartTotal}

### Banners (public)
GET    /banners                — Active banners sorted

### Admin Endpoints (ADMIN role required)
GET    /admin/dashboard        — Stats: totalOrders, totalRevenue, totalUsers, totalProducts, recentOrders(5), ordersByStatus counts
GET    /admin/products         — List all (paginated, inc. inactive)
POST   /admin/products         — Create product with variants
PUT    /admin/products/{id}    — Update product
DELETE /admin/products/{id}    — Soft-delete (is_active=false)
GET    /admin/orders           — All orders (paginated, ?status=)
PUT    /admin/orders/{id}/status — Update order status
GET    /admin/users            — All users (paginated)
PUT    /admin/users/{id}/role  — Change user role
GET    /admin/coupons          — List coupons
POST   /admin/coupons          — Create coupon
PUT    /admin/coupons/{id}     — Update coupon
DELETE /admin/coupons/{id}     — Delete coupon
GET    /admin/reviews          — Pending reviews
PUT    /admin/reviews/{id}/approve — Approve/reject review
GET    /admin/inventory        — Low-stock variants (quantity < threshold)
PUT    /admin/inventory/{variantId} — Adjust stock
GET    /admin/banners          — List banners
POST   /admin/banners          — Create banner
PUT    /admin/banners/{id}     — Update banner
DELETE /admin/banners/{id}     — Delete banner

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
KEY IMPLEMENTATION DETAILS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. JWT Auth: Access token (1h expiry). Store Role in claims.
   Spring Security filter chain: permit /api/v1/auth/**, /api/v1/products/**, /api/v1/categories, /api/v1/banners.
   Admin endpoints require ADMIN role.
2. CORS: Allow origins from environment variable CORS_ALLOWED_ORIGINS (default http://localhost:4200).
3. Global exception handler returning consistent ApiResponse<T> with {success, message, data, errors}.
4. Pagination: Use Spring Pageable, return PagedResponse<T> with {content, page, size, totalElements, totalPages}.
5. Validation: Use Jakarta Bean Validation (@NotBlank, @Email, @Min, etc.) on all DTOs.
6. Inventory: Auto-decrement on order placement, auto-increment on cancellation.
7. Payment: For POC, simulate — always return SUCCESS for UPI/CARD after 1 sec, COD stays PENDING until delivery.
8. Coupon: Validate expiry, min order amount, max uses. Apply discount during order creation.
9. Images: The backend does NOT handle image uploads. All image_url fields store
   Cloudinary URLs provided by the Angular frontend. The backend simply accepts
   and returns these URL strings. No multipart file handling is needed.
10. Seed Data: Create a data.sql or CommandLineRunner that seeds:
   - 1 admin user (admin@havenza.com / Admin@123)
   - 1 customer user (customer@havenza.com / Customer@123)
   - 5 categories, 20 products with 2-3 variants each, sample images (use picsum.photos placeholder URLs)
   - 3 coupons, 5 banners (use picsum.photos placeholder URLs), 10 reviews

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONFIGURATION (application.yml)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Use environment variables for all secrets:
  DATABASE_URL, JWT_SECRET, CORS_ALLOWED_ORIGINS, REDIS_URL (optional)
Default profile for local dev, prod profile for Render.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DOCKER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Dockerfile: Multi-stage build (Maven build → JRE 17 slim runtime)
- docker-compose.yml: app + postgres + redis (for local dev)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RENDER DEPLOYMENT NOTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- render.yaml (Blueprint) with a web service pointing to Dockerfile
- Environment variables: DATABASE_URL, JWT_SECRET, CORS_ALLOWED_ORIGINS
- Health check endpoint: GET /api/v1/health → {status: "UP"}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUTPUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Generate ALL files with complete, runnable code. No placeholders, no TODOs.
The project must compile and run with `mvn spring-boot:run` out of the box
(given a PostgreSQL connection string).
```

---
