# Financial Data SQL Guidebook

## Summary
Developed a collection of SQL examples using historical stock price data to demonstrate relational querying, time-series calculations, joins, aggregations, and window functions.

## Query examples
| File | Purpose |
|---|---|
| `load_prices.sql` | Load price records |
| `check_prices_num_rows.sql` | Validate record counts |
| `apple_rows_by_date.sql` | Retrieve chronological Apple records |
| `monthly_avg_close.sql` | Aggregate monthly closing prices and filter by trading-day count |
| `daily_returns.sql` | Calculate daily returns |
| `moving_avg.sql` | Compute a rolling 20-day average |
| `top_10_volume.sql` | Rank high-volume trading days per symbol |
| `aapl_up_tsla_down.sql` | Compare Apple and Tesla movements using joins |

The project also explores outer joins and unions for combining financial records.

## Concepts
DDL and data loading, SELECT, WHERE, GROUP BY, HAVING, ORDER BY, ranking, rolling windows, joins, and common table expressions.

## Usage
Initialize the price table and load the source data before executing the analytical SQL files. The examples are designed for learning SQL, not providing investment recommendations.
