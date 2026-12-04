# truck-planner

## What it does
Pick a city and a number of days, and see the forecast for my truck in that city.

## What each input changes
- **City**: sets `latitude` and `longitude` in the request
- **Days**: sets `forecast_days` (1 to 16). More days = more rows.

## API
Open-Meteo forecast: https://open-meteo.com/en/docs

https://api.open-meteo.com/v1/forecast?latitude=30.27&longitude=-97.74&daily=temperature_2m_max,precipitation_probability_max&temperature_unit=fahrenheit&timezone=auto&forecast_days=3

## Live site
https://aprilburris.github.io/truck-planner/