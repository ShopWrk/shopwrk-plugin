---
name: shopwrk-services
description: How ShopWrk shops set up services, options, add-ons and vehicle-group prices. Use when creating, changing, pricing or reorganizing a shop's services, or when a menu is set up as flat one-option services.
---

# Services in ShopWrk

A service is one thing a customer books. Its **options** are how much of it they get, and each option has its own price and time. Booking, estimates, vehicle pricing and reports all work from this shape, so a menu set up this way works everywhere in the app.

## The shape

- **One service per film or product line, coverage as options.** Window tint is one service per film: Carbon Window Tint, Ceramic Window Tint, Nano Ceramic Window Tint. Each has options for what gets covered: Two Fronts, Windshield, Eyebrow, Full Car, Full Car + Windshield. PPF works the same way: one service per film or install level, with options such as Partial Front End, Full Front End, High Impact and Full Body.
- **Coatings: one service per product line, with coverage or duration as options.** "1-Year", "3-Year" and "5-Year" are options of one Ceramic Coating service. A shop's named packages (Level 1, Level 2) are options of their own service.
- **Detailing: one service per kind of detail** (Interior Detail, Exterior Detail), with the levels as options.
- **Wraps: one service per kind of wrap** (Full Wrap, Color Change, Chrome Delete, Partial Wrap). The panels of a partial wrap (roof, hood, mirror caps) are options of Partial Wrap.
- **Add-ons are add-ons.** Anything only ever added to another service (interior coating, glass coating, wheel face coating, sunroof tint, PPF headlights, engine bay cleaning) is an add-on offered with the services it goes with. Name it so it reads on its own: "Glass Coating", not "Glass". Never make a service called "Add-ons".
- **Keep services apart when the shop keeps them apart.** A different film brand, warranty or install level is its own service, not an option of another.
- **Not services:** one-off custom quotes, supplies and film rolls, and memberships. Memberships aren't a ShopWrk service yet; say so rather than building one.

Name a service for what customers buy ("Carbon Window Tint", "PPF Full Body") and an option for how much they get ("Two Fronts"). Don't repeat the service name in the option. Categories are the trade: Window Tint, Paint Protection Film, Ceramic Coating, Vinyl Wraps, Detailing, Other.

## Prices by vehicle group

Each option has a price and time per **vehicle group** (for example Standard, SUV, Large, Exotic). Every vehicle in a group pays that group's price.

- "Full car is $449" sets every group of that option. "$499 for SUVs" changes only the SUV group.
- To price one vehicle apart from its group, move it into a new group of its own. Don't use multipliers.
- A blank price means no price is set. Leave it blank rather than guessing.
- Prices come from the shop. Never invent, average or round one.

## Making changes

1. Read first: `getServices` for the menu, then `getService` and `getServiceEditorData` for the one you're changing.
2. Change only what the person asked. `updateService` saves the whole service, so send back everything else as you read it, including revision values.
3. New service: `createService` with at least one option, each option with its vehicle-group prices and hours.
4. Removing a service: `archiveService`. It is hidden from booking and quotes, past work keeps it, and `restoreService` brings it back.

## Fixing a menu that isn't in this shape

Signs: one option per service, a film's coverages as separate services, add-ons sold as services.

1. `planMenuRestructure` plans the new menu and changes nothing.
2. Show the person the new menu in short lines and ask any questions the plan returns.
3. On their OK, `restructureMenu` with the plan. Options keep their prices and history, and services left empty are archived, never deleted.

## Typical times

Use these only when an option has no time and the person has none to give, and say they are estimates:

| Work | Time |
| --- | --- |
| Tint: two fronts, eyebrow or one window | 0.75 h |
| Tint: windshield | 1 h |
| Tint: full car | 2 h |
| Tint: full car + windshield | 2.5 h |
| PPF: partial front end | 3 h |
| PPF: full front end | 6 h |
| PPF: full body | 24 h |
| Ceramic coating, 1-year / 3-year / 5-year | 4 h / 6 h / 8 h |
| Coating add-on | 1 h |
| Interior or exterior detail | 3 h |
| Paint correction | 8 h |
| Full vinyl wrap | 24 h |
