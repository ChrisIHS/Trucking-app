# Backhaul Load Board — Prototype

Single-file clickable prototype for Dan's trucking backhaul marketplace concept.

## What it is

A static HTML/JS app (no build step, no backend) that demos the core workflow:

- Carriers post truck availability (location, equipment, date window) to a load board.
- Shippers post open load requests, or request a quote directly on a listed truck.
- Carriers bid on open load requests; shippers accept a bid to book the load.
- Carriers and shippers can sign up from the Sign Up tab (or the header link). Carrier sign-up collects company, contact, base city, fleet size and equipment run; shipper sign-up collects company, contact, freight type and volume. Accounts are stored in the browser only, with no password or real login yet.
- Equipment types: Dry Van, Flatbed, Step Deck, Lowboy, LTL / Straight Truck, Hot Shot, Picker, Winch Truck.
- An "Acting as" switcher in the header lets you demo both the carrier and shipper side without logging in.

Data is stored in the browser's `localStorage`, so it resets per-browser and there's no real backend or persistence across devices. This is for concept validation and demoing the marketplace flow, not production use.

## Running it

Just open `index.html` in a browser — no server or install needed.

## Status

Prototype only. Not deployed, not pushed anywhere beyond local git history yet.
