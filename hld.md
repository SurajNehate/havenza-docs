# Havenza E-commerce Platform - High Level Design (HLD)

---

## 1. System Architecture Overview

Havenza is designed as a **Modular Monolith** backend connected to a **Single Page Application (SPA)** frontend, with cloud-native image storage and a managed relational database.

```mermaid
graph TD

    %% Client Layer
    Client[Web Browser] -->|HTTPS| UI[Angular 17+ SPA]

    %% API Layer
    UI -->|REST API + JWT| API[Spring Boot Application]

    %% Backend Internal Architecture
    subgraph Spring Boot 3 - Modular Monolith

        %% Entry Layer
        API --> Controllers[REST Controllers]

        %% Security Layer (Cross-Cutting)
        Controllers --> Security[Spring Security + JWT Filter]

        %% Application Layer
        Security --> AppServices[Application Services]

        %% Domain Layer (Bounded Contexts)
        AppServices --> PDM[Product & Catalog Domain]
        AppServices --> CRM[Cart & Wishlist Domain]
        AppServices --> ORD[Order & Fulfillment Domain]
        AppServices --> PROM[Promotion & Coupons Domain]
        AppServices --> ADM[Admin & Dashboard Domain]

        %% Persistence Layer
        PDM --> Repo[(JPA Repositories)]
        CRM --> Repo
        ORD --> Repo
        PROM --> Repo
        ADM --> Repo
    end

    %% Database
    Repo -->|JPA/Hibernate| DB[(Neon PostgreSQL)]

    %% External Services
    UI -.->|Direct Image Uploads| CDN[Cloudinary Service]
    CDN -.->|Returns Secure URLs| UI
```

---

## 2. Technology Stack

### Frontend (Client Layer)

- **Framework:** Angular 17 (Standalone Components, RxJS, Signals)
- **UI Library:** Angular Material, custom SCSS variables
- **Design Flow:** Minimalist homepage with integrated "New Arrivals" as a filter instead of a standalone section. Hero carousel powered by Banners API.
- **Charting:** Chart.js with `ng2-charts`
- **Hosting:** Netlify

---

### Backend (Application Layer)

- **Framework:** Spring Boot 3 (Java 21)
- **Architecture:** Modular Monolith (feature-based packaging)
- **Security:** Spring Security + JWT (stateless authentication)
- **Data Access:** Spring Data JPA / Hibernate
- **Build & Deployment:** Dockerized, deployed on Render

---

### Infrastructure & Services

- **Database:** Neon serverless PostgreSQL
- **Media Storage:** Cloudinary (direct frontend uploads + CDN delivery)
- **Containerization:** Docker & Docker Compose

---

## 3. Database Schema Overview

The relational database is normalized with selective use of PostgreSQL features like `JSONB` for flexibility.

### Core Tables

- **Users**
  - Authentication credentials
  - Roles (`ADMIN`, `CUSTOMER`)

- **Categories**
  - Hierarchical structure (`parent_id`)

- **Products**
  - Core product data (name, base_price, category_id)

- **Product Variants**
  - SKU, stock, variant pricing
  - Attributes stored in `JSONB` (size, color, etc.)

- **Product Images**
  - Cloudinary `image_url`

- **Orders**
  - Pricing snapshot (subtotal, discount, total)
  - Status & shipping info

- **Order Items**
  - Product snapshot per order

- **Coupons**
  - Code, discount rules, constraints

- **Banners**
  - Marketing content (image, redirect URL, sort order)

- **Cart & Wishlist**
  - User-product relationship tables

---

## 4. Key Design Decisions

### 4.1 Cloudinary Direct Uploads

The frontend uploads images directly to Cloudinary using an unsigned upload preset.
Cloudinary returns a secure `image_url`, which is persisted via backend APIs.

**Benefits:**

- Reduces backend load
- Avoids multipart handling complexity
- Improves upload performance

---

### 4.2 Modular Monolithic Architecture

The system is structured by domain (`product`, `cart`, `order`, etc.) inside a single deployable unit.

**Benefits:**

- Lower operational complexity
- Faster development
- Easy transition to microservices later

---

### 4.3 JWT Stateless Authentication

- Uses Bearer tokens
- No session storage
- Token validated per request via Spring Security

**Frontend:**

- Auth interceptor injects JWT automatically
- Skips external services like Cloudinary

---

## 5. Security Posture

1. **Transport Security**
   - HTTPS enforced across all services

2. **Password Security**
   - BCrypt hashing via Spring Security

3. **CORS**
   - Restricted to frontend domains in production

4. **Authorization**
   - Angular Route Guards (UI level)
   - `@PreAuthorize` on backend APIs

---

## 6. Deployment Strategy

### Database

- Hosted on Neon
- Connection via environment variables

### Backend

- Dockerized Spring Boot app
- Deployed on Render via GitHub integration

### Frontend

- Hosted on Netlify
- Build via `npm run build`
- `_redirects` handles SPA routing

---

## 7. Future Scalability (Optional Evolution)

The current modular monolith can evolve into microservices:

- Extract **Order Service**
- Extract **Payment Service**
- Introduce **Kafka (Event-Driven Architecture)**
- Add **Redis (Caching Layer)**
- Integrate **Elasticsearch (Search Optimization)**

---
