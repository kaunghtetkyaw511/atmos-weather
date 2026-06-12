# Atmos Weather

A responsive real-time weather dashboard built with HTML, CSS, and vanilla JavaScript. Atmos uses Open-Meteo's public APIs, so it runs on GitHub Pages without a backend or API key.

![Atmos Weather desktop preview](screenshots/atmos-desktop.png)

## Live demo

[Open Atmos Weather](https://kaunghtetkyaw511.github.io/atmos-weather/)

## Features

- Live current conditions and seven-day forecast
- City search with geocoding suggestions
- Twelve-hour weather timeline
- Celsius and Fahrenheit switching
- Saved cities with localStorage persistence
- Browser geolocation support
- Loading, empty, and network error states
- Responsive desktop, tablet, and mobile layouts

## Run locally

```bash
python3 -m http.server 4195
```

Then open `http://localhost:4195`.

## APIs

- [Open-Meteo Weather Forecast API](https://open-meteo.com/en/docs)
- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api)

No API key is required.
