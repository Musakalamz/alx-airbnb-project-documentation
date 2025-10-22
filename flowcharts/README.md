# Flowchart — Property Booking with Payment

This flowchart visualizes the end-to-end booking workflow including availability checks, pricing, payment capture, and state transitions.

## Steps

1. Start
2. Input: `listingId`, `dateStart`, `dateEnd`, `guests`
3. Validate input formats and constraints
4. Check listing status is `published`
5. Check availability (no overlapping bookings; respect blackout dates)
6. If not available → Show error and End
7. Compute price breakdown (base, fees, taxes, discounts)
8. Create payment intent (amount, currency) with Payment Gateway
9. Present payment form to user (client-side; secure card handling)
10. On submit, attempt capture
11. If capture fails → Show error, optionally retry, End
12. Create booking with status `confirmed`
13. Block calendar for `dateStart`–`dateEnd`
14. Send notifications (email/SMS) to guest and host
15. Return booking details to client
16. End

## Notes

- Cancellation path is modeled separately (policy-dependent).
- Instant book vs request-to-book can insert an approval decision after step 5.

## Deliverables (Task 4)

- Build the flowchart in Draw.io using decision diamonds, process rectangles, and connectors.
- Export PNG as `data-flow-diagram.png` into the `flowcharts/` directory (name per assignment).
- Commit and push to `alx-airbnb-project-documentation`.
