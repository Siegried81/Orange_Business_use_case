# Technical deep dive

How a signal becomes a scored Opportunity Space, what each score measures, and which parts are LLM judgement and which are arithmetic. Setup is in the [README](../README.md), the reasons behind the choices in [decisions.md](decisions.md).

## 1. Architecture

One pipeline, one SQLite file (`radar.db`), two front ends reading it.

```
config.py     verticals, closed taxonomy (use cases x technologies), Orange Business
              asset catalog, customer references, thresholds
ingest.py     9 sources, each wrapped in safe_run()                    -> signals
analyze.py    one LLM call per vertical: titles -> (vertical, use_case, technology)
              in taxonomy -> recurring_themes; outside it -> watchlist_terms
radar_cli.py  create / promote -> opportunity_spaces (UNIQUE on the triple)
              extend_taxonomy.py -> proposals -> `review` (human) -> taxonomy_extensions.json
radar_cli.py  link: >= 2 shared keywords, own vertical + cross-vertical, top_n best per run
scoring.py    deterministic sub-scores and urgency; LLM sub-scores, right-to-win,
              enrichment                                               -> scores, right_to_win_scores
radar_cli.py summary            -> opportunity_spaces_summary.md (generated, git-ignored)
app/streamlit_app.py            -> dashboard, reads radar.db
scripts/export_powerbi.py       -> app/powerbi_data/*.csv -> app/innovation_radar_dashboard.pbip
```

Link runs before score, so a space is scored on its own linked signals, not on everything collected for its vertical. `radar_cli.py all` runs the chain in order. `dags/innovation_radar.py` runs the same stages as one daily Airflow task each (init_db, ingest, analyze, extend_taxonomy, create, promote, link, score, summary).

Data model: `signals` is deduplicated on `(source_url, title)`. `opportunity_signals` links signals to spaces. `scores` and `right_to_win_scores` hold one current row per space (`insert_score()` updates in place) and every read uses them. `score_history` and `right_to_win_history` get a copy of each accepted write, with the label and triple stored and no foreign key, because `wipe` resets the id sequence. `watchlist_terms`, `recurring_themes` and `proposals` drive taxonomy growth.

### Modules

| Module | Owns |
|---|---|
| `pipeline/config.py` | Verticals and search seeds, the closed taxonomy (+ `taxonomy_extensions.json`), source queries and rate-limit settings, the Orange Business catalog (assets, customer references, analyst facts, capability stats), roles, personas, geographies (`normalize_geography()`), `STRONG_THRESHOLD`, `quadrant()`, `TAXONOMY_PROPOSAL_THRESHOLD`. |
| `pipeline/ingest.py` | One fetcher per source, `safe_run()` isolation, feeds downloaded with a timeout and an error on HTTP failure, disk-backed GDELT and Semantic Scholar cooldowns (`logs/.source_cooldowns.json`), pauses after each Google News and arXiv request (`GOOGLE_NEWS_SLEEP_SECONDS`, `ARXIV_SLEEP_SECONDS`), timestamped run log. |
| `pipeline/analyze.py` | Theme extraction: `_call_theme_extraction_llm()` (the only LLM boundary), `_classify_themes()` (pure, unit-tested); `--from=` resumes after a quota stop. |
| `pipeline/theme_promotion.py` | Tracks valid themes across runs; feeds `promote`. |
| `pipeline/extend_taxonomy.py` | Watchlist term to proposal once its frequency reaches `TAXONOMY_PROPOSAL_THRESHOLD`. |
| `pipeline/taxonomy_validation.py` | Rejects bare generic terms ("AI") while keeping compounds ("Generative AI"). |
| `pipeline/ahp.py` | AHP priority vector and consistency ratio from `ahp_weights.xlsx`. |
| `pipeline/scoring.py` | Every formula in section 2, the four scoring LLM calls (evidence quality, strategic relevance, right-to-win, enrichment), and the flags `--force`, `--from/--to`, `--refresh`, `--weights`, `--recalibrate-*`, `--rescue-fallback`, `--prune-scores`; at the end of a scoring run, scores older than 3 days get their deterministic part refreshed. |
| `pipeline/db.py` | Schema, all queries, duplicate-triple cleanup and `UNIQUE` index, latest-score queries with an `id DESC` tiebreaker, foreign-key repair, append-only score history. |
| `llm/llm_client.py` | Provider chain, Groq key rotation, JSON extraction. |
| `radar_cli.py` | `create`, `promote`, `link`, `summary [--top N] [--output PATH]`, `review`, `watchlist`, `themes`, `calibrate`, `dedupe`, `delete`, `scores`, `all`. |
| `app/streamlit_app.py` | Radar (cartesian axes, so clicks register) and bubble views, sidebar filters, per-space breakdown and next actions per role, data dates, pipeline-growth section. |
| `scripts/` | `derive_caps.py` and `rtw_bonus_sensitivity.py` (read-only), `export_powerbi.py` (opens `radar.db` read-only, writes the six CSV files, warns when the model's `DataFolder` points elsewhere), `update-all.ps1` / `update-all.sh` (back up, fast-forward and rebuild every repo under a folder; skip repos with uncommitted changes). |

## 2. Scores

All in `pipeline/scoring.py`, computed on the `n` signals linked to one space.

### 2.1 Attractiveness (0-10)

| Sub-score | Formula | Notes |
|---|---|---|
| Market signal strength | `min(10, n / MARKET_SIGNAL_CAP x 10)` | Cap is 15. |
| Source diversity | `min(10, distinct source_name / SOURCE_DIVERSITY_CAP x 10)` | Cap is 10. Counts publishers, not connectors. TED and EUR-Lex get one fixed name each, so a mirror can't count twice. |
| Evidence quality | LLM, 0-10, on the first 15 linked titles and their source | 0.0 with no signal. Neutral 5.0 when no provider answered. |
| Novelty / momentum | share of dated signals in the most recent third of the window [oldest signal, now], x 10 | Measures acceleration, not recency. Uses `published_date`, then `collected_at`. Neutral 5.0 under 3 datable signals. |
| Strategic relevance | LLM, 0-10, against the Orange Business asset catalog | The prompt gets the triple and the signal count, not the titles. +0.5 for Defense, Aerospace & Defense and Healthcare (`TRUST_CRITICAL_VERTICALS`). |

`total_score` is the weighted sum of the five, weights summing to 1. Default weights are the AHP priority vector of `pipeline/ahp_weights.xlsx` (normalised row geometric means; `pipeline/ahp.py` refuses a consistency ratio of 0.10 or more). The hand-set 30/20/25/10/15 weights stay available with `python -m pipeline.scoring --weights=manual`.

The two caps are the linked-signal and publisher counts at which a sub-score hits 10. `scripts/derive_caps.py` derives them: each cap keeps the percentile position the previous cap held in the per-space distribution (mid-rank percentile, inclusive quantile, rounded). It replays the link rule through `radar_cli.matching_signals()`, so the result doesn't depend on stored links. `tests/test_derive_caps.py` fails when the constants drift.

### 2.2 Right-to-win (0-10)

A separate axis, never summed with attractiveness. One LLM call classifies the space on portfolio distance, given the asset catalog, analyst recognition, capability facts and the named customers of its vertical. It doesn't read the linked signals.

| Level | Meaning |
|---|---|
| L0 | Direct offer: an existing asset does it as is |
| L1 | Bundle: two or more assets, not yet packaged |
| L2 | Partner-dependent |
| L3 | Adjacent: one capability to build or acquire |
| L4 | White space |

Then a deterministic bonus: `CUSTOMER_REFERENCE_BONUS` (0.5) per named customer reference in the vertical, capped at `CUSTOMER_REFERENCE_BONUS_CAP` (1.0), total capped at 10. Both values are hand-set, since there are no outcomes to fit them to. `scripts/rtw_bonus_sensitivity.py` re-applies other values to the stored scores without an LLM call. On the 133 spaces in the committed snapshot:

| Bonus per reference | Scores changed | Cross 7 | Quadrant changes |
|---|---|---|---|
| 0 | 77 | 6 | 6 |
| 0.25 | 50 | 2 | 2 |
| 0.5 (current) | 0 | 0 | 0 |
| 0.75 | 20 | 0 | 0 |

The level never changes, because the bonus doesn't touch it. An invented level becomes L4 and the justification says so. A word, `nan` or `inf` where a number was asked for gives a marked neutral score.

### 2.3 Urgency (0-10)

Shown apart, part of neither axis.

```
weight  = sum(regulation signals x 1.0)
        + sum(buying_signal x max(0, 1 - age_days / 730))     (undated: 0.5)
        + 2.0 x novelty / 10                                   (only if n >= 3)
urgency = min(10, weight / scaling_point x 10)
```

`scaling_point` is the 95th percentile of `weight` over all scored spaces (inclusive quantile, clamped to the observed maximum, floor 1.0, fallback 6.0 with fewer than two weighted spaces). It's recomputed on every run, `--rescue-fallback` included. So a space's urgency can move when nothing about it changed: the population shifts, and buying signals lose weight as they age. Only `regulation` and `buying_signal` count because they carry an external deadline. 730 days is `TED_LOOKBACK_DAYS`.

### 2.4 Quadrants

`quadrant()` in `pipeline/config.py`, with `STRONG_THRESHOLD = 7` on both axes (inclusive), used by the overview and the detail panel.

| | Right-to-win >= 7 | Right-to-win < 7 |
|---|---|---|
| Attractiveness >= 7 | strong | needs capability |
| Attractiveness < 7 | moderate market | low on both |

A missing score gives no quadrant. A space with no linked signal is "insufficient evidence", decided before the grid is read. The Power BI model applies the same rule from `linked_signals` in `latest_scores.csv`.

## 3. Ingestion and linking

Each fetcher runs inside `safe_run()`, so a failing source is logged and skipped. Feeds are downloaded with a timeout and an HTTP error status raises, so an error page can't pass as "no news". GDELT and Semantic Scholar cooldowns persist in `logs/.source_cooldowns.json`. Google News and arXiv are paced (`GOOGLE_NEWS_SLEEP_SECONDS` = 1, `ARXIV_SLEEP_SECONDS` = 3).

`link` attaches a signal to a space when its title shares `MIN_KEYWORD_OVERLAP` (2) or more keywords with the space's use case and technology, excluding `NON_TECH_SOURCES`. Candidates are the signals of the space's vertical plus those with no vertical or one outside the list: vendor blogs and Hacker News are tagged `Cross-vertical`, so they can link to any vertical. It first removes existing links that no longer meet the rule, then adds the best `top_n` (56) matches of this run. Older links that still meet the rule stay, so a space can end up with more than 56.

Taxonomy growth: a watchlist term whose frequency reaches `TAXONOMY_PROPOSAL_THRESHOLD` (5) becomes a proposal (`extend_taxonomy.py`), and a valid theme seen `RECURRING_THEME_PROMOTION_THRESHOLD` (2) times becomes a space (`promote`). `taxonomy_validation.py` rejects bare generic terms ("AI") but keeps compounds ("Generative AI").

## 4. Where the LLM is used

Five kinds of call: theme extraction, evidence quality, strategic relevance, right-to-win, and enrichment (role, buyer persona, geographies, horizon, domain, one next action per role). Each is a single call with a fixed prompt and one JSON answer. No agent, no tools, no loop. Anything countable (volume, diversity, momentum, urgency, linking) stays out of the LLM.

- **Providers**: with `LLM_PROVIDER=auto`, Groq (up to 5 keys, rotated on 429 and quota errors), then SambaNova, then local Ollama. A provider without a key is skipped. Groq and SambaNova get temperature 0. Ollama gets none, so it uses the model's default.
- **Closed vocabularies**: use cases and technologies must come from the taxonomy, anything else goes to the watchlist. Role, buyer persona, horizon and domain are checked against their lists and become `None` when off them, and a `None` never erases a stored value. Geography is reduced to region names from `GEOS` by `normalize_geography()`.
- **Grounding**: the strategic-relevance and right-to-win prompts embed the real asset catalog and customer references.
- **Fallbacks**: a missing required key (`score`, `portfolio_distance`, `role`) makes the whole result fall back (neutral 5.0, L4, "review manually"). Finite scores outside 0-10 are clamped. A fallback result carries the word "unavailable" (`FALLBACK_MARKER`) in its justification. The database refuses to let it overwrite a real score or real enrichment, and a scoring run where no provider answered exits non-zero. `--rescue-fallback` re-scores the spaces still on a fallback.
- **Untrusted titles**: evidence-quality titles go inside a `<signals>` block the system prompt declares to be data, and any spelling of that tag in a title is defanged (`_fence_safe()`).

Temperature 0 doesn't make runs identical. Right-to-win in particular can move a space between levels from one run to the next.

## 5. Limits

- The committed `radar.db` is a snapshot. A fresh ingest returns different news, so a new run won't reproduce its figures.
- At the end of a scoring run, scores older than 3 days get their deterministic part refreshed. A run with nothing to score stops before that step, so use `python -m pipeline.scoring --refresh` to refresh without any LLM call. The LLM parts only change on a rescore (`--force`), or with `--rescue-fallback` for spaces still on a fallback score.
- Right-to-win and strategic relevance are judged against public Orange Business data. Weights and thresholds aren't fitted to won/lost outcomes.
- `PARTNER_TIERS` is unused by any prompt (see the README).

To rerun by hand: `python radar_cli.py all`, or the stages one at a time (`python -m pipeline.ingest`, `python -m pipeline.analyze`, `python -m pipeline.extend_taxonomy`, `python radar_cli.py create`, `python radar_cli.py promote`, `python radar_cli.py link`, `python -m pipeline.scoring`, `python radar_cli.py summary`). `python scripts/export_powerbi.py` writes the CSVs for Power BI. `python -m pytest -q` runs the offline suite.
