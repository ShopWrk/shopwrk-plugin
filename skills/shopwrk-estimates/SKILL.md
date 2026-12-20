---
name: shopwrk-estimates
description: How to build, change and send estimates (quotes) in ShopWrk, with tiers, panels and window shades, deposits and what happens on approval. Use when someone asks to quote a customer, build or edit an estimate, send one, or follow up on one.
---

# Estimates in ShopWrk

An estimate is a quote for one customer and one car, built from the shop's services. The customer approves it from their link. Approval books the job and makes its invoice.

## Before you build

1. Find the customer (`getCustomers`). A new person gets `createCustomer` with a real phone number or email from the person you're helping.
2. The estimate needs a car. If the customer has none on file, add it with `createVehicle` first.
3. Read the services you'll quote (`getServices`, then `getService`). Lines copy the catalog's service and option, and ShopWrk works out the price for that car's vehicle group. Don't type prices in by hand.

## Building it

- `createEstimate` saves a draft. Use a custom line (no service) only for work the shop doesn't have as a service, at a price the person gave you.
- **Tiers:** when a customer is choosing how much to do, quote two or three named tiers (for example a film at different coverages, or tint alone, tint plus windshield, tint plus coating). Put each tier's description on the tier, and leave the estimate's own description empty.
- **Panels and shades:** leave panels out and a line takes its option's panels, with window shades decided later. To set a shade (a VLT such as 35% or 20%) or add or drop a panel, read the option's panel template with `getService` and its `variantId`, and send it back with only that change. A shade the option doesn't offer is saved as "decide later", so tell the person.
- **Changing a draft:** read it with `getEstimate` and `view: "editor"`, then `updateEstimate` with everything else as it was. A sent, approved or converted estimate can't be edited. Copy it with `duplicateEstimate` instead.

## On approval

`updateEstimateApprovalConfig` sets what the customer pays when they approve: nothing, a deposit, or the full amount. A deposit holds their slot, so a no-show doesn't cost the shop the bay. Read the estimate first, and set this before sending.

## Sending

`sendEstimate` sends a saved estimate by text or email, with the shop's link. Through the connector it goes out right away, so show the person the channel and message first and get their OK.

Never approve an estimate for the customer. Only the customer approves.

## After it's sent

- Waiting on an answer: `getEstimates` lists sent estimates. A follow-up is a text to the customer (see the `shopwrk-customers-messages` skill), or an automation if the shop wants it every time (see the `shopwrk-automations` skill).
- Expired or about to expire: `extendEstimateValidity` adds 14 days.
- The customer said no: `markEstimateStatus` with DECLINED.
- Approved: `convertEstimateToJob` books it. Check the time with `previewJobAvailability` first (see the `shopwrk-booking-jobs` skill).

An online booking request can start an estimate too: `convertBookingRequestToEstimate` makes a draft from the request.
