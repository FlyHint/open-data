# Aggregated flight fare statistics, 131 routes

**Snapshot of 21 December 2026.** What one-way economy flights typically cost on 131 routes, in euros per adult. Live and newer
numbers, with a calendar and a check of your own price, are on each route's page (column `page`), for example
[Berlin → Stockholm](https://flyhint.app/en/routes/ber-sto/).

| File | One row is | Numbers |
|---|---|---|
| [route-fares.csv](route-fares.csv) | a route | typical range over all observed fares: `p25_eur`, `median_eur`, `p75_eur`; `fares` observed on `departure_days` |
| [route-month-fares.csv](route-month-fares.csv) | a route and a month of departure | median and 25th–75th percentile of the lowest fare of each departure day; `departure_days` counted; months with at least 15 days |

- `route` — IATA city codes, origin-destination. `departure_month` — YYYY-MM. Amounts are rounded to whole euros.
- `route-fares.csv` uses the weighted percentiles shown on the site as "Recent fares on this route" (newer observations weigh
  more). `route-month-fares.csv` is the unweighted level behind "When is it cheapest to fly". The two are not meant to add up.
- Fares are cached results of searches made by Aviasales users, collected since 6 December 2026. They are not live quotes and not
  a sample of all tickets sold. Baggage is not included in the comparison.
- Routes are those with an open page on the site, not a ranking of the most popular routes in the world.

## Credit and license

*Prices by Aviasales (Travelpayouts Data API); statistics by [FlyHint](https://flyhint.app).*

The files are under [CC BY 4.0](../LICENSE): share and adapt them with this credit and a link to https://flyhint.app. The license
covers only these files with FlyHint's calculated statistics. It gives no rights to the Aviasales Data API or its raw data.
