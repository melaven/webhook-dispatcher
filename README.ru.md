# Secure B2B Webhook Dispatcher

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-supported-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

🇬🇧 [English](README.md) | 🇷🇺 [Русский](README.ru.md) | 🇩🇪 [Deutsch](README.de.md) | 🇫🇷 [Français](README.fr.md) | 🇨🇳 [简体中文](README.zh-CN.md)

FastAPI-сервис для приёма и аудита B2B-вебхуков с аутентификацией по API-ключу, проверкой времени и nonce для защиты от повторного воспроизведения запросов, а также отдельным эндпоинтом для создания PDF-отчётов из Excel.

В репозитории также есть HTML-шаблон отчёта и PDF-конвейер на Pandas, Jinja2 и WeasyPrint. README описывает текущее состояние кода и не заявляет о готовности к production или о мерах защиты, которых нет в реализации.

## Возможности

- Принимает события на `POST /api/v1/webhook/incoming`, проверяет полезную нагрузку и сохраняет данные аудита в SQLite.
- Требует заголовок `X-API-Key` для вебхука и защищённых эндпоинтов статистики.
- По умолчанию проверяет заголовки защиты от повторного воспроизведения `X-Timestamp` и `X-Nonce`.
- Поддерживает заголовок HMAC-SHA256 `X-Hub-Signature-256`.
- Создаёт PDF-отчёты из загруженных Excel-файлов и возвращает результат клиенту.
- Работает за Nginx в предоставленной конфигурации Docker Compose; для API-маршрутов настроено ограничение запросов по IP.

## Архитектура

```mermaid
flowchart LR
    WebhookClient["Внешний вебхук / клиент"] -->|HTTP POST| Nginx["Nginx Reverse Proxy<br/>Ограничение частоты запросов API"]
    Nginx -->|/api/v1/webhook/incoming| WebhookAPI["Эндпоинт вебхуков FastAPI"]

    WebhookAPI --> APIKey["Обязательная проверка API-ключа"]
    APIKey --> Replay["Проверка времени и nonce"]
    Replay --> HMAC["Необязательная проверка HMAC-SHA256<br/>см. примечание о безопасности"]
    HMAC --> Processor["Проверка и обработка вебхука"]
    Processor --> SQLite[("SQLite<br/>Журнал аудита вебхуков")]

    ReportClient["Клиент отчётов"] -->|Загрузка Excel| Nginx
    Nginx -->|/api/reports/generate| ReportAPI["Эндпоинт отчётов FastAPI"]
    ReportAPI --> Pandas["Pandas<br/>Чтение Excel и расчёт метрик"]
    Pandas --> Jinja["Jinja2<br/>HTML-шаблон отчёта"]
    Jinja --> WeasyPrint["WeasyPrint<br/>Создание PDF"]
    WeasyPrint --> TempFile["Временный PDF-файл"]
    TempFile -->|Загрузка через FileResponse| ReportClient
```

Эндпоинт PDF возвращает сгенерированный файл клиенту напрямую. Текущая реализация **не загружает отчёты в S3 или другое объектное хранилище**.

## Поведение безопасности и текущие ограничения

- **API-ключ:** эндпоинт вебхуков и эндпоинты статистики требуют заголовок `X-API-Key`.
- **Защита от повторного воспроизведения:** по умолчанию эндпоинт вебхуков проверяет `X-Timestamp` и `X-Nonce`. Запросы старше пяти минут отклоняются; длина nonce должна быть не менее 16 символов. Использованные nonce хранятся во внутрипроцессном кэше, который не разделяется между процессами и очищается при перезапуске.
- **HMAC сейчас не обеспечивает fail-closed поведение:** маршрут проверяет подпись, если она передана, но допускает запрос без подписи, а неверная подпись лишь записывается в журнал и не приводит к отклонению запроса. Поэтому текущую реализацию нельзя описывать или использовать как обязательный механизм аутентификации на основе HMAC.
- **Рендеринг PDF может блокировать event loop:** async-эндпоинты отчётов синхронно вызывают Pandas и WeasyPrint. Эта ресурсоёмкая работа **сейчас не вынесена в `run_in_threadpool` или фоновую задачу** и может задерживать обработку других запросов тем же worker-процессом.
- **Объектного хранилища нет:** PDF создаются во временных файлах и возвращаются в HTTP-ответе.

До заявления о готовности к production или использования HMAC как границы безопасности следует устранить эти ограничения и покрыть исправления тестами.

## Быстрый запуск

### Docker Compose

```bash
git clone https://github.com/melaven/webhook-dispatcher.git
cd webhook-dispatcher
cp .env.example .env
# Установите уникальные значения DISPATCHER_API_KEY и WEBHOOK_SECRET в .env.
docker compose up --build
```

Конфигурация Compose публикует Nginx на портах 80 и 443. API доступен через прокси. Для локальной разработки можно запустить сервис напрямую:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Отправка тестового вебхука с HMAC

Пример вычисляет HMAC-SHA256 по **точным байтам тела запроса** и добавляет обязательный API-ключ и заголовки защиты от повторного воспроизведения. Сначала задайте локальные учётные данные:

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

> **Важно:** корректная подпись принимается, но текущий эндпоинт не отклоняет запросы с отсутствующей или неверной HMAC-подписью. Пример показывает, как сформировать и отправить подпись, но не делает её проверку обязательной. Не считайте это доказательством отклонения неподписанных или изменённых запросов.

Для каждого запроса нужен новый nonce. Защита от повторного воспроизведения использует внутрипроцессный кэш: он действует только в пределах одного процесса и не сохраняется после перезапуска.

## Создание PDF-отчёта

Загрузите книгу `.xlsx` или `.xls` размером не более 10 МБ и скачайте PDF:

```bash
curl --fail-with-body -X POST "http://localhost/api/reports/generate" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -F "excel_file=@./sample.xlsx" \
  -F "client_name=Demo Client" \
  --output report.pdf
```

Эндпоинт обрабатывает книгу с помощью Pandas, рассчитывает метрики отчёта, формирует HTML через Jinja2, создаёт PDF с помощью WeasyPrint и возвращает его как файл. Сейчас рендеринг выполняется синхронно внутри async-эндпоинта и может блокировать event loop соответствующего API-worker.

## API

| Метод | Эндпоинт | Аутентификация | Назначение |
|---|---|---|---|
| `POST` | `/api/v1/webhook/incoming` | API-ключ; по умолчанию нужны заголовки защиты от повторов; HMAC сейчас необязателен | Проверить и записать входящее событие |
| `GET` | `/api/v1/stats` | API-ключ | Получить статистику вебхуков |
| `GET` | `/api/v1/security/replay-stats` | API-ключ | Получить статистику кэша защиты от повторов |
| `POST` | `/api/reports/generate` | API-ключ | Создать PDF из загруженного Excel-файла |
| `GET` | `/api/reports/sample` | API-ключ | Создать и скачать демонстрационный PDF |
| `GET` | `/health` | Не требуется | Проверка работоспособности |
| `GET` | `/docs` | Не требуется | Интерактивная документация FastAPI |

## Технологический стек

- **API:** Python, FastAPI, Pydantic
- **Хранение:** асинхронный SQLAlchemy и SQLite для аудита вебхуков
- **Контроль вебхуков:** проверка API-ключа, поддержка HMAC-SHA256, проверки времени и nonce для защиты от повторов
- **Отчёты:** Pandas, Jinja2, WeasyPrint
- **Периметр и упаковка:** Nginx, Docker Compose

Redis присутствует в конфигурации Compose, однако кэш nonce в текущей реализации локален для процесса. В README не заявляется, что защита от повторов работает через Redis.

## Тесты и дополнительная документация

Запустите автоматические тесты из корневой папки проекта:

```bash
pytest -q
```

- [Руководство по тестированию](TESTING.md)
- [Руководство по защите от повторов](REPLAY_PROTECTION_GUIDE.md)
- [Лицензия](LICENSE)
