# Transport Ireland — interactive map of Irish transport companies

A single-page website: a map of Ireland with **3,499 transport companies** plotted, each with a
phone number that dials on tap and a location button that opens Google Maps directions.

## Open it

Double-click `index.html` (or open it in any browser). No server, no build step, no API key.

Files:
- `index.html` — the app (Leaflet map, search, filters, list, popups)
- `data.js` — the company directory (name, category, address, town, county, Eircode, phone, lat/lng)

Internet is needed for the map tiles and the Leaflet library (both loaded from CDNs).

## What's on the map

| Category | Count |
|---|---|
| Bus & Coach | 738 |
| Taxi | 1,205 |
| Freight & Logistics | 876 |
| Courier & Parcel | 358 |
| Chauffeur & Limousine | 272 |
| Ferry | 39 |
| Airport & Airline | 8 |
| Rail & Tram | 3 |
| **Total** | **3,499** |

Coverage spans all 32 counties of the island of Ireland, including cross-border operators.

## Tracking who you've called

- Each row has a **round check button** on the right. Tap it to mark the company as called; tap again
  to undo. The row shows **✓ Called 13 Dec**, and the button turns green.
- **Tapping a phone number logs the call automatically** — dial and the row is marked for you. Undo
  it with the same check button if it didn't connect.
- The **All / To call / Called** switch under the category chips filters the list and the map. "Called"
  sorts most-recent first.
- The count of called companies updates live, and works alongside the search and category filters.
- The company card (desktop popup or mobile sheet) has a **Mark as called** button with the date.
- Marks are saved in your browser's local storage (`ti_calls_v1`), so they survive a refresh and
  are private to this machine/browser. Nothing is uploaded.
- **Export called list (.csv)** in the sidebar footer downloads every company you've marked, with
  name, phone, international number, address, county, Eircode, date called and website.

## How it works

- **Search** by company, town or county (sidebar on desktop, top bar on mobile). Press `/` to jump
  to the search box.
- **Filter** with the category chips; counts update live.
- **Every row shows the phone number**, formatted the Irish way (`087 166 8816`, `01 836 6111`,
  `065 707 4455`). Tap it and the phone dials — no copy-paste.
- **Tap a pin** on desktop for the popup card; on a phone it opens a **call sheet** from the bottom
  with a full-width call button, the number type (Mobile / Landline / LoCall), and directions.
- **Directions** opens Google Maps navigation to the company's full address.
- **From abroad** line on every card gives the `+353` / `+44` version with a Copy button, so the
  number is usable outside Ireland.
- **Locate button** (bottom right) → nearest five companies to you, with distances.
- Drag the grab handle (or press Escape) to dismiss the call sheet.
- Pins are clustered; zoom in to split them. Pins sit at town/area level — the Directions link
  carries the full street address, so navigation is exact.

## Data sources

- Golden Pages business listings for Ireland (coach hire, bus hire, haulage, freight forwarding,
  couriers, taxis, limousine hire, ferry services) — ~3,465 records with phone + address.
- gov.ie *Free Travel Scheme Operators* register — licensed bus, coach, ferry and rail operators
  with phone numbers, county by county.
- Operators' own websites for the national carriers (Bus Éireann, Dublin Bus, Irish Rail, Luas,
  Go-Ahead, airports, airlines, An Post, major couriers and ferries).

Addresses are geocoded to town level using the GeoNames Ireland place database. About 4% of records
fall back to the county town where the address had no recognisable town.

## Rebuilding the data

The generator scripts live outside this folder (they scraped Golden Pages and gov.ie). If you need
the dataset refreshed, re-run that pipeline and replace `data.js` keeping the same shape:

```js
const COMPANIES = [{name, cat, sub, addr, town, county, eircode, phone, lat, lng, id}, ...];
```

Details change — confirm directly with a company before relying on it.
