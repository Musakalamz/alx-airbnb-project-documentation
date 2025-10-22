# Data Flow Diagram (DFD) — Airbnb Clone Backend

This document defines the Level 0/1 DFD scope and elements to model in Draw.io, mapping how data moves across core backend operations.

## Context (Level 0)

- External Entities: Guest, Host, Admin, Payment Gateway, Email/SMS Provider, Geocoding API.
- System: Airbnb Clone Backend (API + Services)
- Data Stores: Users DB, Listings DB, Bookings DB, Payments DB, Reviews DB, Notifications DB

## Processes (Level 1)

- Auth Service: handles signup, login, tokens, email verification, password reset.
- User Profile Service: manages profile updates and retrieval.
- Listing Service: CRUD listings, amenities, photos, status.
- Search Service: filter/sort listings, geocoding for location searches.
- Availability Service: listing calendars, blackout dates, min/max stay rules.
- Booking Service: availability checks, booking creation, state transitions, host calendar blocking.
- Payment Service: intents, captures, refunds, payouts; ledger entries.
- Review Service: post-stay reviews; moderation queue.
- Notification Service: email/SMS sends for confirmations, cancellations, payouts.
- Admin Service: approvals, suspensions, disputes, chargebacks, config.

## Data Stores (Logical)

- Users DB: `User(id, email, passwordHash, role, profile, verificationStatus)`
- Listings DB: `Listing(id, hostId, title, description, location, pricing, amenities, status)`
- Availability DB: `AvailabilityBlock(id, listingId, dateStart, dateEnd, rule)`
- Bookings DB: `Booking(id, listingId, guestId, dateStart, dateEnd, guests, status, priceBreakdown)`
- Payments DB: `Payment(id, bookingId, amount, currency, status, gatewayRef, payoutId)`
- Reviews DB: `Review(id, listingId, bookingId?, authorId, rating, comment, status)`
- Notifications DB: `Notification(id, userId, type, payload, status, sentAt)`

## Key Flows

### 1) Signup/Login

- Guest/Host → Auth Service: credentials or verification token
- Auth Service → Users DB: create user or validate hash
- Auth Service → Client: JWT/access token
- Notification Service → Email/SMS Provider: verification or reset emails

### 2) Search & View Listing

- Guest → Search Service: filters (location, dates, guests, price)
- Search Service → Listings DB: query by filters, pagination
- Search Service → Availability Service: optional date filtering
- Client ← Search Service: results with summary info

### 3) Booking Creation

- Guest → Booking Service: listingId, date range, guests
- Booking Service → Availability Service: check conflicts and rules
- Booking Service → Pricing Engine (inside Booking Service): compute price breakdown, fees, taxes
- Booking Service → Payment Service: create payment intent (pending)
- Client ← Payment Service: client secret for secure payment
- Payment Service ↔ Payment Gateway: intent/capture
- On capture success:
  - Booking Service → Bookings DB: create confirmed booking
  - Booking Service → Availability DB: block dates
  - Notification Service → Email/SMS Provider: send confirmation
- On capture failure:
  - Booking Service → Client: error; booking not confirmed

### 4) Cancellation & Refund

- User → Booking Service: cancel booking request
- Booking Service → Policy Engine: determine refund amount by policy and timing
- Payment Service ↔ Payment Gateway: process refund
- Booking Service → Bookings DB: update status
- Availability Service: release blocked dates (if applicable)
- Notification Service: send cancellation and refund updates

### 5) Reviews

- Guest → Review Service: rating/comment after stay
- Review Service → Reviews DB: save, status pending
- Admin Service: moderation action (approve/suspend)
- Listing aggregates update: average rating

### 6) Payouts (Host)

- Payment Service: batch payouts to hosts
- Payment Service ↔ Payment Gateway: payout API
- Payment Service → Payments DB: record payoutId, status
- Notification Service: payout notifications

## Draw.io Modeling Tips

- Use external entity boxes for Guest, Host, Admin, Gateways.
- Use rounded rectangles for processes, cylinder shapes for data stores.
- Label arrows with data payloads, e.g., “booking request”, “payment intent”, “refund”.
- Group flows by scenarios (Booking, Cancellation, etc.) to keep clarity.

## Deliverables (Task 3)

- Create a DFD diagram covering the flows above.
- Export PNG as `data-flow.png` into this `data-flow-diagram/` directory.
- Commit and push to `alx-airbnb-project-documentation`.
