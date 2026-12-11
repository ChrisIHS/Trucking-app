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

## Load details

"Post a Load Request" and the "Request a Quote" popup share one set of load-detail fields (in a quote the equipment is fixed to the truck):

- **Dates:** an ASAP toggle (ASAP requests carry a rush premium, currently 40%, set by `ASAP_PREMIUM_PCT` in `index.html`), or an estimated pickup date and/or delivery date, plus which one is firm (pickup, delivery or neither). At least one date is required and delivery can't be before pickup.
- **Weight and dimensions:** both required, positive numbers. Weight in lbs or kg, dimensions (L × W × H) in ft or m. Approximate is fine.
- **Equipment:** the usual list plus "Not sure — OG will advise" and "Other (describe)", which needs a description. Cranes are not available through OG Load Board.
- **Driver certifications required at site:** First Aid, H2S Alive, WHMIS, TDG, CSO, Fall Protection, plus optional other certifications and site orientation. No driver names or personal details are collected, since that stays between carrier and customer.
- **Dangerous goods** (Yes ticks TDG and asks for the TDG class / UN number and ERAP number), **permits** (Yes / No / Not sure) and **road use agreement** (Yes / No / Not sure, with optional reference notes).
- **Notes**, free text.

Cards and My Activity show the date line, weight and dimensions, and small badges (ASAP, Dangerous Goods, Permits, RUA and one chip per required certification). The Submit a Bid popup shows a full "Load Requirements" summary above the price. Over-height, over-dimension and pilot cars are not in this version.

Browser data was bumped to `backhaulLoadBoard_data_v5`; older requests are converted on load (the old pickup date becomes the estimated pickup date, and a weight such as "18,000 lbs" is parsed, otherwise it is kept in the notes).

## Bids

The Submit a Bid popup shows the full load requirements, then asks the carrier for:

- **Truck type you'll send** (required): the equipment list plus "Other (describe)", which needs a description. It is preselected to the requested equipment, unless the request says "Not sure" or "Other". If it differs from what was requested, a yellow (non-blocking) note asks the carrier to explain why in the notes. Configuration (for example "tri-axle") is optional.
- **Which truck?**: shown when the carrier has trucks posted on the board. The carrier picks one, or "Not posted on the board". Accepting a bid still books the linked truck.
- **Permit billing** (when the load's permits are Yes or Not sure): permits included in my price, cost plus permits, or cost plus permits + admin % (default 10).
- **Acknowledgment** (required): one checkbox that is always shown, plus extra ones when the load lists certs or a site orientation, dangerous goods, a road use agreement (Yes or Not sure) or permits (Yes or Not sure). The Submit Bid button stays disabled until every checkbox shown is ticked. The bid stores `acknowledgedAt` and the exact texts that were ticked.

Customers see each bid's truck type, permit billing, a "Different equipment" badge when it applies, a "✓ Requirements acknowledged" chip, and a "View bid" link with the full bid and acknowledgment record. Carriers see the truck type next to each bid they've submitted. Accepting a bid works as before; load confirmation and trip numbers come in a later step.

Browser data was bumped to `backhaulLoadBoard_data_v6`. Older bids show as "Not specified" with no acknowledgment record.

## Sign-up & vetting

Sign-up collects safety and insurance details. This step only collects and displays them: nothing is blocked yet, and admin approval, expiry alerts and certification matching come later.

- **Carriers** fill in sections for Company (plus an optional WCB account number), Safety Program, Insurance, Dangerous Goods, Driver Certifications and Terms. At least one of COR, SECOR or ISNetworld is required. COR/SECOR asks for a certificate number and expiry date; ISNetworld asks for a grade and a screenshot of the overall score. Insurance asks for the insurer, policy number, general liability, auto liability and cargo limits, expiry, a Certificate of Insurance upload and a required 30-day notice of cancellation box. Dangerous goods = Yes asks for ERAP details and TDG confirmation. Driver names are never collected.
- **Customers** add an Insurance section (insurer, general liability limit, expiry, optional COI) and **Receivers** add only the Terms box. All roles agree to draft Terms & Conditions, which open in a popup (clearly marked as a draft for legal review).
- New accounts are saved as **pending review**: the header shows a yellow "Pending review" chip instead of "✓ Registered", and posting and bidding still work. Seeded accounts are approved, and older saved accounts are treated as approved.
- **My Profile** (side nav, once the company has an account) shows everything submitted, with working links to uploaded files and expiry badges on the COR/SECOR and insurance dates (green Valid, orange when 30 days or less, red Expired). It is read-only for now: to update documents, contact OG.
- **Uploads are temporary** and live in the browser's storage (about 5 MB): images are shrunk to 1400 px and saved as JPEG, PDFs over 750 KB are refused, and if storage fills up a toast says so. File storage moves to the database in Step 6.

Browser data was bumped to `backhaulLoadBoard_data_v7`.

## Limits of the prototype

Data is stored in the browser's `localStorage`, so it resets per-browser and there's no real backend or persistence across devices. There's no password or real login. This is for concept validation and demoing the marketplace flow, not production use.

## Running it

Open `index.html` in a browser — no server or install needed.

## Status

Deployed on Vercel from this repo. Work is being done in steps on separate branches, and each branch gets its own Vercel preview link.
