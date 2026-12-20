---
name: shopwrk-booking-jobs
description: How to book, change, move and cancel jobs on the ShopWrk calendar, assign technicians and bays, handle online booking requests, and manage shifts and time off. Use for anything about the schedule or a job.
---

# Booking and jobs in ShopWrk

A job is booked work on the calendar: a customer's car, its services, a start and an end, and the technicians and bay holding that time.

## Times come from the calendar

Check before you promise or book a time. `previewJobAvailability` checks the whole job (every service, technician and bay) against the calendar and returns any conflicts and an operation key. Never say a time is open without it. Job lengths come from the shop's services, not from general rules of thumb.

- **Starts and Ends:** a job runs from its start until the car is ready. Drop-off time is separate and blocks nothing.
- **Services on their own times:** by default every service runs on the job's window. A long job can schedule a service separately with its own times, technicians and bay.
- **Conflicts:** a conflict the preview says can be overridden needs the person's OK. A hard conflict can't be booked: offer another time or another technician.

## Booking

- New work: `createJob` after the preview, reusing its operation key. ShopWrk works out prices, deposits and taxes from the services. Panels and window shades work as on estimates (see the `shopwrk-estimates` skill).
- From an approved estimate: `convertEstimateToJob`, never `createJob`.
- From an online booking request: `listBookingRequests` shows the Requests tab, and `convertBookingRequestToJob` books one with the request's car, services and any deposit already paid. With a start time, the customer gets the booking confirmation by text and email.
- Who's working: `getTechnicians` and `getStaffSchedule`.

## Changing a job

- **Price, discount, services, car or notes:** read with `getJob`, then `editJob` with only what changes, naming each service by its id. Paid and locked jobs refuse changes and say why.
- **Moving the whole job:** `rescheduleJob` after a preview, with the job's current `updatedAt`. It texts the customer the new time unless you switch that off, so ask the person first.
- **Moving one service or changing its technician or bay:** `scheduleJobService` or `assignJobServiceTechnician`.
- **Progress:** `updateJobStatus`, `markServiceDone`, and the job's checklists and photos.

## Cancelling

1. `previewJobCancellation` shows what was collected.
2. `cancelJob` with `moneyChoice: KEEP`. Through the connector, cancelling never refunds. If the customer should get money back, the person refunds from the job in the ShopWrk app.
3. Cancelling sends no message. If the customer should hear about it, text them separately with the person's OK.

## Shifts, time off and blocked time

- Shifts: `getStaffSchedule`, `saveStaffShift`, `cancelStaffShift`.
- Time off: `createTimeOff`, and `decideTimeOff` to approve or decline a request.
- Holding time with no job (a closed afternoon, a training day): `createBlockedTime`.
