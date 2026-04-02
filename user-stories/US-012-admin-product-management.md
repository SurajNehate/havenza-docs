# US-012: Admin Product Management (CRUD)

As an admin user, I want to create, view, edit, and delete products with variants, categories, thumbnails, and additional images from the admin portal, so that I can manage the Havenza product catalog.

## Business Case
Product management is the core admin function that directly controls what customers see and can purchase. Admins must be able to add new products, update pricing and stock, manage product images, and remove discontinued items. For Havenza, efficient product management ensures the catalog stays current, prices are accurate, and out-of-stock items are properly handled.

## Business Logic
Products are the central entity with relationships to categories, variants, and images. Each product must have at least one variant (which defines SKU, price, and stock). The slug is auto-generated from the product name for SEO-friendly URLs. Products are soft-flagged with an `active` boolean.

### API Endpoints (Admin Only — `@PreAuthorize("hasRole('ADMIN')")`)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/products?page=0&size=10&sort=createdAt,desc` | List products (public but used in admin context) |
| `GET` | `/api/v1/admin/products/{id}` | Get product by ID for editing |
| `POST` | `/api/v1/admin/products` | Create new product |
| `PUT` | `/api/v1/admin/products/{id}` | Update existing product |
| `DELETE` | `/api/v1/admin/products/{id}` | Delete product |
| `GET` | `/api/v1/categories` | List categories for dropdown |

### Create/Update Product Request
```json
{
  "name": "Wireless Headphones",
  "description": "Premium noise-cancelling wireless headphones",
  "basePrice": 2999.00,
  "categoryId": 1,
  "thumbnailUrl": "https://example.com/thumb.jpg",
  "variants": [
    {
      "name": "Black",
      "sku": "WH-BLK-001",
      "price": 2999.00,
      "stockQuantity": 50,
      "imageUrl": null,
      "attributes": null
    }
  ],
  "imageUrls": [
    "https://example.com/img1.jpg",
    "https://example.com/img2.jpg"
  ]
}
```

### Business Rules
- **Slug generation**: Auto-generated from product name: lowercase, special chars replaced with `-`.
- **Variant merge on update**: Variants are matched by SKU. Existing SKUs are updated; new SKUs are created; missing SKUs are removed.
- **Image replacement on update**: All existing images are replaced with the new set.
- **Delete**: Hard delete — product and all associated variants, images, and order item references are removed.

### Frontend Pages
| Route | Component | Purpose |
|-------|-----------|---------|
| `/admin/products` | `AdminProductListComponent` | Product list table |
| `/admin/products/new` | `AdminProductFormComponent` | Create product form |
| `/admin/products/:id/edit` | `AdminProductFormComponent` | Edit product form |

## Step-by-Step Flow

### Create Product
1. Admin navigates to `/admin/products` and clicks "Add New Product".
2. Product form loads with sections: Basic Information, Variants, Thumbnail Image, Additional Images, Publishing.
3. Admin fills in: Name (required), Description (required), Base Price (required), Category (dropdown, required).
4. Admin adds at least one variant with: Name, SKU, Price, Stock Quantity.
5. Admin uploads a thumbnail image via the ImageUploadComponent.
6. Admin optionally uploads additional product gallery images.
7. Admin clicks "Create Product" → `POST /admin/products` is called.
8. On success, admin is redirected to `/admin/products` with snackbar: "Product created successfully".

### Edit Product
1. Admin clicks the edit icon on a product row in the product list.
2. Form loads pre-populated with the product's current data.
3. Admin modifies fields and clicks "Update Product" → `PUT /admin/products/{id}` is called.
4. On success, redirect to product list with snackbar: "Product updated successfully".

### Delete Product
1. Admin clicks the delete icon on a product row.
2. Confirmation dialog: "Are you sure you want to delete this product? This action cannot be undone."
3. Admin confirms → `DELETE /admin/products/{id}` is called.
4. Product removed from list with snackbar: "Product deleted successfully".

## Positive Scenarios
1. **Create with Variants**: Product created with 3 variants, each with unique SKU/price/stock.
2. **Edit Variant**: Existing variant's price and stock updated via SKU matching.
3. **Add New Variant**: New variant added to existing product during edit.
4. **Image Upload**: Thumbnail and extra images uploaded via ImageUploadComponent.
5. **Category Assignment**: Product correctly associated with selected category.
6. **Product List Table**: Paginated table with columns: Image, Name/SKU, Category, Base Price, Stock, Actions.

## Negative Scenarios and Error Messages
1. **Missing Required Fields**: Name, description, price, or category blank → form validation prevents submission.
2. **Category Not Found**: Invalid category ID → `"Category not found"` (backend error).
3. **Duplicate SKU**: Two variants with same SKU in one product → SKU merge behavior on update.
4. **Product Not Found**: Editing deleted product → `"Product not found"`.
5. **Delete Confirmation**: Delete requires explicit confirmation — no accidental deletes.
6. **Broken Product Images**: Invalid image URLs → product placeholder icon in list and form preview.
7. **Non-Admin Access**: Customer tries to access admin product routes → redirected.

## Acceptance Criteria
- [ ] Product list is accessible at `/admin/products` for admin users.
- [ ] Product list table shows: Image, Name/SKU, Category, Price, Stock, Edit/Delete actions.
- [ ] Table supports pagination with page size options (10, 25, 50).
- [ ] "Add New Product" button navigates to `/admin/products/new`.
- [ ] Create form has fields: Name, Description, Base Price, Category dropdown, Thumbnail upload, Extra images, Variants.
- [ ] At least one variant is required.
- [ ] Each variant has: Name, SKU, Price, Stock Quantity fields.
- [ ] "Add Variant" button adds a new variant row.
- [ ] "Remove Variant" button removes a variant (disabled if only one variant).
- [ ] Edit form pre-populates with existing product data.
- [ ] Product slug is auto-generated from name.
- [ ] Delete requires confirmation dialog.
- [ ] Success snackbars appear for create, update, and delete actions.
- [ ] Category and Stock columns hide on mobile (< 600px).
- [ ] Table has horizontal scrolling on mobile.
- [ ] Broken images show product placeholder icon.
