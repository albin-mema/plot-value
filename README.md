# What a plot on the Golem coast is worth

An interactive calculator for one 1,000 m² plot near Golem, Albania: what a builder's
offer is actually worth, and what to counter with.

**Live:** https://albin-mema.github.io/plot-value/

## What it does

- Converts any offer — cash, a percentage of the building, or square metres of flats — into
  one number: today's value.
- Prices the building at any permitted height (2.41–6.07), footprint (30–70%), flat quality
  (±20%) and handover year.
- Shows four benchmarks on one scale: the land price, the offer, the 30% norm, and a 40% ask.
- Solves backwards: pick a target and see which share × height combinations reach it.
- Ranks the uncertainty (P10–P90 tornado) and slices the value by any two variables.

## Method

Value = share × height × land × flat price, less 3% agent, 15% tax over a €155,000 basis,
discounted 5% a year with no price growth. Flat price defaults to the Kryemëdhenj median
(€1,300/m², 354 listings, October 2026). Heights are the four council decisions on this
street. Unit spread ±20%.

Every figure is an asking price or an estimate; Albania publishes no register of sale prices.
Nothing here is a forecast — the permit is not granted.

## Files

- `index.html` — the calculator, single file, no dependencies, works offline.
- `golem-plot.pdf` — two-page print version.

Built by hand in HTML/SVG: no chart library, no build step.
