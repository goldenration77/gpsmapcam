# GPS Map Camera — Android (Java)

A native Android version of the GPS Map Camera tool: camera viewfinder, live coordinates,
an OpenStreetMap map, and a stamped photo (map + address + coordinates + Plus Code + date/time +
weather + metrics) saved to your gallery.

**Java only, one module, no Google Maps API key.**

---

## Build and run

1. Open the `GpsMapCamera` folder in **Android Studio** (Ladybug or newer).
   Let it create the Gradle wrapper when prompted (this zip has no `gradle-wrapper.jar`).
2. Wait for the Gradle sync to finish — it downloads CameraX and osmdroid from Maven Central.
3. Plug in a phone (USB debugging on) and press **Run**.
   The emulator works too, but the emulator has no real GPS — use a phone for real coordinates.

Minimum Android 7.0 (API 24). Compiles against API 34.

No API keys, no extra setup. The first launch asks for **Camera** and **Location** — both are needed.

---

## What it does

- **Viewfinder** — CameraX preview, back/front camera switch, 0.6x / 1x / 2x zoom.
- **Live stamp** — the same card that gets burnt into the photo, shown over the bottom of the viewfinder.
- **Map** — osmdroid (OpenStreetMap tiles, no key) follows your position; its snapshot goes into the photo.
- **Shutter** — takes the photo, composes the stamp card with Canvas, saves a JPEG to
  `Pictures/GPSMapCamera` (API 29+) or the public Pictures folder (API 24–28), and keeps a copy
  in the app for the Shots screen.
- **Template screen** — tick which fields are stamped: Map, Short Address, Full Address, Lat/Long,
  Plus Code, Date & Time, Time Zone, Numbering, Logo, Note/Hashtag, Person Name,
  Speed & Altitude, Battery, Magnetic Field, Weather.
- **Shots screen** — thumbnails of the photos taken; tap to share.

## Where the data comes from

| Field | Source |
|---|---|
| Lat/Long, speed, altitude | `LocationManager` (GPS + network provider) |
| Short / full address | `android.location.Geocoder` (needs a network connection) |
| Plus Code | `PlusCode.java` — computed on the device, works offline |
| Weather | Open-Meteo HTTPS API (`WeatherFetcher.java`), refreshed every 10 min |
| Heading, magnetic field | `SensorManager` (rotation vector + magnetic field) |
| Battery | `BatteryManager` |
| Map tiles | OpenStreetMap via osmdroid (needs internet; tiles are cached in the app folder) |

Offline, the photo still gets coordinates, Plus Code, time, battery and heading — the address and
weather are simply left off.

---

## Map tiles and the OpenStreetMap usage policy

The map uses `tile.openstreetmap.org` through osmdroid. That service is free but has a policy, and
it enforces it: requests that do not identify the app get a **"blocked" error tile** back instead of
the map.

The app now meets the policy:

- **User-Agent** — built at runtime from the device itself: app name, the version name from the
  package manager, and the Android release + device model from `android.os.Build`, e.g.
  `GpsMapCamera/1.0 (Android 14; samsung SM-S911B)` (`tileUserAgent()` in `MainActivity.java`).
  The package name alone is not accepted — that is what caused the blocked tiles.
- **Attribution** — "© OpenStreetMap contributors" is drawn on the map in the viewfinder and burnt
  into the map thumbnail on every stamped photo.
- **Caching** — tiles are cached on disk in the app's `files/osmdroid/tiles` folder (osmdroid does
  this), so repeat views do not re-request tiles. Because the blocked reply is an HTTP 200 image, the
  app wipes that cache once on the first launch after this fix.

Do not raise the tile volume (no bulk download, no tile scraping). If you ever need more, switch
`mapView.setTileSource(...)` to your own tile server or a paid provider with an API key.

## If it shows "Searching for GPS…"

The status line at the bottom of the viewfinder now says exactly which state it is in:

| Line shown | What to do |
|---|---|
| `Location is off — turn on Location` | Turn Location on (quick-settings tile or Settings). The app re-subscribes within a second — no restart needed. |
| `Location permission not granted` | Settings → Apps → GPS Map Camera → Permissions → Location → Allow only while using the app |
| `Precise location is off — allow Precise for a GPS fix` | Same screen, switch **Use precise location** on (Android 12+). With Approximate only, the GPS provider is not allowed and only the coarse network fix is used. |
| `Searching for GPS…` | Permission and providers are fine; the GPS is acquiring. Indoors it can take a while — the network provider usually lands first. |

The app now subscribes to **every** enabled provider (gps, network, passive) and re-checks once a
second, so turning Location on after launch, or granting permission in Settings, is picked up
without restarting. Each provider is requested on its own, so one refusal cannot block the rest.

## Files

```
app/src/main/java/com/example/gpsmapcamera/
  MainActivity.java       viewfinder, camera, location, sensors, shutter, saving
  StampComposer.java      draws the stamp card onto the photo (Canvas)
  TemplateActivity.java   the field checkboxes, note, person name, logo picker
  GalleryActivity.java    the shots grid + share
  TemplatePrefs.java      SharedPreferences wrapper for the template
  PlusCode.java           Open Location Code encoder
  WeatherFetcher.java     Open-Meteo request + JSON parse
app/src/main/res/layout/  activity_main.xml, activity_template.xml, activity_gallery.xml
app/src/main/res/         drawables (chips, shutter, launcher icon), theme, colors
```

## Tunables

- `StampComposer.compose()` — `unit`, `cardH` (card height as a fraction of photo height),
  text sizes, the metrics row.
- `MainActivity.buildData()` — how each line is worded (e.g. `Lat 22.5726° N  Long 88.3639° E`).
- `MainActivity.onNewLocation()` — geocode throttle (30 s / 60 m) and weather refresh (10 min).
- `WeatherFetcher` — the Open-Meteo URL and timeout.
- `MainActivity.setupMap()` — default map zoom (17) and zoom limits.
- `app/build.gradle` — dependency versions, `minSdk` / `targetSdk`.

## Not included

- Google Maps SDK tiles (needs a billing-enabled API key) — osmdroid is used instead.
- Video recording, multi-template presets, cloud sync.
- EXIF GPS tags — the position is drawn into the image, not written as metadata.
- Reverse geocoding without a network connection.
