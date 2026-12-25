# Social Agent

A FastAPI service that studies a founder's social results, keeps track of who is
owed a reply, and proposes what to post and when (IST). Nothing is published
without approval.

The company, people and data in this repository are **made-up examples**.

## Design rules

- Official platform APIs and user-supplied exports only. No scraping.
- Email is strictly read-only (IMAP `EXAMINE` + `BODY.PEEK`); there is no send path.
- Secrets live in AWS Secrets Manager, never in code or Git. A test enforces it.
- An unknown metric stays `None` and is never turned into `0`.
- Small samples are reported as `insufficient_data`, not as findings.
- Claim guardrails in `profile.yaml` flag wording the business may not use.

## Status

Working: Instagram and LinkedIn connectors, Facebook Page connector, CSV and
export imports, basic analytics, read-only email and follow-up ranking, chat
drafting through Amazon Bedrock. Not finished: research feeds, the approval and
publishing pipeline, and the DynamoDB backend.

## Run it

```bash
python -m venv .venv
source .venv/Scripts/activate      # Windows; use .venv/bin/activate elsewhere
pip install -r requirements-dev.txt
pytest -q
uvicorn src.api:app --reload       # http://127.0.0.1:8000/docs
```

Edit `profile.yaml` to describe your own brand. `.env.example` lists the settings.
The default local auth mode has no authentication, so never expose it publicly.
