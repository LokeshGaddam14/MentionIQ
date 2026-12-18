# MentionIQ

Watches the news for mentions of a brand, uses an LLM to classify each one (sentiment, topic, urgency 1 to 5), drafts a reply for the urgent ones, and puts every draft in a queue for a human to approve or reject.

Nothing is posted anywhere automatically. The LLM suggests, a person decides.

> Status: a working backend prototype with a tested core. There is no user interface, only a REST API with interactive docs at `/docs`.

## How it works

```
POST /brands            register a brand to watch
POST /ingest            pull recent mentions from Google News RSS (deduplicated by URL)
POST /classify          LLM labels each new mention: sentiment, topic, urgency 1-5
POST /triage            for mentions at or above an urgency threshold, draft a reply
GET  /drafts            review queue
POST /drafts/{id}/approve   human approves (optionally edits the text)
POST /drafts/{id}/reject    human rejects
GET  /mentions          browse results, filter by brand and minimum urgency
```

## Design decisions

- **Mention text is treated as untrusted input.** Headlines and summaries come from the open web, so they could contain instructions aimed at the model. HTML is stripped, text is length-limited, and it is wrapped in `<mention>` tags with an instruction to treat it as data only.
- **The model's output is validated, not trusted.** Each classification is parsed into a strict schema (allowed sentiment values, a topic list, urgency 1 to 5). Anything that does not fit is rejected instead of stored.
- **Transient and permanent failures are handled differently.** Rate limits, 5xx errors, timeouts and malformed JSON are retried with exponential backoff. A bad API key fails fast with a clear error and is not retried.
- **Every step is safe to repeat.** Mentions are unique per brand and URL, and triage skips mentions that already have a draft. A draft that has been approved or rejected cannot be reviewed again (HTTP 409).
- **Reply drafts have guardrails.** The prompt limits length, forbids admitting liability, and forbids inventing facts. Drafts outside a sensible length range are rejected.
- **Relevance filter.** Ingestion keeps only items whose title or summary actually contains the brand name.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # add your GROQ_API_KEY
uvicorn app.main:app --reload
```

Open http://localhost:8000/docs and try the endpoints in order: add a brand, ingest, classify, triage, then review drafts.

## Tests

```bash
pytest -q
```

14 tests. The model is faked in every test, so they run offline with no API key. They cover classification parsing and validation, retry behavior, ingestion and deduplication, and the triage and review rules.

## Configuration

| Variable | Default | Meaning |
| :-- | :-- | :-- |
| `DATABASE_URL` | `sqlite:///./mentioniq.db` | Any SQLAlchemy URL. The Postgres driver is included. |
| `GROQ_API_KEY` | empty | Required for classify and triage. |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Model used for both steps. |
| `LLM_MAX_RETRIES` | `3` | Attempts for transient failures. |
| `LLM_TIMEOUT_SECONDS` | `30` | Per-request timeout. |

## Known gaps

- **No authentication.** Anyone who can reach the API can use it. Do not deploy it publicly as-is.
- **Approving a draft only records the approval.** It does not post a reply anywhere.
- **One source:** Google News RSS (English, India edition). No social platforms.
- **No scheduler.** You call the endpoints, or run them from cron.
- **No database migrations.** Tables are created on startup with `create_all`.
- **Classification quality is not measured.** The labels come from a zero-shot model and I have not scored them against human-labeled examples.
- **Brand matching is a plain text match**, so a brand with a common word as its name (for example "Apple") will pull in unrelated news.
