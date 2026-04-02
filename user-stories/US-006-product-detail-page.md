# US-006: Product Detail Page

As a visitor or logged-in user, I want to view a detailed product page with an image gallery, variant selection, price display, description, and the ability to add the product to my cart or wishlist, so that I can make an informed purchase decision.

## Business Case
The product detail page is the most critical conversion point in the e-commerce funnel. This is where users evaluate product information and decide whether to purchase. A rich product page with high-quality images, clear variant options, pricing, reviews, and easy add-to-cart functionality directly drives revenue. For Havenza, this page must be visually compelling and functionally complete.

## Business Logic
The product detail page fetches a single product by its URL slug. The page displays all product images in a gallery, allows variant selection (which updates the displayed price), and provides add-to-cart and add-to-wishlist actions. Reviews for the product are loaded separately.

### API Endpoints
1. **Product Detail**: `GET /api/v1/products/{slug}` (Public)
2. **Reviews**: `GET /api/v1/reviews/product/{productId}?page=0&size=10` (Public)
3. **Add to Cart**: `POST /api/v1/cart/items` (Auth required)
   ```json
   { "variantId": 5, "quantity": 1 }
   ```
4. **Add to Wishlist**: `POST /api/v1/wishlists/{productId}` (Auth required)
5. **Add Review**: `POST /api/v1/reviews` (Auth required)
   ```json
   { "productId": 1, "rating": 5, "comment": "Excellent product!" }
   ```

### Product Data Structure
- **name**: Product display name
- **slug**: URL-friendly identifier
- **description**: Full product description
- **basePrice**: Default price (used when no variant selected)
- **thumbnailUrl**: Primary product image
- **category**: Associated category (name, slug)
- **variants**: Array of variants, each with: name, sku, price, stockQuantity, imageUrl
- **images**: Array of additional product images with sort order

### Frontend Pages
- **Route**: `/products/:slug`
- **Component**: `ClientProductDetailComponent`

## Step-by-Step Flow

### Positive Scenario
1. User arrives at `/products/wireless-headphones` (from product card click or direct URL).
2. Main product image is displayed prominently; thumbnail images appear below.
3. User clicks a thumbnail → main image updates to the selected image.
4. Product name, category breadcrumb, and price are displayed.
5. If product has multiple variants, variant chips/buttons are shown.
6. User selects a variant (e.g., "Red / 64GB") → displayed price updates to the variant's price.
7. If the selected variant has stock > 0, "Add to Cart" button is enabled.
8. User clicks "Add to Cart" → `POST /cart/items` is called → success snackbar: "Added to cart!" with "View Cart" action.
9. User can also click "Add to Wishlist" → product saved to wishlist with confirmation snackbar.
10. Below the product details, reviews section loads with star ratings and comments.
11. User can submit their own review (rating + comment).
12. "Back" button returns to the previous page.

## Positive Scenarios
1. **Gallery Navigation**: Clicking thumbnails updates the main image smoothly.
2. **Variant Selection**: Selecting a variant updates the price and may update the displayed image.
3. **Add to Cart**: Logged-in user adds product variant to cart successfully.
4. **Add to Wishlist**: Logged-in user adds product to wishlist → heart icon turns red.
5. **Review Submission**: User submits a review → review appears in the list.
6. **Quantity Selection**: User can select quantity before adding to cart.

## Negative Scenarios and Error Messages
1. **Product Not Found**: Invalid slug → `"Product not found"` error from backend.
2. **Out of Stock**: Variant with `stockQuantity = 0` → "Add to Cart" button disabled or shows "Out of Stock".
3. **Duplicate Review**: User tries to review again → `"You have already reviewed this product"`.
4. **Add to Cart Without Login**: Guest clicks "Add to Cart" → redirect to login page or snackbar prompt.
5. **Broken Images**: Invalid image URLs → product placeholder shown via `ImgFallbackDirective`.
6. **No Reviews**: Product has no reviews → "No reviews yet. Be the first to review!" message.
7. **Network Error**: API failure → loading spinner disappears, error state shown.

## Acceptance Criteria
- [ ] Product detail page loads at `/products/{slug}` without authentication.
- [ ] Main product image and thumbnails gallery are displayed.
- [ ] Clicking thumbnails updates the main image.
- [ ] Product name, category, description, and base price are shown.
- [ ] Variants are displayed as selectable options (if available).
- [ ] Selecting a variant updates the displayed price.
- [ ] "Add to Cart" sends `POST /cart/items` with correct `variantId` and `quantity`.
- [ ] "Add to Wishlist" sends `POST /wishlists/{productId}`.
- [ ] Success snackbar appears for cart and wishlist actions.
- [ ] Reviews section displays existing reviews with star ratings.
- [ ] Authenticated users can submit a new review (rating + comment).
- [ ] Duplicate review prevention with appropriate error message.
- [ ] "Back" navigation works correctly.
- [ ] Broken images show product placeholder icon.
- [ ] Page is responsive on mobile devices.
