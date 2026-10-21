# Secure B2B Webhook Dispatcher

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-supported-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)

🇬🇧 [English](README.md) | 🇷🇺 [Русский](README.ru.md) | 🇩🇪 [Deutsch](README.de.md) | 🇫🇷 [Français](README.fr.md) | 🇨🇳 [简体中文](README.zh-CN.md)

这是一个用于接收和审计 B2B Webhook 的 FastAPI 服务，支持 API 密钥认证、时间戳与 nonce 防重放检查，并提供独立的 Excel 转 PDF 报告接口。

仓库还包含 HTML 报告模板，以及基于 Pandas、Jinja2 和 WeasyPrint 的 PDF 处理流程。本 README 描述当前代码实际实现的行为，不宣称项目已达到生产就绪状态，也不声称具备代码中尚未落实的安全控制。

## 功能

- 通过 `POST /api/v1/webhook/incoming` 接收事件、验证请求数据，并将审计记录保存到 SQLite。
- Webhook 和受保护的统计接口要求提供 `X-API-Key` 请求头。
- 默认检查防重放请求头 `X-Timestamp` 和 `X-Nonce`。
- 支持 `X-Hub-Signature-256` HMAC-SHA256 请求头。
- 从上传的 Excel 文件生成 PDF 报告，并将文件返回给客户端。
- 在提供的 Docker Compose 配置中通过 Nginx 运行；API 路由配置了基于 IP 的请求频率限制。

## 架构

```mermaid
flowchart LR
    WebhookClient["外部 Webhook / 客户端"] -->|HTTP POST| Nginx["Nginx 反向代理<br/>API 请求限流"]
    Nginx -->|/api/v1/webhook/incoming| WebhookAPI["FastAPI Webhook 接口"]

    WebhookAPI --> APIKey["必需的 API 密钥校验"]
    APIKey --> Replay["时间戳 + nonce 防重放检查"]
    Replay --> HMAC["可选的 HMAC-SHA256 校验<br/>参见安全说明"]
    HMAC --> Processor["Webhook 验证与处理"]
    Processor --> SQLite[("SQLite<br/>Webhook 审计记录")]

    ReportClient["报表客户端"] -->|上传 Excel| Nginx
    Nginx -->|/api/reports/generate| ReportAPI["FastAPI 报表接口"]
    ReportAPI --> Pandas["Pandas<br/>解析 Excel 并计算指标"]
    Pandas --> Jinja["Jinja2<br/>HTML 报告模板"]
    Jinja --> WeasyPrint["WeasyPrint<br/>生成 PDF"]
    WeasyPrint --> TempFile["临时 PDF 文件"]
    TempFile -->|通过 FileResponse 下载| ReportClient
```

PDF 接口会将生成的文件直接返回给客户端。当前实现**不会**将报告上传到 S3 或其他对象存储服务。

## 安全行为与当前限制

- **API 密钥：** Webhook 和统计接口要求提供 `X-API-Key` 请求头。
- **防重放检查：** Webhook 接口默认检查 `X-Timestamp` 和 `X-Nonce`。超过五分钟的时间戳会被拒绝；nonce 长度至少为 16 个字符，并保存在当前进程的内存缓存中。该缓存不在多个进程之间共享，服务重启后也会清空。
- **当前 HMAC 检查并非 fail-closed：** 请求提供签名时会进行验证，但缺少签名的请求仍会被允许；签名无效时只记录日志，不会拒绝请求。因此，当前实现不能被描述或用作强制的 HMAC 身份验证机制。
- **PDF 渲染可能阻塞事件循环：** 异步报表接口会同步调用 Pandas 和 WeasyPrint。目前这些 CPU 和 I/O 密集型操作**没有通过 `run_in_threadpool` 或后台任务卸载**，因此可能延迟同一 worker 处理的其他请求。
- **没有对象存储：** PDF 会写入临时文件，并通过 HTTP 文件响应返回。

在宣称项目已具备生产就绪能力，或将 HMAC 作为安全边界之前，应先解决这些限制并为修复添加测试。

## 快速开始

### Docker Compose

```bash
git clone https://github.com/melaven/webhook-dispatcher.git
cd webhook-dispatcher
cp .env.example .env
# 在 .env 中设置唯一的 DISPATCHER_API_KEY 和 WEBHOOK_SECRET。
docker compose up --build
```

Compose 配置会在 80 和 443 端口发布 Nginx。API 通过代理访问；本地开发时也可以直接启动服务：

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## 发送带 HMAC 签名的测试 Webhook

以下示例对**请求正文的确切字节内容**计算 HMAC-SHA256，并附带必需的 API 密钥及防重放请求头。请先设置本地凭据：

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

> **重要提示：** 当前接口会接受有效签名，但不会拒绝缺少 HMAC 签名或签名无效的请求。此示例仅演示如何计算和发送签名，并不会让 HMAC 校验变成强制要求。请勿据此认为无签名或被篡改的请求会遭到拒绝。

每个请求都必须使用新的 nonce。防重放机制使用进程内存缓存，仅在当前进程范围内生效，且服务重启后不会保留。

## 生成 PDF 报告

上传最大 10 MB 的 `.xlsx` 或 `.xls` 工作簿并下载生成的 PDF：

```bash
curl --fail-with-body -X POST "http://localhost/api/reports/generate" \
  -H "X-API-Key: $DISPATCHER_API_KEY" \
  -F "excel_file=@./sample.xlsx" \
  -F "client_name=Demo Client" \
  --output report.pdf
```

接口使用 Pandas 读取工作簿并计算报告指标，通过 Jinja2 渲染 HTML，再由 WeasyPrint 生成 PDF，最后以文件响应返回。当前渲染在异步接口中同步执行，可能阻塞相应 API worker 的事件循环。

## API 接口

| 方法 | 接口 | 认证 | 用途 |
|---|---|---|---|
| `POST` | `/api/v1/webhook/incoming` | API 密钥；默认要求防重放请求头；当前 HMAC 为可选 | 验证并审计接收的事件 |
| `GET` | `/api/v1/stats` | API 密钥 | 获取 Webhook 统计信息 |
| `GET` | `/api/v1/security/replay-stats` | API 密钥 | 获取防重放缓存统计信息 |
| `POST` | `/api/reports/generate` | API 密钥 | 根据上传的 Excel 文件生成 PDF |
| `GET` | `/api/reports/sample` | API 密钥 | 生成并下载示例 PDF |
| `GET` | `/health` | 无 | 健康检查 |
| `GET` | `/docs` | 无 | FastAPI 交互式 API 文档 |

## 技术栈

- **API：** Python、FastAPI、Pydantic
- **持久化：** 异步 SQLAlchemy 和 SQLite，用于保存 Webhook 审计记录
- **Webhook 控制：** API 密钥校验、HMAC-SHA256 支持、时间戳和 nonce 防重放检查
- **报表：** Pandas、Jinja2、WeasyPrint
- **网络边缘与部署：** Nginx、Docker Compose

提供的 Compose 配置中包含 Redis，但当前 nonce 缓存仅保存在进程内存中。本 README 不宣称防重放机制由 Redis 提供支持。

## 测试与更多文档

在项目根目录运行自动化测试：

```bash
pytest -q
```

- [测试指南](TESTING.md)
- [防重放保护指南](REPLAY_PROTECTION_GUIDE.md)
- [许可证](LICENSE)
