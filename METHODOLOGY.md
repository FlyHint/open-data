# FlyHint methodology

How every number on [flyhint.app](https://flyhint.app) is produced. Method version `fare-cohort-v1`, policy
`policy-2026-12-09`. This file changes in the same work as the code it describes; see [CHANGELOG.md](CHANGELOG.md).

## 1. Source

- **Prices by Aviasales** — Travelpayouts Data API, market `pl`, currency EUR. These are **cached results of searches that
  Aviasales users made**, not live quotes. A fare may no longer be bookable; the seller's price can differ.
- FlyHint collects on a fixed schedule (nightly and hourly) within the provider's rate limits and keeps the history.
  Own collection started on 6 December 2026.
- Two kinds of observations, kept apart everywhere:
  - **Calendar fares** (`get_latest_prices`, `month-matrix`): the lowest fare found for a route and departure day, with the
    time users found it (`found_at`), cabin class and number of stops.
  - **Flight listings** (`prices_for_dates`): a concrete flight (airline, number, airports, departure time) with a price.
    The source gives **no "found at" time, no cabin and no baggage** for them — FlyHint shows the time it **last received**
    the listing ("last returned by the provider") and never claims cabin or baggage.

## 2. What each block shows

| Block | Meaning |
|---|---|
| **Calendar fare** (route page, a chosen day) | Lowest calendar fare for that day, route, trip type and cabin — direct or with stops; "found by Aviasales users N h ago" is the source's own time. It is not the price of any listed flight. |
| **Direct only** | Only flight listings with zero stops, returned in the last 48 h; the time shown belongs to the same listing as the price. |
| **Flights and how their prices moved** | Flight listings, sorted by the price shown. Recent (returned ≤ 48 h ago) are listed; 2–7 days old are folded as history; older ones appear only on the flight's own page. Listings that may be the same seat under two codes of one airline group (e.g. FR/RR) are marked "possible duplicate listing" and keep separate prices. Connections are shown by their first leg only and get no single-flight history. |
| **Business / other cabins** | Calendar fares of that cabin only. Flight listings (cabin unknown) are not shown. |
| **Recent fares on this route** | Weighted 25th / 50th / 75th percentiles of calendar fares of the route (any booking window). Context, not a verdict. |
| **Questions about this route** (since 2026-12-20) | Typical price: the same weighted 25th / 50th / 75th percentiles. Cheapest month to fly: median of the lowest one-way economy fare of each future departure day seen, months with ≥ 15 such days; a month is named only if the gap between the cheapest and the priciest is ≥ 10% and ≥ €5. Cheapest weekday to fly: each day's fare ÷ the median of its own month, then the median by weekday (≥ 12 days each); a weekday is named only if the gap is ≥ 10% and the order holds in both odd and even weeks (gap ≥ 5% in each) — otherwise "no clear cheapest day". Nonstop flight time: 5th–95th percentile of the durations of direct listings (≥ 5). About the day of flying, not the day of booking. Example: https://flyhint.app/en/routes/ist-bak/ |
| **Explore** (https://flyhint.app/en/deals/) | For the chosen period: first "Below recent prices" (rules of §3, best day of each destination inside the period), then the 12 cheapest destinations of the period by the lowest one-way economy calendar fare, not compared with usual prices. |
| **Easter and February fares** (https://flyhint.app/en/deals/) | Lowest one-way economy calendar fare per route inside the period; routes with fares on ≥ 5 days of it, shown only if ≥ 8 routes qualify; cheapest 10, with the date and the age of the fare. |

## 3. Comparison group (cohort) and the verdict

1. **Observations**: daily minimum calendar fare per route, trip type, cabin, stay, departure day and observation day, last
   120 days. Fares below **30% of the route's median** are flagged "verify" and excluded from comparisons.
2. **Weight** of an observation: `w = exp(−ln2 · age_days / 90)` (half-life 90 days). Effective size `n_eff = (Σw)² / Σw²`.
3. **Tiers** (best eligible first): A = same route + booking-window bucket + departure month; B = same route + booking window;
   C = same route, any window (context only, never a verdict). Booking-window buckets (days before departure):
   0–3, 4–7, 8–14, 15–30, 31–60, 61–90, 91–180, 181+.
4. **No self-comparison**: observations of the departure day being rated are removed from its group, and the gates are
   re-checked after removal.
5. **Gates**: Beta level ("recent observations") needs `n_eff ≥ 30` and ≥ 10 departure days; the full level needs
   `n_eff ≥ 60`, ≥ 20 departure days and ≥ 28 days of FlyHint's own collection. Below the Beta gate: "too few comparable fares".
6. **Percentiles**: weighted empirical quantiles — the lowest value where cumulative weight reaches `q` of the total;
   percentile of a price = `100 · (W(<P) + 0.5 · W(=P)) / W`.
7. **Verdict** (one rule, same in Python and TypeScript, golden vectors in [examples/golden_stats.json](examples/golden_stats.json)):
   - **Below the range** — price < Q25 **and** ≥ 10% **and** ≥ €15 under the median;
   - **Above the range** — price > Q75 **and** ≥ 10% **and** ≥ €15 over the median;
   - otherwise **within the range**.
   - **"Not recommended"** (red) only in Fare Check, only with comparable conditions **and** a cheaper option that fits the
     user's own rules.
8. **Deals (Explore)**: a calendar fare below its own route's comparable Q25 by ≥ 10% and ≥ €15, same day excluded; ranked by
   how unusual it is, never by commission.

## 4. Fare Check (a price the user found)

- The user's price is converted to **one adult without checked bags** when possible (party total ÷ adults; a known bag cost
  is subtracted). Children or an unknown bag cost → no per-adult comparison.
- **What is compared** is shown: matched (route, dates, trip type, cabin, adults), unknown, and not in our data.
- **Abstains** (no rating) when: the route is not tracked; too few comparable fares; premium economy / first / child fares;
  return stays other than ~1 or ~2 weeks; **a direct fare against a group that mixes direct and connecting flights** (a limit
  of our data — the user is not asked to "fix" anything). Unknown stops or baggage → a rough comparison without a rating.
- **Alternatives**: another day inside the user's flexibility, another airport only if allowed, a cheaper flight the same day —
  each at least €15 per adult cheaper. Each shows a **break-even**: the extra cost (bags, transfer, seats, a night) at which the
  user's own fare becomes the better deal. Baggage of alternatives is unknown, so that limit is conditional.
- From a flight page the check keeps the **exact departure** and first compares the user's price with that departure's own
  observed prices (never with other dates).
- The seller link says before the click which conditions it can't carry (direct only, baggage, children).

## 5. One departure and its history

- A **departure** = airline + flight number + airports + date + local departure time. When the source shows two departure
  times for one flight and date, FlyHint can't tell two flights from a re-timed one: the user chooses, nothing is opened
  silently, and saved flights keep the departure time.
- **History** records are the moments the provider returned a new price (repeats of the same price are folded). FlyHint shows
  separately: records, different amounts (whole euros), changes between neighbouring records, days with records, and the
  period. No line is drawn between records as if the price were known in between.

## 6. Forecasts

Since 2026-12-20 the **last-week forecast is published as an experimental estimate** — on route pages (section
"Will prices drop before departure?") and on the page of each covered departure. Scope: the fixed panel of direct flights
with hourly checks; only departures returned in ≥ 23 of the last 24 checks, leaving 1–7 days later. Question: will a fare
≤ p0 − max(€5, 10% p0) be seen in the Aviasales cache before departure (p0 = last panel price at forecast time). The
probability comes from the fixed candidate rule `L7M2` (version `l7m2-2026-12-19`, fixed before any outcome): base = share
of drops among checked panel departures with the same days left, smoothed towards a prior of 0.2; × 1.6 when the price
now is at least the drop margin above its own 72-hour low, × 0.4 when it is at its 72-hour low; kept within 2–95%. It is
shown as a word plus an approximate percentage: *likely* (≥ 50%),
*possible* (25–49%), *unlikely* (< 25%). The label reads "Experimental estimate — accuracy is being checked"; it is a hint,
not advice to wait or to buy.

Every forecast is written down before its outcome is known and checked when the flight departs (half-day slots; a slot
without observation makes the outcome "unknown", never "no drop"). The label changes from "experimental" to "tested" only
after ≥ 500 finished departures with known outcome, ≥ 100 of each outcome, two later hold-out periods and a better Brier
score than a simple baseline (past share by days left). Other questions — a drop of ≥ €10 within 7 days; a drop to
≤ p0 − max(€5, 10% p0) within 7 days — are still tested privately; longer windows (21, 60 days) follow as data accumulates.

## 7. Not done on purpose

No accounts, no e-mail alerts, no scraping, no paid data, no ranking by commission. Russia and Belarus are hidden from the site.
