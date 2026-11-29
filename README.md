# Kaushik Geo-Stamp

A camera web app that stamps a photo with where and when it was taken: map, address, coordinates, date, time and more.

**Open and install:** https://yatendrakaushik2-art.github.io/kaushik-geo-stamp/

Built by Dr. Yatendra Kaushik as a clean, ad-free alternative to the usual GPS camera apps. The photo is always kept whole: the stamp is written in its own band below the picture, never on top of it.

## Features

| Area | What it does |
|---|---|
| Camera or gallery | Take a full quality photo, or stamp one you already have |
| Location | Uses the photo's own GPS if it has it, otherwise the phone's live GPS |
| Stamp items | Time, day and date, address, coordinates, map with compass ring, name, note, QR code, temperature, heading, altitude, GPS accuracy, plus code |
| Your choice | Switch every item on or off. Three presets: Clean, Full, Private |
| Editable | Change the name, address and note before sharing. The note resets for each photo |
| Saved addresses | Keep up to 15 addresses and reuse them with one tap |
| Colours | Three accent themes |
| Google Maps (optional) | Add your own key for Google's address and map picture |
| Share or save | JPEG output, up to 3200 px on the long side |
| Backup | One file holds your addresses, settings and key |

## Install

On Android Chrome: open the link, tap the menu (three dots), then "Add to Home screen" or "Install app". It then opens full screen like a native app.

Allow **location** and **camera** when asked. Without location the stamp has no place on it.

## Using it

1. **Camera screen.** Tap the frame or the round button for a new photo, or pick one from the gallery. The chips show GPS, address and weather status.
2. **Stamped photo.** Check the result, then Share or Save.
3. **Stamp details.** Edit the words, choose what appears on the stamp, pick the colour. Choices are remembered on the phone.

If GPS is slow, the photo is stamped at once and the location is added by itself when it is found.

A photo left for more than 5 minutes is cleared, so the app opens fresh on the camera.

## Address and map sources

| Mode | Address | Map | Cost |
|---|---|---|---|
| Default | OpenStreetMap | OpenStreetMap | Free, no key |
| With your Google key | Google Maps | Google Maps | Billed to your own Google Cloud account |

Weather comes from Open-Meteo in both modes. If Google is slow or refuses the key, the free address is used, so the stamp is never left empty.

### Setting up a Google key

1. In Google Cloud, create an API key.
2. Enable the Maps JavaScript, Geocoding and Maps Static APIs.
3. Restrict the key to this site's address and to those three APIs.
4. In the app, paste the key under "Google Maps address and map". It is saved on that phone only.

## Privacy and security

- Photos never leave the phone. Only the coordinates are sent to the address, map and weather services.
- No API key is stored in this repository.
- The backup file contains your Google key in plain text. Keep it private.

## Tech

Plain HTML, CSS and JavaScript in a single file. Canvas 2D for the stamp, the Geolocation API, IndexedDB for the current photo, a service worker for the app shell. The only library is `qrcode-generator`, loaded from cdnjs. No framework and no build step.

## Repository layout

```
index.html                   the whole app
sw.js                        service worker
manifest.webmanifest         install metadata
icons/                       app icons
source/index.original.html   untouched first version, for reference
docs/ARCHITECTURE.md         how it is built and why
CHANGELOG.md                 history
.nojekyll                    serve files as they are on GitHub Pages
```

## Run locally

```bash
git clone https://github.com/yatendrakaushik2-art/kaushik-geo-stamp
cd kaushik-geo-stamp
python3 -m http.server 8000     # open http://localhost:8000
```

Location and camera need `localhost` or HTTPS. Test the full flow on a phone through the live link.

## Making changes

- Stamp items: the `FIELDS` list. Presets: `PRESETS`. Colours: `THEMES`.
- Stamp drawing: `stamp()`. Photo flow: `handleFile()` and `render()`.
- Bump `CACHE` in `sw.js` when a change must reach every phone at once.

Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) before a larger change. History is in [CHANGELOG.md](CHANGELOG.md).

## Deploy

GitHub Pages serves the repository root. Every push to `main` is a release.

## Credits

Interface style adapted from the Yahaan place-camera study. Maps and addresses by OpenStreetMap contributors. Weather by Open-Meteo.

## Licence

No licence file yet, so all rights are reserved by default. Copyright Dr. Yatendra Kaushik.
