---
name: shopwrk-customers-messages
description: How to work with ShopWrk customers, leads, the CRM board and customer conversations, including texting one customer or a group. Use when finding or adding customers, moving deals, following up on leads and quotes, or replying to and texting customers.
---

# Customers, deals and messages in ShopWrk

## Customers

A **Contact** is one person, whether they're a lead or a customer, with their cars, conversations, deals, estimates, jobs and invoices.

- Find before you add: `getCustomers`, then `getCustomer` for one person's details, open tasks, linked work and notes.
- `createCustomer` needs a name and a real phone number or email. Never make one up.
- Cars: `createVehicle` and `updateVehicle`.
- The same person twice: `mergeCustomers` prepares the merge and returns a link. Someone at the shop confirms it in the app.
- Reminders to call or follow up: `createCustomerTask`. Notes: `addRecordNote`. Tags: `addCustomerTag`.
- Client Portal (where customers see their jobs, photos, estimates and invoices): `sendClientPortalLink`.

## Deals and the CRM board

A **Deal** is a sale in progress on the CRM board, moving through stages until it's won or lost.

- `getDeals` shows the board. `createDeal` adds one for a customer, `updateDeal` changes it, and `moveDeals` moves deals between stages. A lost deal needs a reason.
- `findDealsToText` finds groups such as everyone quoted for PPF in the last 30 days who didn't book. Use it before texting a group.

## Conversations

Every channel (texts, Instagram, Messenger, email, website chat, the Client Portal) is one inbox per customer.

- `getConversations` shows the inbox. `getConversationMessages` reads one conversation.
- Before you reply to someone, run `getConversationQueue` on their conversation. Lead Closer, the shop's AI, may already be answering them, or a message may already be queued. Don't double up.
- `summarizeConversation` gives a quick catch-up.

## Texting and email

- One customer: `sendSMS` or `sendEmail`. Through the connector it sends right away, so show the person the exact text and get their OK first.
- A group: `findDealsToText`, then `sendBulkSms` (up to 200 people). It skips anyone opted out or with no number, and sends within the shop's texting hours. Show the person who's getting it and the message first.
- Write like someone at the shop: short and specific, with the customer's name and car or service when it helps. Never add "Reply STOP" wording: ShopWrk adds the opt-out line itself.
- Someone who opted out doesn't get texts. ShopWrk skips them, and you never try to reach them another way to get around it.
