# US-001: User Registration

As a new visitor, I want to register for a Havenza account by providing my full name, email, phone number, and password, so that I can access authenticated features like the shopping cart, wishlist, order placement, and profile management.

## Business Case
User registration is the entry point for all authenticated e-commerce functionality. Without an account, visitors can only browse products and categories. Registration converts anonymous visitors into identifiable customers who can purchase products, track orders, save wishlists, and write reviews. For Havenza, this builds a customer base for marketing, order analytics, and personalized experiences.

## Business Logic
This story covers the end-to-end registration flow from the Angular frontend through the Spring Boot backend. On successful registration, the system automatically logs the user in by issuing a JWT token and returning user details. All new users are assigned the `CUSTOMER` role by default.

### Data Model
- **Full Name**: Required, non-blank string
- **Email**: Required, must be valid email format, must be unique across all users
- **Password**: Required, minimum 6 characters, stored as BCrypt hash
- **Phone**: Required, non-blank string
- **Role**: Auto-assigned as `CUSTOMER` (not user-selectable)

### API Endpoint
- **URL**: `POST /api/v1/auth/register`
- **Auth Required**: No (public endpoint)
- **Request Body**:
  ```json
  {
    "fullName": "John Doe",
    "email": "john@example.com",
    "password": "securepass123",
    "phone": "9876543210"
  }
  ```
- **Success Response** (200):
  ```json
  {
    "success": true,
    "message": "User registered successfully",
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

### Frontend Pages
- **Route**: `/register`
- **Component**: `RegisterComponent`
- **Navigation**: Accessible from the "Login" link in the top navigation bar, and from a "Register" link on the Login page.

## Step-by-Step Flow

### Positive Scenario
1. The visitor navigates to the Havenza homepage.
2. The visitor clicks "Login" in the top navigation bar.
3. On the Login page, the visitor clicks the "Create an account" / "Register" link.
4. The Registration form loads with fields: Full Name, Email, Password, Phone Number.
5. The visitor fills in all fields with valid data and clicks "Register".
6. The system validates the input on the client side (required fields, email format, password length).
7. The system sends a `POST /api/v1/auth/register` request to the backend.
8. The backend validates the request, checks email uniqueness, hashes the password, creates the user, and returns a JWT + user details.
9. The frontend stores the JWT in `localStorage`, sets the `currentUser` signal, and redirects to the homepage.
10. The user sees their name in the navigation bar, confirming successful registration.

## Positive Scenarios
1. **Successful Registration**: User fills all fields correctly → account created, auto-login, redirect to homepage.
2. **Navigation to Login**: After registration, "Login" link in navbar changes to user menu options (Profile, Orders, Wishlist, Logout).
3. **Immediate Cart Access**: After registration, user can immediately add items to cart.
4. **Token Persistence**: If user closes and reopens browser, the JWT in `localStorage` keeps them logged in (verified via `GET /api/v1/auth/me`).

## Negative Scenarios and Error Messages
1. **Duplicate Email**: If the email already exists → `"Error: Email is already in use!"` (HTTP 500/RuntimeException).
2. **Missing Full Name**: If full name is blank → `"Full name is required"` (validation error).
3. **Invalid Email Format**: If email is not valid → `"Email should be valid"` (validation error).
4. **Short Password**: If password < 6 characters → `"Password must be at least 6 characters long"` (validation error).
5. **Missing Phone**: If phone is blank → `"Phone number is required"` (validation error).
6. **Network Failure**: If backend is unreachable → frontend shows a generic error snackbar.
7. **Empty Form Submission**: Submit button should be disabled if form is invalid.

## Acceptance Criteria
- [ ] Registration form is accessible at `/register` route.
- [ ] All four fields (fullName, email, password, phone) are present with proper labels.
- [ ] Client-side validation prevents submission of invalid data.
- [ ] Successful registration returns HTTP 200 with JWT token and user details.
- [ ] JWT is stored in `localStorage` under key `token`.
- [ ] User is auto-redirected to homepage after successful registration.
- [ ] Navigation bar reflects logged-in state (shows user name/menu).
- [ ] Duplicate email returns an appropriate error message.
- [ ] Password is stored as BCrypt hash, never in plain text.
- [ ] New users are always assigned `CUSTOMER` role.
- [ ] Registration form includes a link to the Login page for existing users.
