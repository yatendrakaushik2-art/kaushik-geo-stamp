# Kaushik Geo-Stamp

Photo geo-stamp web app by Dr. Yatendra Kaushik. It stamps a photo with a map, time, date, latitude, longitude, address and more.

**Open and install:** https://yatendrakaushik2-art.github.io/kaushik-geo-stamp/

On Android Chrome: open the link, tap the menu (three dots), then "Add to Home screen" / "Install app".

## How it works
- Camera screen: tap the frame or the round button for a full quality camera photo, or pick one from the gallery
- Stamped photo: Share or Save
- Stamp details: switch each item on or off (time, date, address, coordinates, map, name, note, QR, temperature, heading, altitude, accuracy, plus code), edit the name, address and note, pick the stamp colour. Choices are remembered on the phone.
- Map: Google Static Maps at full 1024 px (512 x scale 2), drawn straight onto the stamp so roads and labels stay sharp; OpenStreetMap tiles are the fallback when Google does not answer
- Interface style adapted from the Yahaan place-camera study

## Stamp design (retro, since 30 Nov 2026)
The stamp is drawn on a canvas by `stamp()` in `index.html` as an aged paper card below the photo. The photo itself is never covered or recoloured.

| Part | How it is drawn |
|---|---|
| Card | `paper()`: paper colour, faint stains, repeated grain tile (`grain()`), browned edges. `ticket()` draws the double frame with scooped corners |
| Map | A perforated postage stamp (`perf()`), tilted 2.2 degrees, with a north point, 100 m scale, red ink spot and view cone. A postmark with the date sits over its corner (`arcText()` bends the lettering) |
| Map colours | With a Google key: Static Maps with Google's "Retro" style (`RETRO_STYLE`), road edges darkened. If Google rejects the styled request, the plain Google map is used. Plain Google and OpenStreetMap maps are toned sepia once by `retroMap()` |
| Name | Yatra One (railway signboard lettering, Hindi and English), top right over a thick and thin rule |
| Time | Abril Fatface, with AM/PM as a small tilted rubber stamp |
| Date, coordinates, address, labels | Special Elite (typewriter). Coordinates use straight marks (`dms()`) because the font has no prime signs |
| Note | Kalam handwriting in blue ink on a dotted line across the top of the card |
| Readings | Ledger row under a double rule, dotted dividers |
| QR | Ink on paper, same link and REF code as before |

Three papers can be picked under "Paper and ink" (`THEMES`): old paper with sepia ink, kraft paper with dark ink, airmail paper with blue ink. The keys (`swarn`, `kesar`, `neel`) are unchanged, so saved settings and backups keep working.

Layout is measured in stamp units (`u`), so the card grows and shrinks with what is switched on. `stamp(..., measure=true)` returns only the card height; `render()` uses it to size the canvas before drawing.

After any change to `index.html`, raise the cache name in `sw.js` (now `geo-stamp-v16`) so installed phones pick it up.

## Files
- `index.html` : the app (single file) plus the install hooks
- `manifest.webmanifest`, `sw.js`, `icons/` : what makes it installable
- `source/index.original.html` : untouched copy of the file from Google Drive
