# US-016: Admin Banner Management

As an admin user, I want to create and manage homepage banners so that I can control the visual promotions displayed on the Havenza storefront.

## Business Case
Banners are the primary marketing real estate on the e-commerce homepage. They drive awareness of promotions, new arrivals, and seasonal campaigns. Admins need to create, list, and manage banners without developer intervention. For Havenza, banner management enables agile marketing campaigns that can be deployed instantly.

## Business Logic
Banners have a title, image URL, optional link URL, active flag, and sort order. Only active banners are displayed on the customer-facing homepage. Banners are ordered by `sortOrder` for display sequencing.

### API Endpoints
| Method | URL | Auth | Description |
|--------|-----|------|-------------|
| `GET` | `/api/v1/banners` | Public | Get active banners (customer-facing) |
| `GET` | `/api/v1/admin/banners` | Admin | Get all banners (including inactive) |
| `POST` | `/api/v1/admin/banners` | Admin | Create new banner |
| `PUT` | `/api/v1/admin/banners/{id}` | Admin | Update existing banner |
| `DELETE` | `/api/v1/admin/banners/{id}` | Admin | Delete banner |

### Banner Data Model
| Field | Type | Description |
|-------|------|-------------|
| id | Long | Auto-generated ID |
| title | String | Banner title/description |
| imageUrl | String | Cloudinary-hosted image URL (Primary) |
| linkUrl | String | Optional click-through URL |
| active | Boolean | Whether banner is currently displayed |
| sortOrder | Integer | Display ordering (lower = first) |

### Create Banner Request
```json
{
  "title": "Summer Sale - Up to 50% Off!",
  "imageUrl": "https://example.com/banner-summer-sale.jpg",
  "linkUrl": "/products?category=fashion",
  "active": true,
  "sortOrder": 1
}
```

### Frontend Pages
- **Admin Route**: `/admin/banners`
- **Component**: `AdminBannerListComponent`

## Step-by-Step Flow

### Create & Manage Banner
1. Admin navigates to `/admin/banners`.
2. Existing banners are listed with: Title, Image preview, Link URL, Active status, and Action buttons.
3. Admin clicks "Create Banner" → `BannerFormDialogComponent` opens.
4. Admin clicks the **"Upload Image"** area → selects a local file → file is uploaded to Cloudinary → URL is returned and displayed as preview.
5. Admin fills: Title, Link URL (optional), Active toggle, Sort Order.
6. `POST /admin/banners` is called → New banner appears.
7. Admin clicks "Edit" → Dialog opens with pre-filled content (including existing image preview).
8. Admin clicks "Delete" → `DELETE /admin/banners/{id}` called after confirmation.

### Customer View
1. Customer visits the Havenza homepage.
2. `GET /banners` returns only active banners.
3. Banners may be displayed in the hero section or as promotional strips.

## Positive Scenarios
1. **Create Active Banner**: New banner with `active = true` → immediately visible on homepage.
2. **Create Inactive Banner**: New banner with `active = false` → visible in admin list but not on homepage.
3. **Sort Order**: Banners ordered by `sortOrder` for controlled display sequence.
4. **Link URL**: Banner with link URL → customers can click through to a products page.

## Negative Scenarios and Error Messages
1. **Missing Image URL**: Banner without image → empty/broken display.
2. **No Active Banners**: No banners with `active = true` → homepage banner section may be hidden or show default content.
3. **Network Error**: API failure → banners section not displayed.

## Acceptance Criteria
- [ ] Banner management is accessible at `/admin/banners` for admin users.
- [ ] Banner list displays: Title, Image preview, Link URL, Active status, Sort Order.
- [ ] "Create Banner" form uses the shared **Image Upload Component** for Cloudinary integration.
- [ ] Admin can update existing banners including replacing the image.
- [ ] Created banners appear in the admin list.
- [ ] `GET /banners` (public) returns only active banners.
- [ ] Banners are ordered by `sortOrder`.
- [ ] Active banners are visible on the customer homepage hero section.
