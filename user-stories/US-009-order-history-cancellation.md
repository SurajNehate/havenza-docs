# US-009: Order History & Order Cancellation

As a logged-in user, I want to view my order history with expandable order details and be able to cancel orders that are in PLACED or CONFIRMED status, so that I can track my purchases and manage cancellations when needed.

## Business Case
Order history provides transparency and builds customer trust. Users need to verify what they ordered, track status changes, and take action (cancellation) when necessary. For Havenza, a clear order history reduces customer support inquiries and empowers users to self-serve.

## Business Logic
Users can view a paginated list of their orders, expand any order to see item details, and cancel orders that have not yet been shipped. Cancellation is restricted to `PLACED` and `CONFIRMED` statuses only.

### API Endpoints (All Auth Required)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/orders?page=0&size=10` | List user's orders (paginated, newest first) |
| `GET` | `/api/v1/orders/{id}` | Get single order detail (ownership verified) |
| `PUT` | `/api/v1/orders/{id}/cancel` | Cancel an order (only PLACED/CONFIRMED) |

### Order Response Structure
```json
{
  "id": 1,
  "status": "PLACED",
  "totalAmount": 5998.00,
  "discountAmount": 0,
  "shippingAddress": "123 Main St, Mumbai",
  "paymentMethod": "UPI",
  "items": [
    {
      "id": 10,
      "variant": { "id": 5, "name": "Red", "productName": "Wireless Headphones", "price": 2999 },
      "quantity": 2,
      "unitPrice": 2999.00
    }
  ],
  "createdAt": "2026-04-01T12:00:00",
  "updatedAt": "2026-04-01T12:00:00"
}
```

### Cancellation Rules
| Current Status | Can Cancel? |
|---------------|-------------|
| PLACED | ✅ Yes |
| CONFIRMED | ✅ Yes |
| SHIPPED | ❌ No |
| DELIVERED | ❌ No |
| CANCELLED | ❌ Already cancelled |

### Frontend Pages
- **Route**: `/orders`
- **Component**: `ClientOrderListComponent`

## Step-by-Step Flow

### Positive Scenario
1. User navigates to `/orders` from the user menu.
2. A table/list loads showing: Order ID (`#HVZ-{id}`), Date, Total Amount, Status (color-coded badge), and "View Details" button.
3. User clicks "View Details" on an order → order row expands to show order items.
4. Expanded view shows: product image (with fallback), product name, variant name, SKU, quantity, and line total.
5. For orders in PLACED/CONFIRMED status, a "Cancel Order" button is available.
6. User clicks "Cancel Order" → confirmation prompt appears.
7. User confirms → `PUT /orders/{id}/cancel` is called → status changes to CANCELLED.
8. Success snackbar: "Order cancelled successfully".
9. The status badge updates to CANCELLED.

## Positive Scenarios
1. **View All Orders**: Order list displays with correct data, newest first.
2. **Expand Details**: Clicking "View Details" smoothly expands the order row with animation.
3. **Cancel PLACED Order**: Successfully cancels, status badge updates.
4. **Cancel CONFIRMED Order**: Successfully cancels, status badge updates.
5. **Status Color Coding**: PLACED (blue), CONFIRMED (green), SHIPPED (orange), DELIVERED (green), CANCELLED (red).
6. **Pagination**: Orders paginate correctly with page controls.

## Negative Scenarios and Error Messages
1. **No Orders**: User has no orders → empty state: "No orders yet" with "Shop Now" link.
2. **Cancel Shipped Order**: Order is SHIPPED → `"Order cannot be cancelled at this stage"`.
3. **Cancel Another User's Order**: Ownership check fails → `"Not authorized to cancel this order"`.
4. **Order Not Found**: Invalid order ID → `"Order not found"`.
5. **Broken Product Images**: Images in expanded view → product placeholder icon shown.
6. **Network Error**: API failure → error snackbar.

## Acceptance Criteria
- [ ] Orders page is accessible at `/orders` for authenticated users only.
- [ ] Order list shows: Order ID, Date, Total Amount, Status badge, "View Details" button.
- [ ] "View Details" expands the order to show product items with images, names, quantities, and prices.
- [ ] Status badges are color-coded (PLACED=blue, CONFIRMED=green, SHIPPED=orange, DELIVERED=green, CANCELLED=red).
- [ ] "Cancel Order" button appears only for PLACED and CONFIRMED orders.
- [ ] Cancellation requires confirmation before calling the API.
- [ ] Successful cancellation updates the status badge immediately.
- [ ] Orders are sorted newest first.
- [ ] Empty state shown when user has no orders.
- [ ] Broken product images show product placeholder icon.
- [ ] Page is responsive on mobile devices.
