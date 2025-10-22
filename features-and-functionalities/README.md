# Airbnb Clone Backend — Features and Functionalities

This blueprint documents the backend scope, feature set, and requirements for an Airbnb-like service. It guides subsequent diagrams (Use Case, DFDs), user stories, and technical specifications.

## Scope and Actors

- Guest: browses listings, books stays, pays, writes reviews.
- Host: creates/edits listings, manages availability and pricing, views bookings, gets paid.
- Admin: moderates content, handles disputes, manages platform settings and policies.
- External Services: Payment gateway (e.g., Stripe), Email/SMS provider, Geocoding API.

## Core Features

### 1) Authentication & Authorization

- Email/password signup, login, logout.
- Password hashing (`bcrypt`), JWT-based sessions.
- Role-based access (Guest/Host/Admin).
- Email verification and password reset via token.
- OAuth (optional future scope).

### 2) User Profiles

- View/edit profile: name, bio, avatar, contact details.
- Verification status, roles (host capability toggle).
- KYC (optional for payouts).

### 3) Property Management (Host)

- CRUD for listings: title, description, photos, amenities, rules.
- Address and geolocation (lat/long), map integration (external API).
- Pricing: base price, seasonal/weekday rates, fees (cleaning, service).
- Availability: calendar management, blackout dates, min/max stay rules.
- Listing status: draft, pending review, published, suspended.

### 4) Search & Discovery (Guest)

- Filters: location, date range, guests, price range, type, amenities.
- Sorting: price, rating, relevance.
- Pagination and consistent result ordering.
- Map-based search (optional).

### 5) Booking Lifecycle

- Availability check with date constraints and guest count.
- Create booking request with price breakdown (incl. fees/taxes).
- Host acceptance (optional flow) or instant booking rules.
- Booking states: pending → confirmed → in-stay → completed → cancelled.
- Cancellation policy enforcement (flexible/moderate/strict).
- Host calendar auto-blocking on confirmed bookings.

### 6) Payments

- Payment intent creation and capture (Stripe).
- Secure card handling (client-side), PCI compliance via provider.
- Payouts to hosts, fees distribution (platform cut).
- Refunds and partial refunds; chargeback handling (admin workflows).
- Ledger entries for transparency and audits.

### 7) Reviews & Ratings

- Post-stay reviews: stars (1–5), text comments.
- Review moderation (admin).
- Average rating and visibility rules.

### 8) Wishlists / Favorites

- Save/unsave listings per user.
- Multiple wishlists (optional).

### 9) Messaging (Optional v1.1)

- Guest–Host pre-booking questions.
- Conversation thread, basic moderation.

### 10) Notifications

- Email/SMS/Push for booking confirmations, cancellations, payout updates.
- Preference management per user.

### 11) Admin and Moderation

- Listing review/approval pipeline.
- Fraud detection signals (basic heuristics).
- Dispute management and manual refunds.
- Feature flag toggles and config management.

## Non-Functional Requirements

- Security: OWASP, JWT best practices, rate limiting, input validation.
- Performance: responsive search, efficient pagination, caching strategy.
- Reliability: transactional integrity for bookings & payments.
- Observability: structured logs, metrics, tracing, error reporting.
- Compliance: GDPR basics (data deletion/export), PCI via payment provider.
- Scalability: stateless API nodes, externalized sessions, DB indexing.

## Data Model (High-Level Entities)

- User(id, role, profile, verification)
- Listing(id, hostId, location, pricing, amenities, status)
- AvailabilityBlock(listingId, dateRange)
- Booking(id, listingId, guestId, dateRange, guests, status, priceBreakdown)
- Payment(id, bookingId, amount, currency, status, payoutId)
- Review(id, bookingId or listingId, rating, comment)
- Wishlist(id, userId, items)
- Message(id, senderId, receiverId, bookingId?, text)
- Notification(id, userId, type, status)

## API Surface (Indicative)

- Auth: POST `/auth/signup`, POST `/auth/login`, POST `/auth/logout`, POST `/auth/verify`, POST `/auth/reset`
- Users: GET/PUT `/users/me`
- Listings: CRUD `/listings`, search GET `/listings/search`
- Availability: GET/PUT `/listings/{id}/availability`
- Bookings: POST `/bookings`, GET `/bookings/{id}`, POST `/bookings/{id}/cancel`
- Payments: POST `/payments/intent`, POST `/payments/{id}/capture`, POST `/payments/{id}/refund`
- Reviews: POST `/reviews`, GET `/listings/{id}/reviews`
- Wishlists: POST/DELETE `/wishlists/{id}/items`
- Admin: GET `/admin/listings/pending`, POST `/admin/listings/{id}/approve`

## Deliverables for Task 0

- Create a Draw.io diagram summarizing the above features (e.g., mind map or grouped boxes).
- Export PNG as `features-and-functionalities.png` and add it to this directory.
- Commit `features-and-functionalities/README.md` and the PNG to `alx-airbnb-project-documentation`.
