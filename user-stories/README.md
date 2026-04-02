# Havenza User Stories — Master Index

> **Purpose**: This document serves as the master index for all Havenza user stories. These stories are designed for testers to write Selenium automation scripts, API tests, and perform manual UI/functional testing.

## How to Use These User Stories

Each user story follows a consistent format with:
- **Title & Description**: Who, what, and why
- **Business Case**: Why this feature matters
- **Business Logic**: Technical implementation details, API endpoints, data models
- **Step-by-Step Flow**: Detailed positive scenario walkthrough
- **Positive Scenarios**: All happy-path test cases
- **Negative Scenarios & Error Messages**: All failure/edge-case test cases with exact error messages
- **Acceptance Criteria**: Checklist of testable requirements

### For Selenium Testers
- Use the **Step-by-Step Flow** to script browser automation.
- Use **Positive/Negative Scenarios** to create test data permutations.
- Use **Acceptance Criteria** as the pass/fail checklist.
- All frontend routes are documented for navigation.
- UI element descriptions help identify locators.

### For API Testers
- All **API Endpoints** are documented with HTTP method, URL, auth requirements, request/response bodies.
- Use **Negative Scenarios** to test error codes and error messages.
- All endpoints follow the standard response wrapper: `{ success: boolean, message: string, data: T }`.

### For Manual Testers
- Follow **Step-by-Step Flow** as the test procedure.
- Verify all **Acceptance Criteria** items.
- Check responsiveness on mobile (< 600px) for all pages.

---

## Platform Overview

| Component | Technology | URL |
|-----------|-----------|-----|
| Frontend | Angular 17+, Angular Material | `https://havenza.netlify.app` (Netlify) |
| Backend | Spring Boot 3.2, Java 17, PostgreSQL | `https://<service>.onrender.com` (Render) |
| API Base | REST API | `/api/v1/` |
| Auth | JWT (24h expiry, stored in localStorage) | BCrypt password hashing |

### User Roles
| Role | Access |
|------|--------|
| `CUSTOMER` | Browse, Cart, Orders, Wishlist, Reviews, Profile |
| `ADMIN` | Everything above + Admin Dashboard, Product/Order/User/Coupon/Banner Management |

### Default Test Accounts
- The `DataInitializer` seeds default products and categories on first run.
- Register a new account via `/register` or use existing accounts.

---

## User Stories Index

### 🔐 Authentication & User Management
| ID | Title | Route/API | Priority |
|----|-------|-----------|----------|
| [US-001](US-001-user-registration.md) | User Registration | `POST /auth/register`, `/register` | P0 |
| [US-002](US-002-user-login.md) | User Login | `POST /auth/login`, `/login` | P0 |
| [US-003](US-003-user-profile-management.md) | User Profile Management | `GET/PUT /auth/me`, `/profile` | P1 |

### 🛍️ Shopping Experience
| ID | Title | Route/API | Priority |
|----|-------|-----------|----------|
| [US-004](US-004-browse-products-homepage.md) | Browse Products & Homepage | `GET /products`, `/` | P0 |
| [US-005](US-005-product-list-search-sort-filter.md) | Product List with Search, Sort & Filter | `GET /products`, `/products` | P0 |
| [US-006](US-006-product-detail-page.md) | Product Detail Page | `GET /products/{slug}`, `/products/:slug` | P0 |
| [US-007](US-007-shopping-cart-management.md) | Shopping Cart Management | `/api/v1/cart/*`, `/cart` | P0 |
| [US-010](US-010-wishlist-management.md) | Wishlist Management | `/api/v1/wishlists/*`, `/wishlist` | P1 |
| [US-017](US-017-product-reviews.md) | Product Reviews | `/api/v1/reviews/*` | P2 |

### 📦 Order & Payment
| ID | Title | Route/API | Priority |
|----|-------|-----------|----------|
| [US-008](US-008-order-placement-checkout.md) | Order Placement & Checkout | `POST /orders`, Checkout Dialog | P0 |
| [US-009](US-009-order-history-cancellation.md) | Order History & Cancellation | `GET/PUT /orders/*`, `/orders` | P0 |
| [US-018](US-018-payment-processing.md) | Payment Processing | `POST/GET /payments/{orderId}` | P0 |

### 🛠️ Admin Portal
| ID | Title | Route/API | Priority |
|----|-------|-----------|----------|
| [US-011](US-011-admin-dashboard.md) | Admin Dashboard | `GET /admin/dashboard/stats`, `/admin` | P1 |
| [US-012](US-012-admin-product-management.md) | Admin Product Management (CRUD) | `/api/v1/admin/products/*`, `/admin/products` | P0 |
| [US-013](US-013-admin-order-management.md) | Admin Order Management | `/api/v1/admin/orders/*`, `/admin/orders` | P0 |
| [US-014](US-014-admin-user-management.md) | Admin User Management | `/api/v1/admin/users/*`, `/admin/users` | P1 |
| [US-015](US-015-admin-coupon-management.md) | Admin Coupon Management | `/api/v1/admin/coupons/*`, `/admin/coupons` | P1 |
| [US-016](US-016-admin-banner-management.md) | Admin Banner Management | `/api/v1/admin/banners/*`, `/admin/banners` | P2 |

### 🎨 UI/UX
| ID | Title | Route/API | Priority |
|----|-------|-----------|----------|
| [US-019](US-019-theme-toggle.md) | Theme Toggle (Light/Dark) | Client-side only | P2 |
| [US-020](US-020-global-navigation-layout.md) | Global Navigation & Layout | All routes | P1 |

---

## API Endpoint Summary

### Public Endpoints (No Auth)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/register` | Register new user |
| `POST` | `/api/v1/auth/login` | Login |
| `GET` | `/api/v1/products` | List products (paginated, sortable) |
| `GET` | `/api/v1/products/{slug}` | Get product by slug |
| `GET` | `/api/v1/categories` | List all categories |
| `GET` | `/api/v1/banners` | Get active banners |
| `GET` | `/api/v1/reviews/product/{id}` | Get product reviews |
| `GET` | `/api/v1/coupons/validate/{code}` | Validate coupon code |

### Authenticated Endpoints (JWT Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/auth/me` | Get current user profile |
| `PUT` | `/api/v1/auth/me` | Update current user profile |
| `GET` | `/api/v1/cart` | Get user's cart |
| `POST` | `/api/v1/cart/items` | Add item to cart |
| `PUT` | `/api/v1/cart/items/{id}?quantity=N` | Update cart item quantity |
| `DELETE` | `/api/v1/cart/items/{id}` | Remove cart item |
| `DELETE` | `/api/v1/cart` | Clear cart |
| `POST` | `/api/v1/orders` | Place order |
| `GET` | `/api/v1/orders` | List user's orders |
| `GET` | `/api/v1/orders/{id}` | Get order detail |
| `PUT` | `/api/v1/orders/{id}/cancel` | Cancel order |
| `POST` | `/api/v1/payments/{orderId}` | Process payment |
| `GET` | `/api/v1/payments/{orderId}` | Get payment status |
| `GET` | `/api/v1/wishlists` | Get user's wishlist |
| `POST` | `/api/v1/wishlists/{productId}` | Add to wishlist |
| `DELETE` | `/api/v1/wishlists/{productId}` | Remove from wishlist |
| `POST` | `/api/v1/reviews` | Submit review |
| `DELETE` | `/api/v1/reviews/{id}` | Delete own review |

### Admin Endpoints (JWT + ADMIN Role)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/admin/dashboard/stats` | Dashboard metrics |
| `GET` | `/api/v1/admin/users` | List all users |
| `PUT` | `/api/v1/admin/users/{id}` | Update user |
| `PUT` | `/api/v1/admin/users/{id}/role` | Update user role |
| `GET` | `/api/v1/admin/orders` | List all orders |
| `GET` | `/api/v1/admin/orders/{id}` | Get order detail |
| `PUT` | `/api/v1/admin/orders/{id}/status` | Update order status |
| `DELETE` | `/api/v1/admin/orders/{id}` | Delete order |
| `GET` | `/api/v1/admin/products/{id}` | Get product by ID |
| `POST` | `/api/v1/admin/products` | Create product |
| `PUT` | `/api/v1/admin/products/{id}` | Update product |
| `DELETE` | `/api/v1/admin/products/{id}` | Delete product |
| `GET` | `/api/v1/admin/coupons` | List all coupons |
| `POST` | `/api/v1/admin/coupons` | Create coupon |
| `GET` | `/api/v1/admin/banners` | List all banners |
| `POST` | `/api/v1/admin/banners` | Create banner |
