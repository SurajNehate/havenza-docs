# Havenza E-commerce Platform - High Level Design (HLD)

## 1. System Architecture Overview

Havenza is designed as a **Modular Monolith** backend connected to a **Single Page Application (SPA)** frontend, with cloud-native image storage and a managed relational database.

\`\`\`mermaid
graph TD
    Client[Web Browser] -->|HTTP/REST| UI[Angular 17+ UI]
    UI -->|API Requests / JWT| GW[Spring Boot API Gateway/Controllers]
    
    subgraph Spring Boot 3 Modular Monolith
        GW --> Auth[Security & Auth Module]
        GW --> CoreModules[Domain Modules]
        
        CoreModules --> PDM[Product & Catalog]
        CoreModules --> CRM[Cart & Order]
        CoreModules --> PMT[Payment & Coupons]
        CoreModules --> ADM[Admin & Dashboard]
    end
    
    UI -.->|Direct Image Uploads| CDN[Cloudinary Service]
    CoreModules -->|JPA/Hibernate| DB[(Neon PostgreSQL)]
    CDN -.->|Returns Secure URLs| UI
\`\`\`

---

## 2. Technology Stack

### Frontend (Client Layer)
*   **Framework:** Angular 17 (Standalone Components, RxJS, Signals)
*   **UI Library:** Angular Material, custom SCSS variables
*   **Charting:** Chart.js with `ng2-charts`
*   **Hosting:** Netlify (configured via `netlify.toml` and `_redirects`)

### Backend (Application Layer)
*   **Framework:** Spring Boot 3 (Java 21)
*   **Architecture:** Modular Monolith (Packaging by feature)
*   **Security:** Spring Security + JWT Stateless Tokens
*   **Data Access:** Spring Data JPA / Hibernate
*   **Hosting:** Render (Dockerized API)

### Infrastructure & Services
*   **Database:** Neon serverless PostgreSQL
*   **Media Storage:** Cloudinary (SaaS for direct frontend uploads and optimized delivery)
*   **Containerization:** Docker & Docker Compose (for local parity and deployment packaging)

---

## 3. Database Schema Overview

The relational database is normalized while using specific PostgreSQL features (`JSONB`) for flexible data storage.

*   **Users Table:** Standard user credentials, RBAC (Role: `ADMIN`, `CUSTOMER`).
*   **Categories Table:** Self-referential hierarchy (`parent_id`) for dynamic catalog trees.
*   **Products Table:** Core details (name, base_price, category_id).
*   **Product_Variants Table:** Handles stock, SKU, specific pricing, and `JSONB` for attributes (color, size, weight).
*   **Product_Images Table:** Stores standard `image_url` returned from Cloudinary.
*   **Orders Table:** Order metadata (total_amount, status, shipping_address).
*   **Order_Items Table:** Links products/variants to the order with snapshot pricing.
*   **Coupons Table:** Discount mechanisms (code, percentage, min_order, expiry_date).
*   **Wishlist & Cart:** Junction tables linking Users to Products/Variants.

---

## 4. Key Design Decisions

### 4.1 Cloudinary Direct Uploads
Instead of piping binary image data through the Spring Boot backend via Multipart Form Data, the Angular frontend interacts with Cloudinary directly using an unsigned upload preset. Cloudinary returns a secure URL (`image_url`), which the frontend then sends to the Spring Boot backend as a standard String payload.
**Benefits:** Reduces backend load, saves bandwidth, faster uploads for the user.

### 4.2 Modular Monolithic Architecture
Rather than starting with true microservices (which introduces massive operational complexity like distributed tracing and complex deployments), Havenza is packaged tightly by domain (`auth`, `cart`, `order`, etc.) inside a single Spring Boot application.
**Benefits:** Easy to refactor into microservices later if scaling demands it, straightforward local development.

### 4.3 JWT Stateless Authentication
Authentication uses HttpBearer JWT tokens. The `AuthInterceptor` automatically injects the token into outgoing frontend requests, bypassing external URLs like Cloudinary to prevent header conflicts. Spring Security validates the token signature directly without hitting the database per request, except when hydrating complete Principal objects.

---

## 5. Security Posture

1.  **Transport:** Enforced HTTPS across Render, Netlify, and Cloudinary.
2.  **Passwords:** BCrypt hashing enforced natively via Spring Security.
3.  **Cross-Origin:** Global CORS configuration defined loosely for development but locked down to specific frontend origins via environment variables for Production.
4.  **Authorization:** Route Guards on Angular prevent UI access; `@PreAuthorize` tags on Spring Boot controllers prevent API exploitation.

---

## 6. Deployment Strategy

*   **Database:** Hosted on Neon tech. Connection string securely stored as an ENV variable on Render.
*   **Backend API:** Pushed to GitHub. Render automatically triggers a Docker build using the provided `Dockerfile` and deploys the Web Service.
*   **Frontend UI:** Pushed to GitHub. Netlify picks up the latest commit, runs `npm run build`, outputting to `dist/havenza-frontend/browser`, and serves the static files. The `_redirects` file ensures direct URL navigation correctly traps into Angular's router and doesn't return 404s.
