# US-008: Order Placement & Checkout

As a logged-in user with items in my cart, I want to place an order by providing a shipping address, selecting a payment method, and optionally applying a coupon code, so that I can purchase the products I've selected.

## Business Case
Order placement is the revenue-generating event of the e-commerce platform. A frictionless checkout process is critical to minimizing drop-off at this final stage. Supporting multiple payment methods (UPI, Card, COD) and coupon codes caters to diverse customer preferences and enables promotional campaigns. For Havenza, each successful order directly translates to revenue.

## Business Logic
Order placement converts the user's cart contents into a persistent order record. The system calculates the total from cart item prices, applies any coupon discount, creates order items from cart items, and clears the cart. The order starts in `PLACED` status and progresses through `CONFIRMED → SHIPPED → DELIVERED` (or `CANCELLED`).

### API Endpoints (All Auth Required)
1. **Place Order**: `POST /api/v1/orders`
   ```json
   {
     "shippingAddress": "123 Main St, Mumbai, MH 400001",
     "paymentMethod": "UPI",
     "couponCode": "SAVE10"
   }
   ```
2. **Validate Coupon**: `GET /api/v1/coupons/validate/{code}` (Public)
3. **Process Payment**: `POST /api/v1/payments/{orderId}` (Auth required)

### Order Creation Flow
1. Validate cart is not empty.
2. Calculate `subtotal` = sum of (variant.price × quantity) for all cart items.
3. Validate and apply coupon discount if provided.
4. Calculate final `totalAmount` = `subtotal` - `discountAmount`.
5. Create `OrderEntity` with status `PLACED`.
6. Create `OrderItemEntity` for each cart item (capturing variant reference, quantity, unit price).
7. Save order and items.
8. Clear the user's cart.
9. Return the created order.

### Payment Methods
| Method | Behavior |
|--------|----------|
| `UPI` | Simulated success, generates transaction ID `TXN-XXXXXXXX`, order → `CONFIRMED` |
| `CARD` | Simulated success, generates transaction ID `TXN-XXXXXXXX`, order → `CONFIRMED` |
| `COD` | Payment status = `PENDING`, order → `CONFIRMED` |

### Order Statuses
`PLACED` → `CONFIRMED` → `SHIPPED` → `DELIVERED`
`PLACED` → `CANCELLED` (user can cancel only in PLACED or CONFIRMED status)

### Frontend Flow
- **Checkout Dialog**: `CheckoutDialogComponent` (Material Dialog opened from CartComponent)
- Fields: Shipping Address (required), Payment Method (radio: UPI/Card/COD), Coupon Code (optional with "Apply" button).

## Step-by-Step Flow

### Positive Scenario
1. User has items in cart and clicks "Proceed to Checkout".
2. Checkout dialog opens with: Shipping Address textarea, Payment Method radio buttons, Coupon Code input.
3. User enters their shipping address.
4. User selects "UPI" as payment method.
5. (Optional) User enters coupon code "SAVE10" and clicks "Apply" → coupon is validated via `GET /coupons/validate/SAVE10` → discount percentage displayed.
6. User clicks "Place Order".
7. `POST /api/v1/orders` is called with the form data.
8. Backend creates the order, clears the cart, returns order details.
9. `POST /api/v1/payments/{orderId}` is called to process payment.
10. Success snackbar: "Order placed successfully!"
11. User is redirected to the orders page to view their new order.

## Positive Scenarios
1. **Order with UPI**: Order placed → payment processed → order confirmed → transaction ID generated.
2. **Order with COD**: Order placed → payment pending → order confirmed.
3. **Order with Coupon**: Valid coupon applied → discount shown → total reduced.
4. **Cart Cleared**: After order placement, cart is empty.
5. **Order Visible**: New order appears in user's order history.

## Negative Scenarios and Error Messages
1. **Empty Cart**: Cart has no items → `"Cart is empty"` error, order not created.
2. **Missing Shipping Address**: Address not provided → client-side validation prevents submission.
3. **Invalid Coupon Code**: Code doesn't exist → `"Coupon not found"` error.
4. **Expired Coupon**: Coupon outside valid date range → `"Coupon is expired or not yet valid"`.
5. **Inactive Coupon**: Coupon disabled by admin → `"Coupon is inactive"`.
6. **Payment Already Processed**: Duplicate payment attempt → `"Payment already processing or completed"`.
7. **Network Error**: Backend unreachable → error snackbar, order not placed.

## Acceptance Criteria
- [ ] Checkout dialog opens from the cart page's "Proceed to Checkout" button.
- [ ] Dialog has: Shipping Address (textarea, required), Payment Method (UPI/Card/COD), Coupon Code (optional).
- [ ] Coupon "Apply" button validates the code via API and shows discount.
- [ ] "Place Order" button calls `POST /orders` with correct payload.
- [ ] Payment is processed automatically after order creation.
- [ ] Cart is cleared after successful order placement.
- [ ] Success snackbar appears with confirmation message.
- [ ] User is redirected to orders page.
- [ ] Empty cart prevents checkout (order not created).
- [ ] Invalid/expired/inactive coupons show appropriate error messages.
- [ ] All three payment methods (UPI, Card, COD) are functional.
