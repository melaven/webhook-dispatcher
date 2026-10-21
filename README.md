# Secure B2B Webhook Dispatcher

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-supported-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

🇬🇧 [English](README.md) | 🇷🇺 [Русский](README.ru.md) | 🇩🇪 [Deutsch](README.de.md) | 🇫🇷 [Français](README.fr.md) | 🇨🇳 [简体中文](README.zh-CN.md)

A FastAPI service for receiving and auditing B2B webhooks, with API-key authentication, timestamp/nonce replay checks, and a separate Excel-to-PDF reporting endpoint.

The repository also contains an HTML report template and a PDF pipeline based on Pandas, Jinja2, and WeasyPrint. This README describes the code as it currently exists; it does not claim production readiness or controls that are not enforced by the implementation.

## What It Does

- Accepts webhook events at `POST /api/v1/webhook/incoming`, validates payloads, and records audit data in SQLite.
- Requires an `X-API-Key` for the webhook and protected statistics endpoints.
- Checks replay-protection headers (`X-Timestamp` and `X-Nonce`) by default.
- Supports an `X-Hub-Signature-256` HMAC-SHA256 header.
- Generates PDF reports from uploaded Excel workbooks and serves the resulting file to the client.
- Runs behind Nginx in the supplied Docker Compose configuration, with per-IP request limiting on API routes.

## Architecture

```mermaid
flowchart LR
    WebhookClient["External Webhook / Client"] -->|HTTP POST| Nginx["Nginx Reverse Proxy<br/>API rate limiting"]
    Nginx -->|/api/v1/webhook/incoming| WebhookAPI["FastAPI Webhook Endpoint"]

    WebhookAPI --> APIKey["Required API-Key Check"]
    APIKey --> Replay["Timestamp + nonce replay check"]
    Replay --> HMAC["Optional HMAC-SHA256 check<br/>see security note"]
    HMAC --> Processor["Webhook validation and processing"]
    Processor --> SQLite[("SQLite<br/>Webhook audit records")]

    ReportClient["Report Client"] -->|Excel upload| Nginx
    Nginx -->|/api/reports/generate| ReportAPI["FastAPI Reports Endpoint"]
    ReportAPI --> Pandas["Pandas<br/>Excel parsing and metrics"]
    Pandas --> Jinja["Jinja2<br/>HTML report template"]
    Jinja --> WeasyPrint["WeasyPrint<br/>PDF rendering"]
    WeasyPrint --> TempFile["Temporary PDF file"]
    TempFile -->|FileResponse download| ReportClient
```

The PDF endpoint returns the generated file directly to the client. The current implementation does **not** upload reports to S3 or another object-storage service.

## Security Behavior and Current Limitations

- **API key:** The webhook and statistics endpoints require the `X-API-Key` header.
- **Replay checks:** The webhook endpoint checks `X-Timestamp` and `X-Nonce` by default. Timestamps older than five minutes are rejected; nonces must be at least 16 characters and are kept in an in-process cache. This cache is not shared between processes and is cleared on restart.
- **HMAC is not currently fail-closed:** The webhook route checks a signature when one is supplied, but a missing signature is allowed and an invalid signature is logged without rejecting the request. Therefore, HMAC must not be represented or relied upon as an enforced authentication gate in the current code.
- **PDF rendering can block the event loop:** The async report endpoints call Pandas and WeasyPrint synchronously. This CPU- and I/O-heavy work is **not currently offloaded with `run_in_threadpool` or a background job**, so report generation can delay other requests handled by the same worker.
- **No object storage:** Generated PDFs are written to temporary files and returned through an HTTP file response.

These implementation details should be addressed and covered by tests before describing the service as production-ready or treating HMAC as a security boundary.

## Quick Start

### Docker Compose

```bash
git clone https://github.com/melaven/webhook-dispatcher.git
cd webhook-dispatcher
cp .env.example .env
# Set unique DISPATCHER_API_KEY and WEBHOOK_SECRET values in .env.
docker compose up --build
```

The Compose configuration publishes Nginx on ports 80 and 443. The API is available through the proxy; for local development, the service can also be started directly:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Send a Signed Test Webhook

The example computes HMAC-SHA256 over the **exact request body bytes** and includes the required API key and replay-protection headers. Set local development credentials first:

```bash
export DISPATCHER_API_KEY='replace-with-your-local-api-key'
export WEBHOOK_SECRET='replace-with-your-local-hmac-secret'

BODY='{"event_type":"lead.created","source":"demo","data":{"name":"Demo User","phone":"+12025550123","email":"demo@example.com"}}'
TIMESTAMP="$(date +%s)"
NONCE="$(python -c 'import secrets; print(secrets.token_hex(16))')"
SIGNATURE="$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$WEBHOOK_SECRET" | awk '{print $NF}')"

curl --fail-with-body -X POST "http://localhost/api/v1/webhook/incoming" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -H "X-Timestamp: $TIMESTAMP" \
  -H "X-Nonce: $NONCE" \
  -H "X-Hub-Signature-256: sha256=$SIGNATURE" \
  --data-binary "$BODY"
```

> **Important:** A valid signature is accepted, but the current endpoint does not reject missing or invalid HMAC signatures. This demo shows how to calculate and send a signature; it does not make HMAC enforcement effective. Do not use the current behavior as proof that unsigned or tampered requests are rejected.

Each request needs a fresh nonce. Replay protection uses an in-memory cache, so it is per process and does not survive restarts.

## Generate a PDF Report

Upload an `.xlsx` or `.xls` workbook (maximum 10 MB) and download the generated PDF:

```bash
curl --fail-with-body -X POST "http://localhost/api/reports/generate" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -F "excel_file=@./sample.xlsx" \
  -F "client_name=Demo Client" \
  --output report.pdf
```

The endpoint parses the workbook with Pandas, calculates report metrics, renders the HTML template with Jinja2, generates a PDF with WeasyPrint, and returns it as a file response. Rendering currently runs synchronously inside the async endpoint and can block that API worker's event loop.

## API Endpoints

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/webhook/incoming` | API key; replay headers required by default; HMAC optional in current implementation | Validate and audit an incoming event |
| `GET` | `/api/v1/stats` | API key | Return webhook statistics |
| `GET` | `/api/v1/security/replay-stats` | API key | Return replay-cache statistics |
| `POST` | `/api/reports/generate` | API key | Generate a PDF from an Excel upload |
| `GET` | `/api/reports/sample` | API key | Generate and download a sample PDF |
| `GET` | `/health` | None | Health check |
| `GET` | `/docs` | None | FastAPI interactive API documentation |

## Technology Stack

- **API:** Python, FastAPI, Pydantic
- **Persistence:** SQLAlchemy async with SQLite for webhook audit records
- **Webhook controls:** API-key validation, HMAC-SHA256 support, timestamp and nonce replay checks
- **Reporting:** Pandas, Jinja2, WeasyPrint
- **Edge and packaging:** Nginx, Docker Compose

Redis is included in the supplied Compose configuration, but the current replay nonce cache is process-local; this README does not claim Redis-backed replay protection.

## Tests and Further Documentation

Run the repository's automated tests from the project root:

```bash
pytest -q
```

- [Testing guide](TESTING.md)
- [Replay protection guide](REPLAY_PROTECTION_GUIDE.md)
- [License](LICENSE)
