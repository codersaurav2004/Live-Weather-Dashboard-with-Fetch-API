# Weather dashboard: API notes

No API key is needed for Open-Meteo. Two calls:

1. Find the city (geocoding):
   https://geocoding-api.open-meteo.com/v1/search?name=Pune&count=1
   Read data.results[0].latitude and .longitude. When nothing matches there is no results list, so check
   `if (!data.results || data.results.length === 0)` and show "City not found".
2. Get the weather for those coordinates:
   https://api.open-meteo.com/v1/forecast?latitude=18.52&longitude=73.86&current=temperature_2m,wind_speed_10m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=5

sample_geocoding_reply.json and sample_forecast_reply.json show the shape of the replies (the values are made up), so
you can build and style the page before calling the real API, and test it offline. Always check the documentation for
the current field names.

Weather codes (weather_code, WMO):
| Code | Meaning |
|---|---|
| 0 | Clear sky |
| 1, 2, 3 | Mainly clear, partly cloudy, overcast |
| 45, 48 | Fog |
| 51, 53, 55 | Drizzle: light, moderate, dense |
| 56, 57 | Freezing drizzle |
| 61, 63, 65 | Rain: slight, moderate, heavy |
| 66, 67 | Freezing rain |
| 71, 73, 75 | Snowfall: slight, moderate, heavy |
| 77 | Snow grains |
| 80, 81, 82 | Rain showers: slight, moderate, violent |
| 85, 86 | Snow showers |
| 95 | Thunderstorm |
| 96, 99 | Thunderstorm with hail |

Errors to handle
- City not found: no results (see above).
- No internet: fetch() itself throws (a TypeError): catch it and show "Check your connection and try again".
- Server error: check `response.ok` before reading the JSON.
- Show "Loading..." while waiting, and remove it in a finally block.
