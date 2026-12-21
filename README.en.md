[Русский](README.md) · **English**

# 🚗 Russian Car Market Analysis Based on 2023 Listings (Kaggle)

This educational data analysis project uses a Kaggle dataset of car listings. After validating and cleaning the source data, the project examines which cars were listed, how prices relate to vehicle characteristics, and how the market varies by region.

The project uses Python 3.14.6. Most data processing is done in SQL with DuckDB.

## Power BI Dashboard

[Power BI project file](dashboard/Market.pbix)

![Market overview](reports/01_market_overview.jpg)

![Price and vehicle age](reports/02_price_and_age.jpg)

![Geographic distribution of listings](reports/03_geography.jpg)

![Regional prices](reports/04_regional_prices.jpg)

## Data

The main source is `all_regions.csv`, a file containing 2023 car listings from a [Kaggle dataset](https://www.kaggle.com/datasets/ekibee/car-sales-information).

| Metric | Value |
| --- | --- |
| Source CSV size | About 2 GB |
| Rows | 1,294,757 |
| Columns | 18 |
| Unique listing URLs | 950,457 |
| Listing publication dates | March 27 to June 21, 2023 |
| Data collection dates | May 1 to June 21, 2023 |

The dataset includes make and model, body type, color, fuel type, transmission, year of manufacture, mileage, engine power, price, engine specifications, location, listing description, and publication and collection dates. Prices are in Russian rubles.

A [directory of Russian cities](data/city.csv) supports the regional analysis.
[2023 population figures for Russian regions](data/region_population_2023.csv) are used to estimate listing density.
[Rosstat population estimates](https://rosstat.gov.ru/storage/mediabank/OkrPopul_Comp_2023_Site.xlsx)

The source CSV and intermediate Parquet files are stored locally.

## Data Quality

| Metric | Result |
| --- | --- |
| Exact duplicate rows across all 18 columns | 0 |
| Listing URLs with multiple observations | 213,669 |
| Rows beyond one per listing URL | 344,300 (26.59% of all rows) |
| Rows with a missing year of manufacture | 570,113 (44.03% of all rows) |
| Minimum and maximum price | RUB 270 and RUB 150,000,000 |
| Years of manufacture | 1936–2023 |

## Tools

| Tool | Purpose |
| --- | --- |
| Python, Jupyter Notebook | Writing and running notebook cells |
| DuckDB, SQL | Reading CSV data, assigning data types, validating, and aggregating |
| pandas | Presenting results in tables |
| Parquet | Storing typed data in a compressed format |
