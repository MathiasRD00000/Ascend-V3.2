# ASCEND 3.2

A calmer, clearer local-first personal workspace for daily routines, skincare notes, grooming, wardrobe planning, wellness, goals and progress.

## Run it

This version is fully static and has no backend or build step.

- Extract the ZIP file.
- Open `index.html` in a browser, or publish the folder to GitHub Pages.

## What changed in 3.2

- Reorganized navigation into clear groups: Daily Life, Personal Care, Style & Planning, and Your Space.
- Simplified the overview so it shows a small shortlist, a few useful stats and clear links instead of every section at once.
- Added a large image carousel that changes automatically every 4.8 seconds, with manual arrows and slide dots.
- Added a horizontal inspiration gallery that can be browsed by scrolling.
- Added a separate step-by-step Quick Guide.
- Added a Face & Skin Guide with selectable general-information topics such as blackheads, breakouts, dryness, sensitivity and jaw comfort. It does not upload or scan photos, rate appearance, diagnose skin conditions, or provide facial-reshaping plans.
- Added theme and reduced-motion preferences, plus responsive desktop and mobile navigation.

## Files

- `index.html` — app structure
- `styles.css` — visual system, responsive layouts, themes and animations
- `app.js` — navigation, interactions, local data, import/export and V3 migration

## Data and privacy

- App data is stored locally in the browser using `localStorage` under `ascend-progress-v1`.
- Existing ASCEND 3.1 data under that key is read and merged into the new version. The older Pulse training data key is also read for compatible legacy training information.
- Use Settings → Export backup to save a JSON copy. Import a backup from the same place.
- No account, analytics, external API, AI feature or server is included.
- Editorial photographs load from Unsplash, so an internet connection is needed to display them. The rest of the app works without the photos.

## Important note

The Face & Skin Guide offers general information only. It is not a medical or skincare diagnostic tool. For persistent or painful skin problems, strong irritation, or jaw pain, ask a trusted adult and a qualified healthcare professional for help.
