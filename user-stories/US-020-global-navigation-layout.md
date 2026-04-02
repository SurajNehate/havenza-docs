# US-020: Global Navigation & Layout

As a visitor or logged-in user, I want a responsive navigation bar with search, theme toggle, authentication links, and role-based menu options, so that I can easily navigate the Havenza platform across all device sizes.

## Business Case
The navigation system is the backbone of user experience. A well-structured, responsive navigation reduces friction, improves discoverability, and ensures users can access all features effortlessly. For Havenza, consistent navigation across devices (desktop, tablet, mobile) is critical for user retention and conversion.

## Business Logic
Havenza has two distinct layouts:
1. **Client Layout** (`ClientLayoutComponent`): For all customer-facing pages (home, products, cart, wishlist, orders, profile, auth).
2. **Admin Layout** (`AdminLayoutComponent`): For all admin pages (dashboard, products, orders, users, coupons, banners).

### Client Navigation Bar Elements
| Element | Visibility | Description |
|---------|-----------|-------------|
| Logo / Brand | Always | Havenza brand, links to homepage |
| Search Bar | Always | Text input with search icon, navigates to `/products?search=term` |
| Theme Toggle | Always | Sun/moon icon for light/dark mode |
| Products | Always | Link to `/products` |
| Login | Guest only | Link to `/login` |
| Admin | Admin only | Link to `/admin` |
| Wishlist | Logged-in only | Link to `/wishlist` |
| Cart | Logged-in only | Cart icon, link to `/cart` |
| Profile | Logged-in only | User avatar/name dropdown → Profile, Orders, Logout |

### Admin Sidebar Navigation
| Element | Route | Icon |
|---------|-------|------|
| Dashboard | `/admin` | `dashboard` |
| Products | `/admin/products` | `inventory_2` |
| Orders | `/admin/orders` | `receipt_long` |
| Users | `/admin/users` | `people` |
| Coupons | `/admin/coupons` | `local_offer` |
| Banners | `/admin/banners` | `photo_library` |
| Back to Store | `/` | `storefront` |

### Route Guards
- **`authGuard`**: Protects authenticated routes (cart, orders, wishlist, profile).
- **`adminGuard`**: Protects admin routes, verifies user has `ADMIN` role.

### Mobile Responsiveness
- Navigation bar collapses to a hamburger menu on screens < 768px.
- Admin sidebar collapses to an overlay menu on mobile.

## Step-by-Step Flow

### Guest User
1. Visitor opens Havenza → sees: Logo, Search, Products, Theme Toggle, Login.
2. Visitor searches → redirected to `/products?search=term`.
3. Visitor clicks Login → goes to `/login`.

### Customer User
1. User logs in → navigation updates: Login replaced with user menu (Profile, Orders, Wishlist, Cart icon, Logout).
2. User clicks Cart → goes to `/cart`.
3. User clicks user avatar → dropdown shows: Profile, Orders, Logout.

### Admin User
1. Admin logs in → "Admin" link appears in client navigation.
2. Admin clicks "Admin" → enters admin layout with sidebar navigation.
3. Admin navigates between dashboard, products, orders, users, coupons, banners via sidebar.
4. Admin clicks "Back to Store" → returns to client layout.

## Positive Scenarios
1. **Responsive Desktop**: Full navigation bar with all elements visible.
2. **Responsive Mobile**: Hamburger menu on mobile, collapsible sidebar in admin.
3. **Role-Based Visibility**: Guest sees Login; Customer sees profile menu; Admin sees Admin link.
4. **Search**: Search bar submits query to `/products?search=term`.
5. **Active Route Highlighting**: Current page is highlighted in navigation.

## Negative Scenarios and Error Messages
1. **Unauthorized Route Access**: Customer accesses `/admin` → redirected to homepage.
2. **Guest Route Access**: Guest accesses `/cart` → redirected to login.

## Acceptance Criteria
- [ ] Client navigation bar shows: Logo, Search, Products, Theme Toggle, and auth-appropriate links.
- [ ] Navigation updates dynamically based on authentication state.
- [ ] Admin link visible only for ADMIN users.
- [ ] Cart, Wishlist, Profile visible only for logged-in users.
- [ ] Search bar navigates to `/products?search=term`.
- [ ] Admin layout has a sidebar with: Dashboard, Products, Orders, Users, Coupons, Banners, Back to Store.
- [ ] `authGuard` protects authenticated client routes.
- [ ] `adminGuard` protects admin routes and verifies ADMIN role.
- [ ] Navigation is responsive on mobile (hamburger menu / overlay).
- [ ] Logout clears session and resets navigation to guest state.
