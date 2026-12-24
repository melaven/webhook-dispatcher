# Webhook Dispatcher

A FastAPI service that receives, validates, and logs incoming webhooks to SQLite, with API key authentication and timestamp/nonce replay protection. It also provides endpoints to generate PDF reports from uploaded Excel files.

## Core Features

- Authenticates webhook, stats, security, and report requests via the `X-API-Key` header.
- Enforces replay protection using `X-Timestamp` (300s max age by default) and `X-Nonce` (min 16 chars) backed by an in-memory `ReplayProtectionCache`.
- Logs `X-Hub-Signature-256` / `X-Signature` SHA-256 verification results in audit mode.
- Validates `lead.created`, `payment.succeeded`, and `order.created` payloads with Pydantic, falling back to `GenericWebhookPayload` for other event types.
- Records webhook payloads, statuses, and errors asynchronously in SQLite (`data/webhook_audit.db`) via SQLAlchemy and `aiosqlite`.
- Parses `.xlsx`/`.xls` uploads with Pandas and renders PDF reports using Jinja2 (`templates/report_template.html`) and WeasyPrint.
- Includes an `nginx.conf` reverse-proxy setup with per-IP rate limiting and connection limits.

## Stack & Architecture

- **Runtime**: Python 3.11+, FastAPI, Uvicorn
- **Validation & Storage**: Pydantic, SQLAlchemy (async), SQLite (`aiosqlite`)
- **Reporting**: Pandas, OpenPyXL, Jinja2, WeasyPrint
- **Infrastructure**: Nginx, Docker Compose

```text
Client --> Nginx (:80/:443) --> FastAPI (:8000) --> SQLite (data/webhook_audit.db)
                                                --> Pandas + Jinja2 + WeasyPrint (PDF)
```

## Quick Start

### Docker Compose

```bash
cp .env.example .env
# Edit .env and set DISPATCHER_API_KEY and WEBHOOK_SECRET
docker compose up -d --build
```

Nginx listens on ports `80` and `443` and proxies requests to the API container on port `8000`.

### Local Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

The development server runs at `http://localhost:8000` with interactive OpenAPI docs at `http://localhost:8000/docs`.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DISPATCHER_API_KEY` | `test-secret-key-12345` | API key required in the `X-API-Key` header |
| `WEBHOOK_SECRET` | `super-secret-hmac-key` | Secret used for HMAC-SHA256 signature verification |
| `REPLAY_PROTECTION_ENABLED` | `true` | Enables `X-Timestamp` and `X-Nonce` checks |
| `MAX_TIMESTAMP_AGE_SECONDS` | `300` | Maximum accepted age for `X-Timestamp` in seconds |
| `NONCE_CACHE_SIZE` | `10000` | Maximum number of nonces stored in memory |
| `NONCE_CLEANUP_INTERVAL` | `3600` | Interval in seconds between expired nonce cleanups |


## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Optional `X-API-Key` | Service status and security config summary |
| `GET`, `HEAD` | `/health` | Public | Database connectivity check |
| `POST` | `/api/v1/webhook/incoming` | `X-API-Key`, `X-Timestamp`, `X-Nonce` | Receive, validate, and log a webhook |
| `GET` | `/api/v1/stats` | `X-API-Key` | Webhook counts by status and event type |
| `GET` | `/api/v1/security/replay-stats` | `X-API-Key` | Replay protection cache statistics |
| `GET` | `/api/v1/security/config` | `X-API-Key` | Current security settings (secrets omitted) |
| `POST` | `/api/reports/generate` | `X-API-Key` | Upload `.xlsx`/`.xls` (`excel_file`) and `client_name` to get a PDF |
| `GET` | `/api/reports/sample` | `X-API-Key` | Generate a sample PDF report |
| `GET` | `/api/reports/health` | Public | Check report template availability |

Example webhook request:

```bash
TIMESTAMP=$(date +%s)
NONCE=$(python3 -c "import secrets; print(secrets.token_hex(16))")

curl -X POST http://localhost:8000/api/v1/webhook/incoming \
  -H "Content-Type: application/json" \
  -H "X-API-Key: test-secret-key-12345" \
  -H "X-Timestamp: $TIMESTAMP" \
  -H "X-Nonce: $NONCE" \
  -d '{
    "event_type": "payment.succeeded",
    "timestamp": '"$TIMESTAMP"',
    "source": "billing",
    "data": {
      "transaction_id": "txn_1234567890",
      "amount": 99.95,
      "currency": "USD",
      "customer_email": "alex@example.com"
    }
  }'
```

## Testing

```bash
pytest tests/ -v
```

`tests/test_models.py`, `tests/test_schemas.py`, and the unit tests in `tests/test_replay_protection.py` run without a live server. `tests/test_security.py` and the integration tests in `tests/test_replay_protection.py` send requests to `http://127.0.0.1:8000` and require the service to be running.
