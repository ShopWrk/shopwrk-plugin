---
name: shopwrk-automations
description: How to build, change, check and turn on ShopWrk automations (follow-ups, review requests, lead and estimate follow-ups, tasks and notifications). Use when someone wants something to happen automatically when a customer, deal, estimate, job or invoice changes.
---

# Automations in ShopWrk

An automation is a flow: one trigger (a job is completed, an estimate is sent, a form comes in), then steps that send a text or email, wait, check a condition, move a deal, add a task or notify the team. A new or changed automation is saved as a draft and runs only once it's turned on.

## First, check what ShopWrk already does

ShopWrk already sends booking confirmations, payment receipts, estimate approved and declined emails, final invoice emails and refund emails. Settings › Reminders has built-in reminders for overdue invoices, unpaid deposits, expiring estimates and upcoming jobs, and `getShopSettings` shows which are on. If someone asks for one of these, tell them it's built in and whether it's on. Build nothing unless they still want their own.

## Starting points

`getStarterAutomations` lists ready-made templates (tint lead follow-up, estimate follow-up, review request after a job, and more), with what each needs before it can run, such as a texting number or a Google review link. Start from one of these when it fits.

## Building or changing one

1. **Find it.** To change one, find it with `searchAutomationBuilderResources` (kind automation) and read its draft with `getAutomation`.
2. **Load the definitions.** `searchAutomationBuilderDefinitions`, then `getAutomationBuilderDefinitions` for the triggers, steps and variables you'll use. These give the exact fields. Reload them each time you build.
3. **Find the shop's things.** Stages, tags, team members, templates, forms and services come from `searchAutomationBuilderResources`. Never make up an id. If the shop has no lead form yet, `requestAutomationSetup` says what to set up, and you stop there.
4. **Propose it.** `proposeAutomationChange` saves the change as a draft. A new automation needs a short name and a one-sentence description. Keep existing steps and their ids, and change only what was asked.

How to build it well:
- Prefer a specific milestone trigger (Paid, Completed) over a general "status changed".
- One trigger, every step connected, top to bottom.
- Leave a field empty rather than invent a recipient, template or value.
- Write customer texts like a person at the shop would: short, specific, with the customer's name and car when it helps. No opt-out wording: ShopWrk adds it.

## Turning it on

Only when the person asks. `publishAutomation` makes the draft live for real customers. If it can't go live yet, the result says what it needs (a texting number, a review link, a step with an error). Tell the person in one line.

## Checking one

To review an automation, read it and name each real problem by its step title, in plain words. Change nothing unless they ask.
