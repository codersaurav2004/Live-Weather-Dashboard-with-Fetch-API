# Atmos — Weather Dashboard

**Live website:** `https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`  
Replace this placeholder with your published GitHub Pages URL.

Responsive weather dashboard using the free Open-Meteo Geocoding and Forecast APIs. No API key or build tools are required.

## Features
- City search using Open-Meteo Geocoding.
- Current temperature (°C), wind speed (km/h), and weather conditions.
- Five-day forecast with high/low temperatures and rain probability.
- Loading, city-not-found, and network/API error messages.
- Saves the latest five searched cities in localStorage as quick buttons.
- Responsive forecast cards.

## Run locally
Open `index.html` in a modern browser. An internet connection is required for live API requests.

## APIs
- Geocoding: https://geocoding-api.open-meteo.com/v1/search
- Forecast: https://api.open-meteo.com/v1/forecast
- Documentation: https://open-meteo.com/en/docs

## Publish with GitHub Pages
1. Create a **public** GitHub repository, e.g. `atmos-weather-dashboard`.
2. Upload `index.html`, `style.css`, `script.js`, `README.md` and the supplied starter reference files to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. When deployed, replace the placeholder URL at the top of this README with the live Pages URL.

## Test before submitting
- [ ] Search a valid city such as Surat, Tokyo or London.
- [ ] Search a misspelt city and check the friendly not-found message.
- [ ] Disconnect internet and check the network error message.
- [ ] Confirm temperature uses °C and wind speed uses km/h.
- [ ] Search six cities; only the latest five should remain.
- [ ] Refresh the page; recent city buttons should persist.
- [ ] Click a recent city button and confirm weather loads.
- [ ] Test at 360px width for no horizontal scrolling.
- [ ] Validate HTML at https://validator.w3.org/nu/.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `script.js` — API requests, rendering and local storage
- `weather_api_notes.md`, `sample_forecast_reply.json`, `sample_geocoding_reply.json` — supplied starter references
