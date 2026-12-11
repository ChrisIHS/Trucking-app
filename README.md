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

## Locations & stops

Every location field (truck From/To, load Pickup/Delivery, and the Delivery Location on a quote request) has a type picker:

- **Address / City**: free text, with city suggestions.
- **LSD**: Alberta/Saskatchewan land location such as `06-12-085-07W4`. An `LSD ` prefix, spaces or dashes, and a trailing `M` are accepted, and it is saved in the normalized form. LSD must be 1 to 16, section 1 to 36, township 1 to 126, range 1 to 34, meridian W1 to W6.
- **Lat / Long**: two numbers (latitude -90 to 90, longitude -180 to 180). A positive longitude shows a warning, since Western Canada longitudes are negative.

Each location is stored as `{type, text, lat, lng}`, where `text` is the display string.

Between the start and end, use **+ Add stop** to add up to 20 stops. Each stop has its own location, an optional note, and up/down/remove buttons. On trucks, stops are pass-through points. On load requests and quote requests each stop also has a type (Pickup, Drop-off, or Pickup & Drop-off); the quote form's button reads **+ Add drop-off** and defaults to Drop-off. Cards with more than 2 stops show a short route and a **View all stops** link, and the Load Board search matches stop locations and LSDs (for example `07W4`).

Browser data was bumped to `backhaulLoadBoard_data_v4`; older saved records are converted on load (string locations become address objects, a single old stop becomes a one-item stop list).

## Limits of the prototype

Data is stored in the browser's `localStorage`, so it resets per-browser and there's no real backend or persistence across devices. There's no password or real login. This is for concept validation and demoing the marketplace flow, not production use.

## Running it

Open `index.html` in a browser — no server or install needed.

## Status

Deployed on Vercel from this repo. Work is being done in steps on separate branches, and each branch gets its own Vercel preview link.
