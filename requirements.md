# Airbnb Clone Backend — Requirements Specifications

This document defines technical and functional requirements for core features: Authentication, Property Management, and Booking. Assumes a RESTful JSON API (e.g., Node.js/Express) and a relational DB (e.g., PostgreSQL). All endpoints return JSON and use standard HTTP status codes.

## Global Requirements

- Security: Hash passwords; use JWT (short-lived access, refresh tokens); enforce HTTPS; rate limit auth endpoints; validate inputs server-side.
- Error Handling: Use structured error responses `{ code, message, details? }`; never leak sensitive info.
- Pagination: Use `page` and `pageSize` for list endpoints; default `pageSize` 20; max 100.
- Filtering & Sorting: Support query params with validation (e.g., `priceMin`, `priceMax`, `sort=price|rating`).
- Observability: Log request IDs; record key events (auth, booking, payment) with correlation IDs.
- Idempotency: Payment-related operations must be idempotent (use `Idempotency-Key` header).

---

## 1) User Authentication

### Endpoints

- POST `/auth/signup`
- POST `/auth/login`
- POST `/auth/logout`
- POST `/auth/verify-email`
- POST `/auth/request-password-reset`
- POST `/auth/reset-password`
- GET `/users/me`

### Request/Response Specs

POST `/auth/signup`

- Input: `{ email, password, name? }`
- Validation:
  - `email`: valid format, unique
  - `password`: min 8 chars, at least 1 uppercase, 1 lowercase, 1 number
  - `name`: max 100 chars
- Behavior:
  - Hash password with bcrypt (e.g., cost factor 12)
  - Create user with role `guest` by default
  - Send verification email with token
- Success: `201 Created` `{ id, email, role, verified: false }`
- Errors:
  - `400` invalid input
  - `409` email taken

POST `/auth/login`

- Input: `{ email, password }`
- Behavior:
  - Verify password; reject on failure
  - Issue JWT access token (e.g., 15m) and refresh token (e.g., 7d)
- Success: `200 OK` `{ accessToken, refreshToken, user: { id, email, role } }`
- Errors: `401` invalid credentials; `423` unverified email (if enforced)

POST `/auth/logout`

- Input: `{ refreshToken }` or header
- Behavior: invalidate refresh token (token blacklist or rotation)
- Success: `204 No Content`

POST `/auth/verify-email`

- Input: `{ token }`
- Behavior: validate token, mark `verified=true`
- Success: `200 OK` `{ verified: true }`
- Errors: `400` invalid/expired token

POST `/auth/request-password-reset`

- Input: `{ email }`
- Behavior: generate reset token; send email
- Success: `200 OK` (always, to prevent email enumeration)

POST `/auth/reset-password`

- Input: `{ token, newPassword }`
- Validation: same password rules
- Behavior: validate token, update `passwordHash`
- Success: `200 OK`

GET `/users/me`

- Auth: Bearer access token
- Success: `200 OK` `{ id, email, role, profile }`

### Authorization Rules

- Default roles: `guest`, `host`, `admin`
- Protected endpoints require valid JWT; admin endpoints require `role=admin`
- Host features require `role=host`

### Performance Criteria

- Signup/Login p95 < 300ms (excluding email send latency)
- Token verify p95 < 200ms
- Rate limit: e.g., `/auth/login` 5/min per IP

---

## 2) Property Management

### Endpoints

- POST `/listings`
- GET `/listings/{id}`
- PUT `/listings/{id}`
- DELETE `/listings/{id}`
- GET `/listings` (search & filters)
- GET `/listings/{id}/availability`
- PUT `/listings/{id}/availability`
- POST `/listings/{id}/photos`
- DELETE `/listings/{id}/photos/{photoId}`

### Create Listing — POST `/listings`

- Auth: Host
- Input:
