# Changelog

Every change of a formula, threshold, rule or data source used on https://flyhint.app. Dates in UTC.

## 2026-12-25
- Explore (https://flyhint.app/en/deals/): the best day of a destination is now chosen inside the selected period (before, it was
  chosen over all dates, so short periods looked empty); the 12 cheapest destinations of the period are always listed.

## 2026-12-21
- First open tables: [data/](data/) — typical one-way economy fares on 131 routes, by route and by month of departure
  (median, 25th–75th percentile, number of observations). Same rules as on the site; live numbers: https://flyhint.app/en/routes/ber-sto/
  and other route pages.

## 2026-12-20
- Route pages answer common questions (typical price, cheapest month and weekday to fly, nonstop flight time) and
  https://flyhint.app/en/deals/ lists Easter 2027 and February 2027 fares; rules and minimum data in METHODOLOGY §2.
- Last-week forecast (candidate `L7M2`) published as an **experimental estimate** before admission: route pages
  (https://flyhint.app/en/routes/) and departure pages; words *likely* / *possible* / *unlikely* (≥ 50% / 25–49% / < 25%)
  plus an approximate percentage; labelled "accuracy is being checked". Admission rules unchanged — after passing them the
  label becomes "tested".

## 2026-12-19
- Forecasts (private test, nothing published): a last-week question added — departures 1–7 days ahead, a drop to
  ≤ p0 − max(€5, 10% p0) before departure; baseline = past share by days left. It is the first candidate for the site;
  the same admission rules apply (≥ 500 finished departures with known outcome, ≥ 100 of each outcome, two later hold-out
  periods, better Brier score than the baseline).

## 2026-12-18 — first public version
- Methodology `fare-cohort-v1`, policy `policy-2026-12-09` (verdict gates, Q25/Q75 rule with ≥ 10% and ≥ €15, outlier
  floor 30% of the route median, recency half-life 90 days, no self-comparison).
- Flight listings: freshness ≤ 48 h (recent) / 2–7 days (history); time shown = time of the same listing as the price; no cabin
  or baggage claims; flight listings hidden on business-class pages.
- One departure = flight + date + local departure time; two times on one date → the user chooses.
- History statistics: records, different amounts, changes, days with records.
- Fare Check: no rating of a direct fare against a mixed direct/connecting group; break-even of each alternative; the exact
  departure kept from a flight page.
- Forecast questions tested privately; none published.
