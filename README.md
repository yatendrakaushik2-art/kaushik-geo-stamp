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

## Stamp design (clean, since 2 Dec 2026)
The stamp is drawn on a canvas by `stamp()` in `index.html` as a plain card below the photo. The photo itself is never covered or recoloured. The fonts were kept from the retro version; the paper texture, postage-stamp map, postmark and tilted rubber stamps were removed so the stamp reads as professional.

| Part | How it is drawn |
|---|---|
| Card | One flat colour, a thin rule where it meets the photo and a short accent bar at top left |
| Map | Straight rounded square with Google's normal colours, a red drop pin on the exact spot, a soft blue view cone for the heading, 100 m scale bar, north point, "Map data © Google" credit below. OpenStreetMap tiles are the fallback |
| Name line | Above the time: name in Yatra One on the left (default "Dr. Yatendra Kaushik"), WhatsApp logo + `HANDLE` (@The_Quiet_Stethoscope) in Special Elite on the right, one thin rule under both. The handle has its own on/off switch (`wa`). Since 10 Dec 2026 |
| Time | Abril Fatface, AM/PM in the accent colour beside it |
| Date, coordinates, address, labels | Special Elite (typewriter). Coordinates use straight marks (`dms()`) because the font has no prime signs |
| Note | Special Elite, same typewriter as the coordinates (Kalam dropped 10 Dec 2026), with a thin line under it |
| Readings | One row under a thin rule, thin dividers |
| QR | Always dark on white (readable on every theme), same link and REF code as before. A green tick sits before the REF code only when the spot came from a live GPS fix (`S.acc` set); photos placed from EXIF GPS or without a fix get no tick. The tick is not a tamper check on the pixels |

Three colours can be picked under "Stamp colour" (`THEMES`): white card with charcoal ink, ivory card with brown ink, dark card with white ink. The keys (`swarn`, `kesar`, `neel`) are unchanged, so saved settings and backups keep working.

Layout is measured in stamp units (`u`), so the card grows and shrinks with what is switched on. `stamp(..., measure=true)` returns only the card height; `render()` uses it to size the canvas before drawing.

**Deploy:** GitHub Pages serves the `gh-pages` branch, not `main`. After merging to `main`, push the same commit to `gh-pages` (`git push origin main:gh-pages`) or the live app will not change.

After any change to `index.html`, raise the cache name in `sw.js` (now `geo-stamp-v19`) so installed phones pick it up.

## Files
- `index.html` : the app (single file) plus the install hooks
- `manifest.webmanifest`, `sw.js`, `icons/` : what makes it installable
- `source/index.original.html` : untouched copy of the file from Google Drive
