# Axis Bank branch map (Kolkata area)

Open https://debsankarpal99.github.io/axis-branch-map/ on your phone.

- **91 branches in 9 map areas** (Central, North & Dum Dum, Salt Lake/New Town, South, South-East to Baruipur, Behala & South-West, Barrackpore–Barasat, Howrah, Hooghly), coloured on the map. Bank clusters are still shown and can be filtered.
- **Use my location** sorts branches by driving time and road distance (OpenStreetMap roads via the public OSRM router; no live traffic).
- **Plan route** works with or without your location: pick an area in Filters, choose the number of stops (or All) and where to start (Auto or any branch). The route is ordered by drive time, drawn along roads, and opens in Google Maps (split into parts of up to 5 points, the most Google Maps accepts on phones). **Share** sends the stop list and links; **Route file** downloads a KML for Google My Maps.
- Log **every visit** (date + note); set **Revisit after** (7–90 days) and branches become **due** again. **📅 Remind me** adds a Google Calendar reminder for the due date.
- **Backup & sync**: connect a **private** GitHub repo (e.g. debsankarpal99/Axis-Bank-Branches) and a fine-grained token with Contents read/write on that repo only. Visits are saved to `visits.json` on a separate `visits-data` branch (created on first sync) and merged between devices; public repos are refused. Without it, data lives only in this phone's browser — **⬇ Visits CSV** downloads a copy.

Locations and addresses are from Axis Bank's official branch locator, matched by IFSC (UTIB0 + SOL).
