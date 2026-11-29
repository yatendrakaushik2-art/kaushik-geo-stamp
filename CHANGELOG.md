# Changelog

Newest first. Dates are when the change reached `main`.

## Unreleased
- Repository documentation: full README, architecture notes and this changelog.

## 2026-11-29

### Added
- App source and install files (manifest, service worker, icons); the app installs from GitHub Pages.
- New interface with a switch for every item on the stamp, three presets and three accent colours.
- Optional Google Maps address and map picture, using the owner's own key kept on the phone.
- Saved addresses under the address field, one tap to reuse.
- Backup and restore of saved addresses, settings and key as one file.
- Credit line on the page.

### Changed
- The whole photo is kept: the stamp sits in its own band below it and no longer covers the picture.
- The app waits for GPS before stamping and fills the location in later if the fix is slow.
- The note resets for each photo.
- "Words on the stamp" sits directly under the preview.
- The current photo survives the app being minimised, and is cleared after 5 minutes away (was 12 hours).
- App screens stay upright; the stamp is larger on sideways photos.
- Address and note use a clean upright font (Inter) instead of italic serif.
- Fuller address from the free lookup.

### Fixed
- The address is never left empty when Google is slow or refuses the key.

### Removed
- Automatic Google Drive sync, added and removed the same day. The manual backup is an exact snapshot.
