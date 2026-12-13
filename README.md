# Transport & Haulage Ireland

An interactive map of **871 Irish haulage, freight and logistics companies** — built for working
through them by phone to source used trucks (Scania, Mercedes-Benz).

Open `index.html` in any browser. No server, no build step, no API key.

- `index.html` — the app (map, search, filters, call tracker, notes)
- `data.js` — the company list (name, category, address, town, county, Eircode, phone, lat/lng)
- `backup/` — the earlier all-categories dataset (3,499 bus/taxi/ferry/courier records) and a raw
  `data.json`, kept in case you want them back

Internet is needed for the map tiles and Leaflet (both from CDNs).

## Who's on the map

| Category | Count |
|---|---|
| Haulage | 662 |
| Freight Forwarding | 178 |
| Shipping & Ports | 21 |
| Logistics & 3PL | 10 |
| **Total** | **871** |

Includes the big fleets you'd actually want to buy from — Nolan Transport and O'Brien Transport
(both New Ross), Dixon International, B.M. Transport, Mitroline, Virginia International Logistics,
O'Toole Transport, Cafferys, Eucon, DSV, Kuehne+Nagel, CEVA, GEODIS, DB Schenker, Rhenus, XPO,
DFDS, Masterlink, Johnson Brothers, Clare Distribution and TPN.

## Working the list

- **Phone numbers are in every row** in green, formatted Irish-style (`051 421 965`). Tap to dial.
- **Mark as called** with the round check button, or just tap the number — dialling logs the call
  automatically with the date.
- **All / To call / Called** switch filters list and map, with live counts. Called sorts recent first.
- **Notes per company** — model, year, mileage, price, who to ask. Saved as you type.
- **Notes are searchable**: type `scania` or `R450` to pull up every company you've noted as having one.
- **Export** (sidebar footer) downloads a CSV of every called or noted company, with phone,
  international number, address, date and your notes.
- **Locate** gives the five nearest companies to you.

Everything you mark or write is stored in this browser only (`ti_calls_v1`, `ti_notes_v1`) — private,
survives refresh, nothing uploaded. Export the CSV if you need a backup or want it in Excel.

## Sources & honesty

- Golden Pages business listings for Ireland (haulage contractors, freight forwarding, shipping) —
  ~859 records with phone and address.
- The companies' own websites for the large fleets and the two headline names (Nolan, O'Brien).
- Addresses are geocoded to town level with the GeoNames Ireland gazetteer; about 4% fall back to
  the county town. The pin marks the area — the Directions link carries the full street address.

There is no fleet or "has a Scania for sale" data in here, because no public source lists it. That is
what the phone calls and the notes field are for. Details change — confirm before agreeing a price.
