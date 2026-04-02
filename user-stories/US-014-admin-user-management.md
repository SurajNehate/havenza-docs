# US-014: Admin User Management

As an admin user, I want to view all registered users, edit their profile details (name, phone), and change their role (CUSTOMER ↔ ADMIN), so that I can manage the user base and control access to admin functionalities.

## Business Case
User management allows admins to oversee the customer base, grant or revoke admin privileges, and maintain accurate user records. This is critical for platform governance, security (controlling who has admin access), and customer support (updating user details on request). For Havenza, this ensures proper access control and enables customer support workflows.

## Business Logic
Admins can view a paginated list of all users with their avatar, name, email, role, and registration date. Admins can edit any user's name, phone, and role through an inline edit panel. The email field is read-only (unique identifier). Role changes take effect immediately.

### API Endpoints (Admin Only)
| Method | URL | Description |
|--------|-----|-------------|
| `GET` | `/api/v1/admin/users?page=0&size=20` | List all users (paginated) |
| `PUT` | `/api/v1/admin/users/{id}` | Update user details (name, phone, role) |
| `PUT` | `/api/v1/admin/users/{id}/role` | Update user role specifically |

### Update User Request
```json
{
  "fullName": "Updated Name",
  "phone": "9999999999",
  "role": "ADMIN"
}
```

### User Roles
| Role | Permissions |
|------|------------|
| `CUSTOMER` | Browse, cart, order, wishlist, reviews, profile |
| `ADMIN` | All customer permissions + admin dashboard, product/order/user/coupon/banner management |

### Frontend Pages
- **Route**: `/admin/users`
- **Component**: `AdminUserListComponent`

### Edit Overlay
The edit functionality uses an overlay panel (not a separate page) that appears on top of the user list. The overlay has fields for: Full Name, Email (read-only), Phone Number, Role (dropdown: CUSTOMER/ADMIN).

## Step-by-Step Flow

### Positive Scenario
1. Admin navigates to `/admin/users`.
2. User list table loads with columns: User (avatar + name + email), Role (badge), Joined Date, Actions.
3. Admin clicks the "Edit" icon on a user row.
4. Edit overlay panel slides in, pre-populated with the user's current data.
5. Email field is displayed but disabled with hint: "Email cannot be changed".
6. Admin changes the user's role from CUSTOMER to ADMIN using the Role dropdown.
7. Admin clicks "Save Changes" → `PUT /admin/users/{id}` is called.
8. Success snackbar: "User updated successfully".
9. User list refreshes, showing the updated role badge.
10. Admin clicks "Cancel" → overlay closes without saving.

## Positive Scenarios
1. **View User List**: All users displayed with avatars and role badges.
2. **Change Role to ADMIN**: Customer user promoted to ADMIN → user gains admin access on next login.
3. **Change Role to CUSTOMER**: Admin user demoted → user loses admin access.
4. **Update Name/Phone**: Admin updates user details for customer support scenarios.
5. **Avatar Fallback**: Users without avatars show person placeholder icon (not broken image).
6. **Pagination**: User list paginates correctly.

## Negative Scenarios and Error Messages
1. **User Not Found**: User deleted concurrently → `"User not found"`.
2. **Role Dropdown Behind Overlay**: Role dropdown must appear above the edit panel (z-index resolved).
3. **Self-Demotion**: Admin demotes themselves → they lose admin access (use with caution).
4. **Network Error**: API failure → error snackbar.
5. **Missing Avatar**: User has no avatar URL → user placeholder icon shown via `ImgFallbackDirective="user"`.

## Acceptance Criteria
- [ ] User management page is accessible at `/admin/users` for admin users.
- [ ] Table shows: User avatar + name + email, Role badge, Joined date, Edit action.
- [ ] User avatars without valid URLs show a person placeholder icon (not broken image).
- [ ] Edit overlay opens when clicking the edit icon on a user row.
- [ ] Edit overlay has: Full Name (editable), Email (read-only with note), Phone (editable), Role (CUSTOMER/ADMIN dropdown).
- [ ] Role dropdown opens correctly above the edit overlay (not hidden behind it).
- [ ] "Save Changes" calls `PUT /admin/users/{id}` with updated fields.
- [ ] Success snackbar appears after successful update.
- [ ] "Cancel" closes the overlay without saving.
- [ ] Table supports pagination.
- [ ] Table is responsive with horizontal scrolling on mobile.
