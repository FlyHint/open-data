# FlyHint open data

Methodology and reference examples of [FlyHint](https://flyhint.app) — a free, independent check of a flight price before you
book: where a fare sits among comparable fares, cheaper options that fit your trip, and the observed price history of a flight.

- [METHODOLOGY.md](METHODOLOGY.md) — how every number on the site is calculated, when FlyHint refuses to rate a price, and what
  the source can and can't tell.
- [data/](data/) — typical flight prices on 131 routes, by route and by month of departure (CSV, snapshot of 21 December 2026).
- [examples/](examples/) — control examples (synthetic numbers) that the site's code must pass, in Python and TypeScript.
- [CHANGELOG.md](CHANGELOG.md) — every change of a formula, threshold, rule or source, dated.

Prices on FlyHint are **by Aviasales** (Travelpayouts Data API): cached results of real user searches, not live quotes.
The tables in [data/](data/) are statistics calculated by FlyHint, published with the consent of Travelpayouts. There are no single
fares, no raw data and no access to the API here.

## Cite

FlyHint (2026). *FlyHint methodology* (fare-cohort-v1). https://flyhint.app/en/methodology/ — see [CITATION.cff](CITATION.cff).

## License

Text, examples and tables of statistics: [Creative Commons Attribution 4.0 International](LICENSE) — reuse freely with a credit to FlyHint and a
link to https://flyhint.app. For the tables, credit: *Prices by Aviasales (Travelpayouts
Data API); statistics by FlyHint*. The license does not cover the Aviasales Data API itself.
