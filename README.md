# ShopWrk plugin

ShopWrk is the AI platform for window tint, PPF, ceramic coating, wrap and detailing shops. This plugin connects your AI assistant to your shop in ShopWrk and teaches it how ShopWrk works, so it can run the shop with you.

## What's in it

- **The ShopWrk connector** (`https://mcp.shopwrk.com/`). It signs you in to ShopWrk and can read and change your shop's records: jobs, estimates, invoices, customers, deals, services, automations, messages and reports.
- **Skills**, short guides to doing things the ShopWrk way:

| Skill | What it covers |
| --- | --- |
| `working-in-shopwrk` | How the connector works, the connected record, and what needs your OK |
| `shopwrk-services` | Services, options, add-ons and vehicle-group prices |
| `shopwrk-estimates` | Building, sending and following up on estimates |
| `shopwrk-booking-jobs` | Booking, moving and cancelling jobs, shifts and time off |
| `shopwrk-invoices-payments` | Invoices, deposits, payment requests and reminders |
| `shopwrk-automations` | Building and turning on automations |
| `shopwrk-customers-messages` | Customers, the CRM board, conversations and texting |

## What you need

A ShopWrk account with owner or admin permissions, on the Pro or Autopilot plan. The first time you use it, you sign in to ShopWrk; there's nothing else to set up.

## Install

- **Claude:** add ShopWrk from Claude's directory, or in Claude Code run `/plugin install shopwrk --marketplace ShopWrk/shopwrk-plugin`.
- **ChatGPT and Codex:** add this repository as a plugin source.
- **Grok Build:** in Customize, choose From GitHub Repository and enter `ShopWrk/shopwrk-plugin`.
- **Any MCP client:** add `https://mcp.shopwrk.com/` as a remote MCP server. The skills in `skills/` follow the open [Agent Skills](https://agentskills.io) format.

The plugin follows the [Agent Plugins](https://agent-plugins.org) standard (`plugin.json`, `mcp.json`, `skills/`), with `.claude-plugin/` and `.mcp.json` for Claude and `.cursor-plugin/marketplace.json` for Grok Build.

## What it won't do

Refunds stay in the ShopWrk app. The connector doesn't generate images or browse the web. Texts, emails and other changes happen as soon as your assistant makes them, so it shows you what it's about to send first.

## What ShopWrk receives

- **What you ask it to do.** Each request carries what that action needs, such as a customer's name or a job's new time, and goes to your own shop's account in ShopWrk.
- **Usage records.** ShopWrk records which tools were called, by which account and AI app, how long they took and whether they worked. It doesn't record your conversation.
- **Problem reports.** If a tool fails, your assistant can offer to report it. With your OK, `send_feedback` sends ShopWrk a short description of the fault, never your messages.

## Help

Setup and support: [shopwrk.com/mcp](https://www.shopwrk.com/mcp) or support@shopwrk.com. Privacy: [shopwrk.com/legal/privacy](https://www.shopwrk.com/legal/privacy).
