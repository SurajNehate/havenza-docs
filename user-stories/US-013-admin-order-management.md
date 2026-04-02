# US-013: Admin Order Management

As an admin user, I want to view all customer orders, see detailed order information, update order status (PLACED → CONFIRMED → SHIPPED → DELIVERED), and delete orders, so that I can manage the fulfillment pipeline.

## Business Case
Order management is the operational backbone of e-commerce. Admins must track incoming orders, update their status as they progress through fulfillment stages, view item details for packaging/shipping, and handle problem orders (cancellation, deletion). For Havenza, efficient order management ensures timely delivery, customer satisfaction, and accurate reporting.

## Business Logic
The admin order management system provides a paginated list of all orders across all users. Admins can view full order details including customer information, order items, financials, and status. Status updates follow the fulfillment pipeline and are unrestricted for admins (unlike customers who can only cancel).

### API Endpoints (Admin Only)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/admin/orders?page=0&size=20&sort=createdAt,desc` | List all orders |
| `GET` | `/api/v1/admin/orders/{id}` | Get order detail with customer info |
| `PUT` | `/api/v1/admin/orders/{id}/status` | Update order status |
| `DELETE` | `/api/v1/admin/orders/{id}` | Permanently delete order |

### Status Update Request
```json
{ "status": "SHIPPED" }
```

### Order Detail Response (Admin View)
Includes customer details not visible to regular users:
- `userName`: Customer's full name
- `userEmail`: Customer's email
- `userPhone`: Customer's phone number

### Order Status Flow (Admin)
Admin can set any status: `PLACED`, `CONFIRMED`, `SHIPPED`, `DELIVERED`, `CANCELLED`

### Frontend Pages
| Route | Component | Purpose |
|-------|-----------|---------|
| `/admin/orders` | `AdminOrderListComponent` | Paginated order list table |
| `/admin/orders/:id` | `AdminOrderDetailComponent` | Full order detail view |

## Step-by-Step Flow

### View & Update Order
1. Admin navigates to `/admin/orders`.
2. Order list table loads with columns: Order ID, Customer, Date, Total, Status, Actions.
3. Admin clicks on an order row or "View" button → navigates to `/admin/orders/{id}`.
4. Order detail page shows four info cards: Customer (name, email, phone), Order Info (status, payment, shipping), Financials (Subtotal, Discount amount, Final Total), Update Status (dropdown + button).
5. Below cards, Order Items section lists each item with product image, name, variant, SKU, quantity, and line total.
6. Admin selects a new status from the dropdown (e.g., "SHIPPED") and clicks "Update Status".
7. `PUT /api/v1/admin/orders/{id}/status` is called with `{"status": "SHIPPED"}`.
8. Status badge updates, snackbar: "Order status updated!".
9. Financials card correctly reconciles: `Final Total` = `Subtotal` - `Discount Amount`.

### Delete Order
1. Admin clicks "Delete Order" button on the detail page.
2. Confirmation: "Are you sure you want to permanently delete order #HVZ-{id}?"
3. Admin confirms → `DELETE /admin/orders/{id}` → redirected to order list.
4. Snackbar: "Order permanently deleted".

## Positive Scenarios
1. **View All Orders**: Paginated list with all orders from all customers, newest first.
2. **Status Update**: Admin changes status from PLACED → CONFIRMED → SHIPPED → DELIVERED.
3. **Customer Details**: Order detail shows customer name, email, and phone.
4. **Financial Summary**: Subtotal, discount, and net total are clearly displayed.
5. **Order Items**: Each item shows product image, variant info, quantity, and pricing.
6. **Delete Order**: Order permanently removed from the system.

## Negative Scenarios and Error Messages
1. **Order Not Found**: Invalid order ID → `"Order not found"`.
2. **Invalid Status**: Status not in enum → server error.
3. **Delete Confirmation**: Requires explicit confirmation before deletion.
4. **Update Same Status**: "Update Status" button disabled when new status equals current status.
5. **Broken Product Images**: Item images → product placeholder icon shown.
6. **Network Error**: API failure → error snackbar.

## Acceptance Criteria
- [ ] Admin order list is accessible at `/admin/orders` for admin users.
- [ ] Table shows: Order ID, Customer Name, Date, Total, Status badge, View action.
- [ ] Table supports pagination.
- [ ] Clicking an order navigates to the detail page at `/admin/orders/{id}`.
- [ ] Detail page shows: Customer info card, Order info card, Financials card, Status update card.
- [ ] Update Status dropdown contains all status options: PLACED, CONFIRMED, SHIPPED, DELIVERED, CANCELLED.
- [ ] "Update Status" button is disabled when selected status equals current status.
- [ ] Order items section shows product images, names, variants, quantities, and prices.
- [ ] "Delete Order" requires confirmation and permanently removes the order.
- [ ] Status badges are color-coded.
- [ ] Broken images show product placeholder icon.
- [ ] Header actions (Delete, Back) wrap correctly on mobile.
- [ ] Table has horizontal scrolling on mobile.
