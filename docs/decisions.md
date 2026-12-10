# Design decisions

Decisions that still hold, with the reason and when to revisit. How the code got here is in git.

## Scoring

**Two axes, kept apart (2026-10-16).** Attractiveness (market evidence) and Right-to-Win (fit with the public Orange Business portfolio) are never summed, and Urgency is shown separately. "Top Opportunity" ranks on attractiveness alone, because right-to-win is an LLM classification against public data. Revisit when right-to-win is scored against internal data.

**Weights come from an AHP sheet (2026-10-12).** `pipeline/ahp.py` reads `pipeline/ahp_weights.xlsx` and refuses a consistency ratio of 0.10 or more. The hand-set weights stay available (`--weights=manual`). AHP makes judgements consistent, it doesn't validate them: revisit if won/lost outcomes appear. The sheet sits in `pipeline/` because the Docker image excludes `tests/`.

**Caps are derived (2026-10-12).** `MARKET_SIGNAL_CAP` and `SOURCE_DIVERSITY_CAP` come from `scripts/derive_caps.py`, and `tests/test_derive_caps.py` fails if they drift. Re-run the script whenever the link rule or `top_n` changes.

**The customer-reference bonus stays hand-set (2026-10-12).** Fitting it needs an outcome per space, and there are none. `scripts/rtw_bonus_sensitivity.py` shows what moves if it changes.

**One quadrant threshold (2026-09-29).** `STRONG_THRESHOLD = 7` in `pipeline/config.py`, used by every view, because two thresholds once made a space "strong" in one place and not another. A space with no linked signal is "insufficient evidence" (added 2026-10-12), not "low": its attractiveness is computed on nothing.

**One current score row per space, plus append-only history (2026-10-12).** `score_history` and `right_to_win_history` have no foreign key, so a history outlives its space. Revisit when the history gets large or the dashboard shows score evolution.

**One constant per concept (2026-10-12).** `TAXONOMY_PROPOSAL_THRESHOLD = 5` is read by every entry point. Two defaults (3 and 5) once proposed different terms from the same data.

**Urgency always scales on the scored population (2026-11-08).** Every path, `--rescue-fallback` included, uses `compute_urgency_scaling_point`, not the static `URGENCY_CAP`.

## Linking

**A signal links only with 2 shared keywords (2026-10-12).** `MIN_KEYWORD_OVERLAP` in `radar_cli.py`. One shared word linked unrelated articles. On 120 hand-labelled links (`docs/link_sample_2026-10-12.csv`), 31 of 80 single-keyword links were off-topic, against 3 of 40 at two or more. The cost: many spaces get no link and show as "insufficient evidence". Revisit with a looser rule that's measured to stay precise. A rule change only applies to new runs: re-link and re-score after one, or the old data stays wrong.

**Link runs before score (2026-09-29).** Each space is scored on its own signals.

## LLM

**Provider chain Groq, SambaNova, Ollama (2026-09-29).** `LLM_PROVIDER=auto`, with Groq keys 1 to 5 rotated on rate limits. Cerebras was dropped (2026-10-12) when its free tier stopped working, and `tests/test_llm_chain.py` checks it stays gone.

**LLM output is untrusted (2026-10-13, extended 2026-11-08 and 2026-11-20).** Scores are clamped to 0-10. `nan`, `inf` and non-numeric answers become a neutral fallback. Titles are fenced in a `<signals>` block that the system prompt declares to be data. A fallback must never look like a result: the database won't let one overwrite a real score or real enrichment, and a scoring run with no answering provider exits non-zero. Role, buyer persona, horizon and domain must match their lists or are stored as `None`. Geography is reduced to region names (`normalize_geography()`) when written, when the dashboard loads and in the Power BI export. Constraints belong in the database, not in a warning.

## Data and storage

**`radar.db` is committed (2026-10-01).** Streamlit Cloud and Render deploy from the repo and can't run the pipeline. It changes only when someone re-runs the pipeline and commits it.

**Foreign keys are on (2026-10-10).** `get_connection()` sets `PRAGMA foreign_keys = ON`, and `init_db()` repairs child tables whose FOREIGN KEY names a table that no longer exists. A migration that renames a parent table must set `PRAGMA legacy_alter_table = ON` around the rename.

**Paths are anchored to the repo (2026-11-08).** `DB_PATH` and the log folder are absolute, derived from the file location, so opening the database from another directory never creates an empty `radar.db`. There's no environment override, so the pipeline and the scripts can't read two different files.

**Feed errors are failures (2026-11-08).** `_parse_feed` raises on an HTTP error status. An error page used to parse as a feed with no entries and read as "nothing new". TED and EUR-Lex each get one fixed source name (2026-09-29), so `source_diversity` can't count a mirror twice.

**Requests are paced (2026-11-20).** `run_full_refresh()` waits `ARXIV_SLEEP_SECONDS` (3) after each arXiv request and `GOOGLE_NEWS_SLEEP_SECONDS` (1) after each Google News one, so neither source rate-limits a full ingest.

**A fallback never overwrites real enrichment (2026-11-08).** Enrichment carrying `FALLBACK_MARKER` only fills empty fields, the rule `insert_score()` already applies to scores.

## Delivery

**Power BI reads a CSV export (2026-09-30).** `scripts/export_powerbi.py`, because Power BI has no SQLite connector. The report is a PBIP project, so measures and visuals are diffable text. Its `DataFolder` parameter is an absolute local path and the quadrant threshold is restated in the model. Revisit if the report must refresh elsewhere. The model is saved as TMDL since 2026-12-09, so the export checks `DataFolder` in `definition/expressions.tmdl`.

**The radar is drawn on cartesian axes (2026-10-16).** Streamlit's `on_select` never reports a click on a `Scatterpolar` trace. Revisit if Streamlit adds polar selection events.

**An Airflow DAG runs the same stages as `radar_cli.py all` (2026-11-04).** One `@daily` task per stage, `catchup=False`. Airflow has its own `requirements-airflow.txt` (Python 3.12, own environment) because its dependency tree conflicts with the pipeline's pins. CI runs the DAG tests against a stub Airflow in the main job and against the real Airflow in a second job.

**Airflow 3.3 was the floor (2026-12-08, superseded by the 3.4 floor below).** CVE-2026-33264 lets a DAG author run code on the scheduler through a crafted serialized trigger, and no 2.x release fixes it. `requirements-airflow.txt` moved from `>=2.9,<3.0` to `>=3.3.0,<4.0`, and the CI DAG job installs 3.4.0 under its constraints file. The DAG already used `schedule=` and the Airflow 3 import, so only the 2.x fallback import went, and the test stub mirrors the Airflow 3 module path. Advisory: https://lists.apache.org/thread/otvdw8qt2y7xy2n5nq9xby9ky4rf5ltj

**Airflow 3.4 is the floor (2026-12-09).** OSV lists 15 CVEs against 3.3.0 (CVE-2026-58076 and CVE-2026-67260 among them, both deserialization) and 3 against 3.3.1; 3.3.2 and 3.4.0 have none. The floor moved from `>=3.3.0` to `>=3.4.0`. 3.3.2 is clean too, but CI only tests 3.4.0, so the floor tracks the tested version. Counts checked on 2026-12-09 at https://osv.dev/list?ecosystem=PyPI&q=apache-airflow

**The Docker image carries no test tooling (2026-11-22).** The `Dockerfile` has a `test` stage (adds `requirements-dev.txt`) used only by CI, and a last `prod` stage that's the default and what Render builds.

**The image runs Python 3.15 (2026-12-09).** Dependabot bumped the base image and the CI docker job runs the whole suite inside it, so 3.15 is tested there; the pytest job stays on 3.12. Airflow keeps its own 3.12 environment, since Airflow 3.4 excludes 3.15. Revisit the pytest job's version if a 3.15-only break ever shows up late.

## Scope

**Partner tiers stay out of the prompts (2026-11-22).** `PARTNER_TIERS` in `pipeline/config.py` is read by nothing. Using it in the right-to-win prompt needs a full LLM rescore and would move scores, levels and quadrants. Listed in the README limits.

**`SIGNAL_TYPES` is the declared list of signal types (2026-11-22).** `tests/test_ingest_pacing.py` checks that every type a fetcher assigns, and every type stored, is in it.

**Generated summaries aren't tracked (2026-11-22).** `opportunity_spaces_summary*.md` are git-ignored. Regenerate with `radar_cli.py summary`.
