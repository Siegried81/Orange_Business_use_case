# Innovation Radar

Turns external market signals (news, research, regulation, public procurement) into scored, ranked Opportunity Spaces for an Orange Business use case, and shows them in a Streamlit dashboard.

Live demo: https://orangebusinessusecase.streamlit.app/ (it sleeps when nobody uses it, so click the wake-up button first)

Docker image: [`siegried/orange-business`](https://hub.docker.com/r/siegried/orange-business) (built from the 8 November 2026 commit, older than `main`)

![Innovation Radar dashboard: overview, radar and the top opportunity space](screenshots/homepage_top_OS.png)

## What it does

- **Ingest**: 9 sources (Google News, NewsAPI.ai, GDELT, arXiv, Semantic Scholar, vendor blogs, Hacker News, EUR-Lex, TED). Each source runs in isolation, so one failure doesn't block the others.
- **Link**: a signal attaches to an opportunity space only if its title shares at least 2 keywords with the space's use case and technology.
- **Score**: Attractiveness (five sub-scores, AHP weights), Right-to-Win (distance to the Orange Business portfolio, L0 to L4) and Urgency. Part arithmetic, part LLM judgement.
- **Promote**: recurring themes become new spaces, and watchlist terms can become taxonomy proposals.
- **Show**: dashboard (radar and bubble views, next actions per role), a Markdown summary, and a CSV export for Power BI.

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env                 # add at least one LLM key
python radar_cli.py all              # ingest, analyze, link, score, summary
streamlit run app/streamlit_app.py   # http://localhost:8501
```

The repo ships a ready `radar.db`, so the dashboard works without running the pipeline.

With Docker: `docker compose up --build` serves the dashboard on http://localhost:8505. `docker compose run --rm dashboard python radar_cli.py all` runs the pipeline in the same image.

## Configuration

Set in `.env` (template: `.env.example`).

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` | `auto` (Groq, then SambaNova, then Ollama), `groq`, `sambanova` or `ollama` |
| `GROQ_API_KEY`, `_2` to `_5`, `GROQ_MODEL` | Groq; extra keys rotate on rate limits |
| `SAMBANOVA_API_KEY`, `SAMBANOVA_MODEL` | SambaNova fallback |
| `OLLAMA_URL`, `OLLAMA_MODEL` | Local Ollama fallback |
| `NEWSAPI_AI_KEY` | NewsAPI.ai source (skipped when unset) |
| `SEMANTIC_SCHOLAR_API_KEY` | Optional, avoids rate limits |

## Layout

```
pipeline/     ingest, analyze, scoring, AHP, taxonomy, SQLite layer (db.py), config
llm/          LLM client (Groq, SambaNova, Ollama)
app/          Streamlit dashboard and the Power BI project (.pbip)
dags/         Airflow DAG, same stages as `radar_cli.py all`
scripts/      export_powerbi.py, derive_caps.py, rtw_bonus_sensitivity.py, update-all.*
tests/        offline test suite (conftest.py blocks the network)
radar_cli.py  CLI entry point
radar.db      committed SQLite snapshot, served by the deployed dashboard
```

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest -q      # 309 tests, offline
ruff check .
```

CI (`.github/workflows/tests.yml`) runs four jobs: lint; pytest with a coverage floor of 60% (`pipeline`, `llm`, `radar_cli`, `app`); the DAG tests against Airflow 3.4; and the Docker build, which also runs the suite inside the image's `test` stage.

## Deployment

- **Render / Docker**: `render.yaml` builds the `Dockerfile` (default stage, no test tooling) and serves the committed `radar.db`. Commit a new database to refresh it.
- **Streamlit Community Cloud**: point it at `app/streamlit_app.py`. No secret needed.
- **Airflow**: `dags/innovation_radar.py` runs the pipeline daily. Install `requirements-airflow.txt` in its own Python 3.12 environment. Airflow 3.4 is the minimum (CVE-2026-33264 and later CVEs, see [decisions](docs/decisions.md)).

## Limits

- The dashboard shows the last committed `radar.db`. It moves only when someone re-runs the pipeline and commits the result.
- Evidence quality, strategic relevance, right-to-win and next actions come from an LLM and vary between runs. Read them as a starting point.
- `PARTNER_TIERS` in `pipeline/config.py` isn't used by any prompt, so the right-to-win model doesn't know Orange's partners when it judges L2. Using it means a full LLM rescore and moves scores and quadrants.
- Right-to-win is judged on public portfolio data. Weights and thresholds aren't fitted to won/lost outcomes.

## Docs

[Technical deep dive](docs/technical_deep_dive.md), [decision log](docs/decisions.md), [security policy](SECURITY.md).

Started as a BeCode team assignment with Hiba, Irene and Gaetan. The team's version is in [its own repository](https://github.com/amellalajiba-sys/Orange_use_case); this repo is my continuation.

<details>
<summary>More screenshots</summary>

![Radar view](screenshots/radar.png)
![Detail panel](screenshots/top_OS.png)

</details>
