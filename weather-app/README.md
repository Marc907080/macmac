# Clarity Weather ⛅

A beautiful, fast, installable weather app that works on every phone — one static page, no build step, no API key.

## Features

- **Current conditions** — temperature, condition, high/low, rain chance
- **Next 24 hours** — scrollable hourly strip with icons and precipitation probability
- **7-day forecast** — daily icons, precipitation chance, and min/max temperature range bars
- **Details grid** — feels like, humidity, wind (speed + direction + gusts), UV index, pressure, visibility, cloud cover, precipitation
- **Sun card** — animated sun position along the day arc, sunrise/sunset, daylight length
- **Dynamic themes** — background gradient and colors change with the weather and day/night
- **City search** — worldwide geocoding with recent locations saved on-device
- **Geolocation** — one tap to use your current location (reverse-geocoded to a city name)
- **°C / °F toggle** — metric and imperial units (detected from device locale)
- **Offline support** — service worker caches the app shell and the latest forecast; an offline banner appears when saved data is shown
- **Installable PWA** — add to home screen on iOS and Android, standalone display, safe-area aware

## Tech

- Single `index.html` (vanilla HTML/CSS/JS, zero dependencies)
- [Open-Meteo](https://open-meteo.com/) free forecast + geocoding APIs (no key required)
- [BigDataCloud](https://www.bigdatacloud.com/) free client reverse-geocoding
- Service worker (`sw.js`) + web app manifest (`manifest.webmanifest`)

## Run

Any static file server works:

```bash
cd weather-app
python3 -m http.server 8080
# open http://localhost:8080
```

Or deploy the folder as-is to GitHub Pages, Netlify, Vercel, or Cloudflare Pages.
