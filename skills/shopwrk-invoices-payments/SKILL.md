---
name: shopwrk-invoices-payments
description: How to make and send invoices, request deposits and balances, record cash and cheque payments, manage invoice reminders and set up recurring invoices in ShopWrk. Use for anything about invoices, payments, deposits or who owes the shop money.
---

# Invoices and payments in ShopWrk

Customers pay through the shop's link, by card through ShopWrk Pay. The connector never charges a card and never refunds. It makes invoices, sends links and records money the shop received in person.

## Who owes what

- `getInvoices` lists invoices with their status. `getInvoicePaymentState` gives one invoice's paid, due, deposit and balance amounts.
- Quote ShopWrk's amounts exactly. A customer saying they paid, or a link they opened, doesn't make an invoice paid.

## Invoicing a job

1. `createInvoice` with the job's `jobId` and nothing else. ShopWrk takes the job's services, totals and any payments already made. If the job already has an invoice, use that one.
2. A standalone invoice (no job) takes lines with the person's prices. Totals, tax and rounding come from ShopWrk.
3. `sendInvoice` sends it by text or email. Through the connector it goes out right away, so show the person first and get their OK.
4. A draft can be changed with `updateInvoice` (read it with `getInvoice` first). Issued or paid invoices can't be rewritten.

## Deposits and balances

- A deposit holds a booking. Each service has its own deposit (set in its service settings), and estimates and jobs take it from there.
- `requestDeposit` or `requestBalance` prepares the payment link for a job or invoice. ShopWrk works out the amount, and nothing is sent yet.
- `sendPaymentRequest` sends that link to the customer, after the person's OK.

## Money received in person

Cash or cheque: `previewCreateCashPayment` or `previewCreateChequePayment` first, then `createCashPayment` or `createChequePayment` with the preview's amount and key. Confirm the amount with the person before recording it.

## Reminders

The shop sets which reminders go out (overdue invoices, unpaid deposits, expiring estimates, upcoming jobs) in Settings › Reminders. `getShopSettings` shows which are on.

- `getInvoiceReminders` shows when an invoice's next reminder goes.
- `setInvoiceRemindersPaused` pauses or resumes one invoice's reminders, for example while the customer sorts out payment.
- Don't build an automation for a reminder the shop already has built in.

## Voiding

`previewVoidInvoice`, then `voidInvoice` with the preview's amount and key, after the person's OK. Voiding refunds nothing.

## Recurring invoices

For customers billed on a schedule (a fleet, a maintenance plan): `previewRecurringInvoice`, then `createRecurringInvoice` with the preview's amount. It sends on its schedule and charges the customer's autopay card when they have one. `pauseRecurringInvoice` pauses it.

## Refunds and disputes

Refunds are made in the ShopWrk app, from the job or invoice. If the person asks for one, tell them where. A cancelled job keeps its money through the connector (see the `shopwrk-booking-jobs` skill).
