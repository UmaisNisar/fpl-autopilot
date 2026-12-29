# FPL Autopilot

A one-button decision tool for a Fantasy Premier League manager: open it before the deadline, press **Analyze My Team**, and get one concrete plan covering transfers, captain, starting XI, bench order and chips.

**Live: [fpl-autopilot-seven.vercel.app](https://fpl-autopilot-seven.vercel.app)**

![Next.js 15](https://img.shields.io/badge/Next.js-15-black)
![React 19](https://img.shields.io/badge/React-19-149eca)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)
![Gemini](https://img.shields.io/badge/Gemini-structured_output-8e75b2)
![Vitest](https://img.shields.io/badge/tested_with-Vitest-6e9f18)

![FPL Autopilot home screen: a countdown to the gameweek 18 deadline, a status bar with team value, bank, free transfers, points and rank, and the current squad laid out on a pitch](docs/screenshots/home.png)

## What it does

- Loads a real squad from the public FPL API by manager ID, with bank, chips left and free transfers.
- Projects expected points for every player, then prices each realistic transfer against the option most advice forgets: doing nothing.
- Picks the XI, bench order, captain and vice-captain, and says whether any chip is worth playing.
- Shows its working: ranked transfer options, captain candidates, and each chip's value against its threshold.
- Turns the plan into a checklist of only what changes, with links to the right FPL page.
- Falls back to a squad builder when the API will not reveal a new team yet.

## How it is built

A deterministic engine makes every decision first. The language model reviews the result and explains it, and its answer is checked against the real squad before anything is shown.

```mermaid
flowchart LR
  A[FPL public API] --> B[Snapshot<br/>squad, bank, chips]
  B --> C[Engine<br/>minutes, fixtures, expected points]
  C --> D[Transfers, XI,<br/>captain, chips]
  D --> E[Gemini review<br/>JSON schema output]
  E --> F[Validator<br/>checks and repairs]
  F --> G[Plan on the pitch]
  D -. Gemini fails or is unreadable .-> G
```

### Decisions worth reading

**The model is not trusted with facts or arithmetic.** [`validate.ts`](src/lib/gemini/validate.ts) resolves every name to a real player, re-checks affordability, squad shape and the three-per-club limit, recomputes the hit cost, and rebuilds an illegal lineup. If the model departs from the engine's best option, the UI says so and estimates the cost in points. If Gemini is down, the engine's own plan is shown instead.

**The backtest is built to prevent leakage.** Seasons are replayed one gameweek at a time from what was knowable before each deadline. [`season.ts`](scripts/backtest/season.ts) records which rounds were read, and `assertNoLeakage` throws if the target gameweek reaches the model. FPL's published `xP` column is rejected as a baseline because it appears to be captured after the matches; [`inspect-baseline.ts`](scripts/backtest/inspect-baseline.ts) shows the evidence.

**Doing nothing has a price.** [`transfers.ts`](src/lib/engine/transfers.ts) scores each move on the whole squad's best XI over five gameweeks, less any hit and less the value of using up the last free transfer. Two-transfer plans are found with a beam search over the best single moves.

**CI guards engine quality, not just types.** The [workflow](.github/workflows/ci.yml) replays a season and runs [`guard.ts`](scripts/backtest/guard.ts), which fails if the engine ranks players worse than the model it replaced, or if a season simulation drops more than 60 points below its recorded score.

### The engine

| Part | Approach |
| --- | --- |
| [Expected points](src/lib/engine/expected.ts) | Models each scoring route separately: appearance, goals, assists, clean sheets, saves, defensive contributions, bonus, cards |
| [Minutes](src/lib/engine/minutes.ts) | Recency-weighted selection rate, shrunk toward a prior, adjusted for injury flags |
| [Fixtures](src/lib/engine/strength.ts) | Attack and concede ratings per team, shrunk toward a prior from FPL difficulty; clean sheets are Poisson |
| [Captain](src/lib/engine/captain.ts) | Expectation plus weighted upside, because the armband doubles the score |
| [Chips](src/lib/engine/chips.ts) | Each chip priced in points and held to a threshold |
| [Weights](src/lib/engine/weights.ts) | The tunable weights and engine version, in one file |

### Backtest results

Engine 2.2.0, gameweeks 6 to 38, from [`history.json`](backtest-results/history.json). "v1" is a rebuild of the projection model this engine replaced, run through the same decision code.

| | 2025-26 | 2024-25 |
| --- | --- | --- |
| Rank correlation, engine / v1 | 0.499 / 0.469 | 0.533 / 0.512 |
| Mean absolute error, engine / v1 (lower is better) | 1.803 / 1.742 | 1.654 / 1.558 |
| Simulated season points, engine | 1959 | 2068 |
| Simulated season points, v1 projections | 1772 | 1859 |
| Simulated season points, no transfers | 1411 | 1371 |

How to read this fairly:

- Projection and decision weights were fitted on 2025-26 and validated on 2024-25, so 2024-25 is the better test. The calibration step did use the first half of both seasons.
- The engine ranks players better than v1 but has a higher absolute error. That was a deliberate trade: most players score near zero, so optimising that error rewards under-prediction.
- The simulation plays no chips and has no historical injury news.
- Last season's data is wired in but weighted at zero, because it did not improve results. The measurements are recorded in [`weights.ts`](src/lib/engine/weights.ts).

## Run it locally

CI uses Node 24.

```bash
git clone https://github.com/UmaisNisar/fpl-autopilot.git
cd fpl-autopilot
npm install
cp .env.local.example .env.local
npm run dev
```

Open http://localhost:3000 and enter a manager ID, which is the number in the URL of your FPL points page. Set `GEMINI_MOCK=1` to work on the UI without an API key.

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | yes, unless mocking | Google Gemini API key, used only on the server |
| `GEMINI_MODEL` | no | Defaults to `gemini-2.5-flash` |
| `GEMINI_MOCK` | no | `1` returns a canned plan with no API call |
| `ALLOWED_MANAGER_IDS` | no | Comma-separated IDs this deployment will serve; unset means any |
| `NEXT_PUBLIC_DEFAULT_MANAGER_ID` | no | Skips the ID prompt |
| `NEXT_PUBLIC_DEFAULT_SQUAD` | no | 15 player IDs, used before a team's first deadline |
| `NEXT_PUBLIC_DEFAULT_BANK` | no | Bank in millions, to go with the squad above |

## Tests and backtests

```bash
npm test                    # Vitest unit tests
npm run typecheck
npm run lint

npm run data:fetch          # download two past seasons (gitignored)
npm run verify:scoring      # scoring rules against every appearance in a real season
npm run backtest            # full suite, recorded against the engine version
npm run backtest:simulate   # play a season decision by decision
npm run backtest:tune       # fit projection weights, report held-out scores
npm run tune:decisions      # fit transfer and captaincy weights on season points
```

The unit tests cover scoring, minutes, expected points, squad rules, transfers, captaincy, chips, free-transfer derivation, the AI output validator and the apply checklist. The backtest integrity tests skip themselves until the season data has been downloaded.

## Project layout

```
src/app/api/       team (load a squad), players (squad builder), analyze (the button)
src/lib/fpl/       API client, caching, domain model, snapshot service
src/lib/engine/    projections and decisions, no UI or network code
src/lib/analysis/  the brief handed to Gemini
src/lib/gemini/    client, prompt, validator, mock
src/components/    dashboard, pitch, plan view, squad builder, shadcn/ui primitives
scripts/backtest/  season loader, simulation, tuning, CI guard
test/              Vitest suites
```

Player and fixture data is cached for 15 minutes and an hour. A manager's own data is held in memory for five minutes at most and never in the persistent cache, because a stale copy surviving a restart once showed 0 points for a team that had already played. The refresh control bypasses it.

## Status and limitations

- Built for one manager. There are no accounts and no database.
- The FPL API only shows a squad as it stood at the last deadline. The app labels it that way and lets you correct it; the correction expires with the gameweek.
- Selling prices are approximated with current prices, so a risen player may sell for up to 0.5m less than shown.
- Free transfers are derived from history, not read from the API.
- The app cannot change your team. FPL has no supported way to do that, and it does not ask for your login.
- `/api/analyze` has an ID allowlist but no rate limit.
- Projections are estimates. The decision is still yours.
