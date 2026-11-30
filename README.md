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

## Files
- `index.html` : the app (single file) plus the install hooks
- `manifest.webmanifest`, `sw.js`, `icons/` : what makes it installable
- `source/index.original.html` : untouched copy of the file from Google Drive
