# Example Spec: Salon Booking App

> A filled-in example using `templates/spec-template.md`. Your spec can be shorter — clarity beats length.

## 1. Goal
A booking website where salon customers pick a service, choose a time slot, and receive a confirmation — without phoning the salon.

## 2. User
Local customers (mostly on phones) and the salon owner, who needs to see today's bookings at a glance.

## 3. Scope
### In scope
- Service list with prices and durations
- Calendar of available slots (next 14 days)
- Booking form: name, phone, service, slot
- Owner view: today's and upcoming bookings

### Out of scope (not now)
- Online payments
- Customer accounts / login
- SMS reminders

## 4. User stories
- As a customer, I want to see free slots so that I can book without calling.
- As the owner, I want one list of today's bookings so that I can plan staff.

## 5. Screens / pages
| Screen | Purpose | Key elements |
| --- | --- | --- |
| Home | Sell the salon | Hero, services, Book button |
| Book | Pick service + slot | Service cards, date picker, slot grid |
| Confirm | Capture details | Name, phone, summary, Confirm button |
| Owner | Manage bookings | Today list, cancel action |

## 6. Data model
| Entity | Fields | Notes |
| --- | --- | --- |
| Service | id, name, price, duration_mins | Owner-editable later |
| Booking | id, service_id, starts_at, customer_name, phone, status | status: confirmed / cancelled |

## 7. Rules and edge cases
- A slot cannot be double-booked; show a friendly message if it was just taken.
- No bookings in the past; salon closed on Sundays.
- Phone must look like a valid number before confirming.
- Empty day: show "No bookings yet" in the owner view.

## 8. Design
- Calm, premium look; one accent colour; large tap targets.
- Mobile-first; booking flow completable in under a minute.

## 9. Tech choices
- Stack: [your framework]; database: [your choice]; hosting: [your choice].
- No auth for customers; owner page behind a simple password.

## 10. Acceptance criteria
- [ ] Given a free slot, when a customer confirms, then the booking appears in the owner view.
- [ ] Given a taken slot, when a customer tries to book it, then they see a clear message and can pick another slot.
- [ ] Given a Sunday, then no slots are offered.

## 11. Open questions
- [ ] Should cancellations need owner approval? (Assumed: no.)

## 12. Assumptions
- One salon, one location, one timezone.
