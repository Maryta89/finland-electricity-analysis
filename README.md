# Electricity Price and Consumption in Finland (Dec 2025 – Nov 2026)         

Exploring how temperature, time of day and weekends relate to
electricity price and consumption.     

**Tools:** Python, pandas, SQL (SQLite), matplotlib   

## Price    

![Price by month](01_price_by_month.png)
February was the most expensive month and July the cheapest.

![Price by hour and season](02_price_by_hour_season.png)
Winter prices peaked around 09:00; summer prices peaked around 20:00.

![Weekday and weekend price](03_price_weekday_weekend.png)
The weekday morning peak almost disappeared on weekends.

## Consumption

![Weekday and weekend consumption](04_consumption_weekday_weekend.png)
The largest weekday–weekend gap was in the morning.

![Consumption and temperature](05_consumption_temperature.png)
Colder months had higher consumption.

![Actual vs expected](06_actual_vs_expected.png)
After adjusting for temperature and weekends, July showed no clear drop.

![Tourism](07_tourism.png)
Foreign overnight stays correlated with unexplained consumption (about 0.65),
but this is unlikely to be causal. Data is available up to October 2026.

## Key findings
- Price and temperature were negatively correlated (about -0.46; -0.17 without Jan–Feb).
- Temperature and weekends explained about 91% of daily consumption variation (in-sample).

## Data sources
Elering (prices), Finnish Meteorological Institute (temperature),
Fingrid (consumption), Statistics Finland (accommodation).

## How to run
Run `01_data.ipynb` from top to bottom. A free Fingrid API key is required.

## Limitations
One year of data; simple three-city temperature average; wind, hydro,
nuclear outages and imports not analysed; 2026 tourism data is preliminary.
