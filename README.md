# Token Radar

A token launch radar for the make.fun bounty
[Build the best token launch radar](https://make.fun/bounty/token-radar-01)
(`token-radar-01`). It reads a sealed DefiLlama snapshot, ranks the
protocols that record no token by what their launch would be worth, and
hands in a web dashboard with a board, a detail view for every protocol,
and a farm plan for each one.

## The model (radar-2)

Implied value follows only from the snapshot's own figures, the same
function for every protocol, no name ever special-cased:

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.60)
  x (0.55 + min(age_days, 1095) / 1095 x 0.45)
  x (1 + min(chains - 1, 5) x 0.04) )
```

TVL is the protocol's size, seven-day growth is its momentum, age is how
long it has run with no token, and breadth is how many chains it runs on.
A protocol "records no token" when the snapshot carries no market cap, no
CoinGecko id and no symbol for it — a statement about the record, never
proof that no token exists. Implied value is a model, not a promise, and
never a prediction that a token will launch.

The board covers the whole 40-protocol watchlist (the floor, never the
ceiling) plus the 138 strongest pre-token protocols below the floor, by
TVL — 178 rows in all. The early radar applies the watchlist's own
exclusions (no exchanges, no bridges, no liquid-staking or restaking
products, no versioned pools), so wrapped products of tokens that already
trade are never ranked as launches of their own. Protocols whose token
already trades are set aside in a live view with their market caps, which
are facts, not a model.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input token-radar-01-kit/input/snapshot.json
```

Node 22.18 or later, standard library only, no install. The program
writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` to the output directory. It is deterministic: two runs on
the same snapshot write the same bytes.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the outputs.
- `lib/model.ts` — the radar-2 model, the farm plans, the board checks.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the
  kit unchanged.
- `dashboard/` — the static page (index.html, app.css, app.js). No network:
  it renders only from `data.js`.
- `screenshots/` — three renders of the dashboard: the board, a protocol's
  detail view, and a filtered view.
