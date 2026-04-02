# US-003: User Profile Management

As a logged-in user, I want to view and update my profile information (full name, phone number, avatar), so that my account details remain current and my identity is correctly reflected across the platform.

## Business Case
Profile management allows users to maintain accurate personal information. This is critical for order fulfillment (contact information), customer support interactions, and builds trust through personalization (displaying the user's name and avatar in the UI). For Havenza, up-to-date profiles support better customer service and marketing personalization.

## Business Logic
Authenticated users can view and update their own profile via the `/auth/me` endpoint. The email address is read-only and cannot be changed (it serves as the unique identifier). Password changes are not supported in the current implementation.

### API Endpoints
- **View Profile**: `GET /api/v1/auth/me` (Auth required)
- **Update Profile**: `PUT /api/v1/auth/me` (Auth required)
  ```json
  {
    "fullName": "John D. Updated",
    "phone": "9999999999",
    "avatarUrl": "https://example.com/avatar.jpg"
  }
  ```
- **Response**: Returns updated `UserDto` with fields: `id`, `email`, `fullName`, `phone`, `role`, `avatarUrl`, `createdAt`.

### Updatable Fields
| Field | Updatable | Notes |
|-------|-----------|-------|
| fullName | ✅ | Can be changed anytime |
| phone | ✅ | Can be changed anytime |
| avatarUrl | ✅ | URL to profile picture |
| email | ❌ | Read-only, shown but disabled |
| role | ❌ | Admin-only operation |
| password | ❌ | Not implemented |

### Frontend Pages
- **Route**: `/profile`
- **Component**: `ProfileComponent`
- **Navigation**: Accessible via user menu dropdown in the navigation bar.

## Step-by-Step Flow

### Positive Scenario
1. User logs in and clicks on their profile icon/name in the navigation bar.
2. User selects "Profile" from the dropdown menu.
3. The Profile page loads, displaying current user information (name, email, phone, avatar).
4. Email field is displayed but disabled/read-only with a helper text: "Email cannot be changed".
5. User modifies their full name and/or phone number.
6. User clicks "Save Changes".
7. `PUT /api/v1/auth/me` is called with the updated fields.
8. Backend updates the user record and returns the updated user object.
9. Frontend updates the `currentUser` signal, reflecting changes across the entire UI.
10. A success snackbar appears: "Profile updated successfully".

## Positive Scenarios
1. **Update Name Only**: User changes only name → name updated, phone unchanged.
2. **Update Phone Only**: User changes only phone → phone updated, name unchanged.
3. **Update Avatar**: User provides an avatar URL → avatar displayed in navigation and admin user list.
4. **Immediate UI Refresh**: After update, the navigation bar immediately reflects the new name.

## Negative Scenarios and Error Messages
1. **Unauthenticated Access**: No valid JWT → `"User not authenticated"` (HTTP 401), redirect to login.
2. **User Not Found**: Token valid but user deleted from DB → `"User not found"` (HTTP 500).
3. **Network Error**: Backend unreachable → generic error snackbar.
4. **Empty Name**: Submitting blank name → client-side validation prevents it / backend allows null fields selectively.

## Acceptance Criteria
- [ ] Profile page is accessible at `/profile` route for authenticated users.
- [ ] All user fields (name, email, phone, avatar) are displayed.
- [ ] Email field is read-only with an explanatory note.
- [ ] Name and phone fields are editable.
- [ ] Save action calls `PUT /auth/me` with only the changed fields.
- [ ] Success snackbar appears after successful update.
- [ ] Navigation bar immediately reflects updated name/avatar.
- [ ] Unauthenticated users are redirected to the login page.
