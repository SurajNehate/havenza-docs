# US-002: User Login

As a registered user, I want to log into my Havenza account using my email and password, so that I can access my personalized shopping experience including my cart, wishlist, order history, and profile.

## Business Case
Login is the authentication gateway that unlocks all personalized e-commerce features. Without authentication, users cannot purchase products, manage their cart, track orders, or leave reviews. For Havenza, authenticated sessions allow the platform to associate activities with specific users, enabling order tracking, cart persistence, and customer analytics.

## Business Logic
The login flow authenticates a user via email and password against BCrypt-hashed credentials stored in the PostgreSQL database. On success, the server issues a JWT token (valid for 24 hours by default) that the frontend stores in `localStorage` and attaches to all subsequent API requests via an HTTP interceptor.

### API Endpoint
- **URL**: `POST /api/v1/auth/login`
- **Auth Required**: No (public endpoint)
- **Request Body**:
  ```json
  {
    "email": "john@example.com",
    "password": "securepass123"
  }
  ```
- **Success Response** (200):
  ```json
  {
    "success": true,
    "message": "Login successful",
    "data": {
      "token": "eyJhbGciOiJIUzI1NiJ9...",
      "user": {
        "id": 1,
        "email": "john@example.com",
        "fullName": "John Doe",
        "phone": "9876543210",
        "role": "CUSTOMER",
        "avatarUrl": null,
        "createdAt": "2026-04-01T10:00:00"
      }
    }
  }
  ```

### Session Persistence
- **`GET /api/v1/auth/me`**: Called on app startup if a JWT exists in `localStorage`. Returns current user details or 401 if token is expired/invalid. On 401, the frontend clears the token and logs the user out.

### Frontend Pages
- **Route**: `/login`
- **Component**: `LoginComponent`
- **Navigation**: Accessible via "Login" link in the top navigation bar.

## Step-by-Step Flow

### Positive Scenario
1. User navigates to the Havenza homepage.
2. User clicks "Login" in the top navigation bar.
3. The Login form loads with Email and Password fields.
4. User enters valid credentials and clicks "Login".
5. Backend authenticates the credentials, returns JWT + user data.
6. Frontend stores the JWT in `localStorage`, sets the `currentUser` signal.
7. User is redirected to the homepage.
8. Navigation bar updates to show user menu (Profile, Orders, Wishlist, Cart, Logout).
9. If user is an ADMIN, an "Admin" link appears in the navigation.

## Positive Scenarios
1. **Successful Login**: Valid credentials → JWT issued, user redirected to homepage.
2. **Admin Login**: Admin user logs in → "Admin" link visible in navigation, admin routes accessible.
3. **Session Persistence**: User refreshes page → `GET /auth/me` validates token, user stays logged in.
4. **Redirect After Login**: User was on a product page → after login, returns to the same context.

## Negative Scenarios and Error Messages
1. **Wrong Password**: Invalid password → `"Bad credentials"` (Spring Security default, HTTP 401).
2. **Non-existent Email**: Email not registered → `"Bad credentials"` (HTTP 401).
3. **Empty Email**: No email provided → client-side validation prevents submission.
4. **Empty Password**: No password provided → client-side validation prevents submission.
5. **Expired Token**: User returns after 24+ hours → `GET /auth/me` returns 401, user is logged out silently, must re-login.
6. **Backend Unavailable**: Network error → generic error snackbar displayed.

## Acceptance Criteria
- [ ] Login form is accessible at `/login` route.
- [ ] Form has Email and Password fields with proper validation.
- [ ] Successful login stores JWT in `localStorage` under key `token`.
- [ ] User is redirected to homepage after successful login.
- [ ] Navigation bar reflects logged-in state with user's name.
- [ ] Admin users see an "Admin" link in the navigation.
- [ ] Invalid credentials show an appropriate error message.
- [ ] App startup calls `GET /auth/me` to restore session from stored token.
- [ ] Expired/invalid tokens result in silent logout (token cleared, user set to null).
- [ ] Login page includes a link to the Registration page.
- [ ] Logout clears the token from `localStorage` and resets `currentUser` to null.
