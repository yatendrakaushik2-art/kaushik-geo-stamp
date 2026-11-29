# Architecture

## Shape

A static, single-page progressive web app served by GitHub Pages. Markup, styles and logic are all in `index.html`. There is no server and no build step. Photos are processed entirely on the phone and are never uploaded; only the coordinates are sent to the place services listed below.

| Path | Role |
|---|---|
| `index.html` | The whole app: camera flow, sensors, place lookup, stamp renderer, settings |
| `sw.js` | Service worker: app shell cache |
| `manifest.webmanifest`, `icons/` | Install metadata (standalone, portrait) |
| `source/index.original.html` | Untouched copy of the first version, kept for reference. Not used by the app |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Flow of one photo

1. **Input.** `handleFile()` receives a file from the camera input or the gallery picker.
2. **EXIF.** `parseExif()` reads the JPEG's own date, GPS position, altitude and direction with a small built-in TIFF reader (no library).
3. **Position.** If the photo carries GPS, that is used. Otherwise `waitFix()` waits up to 12 s for a live fix from `watchPosition`. If none arrives, the stamp is made without a location and `onFix()` adds it later, for up to 5 minutes after the shot.
4. **Place data.** `getPlace()` fetches address, map and weather for the coordinates together, with a 12 s budget. Late answers are patched into the stamp when they arrive. Weather is used only for photos taken within the last 3 hours.
5. **Render.** `render()` draws the photo and the stamp to a canvas. `stamp()` runs twice: once in measure mode to get the band height, then for real.
6. **Output.** The canvas is exported as JPEG at quality 0.93 for Share or Save.

## The stamp

- The photo is never covered. The stamp sits in its own band **below** the photo, and the output image is taller by that band.
- The band's background is the foot of the photo, blurred and darkened, so it belongs to the picture.
- The layout flows: the band is only as tall as the items that are switched on and actually available.
- The long side is capped at 3200 px.
- `FIELDS` lists the thirteen items that can be switched on or off. `PRESETS` holds three ready sets (`clean`, `full`, `private`). `THEMES` holds three accent colours (`swarn`, `kesar`, `neel`).
- App screens are locked to portrait, through the manifest and `screen.orientation.lock`.

## External services

| Service | Used for | Key needed |
|---|---|---|
| OpenStreetMap Nominatim | Reverse geocoding (default address) | No |
| OpenStreetMap tiles | Map picture (default) | No |
| Open-Meteo | Temperature and weather code | No |
| Google Maps JavaScript API, Geocoder | Address, when a key is saved | Owner's key |
| Google Static Maps | Map picture, when a key is saved | Owner's key |
| cdnjs (`qrcode-generator` 1.4.4) | QR code that opens the spot in Google Maps | No |
| Google Fonts | Stamp typefaces | No |

Google is optional and layered over the free services. `fetchAddress()` always starts the free lookup, so the address is never left empty when Google is slow, fails to load, or refuses the key (`gm_authFailure`). The settings screen reports which source was used and why.

## Storage

All on the device.

| Where | Key | Content |
|---|---|---|
| `localStorage` | `ks_opt` | Which stamp items are on, and the theme |
| `localStorage` | `ks_name` | Name shown on the stamp |
| `localStorage` | `ks_addrs` | Up to 15 saved addresses |
| `localStorage` | `ks_fix` | Last GPS fix, as a fallback |
| `localStorage` | `ks_gkey` | Google Maps key, if the owner entered one |
| IndexedDB `ks` / `kv` | `photo`, `meta` | The current photo and its details |

Phones often close a minimised page. The current photo and its details are kept in IndexedDB so the app returns exactly where it was. If it has been left for longer than `KEEP_MS` (5 minutes), the saved photo is cleared and the app opens fresh on the camera. `navigator.storage.persist()` asks the browser not to evict this data.

## Backup and restore

The backup is one text file of JSON:

```json
{ "app": "kaushik-geo-stamp", "v": 1, "saved": "<ISO date>",
  "addresses": [], "name": "", "options": {}, "googleKey": "" }
```

It is shared through the system share sheet (for example to Google Drive) or downloaded. Restore validates the `app` field, trims and limits every value, and never overwrites a Google key that is already saved.

## Security notes

- **No API key is stored in this repository.** The Google key is typed into the app by the owner and lives only in that phone's `localStorage`.
- The backup file contains that key in plain text. Keep backups private.
- In Google Cloud, restrict the key to this site's address (HTTP referrer) and to the Maps JavaScript, Geocoding and Maps Static APIs only. A restricted key is useless on any other site.

## Offline (sw.js)

- Cache name `geo-stamp-v14`. Old caches are deleted on activate.
- Same-origin files: network first, so an update shows at once; the cache is used when offline.
- Fonts and the QR library: cache first.
- Maps, address and weather: never cached, always live.

Bump the cache name when a shell file changes in a way that must not be served stale.

## Known limits

- Address, map and weather need a connection. Offline, the stamp still carries time, date, coordinates and the other sensor readings.
- GPS accuracy depends on the phone and the sky view; the accuracy item on the stamp reports it.
- Nominatim and OpenStreetMap tiles are free shared services with fair-use limits. They suit personal use, not bulk stamping.
