# Electricity Price and Consumption in Finland (Dec 2025 – Nov 2026)

Exploring how temperature, time of day and weekends relate to
electricity price and consumption.

**Tools:** Python, pandas, SQL (SQLite), matplotlib

![Price by month](images/01_price_by_month.png)
![Consumption and temperature](images/05_consumption_temperature.png)

## Key findings
- Price and temperature were negatively correlated (about -0.46; -0.17 without Jan–Feb).
- The weekday price peak around 09:00 almost disappeared on weekends.
- Temperature and weekends explained about 91% of daily consumption variation (in-sample).
- No clear drop in monthly consumption during July after adjusting for temperature and weekends.

## Data sources
Elering (prices), Finnish Meteorological Institute (temperature),
Fingrid (consumption), Statistics Finland (accommodation).

## How to run
Run `01_data.ipynb` from top to bottom. A free Fingrid API key is required.

## Limitations
One year of data; simple three-city temperature average; wind, hydro,
nuclear outages and imports not analysed; 2026 tourism data is preliminary.
