# Secure B2B Webhook Dispatcher

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-supported-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

🇬🇧 [English](README.md) | 🇷🇺 [Русский](README.ru.md) | 🇩🇪 [Deutsch](README.de.md) | 🇫🇷 [Français](README.fr.md) | 🇨🇳 [简体中文](README.zh-CN.md)

Ein FastAPI-Dienst zum Empfang und zur Protokollierung von B2B-Webhooks mit API-Key-Authentifizierung, Timestamp-/Nonce-Prüfungen gegen Replay-Angriffe und einem separaten Endpunkt zur PDF-Berichterstellung aus Excel-Dateien.

Das Repository enthält außerdem eine HTML-Berichtsvorlage und eine PDF-Pipeline mit Pandas, Jinja2 und WeasyPrint. Diese README beschreibt den tatsächlichen Stand des Codes und behauptet weder Produktionsreife noch Sicherheitsmaßnahmen, die nicht implementiert sind.

## Funktionen

- Nimmt Ereignisse unter `POST /api/v1/webhook/incoming` entgegen, validiert die Nutzdaten und protokolliert sie in SQLite.
- Erfordert den Header `X-API-Key` für den Webhook- und die geschützten Statistik-Endpunkte.
- Prüft standardmäßig die Replay-Schutz-Header `X-Timestamp` und `X-Nonce`.
- Unterstützt den HMAC-SHA256-Header `X-Hub-Signature-256`.
- Erstellt PDF-Berichte aus hochgeladenen Excel-Dateien und liefert die Datei an den Client zurück.
- Läuft in der bereitgestellten Docker-Compose-Konfiguration hinter Nginx; API-Routen unterliegen einer IP-basierten Ratenbegrenzung.

## Architektur

```mermaid
flowchart LR
    WebhookClient["Externer Webhook / Client"] -->|HTTP POST| Nginx["Nginx Reverse Proxy<br/>API-Ratenbegrenzung"]
    Nginx -->|/api/v1/webhook/incoming| WebhookAPI["FastAPI Webhook-Endpunkt"]

    WebhookAPI --> APIKey["Obligatorische API-Key-Prüfung"]
    APIKey --> Replay["Timestamp- und Nonce-Prüfung"]
    Replay --> HMAC["Optionale HMAC-SHA256-Prüfung<br/>siehe Sicherheitshinweis"]
    HMAC --> Processor["Webhook-Validierung und Verarbeitung"]
    Processor --> SQLite[("SQLite<br/>Webhook-Auditprotokoll")]

    ReportClient["Berichts-Client"] -->|Excel-Upload| Nginx
    Nginx -->|/api/reports/generate| ReportAPI["FastAPI-Berichts-Endpunkt"]
    ReportAPI --> Pandas["Pandas<br/>Excel-Verarbeitung und Kennzahlen"]
    Pandas --> Jinja["Jinja2<br/>HTML-Berichtsvorlage"]
    Jinja --> WeasyPrint["WeasyPrint<br/>PDF-Erzeugung"]
    WeasyPrint --> TempFile["Temporäre PDF-Datei"]
    TempFile -->|Download via FileResponse| ReportClient
```

Der PDF-Endpunkt liefert die erzeugte Datei direkt an den Client zurück. Die aktuelle Implementierung lädt Berichte **nicht** zu S3 oder einem anderen Objektspeicher hoch.

## Sicherheitsverhalten und aktuelle Einschränkungen

- **API-Key:** Der Webhook- und die Statistik-Endpunkte erfordern den Header `X-API-Key`.
- **Replay-Schutz:** Der Webhook-Endpunkt prüft standardmäßig `X-Timestamp` und `X-Nonce`. Zeitstempel, die älter als fünf Minuten sind, werden abgelehnt. Nonces müssen mindestens 16 Zeichen lang sein und werden in einem prozesslokalen Cache gespeichert. Dieser Cache wird nicht zwischen Prozessen geteilt und beim Neustart geleert.
- **HMAC erzwingt derzeit kein Fail-Closed-Verhalten:** Eine übermittelte Signatur wird geprüft. Eine fehlende Signatur wird jedoch zugelassen, und eine ungültige Signatur wird lediglich protokolliert, ohne die Anfrage abzulehnen. Die aktuelle Implementierung darf daher nicht als verpflichtende HMAC-Authentifizierung dargestellt oder verwendet werden.
- **PDF-Rendering kann den Event Loop blockieren:** Die asynchronen Berichts-Endpunkte rufen Pandas und WeasyPrint synchron auf. Diese rechen- und I/O-intensive Arbeit wird derzeit **weder mit `run_in_threadpool` noch als Hintergrundaufgabe ausgelagert** und kann andere Anfragen desselben Workers verzögern.
- **Kein Objektspeicher:** PDFs werden in temporären Dateien erzeugt und als HTTP-Dateiantwort zurückgegeben.

Vor einer Aussage zur Produktionsreife oder der Verwendung von HMAC als Sicherheitsgrenze sollten diese Einschränkungen behoben und die Änderungen getestet werden.

## Schnellstart

### Docker Compose

```bash
git clone https://github.com/melaven/webhook-dispatcher.git
cd webhook-dispatcher
cp .env.example .env
# Setzen Sie eindeutige Werte für DISPATCHER_API_KEY und WEBHOOK_SECRET in .env.
docker compose up --build
```

Die Compose-Konfiguration veröffentlicht Nginx auf den Ports 80 und 443. Die API ist über den Proxy erreichbar. Für die lokale Entwicklung kann der Dienst direkt gestartet werden:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Signierten Test-Webhook senden

Das Beispiel berechnet HMAC-SHA256 über die **exakten Bytes des Request-Bodys** und sendet den erforderlichen API-Key sowie die Replay-Schutz-Header. Legen Sie zunächst lokale Zugangsdaten fest:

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

> **Wichtig:** Eine gültige Signatur wird akzeptiert, aber der aktuelle Endpunkt lehnt fehlende oder ungültige HMAC-Signaturen nicht ab. Dieses Beispiel zeigt, wie eine Signatur berechnet und übertragen wird; es macht die HMAC-Prüfung nicht verpflichtend. Dies ist kein Nachweis dafür, dass unsignierte oder veränderte Anfragen abgelehnt werden.

Verwenden Sie für jede Anfrage eine neue Nonce. Der Replay-Schutz verwendet einen prozesslokalen Cache, der nur innerhalb eines Prozesses gilt und Neustarts nicht übersteht.

## PDF-Bericht erstellen

Laden Sie eine `.xlsx`- oder `.xls`-Datei mit maximal 10 MB hoch und laden Sie das erzeugte PDF herunter:

```bash
curl --fail-with-body -X POST "http://localhost/api/reports/generate" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -F "excel_file=@./sample.xlsx" \
  -F "client_name=Demo Client" \
  --output report.pdf
```

Der Endpunkt verarbeitet die Arbeitsmappe mit Pandas, berechnet Kennzahlen, rendert das HTML mit Jinja2, erzeugt ein PDF mit WeasyPrint und liefert es als Dateiantwort zurück. Das Rendering läuft derzeit synchron im asynchronen Endpunkt und kann den Event Loop des betreffenden API-Workers blockieren.

## API-Endpunkte

| Methode | Endpunkt | Authentifizierung | Zweck |
|---|---|---|---|
| `POST` | `/api/v1/webhook/incoming` | API-Key; Replay-Header standardmäßig erforderlich; HMAC derzeit optional | Eingehendes Ereignis validieren und protokollieren |
| `GET` | `/api/v1/stats` | API-Key | Webhook-Statistiken abrufen |
| `GET` | `/api/v1/security/replay-stats` | API-Key | Statistiken des Replay-Caches abrufen |
| `POST` | `/api/reports/generate` | API-Key | PDF aus einem Excel-Upload erstellen |
| `GET` | `/api/reports/sample` | API-Key | Beispiel-PDF erstellen und herunterladen |
| `GET` | `/health` | Keine | Health-Check |
| `GET` | `/docs` | Keine | Interaktive FastAPI-Dokumentation |

## Technologie-Stack

- **API:** Python, FastAPI, Pydantic
- **Persistenz:** Asynchrones SQLAlchemy mit SQLite für Webhook-Auditdaten
- **Webhook-Kontrollen:** API-Key-Prüfung, HMAC-SHA256-Unterstützung, Timestamp- und Nonce-Replay-Prüfung
- **Berichte:** Pandas, Jinja2, WeasyPrint
- **Edge und Packaging:** Nginx, Docker Compose

Redis ist in der bereitgestellten Compose-Konfiguration enthalten. Der aktuelle Nonce-Cache ist jedoch prozesslokal; eine Redis-basierte Replay-Schutzfunktion wird hier nicht behauptet.

## Tests und weitere Dokumentation

Führen Sie die automatisierten Tests im Projektstammverzeichnis aus:

```bash
pytest -q
```

- [Testanleitung](TESTING.md)
- [Anleitung zum Replay-Schutz](REPLAY_PROTECTION_GUIDE.md)
- [Lizenz](LICENSE)
