# Security policy

This is a portfolio and training project with no releases. Only the latest commit on `main` is maintained, and fixes land there.

## Reporting a vulnerability

Don't open a public issue. Use the repository's **Security** tab, then **Report a vulnerability**. If that button isn't there, open an issue titled "Security contact" with no details and a private channel will be arranged.

Say what you found, how to reproduce it and what an attacker gains. Expect a first answer within seven days. A confirmed issue is fixed on `main` and credited in the fix, unless you'd rather it wasn't.

## Secrets

Keys are read from a local `.env` that git ignores. `.env.example` lists the names with empty values: `GROQ_API_KEY` (and `_2` to `_5`), `SAMBANOVA_API_KEY`, `NEWSAPI_AI_KEY`, `SEMANTIC_SCHOLAR_API_KEY`. A credential found in the repository's history counts as a vulnerability: report it the same way, and it will be revoked, not just deleted.

## Scope

`radar.db` holds public market signals and no customer data. In scope: a fetched signal that changes the model's instructions, and the dashboard exposing anything beyond the scored opportunities.
