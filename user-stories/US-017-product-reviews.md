# US-017: Product Reviews

As a logged-in user who has browsed a product, I want to submit a star rating and text review for a product and view other customers' reviews, so that I can share my experience and make informed purchasing decisions based on community feedback.

## Business Case
Product reviews provide social proof that directly influences purchase decisions. Reviews build trust, improve product discoverability (content for SEO), and give the business actionable feedback on product quality. For Havenza, reviews increase conversion rates by reducing uncertainty for prospective buyers.

## Business Logic
Any authenticated user can submit one review per product (duplicate prevention). Reviews consist of a 1-5 star rating and a text comment. Reviews are auto-approved (`approved = true`) in the current implementation. Only approved reviews are visible on the product page. Users can delete their own reviews.

### API Endpoints
| Method | URL | Auth | Description |
|--------|-----|------|-------------|
| `POST` | `/api/v1/reviews` | Required | Submit a new review |
| `GET` | `/api/v1/reviews/product/{productId}?page=0&size=10` | Public | Get product reviews (paginated) |
| `DELETE` | `/api/v1/reviews/{reviewId}` | Required | Delete own review |

### Create Review Request
```json
{
  "productId": 1,
  "rating": 5,
  "comment": "Excellent product! Great build quality and fast delivery."
}
```

### Review Response
```json
{
  "id": 1,
  "productId": 1,
  "userName": "John Doe",
  "rating": 5,
  "comment": "Excellent product!",
  "approved": true,
  "createdAt": "2026-04-01T12:00:00"
}
```

### Business Rules
- One review per user per product (enforced by `existsByUserIdAndProductId` check).
- Rating range: 1-5 (validation TBD — currently no min/max constraint in backend).
- Reviews are auto-approved (no manual moderation workflow).
- Users can only delete their own reviews (ownership verified by `userId`).
- Reviews are displayed newest first on the product detail page.

### Frontend Integration
- Reviews section is part of the `ClientProductDetailComponent` at `/products/{slug}`.
- Review form appears below the product details.
- Existing reviews are listed with: user name, star rating, comment text, and date.

## Step-by-Step Flow

### Submit Review
1. User navigates to a product detail page.
2. Below product details, user sees existing reviews and a "Write a Review" form.
3. User selects a star rating (1-5 stars).
4. User types a comment in the text area.
5. User clicks "Submit Review" → `POST /reviews` is called.
6. Snackbar: "Review added successfully".
7. New review appears at the top of the reviews list.

### Delete Review
1. User sees their own review with a delete option.
2. User clicks "Delete" → `DELETE /reviews/{reviewId}`.
3. Snackbar: "Review deleted". Review removed from the list.

## Positive Scenarios
1. **Submit Review**: User leaves a 5-star review with comment → review appears immediately.
2. **View Reviews**: All approved reviews visible with star ratings, comments, and usernames.
3. **Pagination**: More than 10 reviews → pagination controls appear.
4. **Delete Own Review**: User removes their review → review disappears from list.

## Negative Scenarios and Error Messages
1. **Duplicate Review**: User tries to submit a second review for the same product → `"You have already reviewed this product"`.
2. **Product Not Found**: Review for non-existent product → `"Product not found"`.
3. **Delete Others' Review**: User tries to delete another user's review → `"Not authorized to delete this review"`.
4. **Unauthenticated**: Guest tries to submit review → must log in first.
5. **No Reviews**: Product has no reviews → "No reviews yet. Be the first to review!" message.

## Acceptance Criteria
- [ ] Reviews section is visible on the product detail page.
- [ ] Review form has: Star rating selector (1-5), Comment text area, Submit button.
- [ ] Submitting a review calls `POST /reviews` with `productId`, `rating`, `comment`.
- [ ] Success snackbar appears after submission.
- [ ] New review appears in the list immediately.
- [ ] Reviews display: user name, star rating, comment, date.
- [ ] One review per user per product — duplicate submission is prevented.
- [ ] Users can delete their own reviews.
- [ ] Non-owner deletion attempts are rejected.
- [ ] Reviews are paginated (10 per page).
- [ ] Reviews are sorted newest first.
- [ ] Empty state: "No reviews yet" message.
