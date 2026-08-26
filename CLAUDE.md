# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

fishertiger is a local-first advisor for a Classic Fantacalcio Serie A auction: it builds player
projections, supports a live auction, replays randomized auctions, and runs a season-level Monte
Carlo simulation using the configured league rules. Everything runs locally; there is no remote
scraping layer or hosted backend.

## Setup

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
cd web && npm install
```

## Run Locally

From the repository root, start the API:

```bash
.venv/bin/python -m advisor.server --host 127.0.0.1 --port 8000
```

In another terminal, start Vite:

```bash
cd web && npm run dev
```

Open the Vite URL. On first launch the app opens **Impostazioni**: upload the private
`calendario_lega.xlsx` (never committed — it identifies a real fantasy league), verify
participants/sources, then use **Genera dati**. `VITE_LOCAL_API_BASE` overrides the client's API
URL (defaults to `http://127.0.0.1:8000`).

## CLI (bypasses the UI, requires a private calendar already uploaded)

```bash
.venv/bin/python -m advisor.pipeline --profile config/default_profile.json --raw-dir data/raw --output-dir data/processed
.venv/bin/python -m advisor.simulate --profile config/default_profile.json --raw-dir data/raw --output-dir data/processed --iterations 1000 --seed 202627
```

Generation must precede simulation. Pipeline outputs land under
`data/processed/<profile_id>/<season-with-hyphen>/`; simulate expects `auction_data.json` there.

## Verification

```bash
.venv/bin/python -m pytest                    # all Python tests
.venv/bin/python -m pytest tests/test_defense.py   # single file
.venv/bin/python -m pytest tests/test_defense.py -k test_name  # single test

cd web && npm test                             # runs web/tests/*.test.js only
cd web && node --test src/profile-client.test.js  # profile-client has its own colocated test
cd web && npm run build
```

There are no configured lint or typecheck scripts — don't infer additional commands from framework
defaults.

## Architecture

**`advisor/`** — Python 3.10+ API, profile handling, projection pipeline, and Monte Carlo
simulation. `advisor.server` (stdlib `http.server`, no framework) is the local HTTP entrypoint;
routes are dispatched by hand in `do_GET`/`do_POST`/`do_PUT` (see `advisor/server.py`) under
`/api/profiles`, `/api/default-profile`, `/api/datasets/...`, `/api/uploads/...`,
`/api/sources/status`, `/api/generate`, `/api/simulate`.

**`web/`** — Vite/React client. It only consumes profile-scoped generated JSON from the local API;
the browser never runs the Python pipeline itself. Heavy simulation-adjacent work in the client
runs in `web/src/simulation.worker.js`.

**Pipeline flow**: `advisor/pipeline.py` loads and validates raw inputs (listone, stats, calendar),
name-matches players across seasons with `rapidfuzz`, and produces player projections weighted
60/30/10 (newest to oldest season). `advisor/league_calendar.py` validates the Serie A calendar
(always 20 teams / 38 matchdays / 380 matches) and preprocesses legacy calendar formats.
`advisor/league_profile.py` defines the `LeagueProfile` shape (participants, sources, scoring,
roster rules, formations, bench_switch, defense_modifier, payouts, etc.) that both the pipeline and
simulator consume. `advisor/generate.py` orchestrates dataset generation from a resolved profile.

**Simulation flow**: `advisor/simulation.py` runs a reproducible (seeded) Monte Carlo over the
configured league — building sample rosters, applying substitutions per `bench_switch`
(`Basic`/`Strict` preserve the absent starter's role; `None` disables replacements), and folding in
the defensive modifier from `advisor/defense.py` (keeper + top-3 defender votes averaged against a
selectable tier table — `LEAGUE`/`A`/`B`). `advisor/simulate.py` is the CLI/entrypoint wrapper.

**Freshness/staleness**: `advisor/freshness.py` computes SHA-256 fingerprints of source inputs and
canonical hashes of profile-relevant fields (`dataset_input_hash`, `simulation_input_hash`). The
server and pipeline use these to detect when a generated dataset or simulation is stale relative to
its inputs (source files changed, profile rules changed) and to reject simulations built on stale
data — see recent history around dataset/simulation freshness metadata.

**Config**: `config/default_profile.json` is the only committed public profile — the API serves it
to the client; there's no separate hardcoded browser-side profile. `config/profiles/` holds saved
profiles (git-ignored, like generated datasets and uploads). `advisor/config.py` defines
`LeagueConfig`/`ModelConfig` defaults referenced by the simulator.

**Data**: `data/raw/` ships versioned, licensed base inputs (player list, historical stats, club
priors, likely starters, set-piece order, auction tiers) so a fresh clone can generate a dataset
locally. `data/raw/calendario_lega.xlsx` (the private league calendar) is the only excluded input —
upload it via the UI. `data/processed/<profile_id>/<season>/` holds generated, git-ignored output.

## Model assumptions (see `MODEL.md` for full detail)

- Player availability prior by status: `TITOLARE` 85%, `BALLOTTAGGIO` 55%, `RISERVA` 15%; blended
  65/35 with historical availability when history exists.
- Event rates normalize to a 75-minute rated appearance; primary penalty takers get a +0.12
  expected-goal-per-90 uplift; European competition participation applies a rotation discount.
- Auction FVM: the source value is preserved as `fvm_original`; the UI allocates role budgets using
  FVM as a relative weight (default split P 7% / D 18% / C 25% / A 50%, ±5% soft flexibility) —
  these are editable profile rules, not hardcoded.
- Simulation defaults to 1,000 iterations with a reproducible seed.

## Licensing boundaries

Software is MIT. Structured base data in `data/raw/` is CC BY 4.0 (`DATA_LICENSE.md`) — if you
swap in data for another season, update the profile's source declarations and preserve required
attribution (`DATA_SOURCES.md`).
