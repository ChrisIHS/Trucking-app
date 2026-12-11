# OG Load Board — Prototype

Single-file clickable prototype for Dan's trucking backhaul marketplace concept.

## What it is

A static HTML/JS app (no build step, no backend) that demos the core workflow:

- Carriers post truck availability (from / optional stop / to, equipment, date window) to a load board.
- Customers post open load requests, or request a quote directly on a listed truck.
- Carriers bid on open load requests; customers accept a bid to book the load.
- Receivers see the loads headed to their site and mark booked loads as received.
- Equipment types: Dry Van, Flatbed, Step Deck, Lowboy, LTL / Straight Truck, Hot Shot, Picker, Winch Truck.

## The three roles

| Role | Who they are | What they can do |
| --- | --- | --- |
| **Customer** | Whoever pays for or contracts the transport. | Post load requests, request quotes on trucks, accept bids. |
| **Carrier** | The trucking company. | Post truck availability, bid on load requests. |
| **Receiver** | The company or site (consignee) the load is delivered to. | View loads headed to them under My Activity and mark booked loads as received. View only everywhere else. |

On each load the customer can optionally name a separate **Pickup From** company and a **Receiver / Consignee**. If the receiver is left blank, the customer is treated as the receiver. Once a receiver marks a load as received, the customer sees a green "Received" badge on it.

Anyone can sign up from the Sign Up tab (or the header link) as a customer, carrier or receiver. The "Acting as" switcher in the header lets you demo each side without logging in.

## Limits of the prototype

Data is stored in the browser's `localStorage`, so it resets per-browser and there's no real backend or persistence across devices. There's no password or real login. This is for concept validation and demoing the marketplace flow, not production use.

## Running it

Open `index.html` in a browser — no server or install needed.

## Status

Deployed on Vercel from this repo. Work is being done in steps on separate branches, and each branch gets its own Vercel preview link.
