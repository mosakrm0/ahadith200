# Ahadith Web App

A lightweight static web app that displays a curated set of 200 short hadith from Sahih al-Bukhari and Sahih Muslim.

The interface is Arabic-first (RTL) and optimized for mobile and desktop, with search, favorites, pagination, copy/share actions, and dark mode.

## Live Demo

- https://almo5tara.web.app/

## Overview

This project is a pure frontend app with no build step and no backend.

- `index.html`: UI, styling, and all app logic.
- `data.js`: Hadith dataset (`hadiths`) used by the app.

## Features

- Arabic RTL interface with readable typography.
- Search by hadith text, narrator, or source.
- Pagination (20 hadith per page).
- Favorites system using `localStorage`.
- Filter to show favorites only.
- Copy hadith text to clipboard.
- Native share support (with clipboard fallback).
- Light/dark theme toggle with saved preference.
- Smooth transitions, toast messages, and scroll-to-top button.

## Data Format

The app expects `data.js` to define a global array named `hadiths`.

Each item should look like:

```js
{
  id: 1,
  narrator: "...",
  text: "...",
  source: "رواه البخاري ومسلم"
}
```

Notes:

- Keep `id` unique.
- Keep `id` sequential if possible (used in badge display and actions).
- Preserve valid JavaScript syntax in `data.js`.

## Persistence

The app stores user preferences in browser `localStorage`:

- `hadith_favs`: favorite hadith IDs.
- `hadith_theme`: selected theme (`light` or `dark`).

Clearing browser site data will reset these.

## Customization

- Change page size via `PER_PAGE` in `index.html`.
- Adjust search delay via `SEARCH_DEBOUNCE_MS` in `index.html`.
- Update colors/fonts via CSS variables in the `:root` and `.dark` sections.
- Replace or expand the dataset in `data.js`.

## Browser Support

Designed for modern browsers that support:

- `localStorage`
- `navigator.clipboard`
- `navigator.share` (optional; app falls back to clipboard)

