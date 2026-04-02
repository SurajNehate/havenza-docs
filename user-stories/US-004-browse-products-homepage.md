# US-004: Browse Products & Homepage

As a visitor or logged-in user, I want to browse the Havenza homepage with a dynamic product carousel, category filters, and a product grid, so that I can discover products easily and navigate to items of interest.

## Business Case
The homepage is the primary landing page and the most critical conversion funnel entry point. A visually appealing carousel of featured products captures attention, while category filters and a product grid enable product discovery. For Havenza, an engaging homepage reduces bounce rates and increases product page visits, directly impacting conversion rates.

## Business Logic
The homepage fetches dynamic promotional content from the Banners API for the hero section. The "Our Collection" grid shows up to 50 products and supports client-side category filtering, including a special "NEW" filter that highlights the most recently added items.

### API Endpoints (Public — No Auth Required)
1. **Featured Banners (Carousel)**: `GET /api/v1/banners`
2. **All Products (Grid)**: `GET /api/v1/products?page=0&size=50&sort=createdAt,desc`
3. **Categories**: `GET /api/v1/categories`

### Response Structure
```json
{
  "success": true,
  "data": {
    "content": [ { "id": 1, "name": "...", "slug": "...", "basePrice": 350, "thumbnailUrl": "...", "category": { "id": 1, "name": "Electronics" }, "variants": [...], "images": [...] } ],
    "totalElements": 25,
    "totalPages": 1,
    "pageNo": 0,
    "pageSize": 50
  }
}
```

### Frontend Pages
- **Route**: `/` (root)
- **Component**: `HomeComponent`

### Homepage Sections
1. **Hero Carousel**: Fixed 450px height (not full-viewport to improve scroll discovery), auto-rotating every 5 seconds, with left/right navigation arrows and dot indicators. Each slide displays the banner title/promotion and an optional "Shop Now" button that routes to a specific link.
2. **Our Collection Grid**: Tabbed filter navigation (All, NEW, followed by dynamic categories), responsive product grid (`grid-template-columns: repeat(auto-fill, minmax(260px, 1fr))`), each card shows thumbnail, category label, product name, and price.

## Step-by-Step Flow

### Positive Scenario
1. Visitor opens `https://havenza.netlify.app/`.
2. The hero carousel loads with the 5 newest products, auto-rotating every 5 seconds.
3. Visitor can click left/right arrows or dot indicators to navigate slides manually.
4. Each slide shows the product image as background, with an overlay containing product name, description snippet, price (₹), and "View Product" button.
5. Below the carousel, the "Our Collection" section loads with category filter chips including "All" and "NEW".
6. By default, "All" filter is active, showing all products.
7. Visitor clicks the "NEW" category chip → grid filters to show the 5 most recently arrivals.
8. Visitor clicks a category chip (e.g., "Electronics") → grid filters to show only products in that category.
9. Visitor clicks the "All" chip → grid resets to show all products.
10. Visitor clicks on a product card → navigated to `/products/{slug}` (product detail page).
10. Hovering over a product card shows a subtle scale animation and a shopping cart FAB.

## Positive Scenarios
1. **Auto-rotation**: Carousel cycles through products automatically every 5 seconds.
2. **Manual Navigation**: Left/right arrows and dot indicators work correctly.
3. **Category Filtering**: Clicking a category chip filters products instantly (client-side).
4. **Product Card Interaction**: Hover effect (translateY + shadow) and cart icon overlay appear.
5. **Responsive Layout**: Grid adapts from 4 columns on desktop to 1 column on mobile.
6. **Image Fallback**: Products without thumbnail show a product placeholder icon (not a broken image).

## Negative Scenarios and Error Messages
1. **No Products**: API returns empty content → "No products found in this category." message displayed.
2. **Backend Unavailable**: API call fails → products grid is empty, no error is shown to user.
3. **Broken Images**: Product thumbnail URL invalid → `ImgFallbackDirective` replaces with product placeholder SVG.
4. **Slow Network**: Carousel and grid show loading state until data arrives.
5. **No Categories**: If categories API fails → only "All" filter chip is shown.

## Acceptance Criteria
- [ ] Homepage loads at `/` route without authentication.
- [ ] Hero carousel displays up to 5 active banners fetched from the Banners API with auto-rotation (5s interval).
- [ ] Carousel has left/right navigation arrows and dot indicators.
- [ ] Carousel has a fixed height of 450px for better vertical visibility of the grid below.
- [ ] Each carousel slide shows the promotional title and an optional "Shop Now" button.
- [ ] "Our Collection" section displays a product grid with all products.
- [ ] Category filter chips are rendered dynamically, including hardcoded "All" and "NEW" tabs.
- [ ] Clicking the "NEW" chip filters for the most recent 5 products.
- [ ] Clicking a category chip filters the product grid client-side.
- [ ] Product cards show thumbnail, category label, name, and price.
- [ ] Clicking a product card navigates to `/products/{slug}`.
- [ ] Broken product images display a product placeholder icon via `ImgFallbackDirective`.
- [ ] Layout is responsive: 4 columns on desktop, 1 column on mobile.
- [ ] Empty category shows "No products found in this category." message.
