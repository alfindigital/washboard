# Washboard

> Evidence before conviction.

Washboard is a screening board for DEX traders and researchers. It lists tokens whose trading looks out of proportion to the crowd reported behind it, using data from the CoinMarketCap DEX API. Built for the Build with CMC: API Hackathon 2026.

Not financial advice. A flag means "observed anomaly in this window". It is not a prediction and not an accusation.

There is no hosted demo yet. Run it locally (below); the board and three sample drill pages work without an API key.

## What it does

Two separate lenses over the same inputs (`ut24h` = CMC-reported unique traders, plus volume). They are not one score and not independent proof of each other.

- `TURNOVER_ANOMALY`: turnover that is out of proportion to the reported crowd.
- `EMPTY_ROOM` / `FADING_CROWD`: a pump with little or no crowd behind it.
- `INSUFFICIENT`: shown when the provider does not populate the data needed, instead of forcing a "no move" answer.

## Modes

- **Board (`/`)**: reads the committed snapshot in `data/universe/`. Zero CMC calls when rendering; the snapshot date and `sha256` are always shown.
- **Drill (`/drill/[id]`, `POST /api/drill`)**: an evidence card per token. **Live** if `CMC_API_KEY` is set (search, token, pools; up to 3 credits). **Replay** from committed fixtures otherwise. A `live` or `replay` badge is always shown.
- **Harvest (operator only)**: `node scripts/harvest-universe.mjs` and `node scripts/update-persistence.mjs` (need a key in `.env.local`).

Replayable drill pages (committed fixtures, no key needed):

- `/drill/Base:0xba3785f43d0b28080879cdbd9cf8d1759b0979f0` (FROG, EMPTY_ROOM)
- `/drill/Ethereum:0x4a220e6096b25eadb88358cb44068a3248254675` (QNT, FADING)
- `/drill/Base:0x822419392804df483fa504dcf79606857f2eded4` (67OHIO, INSUFFICIENT: provider did not populate `sts[]`)

## Run locally

Requires Node and pnpm (the repo uses `pnpm-lock.yaml`).

```bash
pnpm i
pnpm dev              # dev server on http://localhost:3000
pnpm test             # vitest
pnpm typecheck        # tsc --noEmit
pnpm build            # next build
pnpm evidence:verify  # sha256 of all committed evidence artifacts
```

Copy `.env.example` to `.env.local` for live mode. Variables: `CMC_API_KEY`, `TYPESAFE_API_KEYS` (optional second opinion), `WB_DAILY_CREDIT_BUDGET`, `WB_PER_IP_LIMIT`, `WB_GLOBAL_LIMIT`.

## Honesty notes

- `ut24h` is CMC-reported unique traders. Addresses are not entities, and the number can be farmed.
- The universe is the result of a set of `/v1/dex/search` queries (query-bounded), not the whole market.
- Tokens whose provider does not populate `sts[]` are reported `INSUFFICIENT`.

## Demo video

`video/washboard-demo.mp4` is a 64 second explainer made with Remotion (`src/remotion/WashboardDemo.tsx`, 1920x1080, numbers taken from the committed snapshot). Screenshots are in `docs/shots/`.

## Data and license

Source code is MIT (see `LICENSE`). The committed CoinMarketCap captures are not MIT and are published for evaluation and reproducibility only; see `NOTICE.md`.
