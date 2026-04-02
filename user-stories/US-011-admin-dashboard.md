# US-011: Admin Dashboard

As an admin user, I want to view a dashboard with key business metrics (total users, total orders, total products, total revenue), so that I can monitor the overall health and performance of the Havenza platform at a glance.

## Business Case
The admin dashboard provides a single-screen summary of the most critical business KPIs. Admins need to quickly assess platform activity without navigating multiple pages. For Havenza, this enables data-driven decision making around inventory, marketing, and operations.

## Business Logic
The dashboard aggregates data from users, orders, and products tables. Revenue is calculated from CONFIRMED and DELIVERED orders only (excluding CANCELLED/PLACED orders that haven't been paid). The dashboard also provides sales breakdown by order status and monthly sales trends.

### API Endpoint (Admin Only)
- **URL**: `GET /api/v1/admin/dashboard/stats`
- **Auth**: Required (JWT + `ADMIN` role via `@PreAuthorize("hasRole('ADMIN')")`)
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "totalUsers": 150,
      "totalOrders": 85,
      "totalProducts": 42,
      "totalRevenue": 254750.00,
      "salesByStatus": {
        "PLACED": 10,
        "CONFIRMED": 25,
        "SHIPPED": 15,
        "DELIVERED": 30,
        "CANCELLED": 5
      },
      "monthlySales": {
        "JAN 2026": 45000.00,
        "FEB 2026": 52000.00,
        "MAR 2026": 78000.00
      }
    }
  }
  ```

### Revenue Calculation
`totalRevenue = SUM(totalAmount - discountAmount)` for orders with status `CONFIRMED` or `DELIVERED`.

### Frontend Pages
- **Route**: `/admin` (default admin route)
- **Component**: `DashboardComponent`
- **Access Guard**: `adminGuard` — redirects non-admin users.

## Step-by-Step Flow

### Positive Scenario
1. Admin user logs in with ADMIN role account.
2. Admin navigates to `/admin` (or clicks "Admin" in the navigation bar).
3. Dashboard loads with four stat cards: Total Users, Total Orders, Total Products, Total Revenue.
4. Each card shows the numeric value with an icon and label.
5. Below the cards, charts/graphs may show sales by status and monthly trends.

## Positive Scenarios
1. **Stats Load**: All four metric cards populate with correct data from the API.
2. **Revenue Accuracy**: Revenue reflects only CONFIRMED/DELIVERED orders.
3. **Sales by Status**: Breakdown shows counts for each order status.
4. **Monthly Trends**: Monthly revenue data is available for charting.

## Negative Scenarios and Error Messages
1. **Non-Admin Access**: Customer user tries to access `/admin` → redirected to homepage by `adminGuard`.
2. **Unauthenticated Access**: No JWT → redirected to login page.
3. **No Data**: Fresh system with no orders → all metrics show 0.
4. **API Error**: Stats endpoint fails → error message or empty state.

## Acceptance Criteria
- [ ] Dashboard is accessible at `/admin` for ADMIN users only.
- [ ] Non-admin users are redirected away from admin routes.
- [ ] Four stat cards display: Total Users, Total Orders, Total Products, Total Revenue.
- [ ] Revenue is calculated only from CONFIRMED and DELIVERED orders.
- [ ] Dashboard loads within acceptable time (< 3 seconds).
- [ ] Sales by status breakdown is available.
- [ ] Dashboard is responsive on mobile devices.
