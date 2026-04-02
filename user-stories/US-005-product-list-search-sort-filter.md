# US-005: Product List with Search, Sort & Filter

As a visitor or logged-in user, I want to view a dedicated products page with category filtering, sorting options (newest, price low-to-high, price high-to-low), and search functionality, so that I can efficiently find the products I am looking for.

## Business Case
A dedicated product listing page with robust filtering and sorting is essential for product discovery beyond the homepage. Users often arrive via search or direct links and need powerful tools to narrow down selections from a large catalog. For Havenza, effective search and filter capabilities reduce friction in the purchase journey and increase conversion rates.

## Business Logic
The Products page fetches all products from the backend with server-side sorting. Category filtering and text search are handled client-side after the initial data load. The wishlist state is also loaded for authenticated users to show heart icons on product cards.

### API Endpoints
1. **Products**: `GET /api/v1/products?page=0&size=100&sort={sortParam}` (Public)
   - Sort params: `createdAt,desc` (default), `price_asc`, `price_desc`
2. **Categories**: `GET /api/v1/categories` (Public)
3. **Wishlist**: `GET /api/v1/wishlists` (Auth required — loaded for heart icon state)

### Sorting Options
| UI Label | Sort Parameter |
|----------|---------------|
| Newest First | `createdAt,desc` |
| Price: Low to High | `price_asc` |
| Price: High to Low | `price_desc` |

### Search Behavior
- Search is triggered via URL query parameter: `/products?search=keyword`
- Search filters client-side across: product name, description, and category name (case-insensitive).
- Search can be initiated from the global search bar in the navigation header.

### Frontend Pages
- **Route**: `/products` (with optional query params `?category=ID&search=term`)
- **Component**: `ClientProductListComponent`

## Step-by-Step Flow

### Positive Scenario
1. User navigates to `/products` from the navigation bar "Products" link.
2. The page loads with all products displayed in a responsive grid.
3. Two dropdown filters appear: Category (default: "All Categories") and Sort By (default: "Newest First").
4. User selects "Electronics" from the Category dropdown → grid filters to show only electronics products.
5. User changes Sort By to "Price: Low to High" → page re-fetches products with `sort=price_asc`.
6. Each product card shows: thumbnail image, category tag, product name, price, and a wishlist heart icon.
7. User clicks the heart icon → if logged in, product is added/removed from wishlist; if not logged in, a snackbar says "Please login to use wishlist" with a "Login" action button.
8. User clicks a product card → navigated to product detail page `/products/{slug}`.

## Positive Scenarios
1. **Category Filter**: Selecting a category filters products instantly (client-side).
2. **Sort Change**: Changing sort triggers a new API call with updated sort parameter.
3. **Search from Navbar**: Typing in the global search bar and pressing enter navigates to `/products?search=term`.
4. **Wishlist Toggle**: Logged-in user can add/remove from wishlist with visual feedback (filled/outline heart).
5. **Combined Filters**: Category + Search work together (both applied client-side).
6. **Empty Result**: No matching products → "No products found" empty state with icon.

## Negative Scenarios and Error Messages
1. **No Products Match**: Filter/search combination returns 0 results → empty state with inventory icon and message: "No products found. We couldn't find any products matching your criteria."
2. **Wishlist Without Login**: Guest clicks heart icon → snackbar: "Please login to use wishlist" with "Login" button.
3. **Backend Error**: Products API fails → empty grid, no crash.
4. **Broken Images**: Invalid thumbnail URLs → product placeholder icon shown via `ImgFallbackDirective`.

## Acceptance Criteria
- [ ] Products page is accessible at `/products` route without authentication.
- [ ] Category dropdown lists all categories from the API plus "All Categories" option.
- [ ] Sort dropdown offers: Newest First, Price Low to High, Price High to Low.
- [ ] Changing sort triggers a new API call with the correct sort parameter.
- [ ] Category filter works client-side and filters the displayed products.
- [ ] Search query parameter filters products by name, description, and category name.
- [ ] Product cards display: thumbnail, category tag, name, price, and wishlist heart icon.
- [ ] Wishlist heart icon toggles correctly for authenticated users.
- [ ] Unauthenticated users see a "Login" prompt when clicking the heart icon.
- [ ] Empty results show an appropriate empty state.
- [ ] Product cards are clickable and navigate to `/products/{slug}`.
- [ ] Broken images show a product placeholder icon.
- [ ] Grid is responsive across desktop, tablet, and mobile.
