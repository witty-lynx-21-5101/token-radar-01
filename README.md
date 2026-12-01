# Token Radar — radar-2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)

A token launch radar for make.fun's `token-radar-01` bounty: it reads a frozen DefiLlama
protocol snapshot, ranks every pre-token protocol by an implied value, and hands in a dashboard
a reader can use — a board, a detail view per protocol, filters, and a farm plan for each row.

## The model

Implied value is a peer-comparable valuation, computed only from the snapshot's own figures:

```
implied = round( tvl_usd x peer_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

`peer_multiple` is the median market-cap-to-TVL ratio of the live-token protocols in the same
category (four or more of them; fewer, and the global median), clamped to 0.05–1.5. A lending
protocol is priced off lending protocols that already trade, a DEX off DEXes that already
trade. No protocol name is special-cased: the same function scores every row.

The board covers the snapshot's 40-protocol watchlist and every rankable pre-token protocol
below its floor (226 rows), with the 24 largest live-token protocols set aside at their market
values. Each row carries a six-step farm plan derived from its category, chains, TVL and age,
with the capital, the gas cost and the time each step takes.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Node 22, standard library only. It writes `board.json`, `data.js`, `dashboard/`,
`screenshots/` and `dossier.json` to the output directory, and runs twice to the same bytes.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, scores the board, writes the output.
- `lib/model.ts` — the radar-2 model, the farm plans and the snapshot parsing.
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored from the kit).
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`. No network.
- `screenshots/` — the board, a detail view and a filtered view, 1440x900 each.
