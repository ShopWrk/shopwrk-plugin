---
name: working-in-shopwrk
description: How to work in a ShopWrk shop through the ShopWrk connector. Use before any ShopWrk task (finding operations, reading records, making changes, texting customers) and whenever another ShopWrk skill applies.
---

# Working in ShopWrk

ShopWrk is the AI platform for window tint, PPF, ceramic coating, wrap and detailing shops. The connector signs in as one person in one shop, and it can do what that person can do in the app.

## The four tools

1. `shopwrk_search` finds operations. Search by what you want to do ("book a job", "send invoice"). An empty query lists every operation, grouped by area.
2. `shopwrk_operation_details` gives an operation's exact input. Read it before the first call to an operation. Don't guess field names.
3. `shopwrk_read` runs read operations.
4. `shopwrk_write` runs everything that changes a record or reaches a customer. Every write needs an `idempotencyKey`. Use a new key for each new action, and the same key only to retry that exact call.

## One connected record

A shop's work is one record that moves forward: a **Contact** (a lead or customer, with their cars) gets a **Deal** on the CRM board, an **Estimate**, a **Job** on the calendar and an **Invoice** that gets paid. Each step builds on the last, so start from what exists:

- Find the customer before creating one. A second record for the same person splits their history.
- Turn an approved estimate into a job with `convertEstimateToJob`. Don't rebuild it with `createJob`.
- Invoice a job with `createInvoice` and its `jobId`. Don't copy its lines by hand.

## Writes are real

Through the connector, a write happens as soon as you call it. In the ShopWrk app, the staff member approves changes on a card first. Here, you are the card:

- Before you text or email a customer, send an estimate or invoice, move a job's time (the customer gets a message unless you turn it off), or record a payment, show the person exactly what will happen and get their OK.
- Reads and drafts need no OK.
- When a result says something was sent, it went out. Don't send it again.

## What stays in the app

Refunds are made in the ShopWrk app. Cancelling a job through the connector keeps any money already collected (`moneyChoice: KEEP`); the person refunds from the job in ShopWrk. Merging two contacts, ShopWrk Pay setup and buying a phone number also happen in the app. When an operation says it needs the app, tell the person where to go.

## Prices and facts come from the shop

Never invent a price, a duration, a phone number, an email or a customer's answer. Prices come from the shop's services, times come from the calendar, and anything else comes from the person. When an operation refuses, its error says why and what to fix; follow it rather than working around it.

## Words

Use the app's words, so the person can find what you did: Services, options, add-ons, vehicle groups, Estimates, Jobs, Invoices, Automations, Lead Closer, ShopWrk Pay, the CRM board. Write money as the app does ("$1,399") and dates and times in the shop's time zone.

## When something is wrong

If an operation fails in a way its error doesn't explain, gives a wrong result, or something the person needs is missing, offer to report it to ShopWrk. Call `send_feedback` only if the person agrees, and describe the fault in a sentence or two. Never include their messages, the conversation, or customer or shop details.
