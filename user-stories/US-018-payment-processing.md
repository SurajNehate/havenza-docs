# US-018: Payment Processing

As a logged-in user who has placed an order, I want the payment to be processed automatically based on my selected payment method (UPI, Card, or COD), so that my order is confirmed and ready for fulfillment.

## Business Case
Payment processing is the revenue-capture event that turns orders into actual sales. Supporting multiple payment methods (UPI, Card, COD) caters to diverse customer preferences across the Indian market. For Havenza, reliable payment processing ensures revenue collection and enables order fulfillment to begin.

## Business Logic
Payment processing is triggered automatically after order placement. The system currently simulates a payment gateway. For UPI and Card payments, the system generates a transaction ID and marks payment as `SUCCESS`. For COD, payment remains in `PENDING` status until delivery. Regardless of payment method, the order status moves to `CONFIRMED` after payment processing.

### API Endpoints (Auth Required)
| Method | URL | Description |
|--------|-----|-------------|
| `POST` | `/api/v1/payments/{orderId}` | Process payment for an order |
| `GET` | `/api/v1/payments/{orderId}` | Get payment status for an order |

### Payment Processing Logic
| Payment Method | Payment Status | Transaction ID | Order Status After |
|---------------|---------------|----------------|-------------------|
| `UPI` | `SUCCESS` | `TXN-XXXXXXXX` (UUID-based) | `CONFIRMED` |
| `CARD` | `SUCCESS` | `TXN-XXXXXXXX` (UUID-based) | `CONFIRMED` |
| `COD` | `PENDING` | `null` | `CONFIRMED` |

### Payment Amount Calculation
`paymentAmount = order.totalAmount - order.discountAmount`

### Payment Data Model
| Field | Type | Description |
|-------|------|-------------|
| id | Long | Auto-generated |
| order | OrderEntity | Reference to the order |
| method | PaymentMethod | UPI, CARD, or COD |
| amount | BigDecimal | Payment amount |
| status | PaymentStatus | PENDING, SUCCESS, FAILED, REFUNDED |
| transactionId | String | Gateway transaction reference |
| createdAt | LocalDateTime | Payment timestamp |

### Payment Statuses
- `PENDING` — Payment initiated but not completed (COD)
- `SUCCESS` — Payment confirmed (UPI/Card)
- `FAILED` — Payment rejected (not implemented yet)
- `REFUNDED` — Payment refunded (not implemented yet)

## Step-by-Step Flow

### Positive Scenario (UPI/Card)
1. User places an order with UPI as payment method.
2. After order creation, `POST /payments/{orderId}` is auto-called from the frontend checkout flow.
3. Backend verifies the order belongs to the user.
4. Backend checks no duplicate payment exists for this order.
5. Payment record created with `status = SUCCESS`, transaction ID generated.
6. Order status updated from `PLACED` to `CONFIRMED`.
7. Frontend receives success response.

### Positive Scenario (COD)
1. User places an order with COD as payment method.
2. `POST /payments/{orderId}` is called.
3. Payment record created with `status = PENDING`.
4. Order status updated to `CONFIRMED`.
5. Payment will be marked as SUCCESS upon delivery (manual step).

## Positive Scenarios
1. **UPI Payment**: Payment processed instantly → SUCCESS, transaction ID generated.
2. **Card Payment**: Same as UPI → SUCCESS.
3. **COD Payment**: Payment status = PENDING, order still CONFIRMED.
4. **Get Payment Status**: `GET /payments/{orderId}` returns current payment details.

## Negative Scenarios and Error Messages
1. **Order Not Found**: Invalid order ID → `"Order not found"`.
2. **Not Authorized**: User tries to process payment for another user's order → `"Not authorized"`.
3. **Duplicate Payment**: Payment already exists for this order → `"Payment already processing or completed"`.
4. **Payment Not Found**: `GET /payments/{orderId}` for order without payment → `"Payment not found for order"`.

## Acceptance Criteria
- [ ] Payment is processed automatically after order placement in the checkout flow.
- [ ] UPI and Card payments result in `SUCCESS` status with a generated transaction ID.
- [ ] COD payments result in `PENDING` status with no transaction ID.
- [ ] Order status changes to `CONFIRMED` after payment processing.
- [ ] Duplicate payment attempts are rejected.
- [ ] Payment status can be retrieved via `GET /payments/{orderId}`.
- [ ] Only the order owner can process payment or view payment status.
