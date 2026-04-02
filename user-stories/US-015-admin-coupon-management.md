# US-015: Admin Coupon Management

As an admin user, I want to create and manage discount coupons with configurable parameters (code, discount percentage, max discount, min order, validity period), so that I can run promotions to incentivize purchases on the Havenza platform.

## Business Case
Coupons are a powerful promotional tool that drives sales, rewards loyal customers, and helps clear inventory. Admins need to create coupons with precise controls over discount amounts, order minimums, and validity windows. For Havenza, coupon management directly supports marketing campaigns and customer acquisition strategies.

## Business Logic
Coupons are identified by unique codes (auto-uppercased). Each coupon has a percentage-based discount with optional maximum discount cap and minimum order threshold. Coupons have a validity window defined by `validFrom` and `validUntil` dates and can be deactivated via the `active` flag. Customers validate coupons during checkout.

### API Endpoints
| Method | URL | Auth | Description |
|--------|-----|------|-------------|
| `GET` | `/api/v1/admin/coupons` | Admin | List all coupons |
| `POST` | `/api/v1/admin/coupons` | Admin | Create new coupon |
| `PUT` | `/api/v1/admin/coupons/{id}` | Admin | Update existing coupon |
| `DELETE` | `/api/v1/admin/coupons/{id}` | Admin | Delete coupon |
| `PATCH` | `/api/v1/admin/coupons/{id}/status` | Admin | Toggle active status |
| `GET` | `/api/v1/coupons/validate/{code}` | Public | Validate coupon for checkout |

### Create Coupon Request
```json
{
  "code": "SAVE20",
  "discountPercentage": 20,
  "maxDiscountAmount": 500.00,
  "minOrderAmount": 1000.00,
  "validFrom": "2026-04-01T00:00:00",
  "validUntil": "2026-04-30T23:59:59"
}
```

### Coupon Validation Rules
1. Coupon code must exist (case-insensitive, stored as uppercase).
2. Coupon must have `active = true`.
3. Current date/time must be between `validFrom` and `validUntil`.

### Coupon Data Model
| Field | Type | Description |
|-------|------|-------------|
| code | String | Unique coupon code (uppercase) |
| discountPercentage | Double | Discount percentage (e.g., 20 = 20%) |
| maxDiscountAmount | BigDecimal | Maximum discount cap in ₹ |
| minOrderAmount | BigDecimal | Minimum order amount to use coupon |
| validFrom | LocalDateTime | Start of validity window |
| validUntil | LocalDateTime | End of validity window |
| active | Boolean | Whether coupon is currently active |

### Frontend Pages
- **Route**: `/admin/coupons`
- **Component**: `AdminCouponListComponent`

## Step-by-Step Flow

### Create & Manage Coupon
1. Admin navigates to `/admin/coupons`.
2. Existing coupons are listed with: Code, Discount %, Max Discount, Min Order, Validity dates, and an Active/Inactive toggle.
3. Admin clicks "Create Coupon" button → `CouponFormDialogComponent` opens.
4. Admin fills: Code, Discount %, Max Discount, Min Order, Valid From, Valid Until and clicks "Save".
5. `POST /admin/coupons` is called → New coupon appears.
6. Admin clicks "Edit" (pencil icon) on an existing coupon → Dialog opens with pre-filled data.
7. Admin clicks "Delete" (trash icon) → Confirmation appears → `DELETE /admin/coupons/{id}` called.
8. Admin flips the "Status" toggle → `PATCH /admin/coupons/{id}/status` called → Coupon instantly activated/deactivated.

### Customer Validates Coupon (During Checkout)
1. Customer enters coupon code "SAVE20" in the checkout dialog.
2. Customer clicks "Apply".
3. `GET /coupons/validate/SAVE20` is called.
4. If valid → discount percentage is displayed, checkout total is reduced.
5. If invalid/expired → error message shown.

## Positive Scenarios
1. **Create Coupon**: New coupon created with all fields → appears in the admin list.
2. **Validate Valid Coupon**: Customer applies valid, active, within-date-range coupon → discount applied.
3. **List Coupons**: Admin sees all coupons with relevant details.
4. **Uppercase Handling**: Coupon code entered as "save20" is matched as "SAVE20".

## Negative Scenarios and Error Messages
1. **Duplicate Code**: Creating coupon with existing code → `"Coupon code already exists"`.
2. **Coupon Not Found**: Invalid code validation → `"Coupon not found"`.
3. **Inactive Coupon**: Coupon with `active = false` → `"Coupon is inactive"`.
4. **Expired Coupon**: Current date outside validity window → `"Coupon is expired or not yet valid"`.
5. **Future Coupon**: Coupon with `validFrom` in the future → same error as expired.

## Acceptance Criteria
- [ ] Coupon management is accessible at `/admin/coupons` for admin users.
- [ ] Coupon list displays: Code, Discount %, Max Discount, Min Order, Validity dates, Active status.
- [ ] "Create Coupon" form has all required fields with validation.
- [ ] Admin can Edit all fields of an existing coupon.
- [ ] Admin can permanently Delete a coupon with a confirmation step.
- [ ] Admin can Toggle coupon status (active/inactive) without opening a dialog.
- [ ] Coupon code is auto-uppercased on creation/update.
- [ ] Duplicate coupon codes are rejected with an error message.
- [ ] Coupon validation via `GET /coupons/validate/{code}` returns coupon details for valid coupons.
- [ ] Validation rejects: non-existent, inactive, and expired coupons with specific error messages.
- [ ] Coupon discount is correctly applied during checkout flow.
