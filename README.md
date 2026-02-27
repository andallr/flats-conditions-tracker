# 🎣 Texas Flats Conditions Tracker

A fishing conditions dashboard for Gulf Coast fly fishers — built for the boat ramp, not the desktop.

## What It Does

Shows a 4-day rolling forecast (today + 3 days) for 6 Texas Gulf Coast fishing spots, answering one question: **Is tomorrow a good day to go?**

### Locations
- Port Aransas
- Rockport
- Corpus Christi Bay
- South Padre Island
- Galveston Bay
- Matagorda Bay

### For each day it shows:
- 🌊 **Tide times + heights** — pulled live from NOAA CO-OPS API (free, no key)
- 💨 **Wind speed + direction** — from Open-Meteo API (free, no key)
- 🌙 **Moon phase** — calculated client-side from date math
- 🌡️ **Temperature + cloud cover** — from Open-Meteo
- 🎯 **Bite Window Score (1–10)** — colored badge with scoring logic:
  - Incoming tide in morning = +3
  - Wind < 12 mph = +3
  - Moon near new or full = +2
  - Partly cloudy / overcast = +2
  - 🔥 GO (8–10) | ✅ GOOD (5–7) | ⚠️ MARGINAL (<5)
- 🐟 **Species tip** — context-specific callout on favorable days ("incoming tide + light wind = permit tailing conditions")

### Target species: Permit · Redfish · Tarpon

---

## How to Run

Open `index.html` in any browser. No server needed.

```bash
open index.html
# or just double-click the file
```

All API calls are client-side. Works offline if you opened it recently (browser cache may retain weather data).

---

## V2 Ideas

- [ ] **Hourly tide chart** — SVG sparkline showing the full tide curve, not just H/L marks
- [ ] **Solunar tables** — major/minor feeding windows overlaid on tides
- [ ] **Wind alerts** — push notification if next-day wind drops below 10 mph
- [ ] **Saved spots** — let users pin custom lat/lon locations (kayak launch points, etc.)
- [ ] **Historical conditions** — "was it fishable?" log Randall can fill in after trips
- [ ] **PWA** — add a manifest + service worker so it installs on the phone home screen
- [ ] **Wading conditions** — water temp from NOAA NDBC buoys (redfish get sluggish below 55°F)
- [ ] **Turbidity layer** — color-code clarity estimate from wind/rain history
- [ ] **Spring tide alert** — flag days when new/full moon aligns with strong tide swing
- [ ] **Species calendar** — seasonal run calendar overlay (tarpon: May-Aug, permit: spring/fall, etc.)

---

## Data Sources
- NOAA CO-OPS Tide Predictions: https://tidesandcurrents.noaa.gov/
- Open-Meteo Weather API: https://open-meteo.com/

Both APIs are free and require no API keys.

---

*Built overnight as a YOLO prototype. Ship it, fish it, improve it.*
