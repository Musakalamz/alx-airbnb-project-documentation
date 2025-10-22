# Use Case Diagram — Airbnb Clone Backend

This document explains the actors and use cases to model in Draw.io.

## Actors

- Guest
- Host
- Admin
- Payment Gateway (External)
- Email/SMS Provider (External)

## Core Use Cases

### Guest

- Sign up / Log in
- Search listings with filters
- View listing details
- Check availability
- Create booking
- Pay for booking
- Cancel booking (policy applied)
- Write a review
- Manage wishlists

### Host

- Create/edit listing
- Manage pricing & availability
- View bookings
- Accept/decline booking requests (if not instant book)
- Manage payouts
- Respond to messages (optional)

### Admin

- Approve/suspend listings
- Moderate reviews and messages
- Handle disputes/chargebacks
- Manage platform configs/flags

### External Systems

- Payment Gateway: create payment intent, capture, refund
- Email/SMS: send notifications (booking confirmation, cancellation, payout)

## Relationships (Hints for Draw.io)

- Guest ↔ Listing: browse and view details
- Guest → Booking: creates, cancels (decision nodes for policy)
- Booking → Payment Gateway: intent/capture/refund flows
- Host ↔ Listing: create/edit, availability management
- Admin → Listing/Review/Message: moderation actions
- System → Email/SMS Provider: notifications on key events

## Deliverables for Task 1

- Build the Use Case diagram in Draw.io with the actors and use cases above.
- Export PNG as `use-case-diagram.png` and place it in this directory.
- Commit `use-case-diagram/README.md` and the PNG to `alx-airbnb-project-documentation`.
