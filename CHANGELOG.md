# Changelog

Every change of a formula, threshold, rule or data source used on https://flyhint.app. Dates in UTC.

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
