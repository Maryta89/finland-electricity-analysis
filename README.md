# Electricity Price and Consumption in Finland (Dec 2025 – Nov 2026)

## Overview  
This project explores how temperature, season, time of day and weekends    
relate to electricity price and consumption in Finland, using one year
of open data. Prices are wholesale day-ahead prices in EUR/MWh.    

## Questions
1. Which months were the most and least expensive?
2. Is colder weather linked to higher prices?   
3. Which hours are the most expensive?
4. Are weekends cheaper?
5. How does consumption differ on weekends?
6. How does consumption change through the year?    
7. How much do temperature and weekends explain?
8. Did consumption drop during the July holidays?
9. Does foreign tourism affect consumption?

## Key findings
- February was the most expensive month, July the cheapest.
- Colder hours tended to be more expensive, mainly driven by January and February.
- The weekday morning price peak almost disappeared on weekends.
- Temperature and weekends explained about 91% of daily consumption variation.
- No clear consumption drop appeared in July.

## Answers

### 1. Which months were the most and least expensive?
February was the most expensive (137.2), followed by January (117.3).
July was the cheapest (15.4).

![Price by month](01_price_by_month.png)

### 2. Is colder weather linked to higher prices?
Yes, moderately: the correlation was about -0.46.
Without January and February it drops to -0.17.

| City | Correlation with price |
|---|---|
| Helsinki | -0.453 |
| Tampere | -0.461 |
| Oulu | -0.469 |

### 3. Which hours are the most expensive?
Winter: highest at 09:00 (123.4), lowest at 03:00 (61.0).
Summer: highest at 20:00 (52.3), lowest at 03:00 (23.8).

![Price by hour](02_price_by_hour_season.png)

### 4. Are weekends cheaper?
Yes. At 09:00 the average was 91.1 on weekdays and 38.0 on weekends.

![Weekend price](03_price_weekday_weekend.png)

### 5. How does consumption differ on weekends?
The largest gap was in the morning. At 07:00, weekday consumption
was about 9% higher (10,324 vs 9,459 MWh per hour).

![Weekend consumption](04_consumption_weekday_weekend.png)

### 6. How does consumption change through the year?
It was highest in February (13,032 MWh per hour) and lowest in June (8,285).

![Consumption and temperature](05_consumption_temperature.png)

### 7. How much do temperature and weekends explain?
About 91% of the variation in daily consumption
(linear regression, evaluated on the same data it was fitted on).

### 8. Did consumption drop during the July holidays?
No clear drop: July was 1.2% above the model's expectation.

![Actual vs expected](06_actual_vs_expected.png)

### 9. Does foreign tourism affect consumption?
This data cannot show that. The correlation with unexplained consumption
was about 0.65 (11 months), but visitor numbers are too small to plausibly
explain differences of this size.

![Tourism](07_tourism.png)

## Data processing
- 15-minute prices were averaged to hourly values.
- Temperature is the average of Helsinki, Tampere and Oulu.
- Short temperature gaps (up to 3 hours) were interpolated.
- Time-of-day and monthly analyses use Finnish local time.
- Data was joined and aggregated with SQL (SQLite).

## Tools
Python, pandas, NumPy, SQL (SQLite), matplotlib

## Data sources
- Prices: Elering
- Temperature: Finnish Meteorological Institute
- Consumption: Fingrid (dataset 124)
- Accommodation: Statistics Finland (table 11iz)

## How to run
1. Get a free API key from Fingrid Open Data.
2. Run `01_data.ipynb` from top to bottom.
3. Enter the key when asked. It is not saved in the notebook.

## Limitations
- One year of data only.
- The temperature average is not weighted by population.
- Wind, hydro, nuclear outages and electricity imports were not analysed.
- Tourism data for 2026 is preliminary and ends in October.
