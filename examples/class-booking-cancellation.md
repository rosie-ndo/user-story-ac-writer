# Example: class booking cancellations

All names and details here are invented.

## Before: what came in

> **From:** Club manager, Riverside Community Sports Club
>
> Hi team, members keep emailing us to cancel their class bookings and we have to do it by hand. Can you add a cancel button? Also people cancel at the last minute and the spot goes to waste, so maybe stop that somehow. And the waitlist people never hear about it when a spot opens up.

## Prompt used

> Write user stories and acceptance criteria from this email.

## After: what the skill produced

## Summary
Members cannot cancel their own class bookings, so staff do it by hand from emails. Late cancellations leave spots empty because waitlisted members are not told.

## Assumptions
- Members already sign in and book classes themselves.
- A waitlist already exists for full classes.

## Open questions
- How late can a member cancel? Recommended answer: up to 2 hours before the class starts. After that, only staff can cancel.
- Should staff be able to cancel for a member? Recommended answer: yes, for members who phone in.
- When a spot opens, does the first person on the waitlist get it straight away, or get offered it? Recommended answer: they get it straight away and are told by email.

## Story 1: Cancel my own class booking
As a club member, I want to cancel a class I have booked, so that I do not have to email the club and my spot can go to someone else.

**Acceptance criteria**
- [ ] On "My bookings", each upcoming booking shows a "Cancel booking" option.
- [ ] Choosing it asks "Cancel your booking for [class name] on [date and time]?" with "Keep booking" and "Cancel booking".
- [ ] After cancelling, the booking no longer shows under upcoming bookings and the member sees "Your booking has been cancelled."
- [ ] The class's free spots go up by one.
- [ ] The member gets a cancellation email.
- [ ] A member cannot cancel another member's booking.
- [ ] The cancellation is recorded in the booking history with the date, time and who cancelled.

**Out of scope**
- Refunds or credits for paid classes.

## Story 2: Stop cancellations close to class time
As a club manager, I want members to be unable to cancel close to the class start, so that spots are not wasted at the last minute.

**Acceptance criteria**
- [ ] From 2 hours before the class starts, "Cancel booking" is not shown to the member.
- [ ] In its place the member sees "Too late to cancel online. Please call the club."
- [ ] A booking for a class starting in exactly 2 hours can no longer be cancelled by the member.
- [ ] The 2 hour limit applies to every class type.

**Out of scope**
- Different cut-off times per class type.
- Penalties for no-shows.

## Story 3: Cancel a booking for a member
As front desk staff, I want to cancel a member's booking at any time, so that I can help members who phone in.

**Acceptance criteria**
- [ ] Staff can cancel any member's booking, including within 2 hours of the class.
- [ ] Staff are asked to confirm before the booking is cancelled.
- [ ] The member gets the same cancellation email as in Story 1.
- [ ] Booking history shows the staff member's name as the person who cancelled.
- [ ] Members do not have this option.

## Story 4: Give a freed spot to the waitlist
As a waitlisted member, I want to get a spot when someone cancels, so that I can attend a class that was full.

**Acceptance criteria**
- [ ] When a booking is cancelled for a class with a waitlist, the first person on the waitlist is booked into the class.
- [ ] They get an email: "A spot opened up. You are now booked into [class name] on [date and time]."
- [ ] They move from the waitlist to "My bookings".
- [ ] If the waitlist is empty, the spot is simply shown as free.
- [ ] If two bookings are cancelled at the same moment, the first two people on the waitlist each get one spot.

**Out of scope**
- Letting waitlisted members accept or decline the spot.

## Suggestions (not in scope)
- A report of late cancellations and no-shows per member, if the club wants to act on repeat offenders.
