# US-007: Shopping Cart Management

As a logged-in user, I want to manage my shopping cart by adding items, updating quantities, removing items, and viewing the cart total, so that I can prepare my order before checkout.

## Business Case
The shopping cart is the central staging area for purchases. Users must be able to easily manage their selections—adjusting quantities, removing unwanted items, and seeing a clear total—before committing to a purchase. A seamless cart experience reduces cart abandonment. For Havenza, cart management is a direct precursor to order placement and revenue generation.

## Business Logic
Each authenticated user has a single persistent cart stored in the database. Cart items reference specific product variants (not products directly), which ensures correct pricing and stock tracking. The cart is automatically created when first accessed and is cleared after successful order placement.

### API Endpoints (All Auth Required)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/cart` | Get current user's cart |
| `POST` | `/api/v1/cart/items` | Add item to cart |
| `PUT` | `/api/v1/cart/items/{itemId}?quantity=N` | Update item quantity |
| `DELETE` | `/api/v1/cart/items/{itemId}` | Remove item from cart |
| `DELETE` | `/api/v1/cart` | Clear entire cart |

### Add to Cart Request
```json
{ "variantId": 5, "quantity": 1 }
```

### Cart Response
```json
{
  "success": true,
  "data": {
    "id": 1,
    "userId": 1,
    "items": [
      {
        "id": 10,
        "variant": {
          "id": 5,
          "sku": "WH-RED-001",
          "name": "Red",
          "price": 2999.00,
          "stockQuantity": 15,
          "productName": "Wireless Headphones",
          "productSlug": "wireless-headphones"
        },
        "quantity": 2
      }
    ],
    "updatedAt": "2026-04-01T12:00:00"
  }
}
```

### Business Rules
- If the same variant is added again, the quantity is incremented (not a duplicate entry).
- Quantity cannot exceed `variant.stockQuantity`.
- Setting quantity to 0 removes the item.
- Cart is cleared automatically after successful order placement.

### Frontend Pages
- **Route**: `/cart`
- **Component**: `CartComponent`
- **Navigation**: Accessible via cart icon in the navigation bar.

## Step-by-Step Flow

### Positive Scenario
1. User clicks the cart icon in the navigation bar.
2. Cart page loads, showing all cart items with product image, name, variant name, unit price, and quantity controls.
3. Each item has +/- buttons to adjust quantity and a delete button to remove.
4. User clicks "+" to increase quantity → `PUT /cart/items/{itemId}?quantity=N` is called.
5. User clicks "-" to decrease quantity → same PUT call with decremented quantity.
6. Cart total is calculated and displayed in a summary sidebar.
7. User clicks "Proceed to Checkout" → checkout dialog opens.
8. User fills shipping address, selects payment method (UPI/Card/COD), optionally applies a coupon code.
9. User clicks "Place Order" → order is created from cart contents → cart is cleared → redirect to order confirmation.

## Positive Scenarios
1. **Add Item**: Adding a new variant creates a new cart item.
2. **Increment Existing**: Adding an already-carted variant increments its quantity.
3. **Quantity Update**: +/- buttons correctly update quantity via PUT API.
4. **Remove Item**: Delete button removes the item and refreshes cart view.
5. **Cart Total**: Total is calculated as sum of (unit price × quantity) for all items.
6. **Clear Cart**: "Clear Cart" action removes all items.
7. **Checkout Flow**: Proceed to checkout opens the checkout dialog.

## Negative Scenarios and Error Messages
1. **Empty Cart**: No items in cart → empty state: "Your cart is empty" with a "Shop Now" button linking to `/products`.
2. **Stock Exceeded**: Quantity exceeds stock → "+" button is disabled when `quantity >= stockQuantity`.
3. **Minimum Quantity**: Quantity at 1 → "-" button is disabled.
4. **Unauthenticated Access**: Guest visits `/cart` → redirected to login (via auth guard).
5. **Item Not Found**: Cart item deleted from DB → `"Cart item not found"` error.
6. **Network Error**: API failure → error snackbar.
7. **Product Image Missing**: Broken image URL → product placeholder icon shown.

## Acceptance Criteria
- [ ] Cart page is accessible at `/cart` for authenticated users only.
- [ ] All cart items are displayed with product image, name, variant, price, and quantity.
- [ ] Quantity +/- buttons correctly call `PUT /cart/items/{itemId}?quantity=N`.
- [ ] "+" button is disabled when quantity equals stock quantity.
- [ ] "-" button is disabled when quantity is 1.
- [ ] Delete button removes the item via `DELETE /cart/items/{itemId}`.
- [ ] Cart total is correctly calculated and displayed.
- [ ] Empty cart shows an appropriate empty state with "Shop Now" link.
- [ ] "Proceed to Checkout" opens the checkout dialog.
- [ ] Checkout dialog has: shipping address field, payment method selector (UPI/Card/COD), optional coupon code field.
- [ ] Successful order placement clears the cart.
- [ ] Broken product images display product placeholder icon.
- [ ] Cart page is responsive on mobile devices.
