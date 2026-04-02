# US-010: Wishlist Management

As a logged-in user, I want to add products to my wishlist, view my saved items, remove items from the wishlist, and quickly add wishlist items to my cart, so that I can save products for later purchase.

## Business Case
Wishlists serve as a "save for later" mechanism that increases user engagement and return visits. Users may not be ready to purchase immediately but want to bookmark items. For Havenza, wishlists provide insight into product interest (even without purchase) and serve as a re-engagement tool.

## Business Logic
Each user can add any product to their wishlist. Wishlists are stored per-user with references to product entities. The system prevents duplicate entries (same user + same product). Users can also "Quick Add" items from the wishlist directly to their cart.

### API Endpoints (All Auth Required)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/wishlists?page=0&size=10` | Get user's wishlist (paginated) |
| `POST` | `/api/v1/wishlists/{productId}` | Add product to wishlist |
| `DELETE` | `/api/v1/wishlists/{productId}` | Remove product from wishlist |

### Frontend Pages
- **Route**: `/wishlist`
- **Component**: `WishlistComponent`
- **Navigation**: Accessible via "Wishlist" in the user menu dropdown.

### Wishlist State
- The `WishlistService` maintains a `wishlistItems` signal that is loaded on app startup for authenticated users.
- `isWishlisted(productId)` method checks if a product is in the wishlist (used for heart icon state on product cards).

## Step-by-Step Flow

### Positive Scenario
1. User navigates to `/wishlist` from the user menu.
2. Wishlist page loads showing all saved products in a grid layout.
3. Each card shows: product image, category tag, name, price, a "Remove" (X) button, and a "Quick Add" button.
4. User clicks "Quick Add" on a product → first variant is added to cart with quantity 1 → snackbar: "Added to cart!".
5. User clicks "Remove" (X) on a product → product removed from wishlist → snackbar: "Removed from wishlist".
6. The product list page and homepage show filled heart icons for wishlisted products.

## Positive Scenarios
1. **Add from Product List**: User clicks empty heart on product card → product added to wishlist, heart fills red.
2. **Add from Product Detail**: User clicks "Add to Wishlist" button → product added.
3. **Remove from Product List**: User clicks filled heart → product removed, heart becomes outline.
4. **Remove from Wishlist Page**: User clicks X button → product removed, card disappears.
5. **Quick Add to Cart**: User clicks "Quick Add" → first variant added to cart.
6. **Persistent State**: Heart icon state is consistent across product list, homepage, and wishlist page.

## Negative Scenarios and Error Messages
1. **Empty Wishlist**: No saved items → empty state with heart icon: "Your wishlist is empty. You haven't added any products to your wishlist yet." with "Explore Products" link.
2. **Not Logged In**: Guest tries to add to wishlist → snackbar: "Please login to use wishlist" with "Login" button.
3. **Duplicate Add**: Product already in wishlist → API may return error or silently ignore.
4. **Network Error**: API failure → error snackbar.
5. **Broken Images**: Invalid thumbnails → product placeholder icon shown.

## Acceptance Criteria
- [ ] Wishlist page is accessible at `/wishlist` for authenticated users only.
- [ ] Wishlist grid shows product image, category, name, price, remove button, and "Quick Add" button.
- [ ] "Quick Add" adds the first variant of the product to the cart via `POST /cart/items`.
- [ ] Remove button calls `DELETE /wishlists/{productId}` and removes the card from the grid.
- [ ] Heart icon on product list and homepage reflects wishlist state correctly.
- [ ] Heart icon toggles between outline (not wishlisted) and filled red (wishlisted).
- [ ] Unauthenticated users see a "Login" prompt when clicking the heart icon.
- [ ] Empty wishlist shows appropriate empty state.
- [ ] Broken product images show product placeholder icon.
- [ ] Wishlist is responsive on mobile devices.
