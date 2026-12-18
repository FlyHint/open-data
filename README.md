# FlyHint open data

Methodology and reference examples of [FlyHint](https://flyhint.app) — a free, independent check of a flight price before you
book: where a fare sits among comparable fares, cheaper options that fit your trip, and the observed price history of a flight.

- [METHODOLOGY.md](METHODOLOGY.md) — how every number on the site is calculated, when FlyHint refuses to rate a price, and what
  the source can and can't tell.
- [examples/](examples/) — control examples (synthetic numbers) that the site's code must pass, in Python and TypeScript.
- [CHANGELOG.md](CHANGELOG.md) — every change of a formula, threshold, rule or source, dated.

Prices on FlyHint are **by Aviasales** (Travelpayouts Data API): cached results of real user searches, not live quotes.
This repository contains **no Aviasales prices**. Tables of aggregated statistics will be added only with the provider's
consent.

## Cite

FlyHint (2026). *FlyHint methodology* (fare-cohort-v1). https://flyhint.app/en/methodology/ — see [CITATION.cff](CITATION.cff).

## License

Text and examples: [Creative Commons Attribution 4.0 International](LICENSE) — reuse freely with a credit to FlyHint and a
link to https://flyhint.app.
