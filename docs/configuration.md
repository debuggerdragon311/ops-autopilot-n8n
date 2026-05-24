# Configuration reference

All configuration lives in `.env`. Copy `.env.example` to `.env` and edit it before running `docker compose up -d`.

---

## Environment variables

### Required

| Variable | Example | Description |
|---|---|---|
| `DOMAIN` | `inbox-pilot.example.com` | Domain Caddy serves n8n on. Must have a DNS A record pointing to your server before first start — Caddy auto-fetches the TLS cert. |
| `POSTGRES_PASSWORD` | `s3cur3pass!` | PostgreSQL password. Used by both the `postgres` and `n8n` containers. Set before first run — changing it later requires a DB migration. |
| `REDIS_PASSWORD` | `r3dispass!` | Redis auth password. Used by n8n and n8n-worker. Required even in single-node mode. |
| `N8N_ENCRYPTION_KEY` | *(32-byte hex)* | Encrypts all stored credentials. Generate with `openssl rand -hex 32`. **Critical:** back this up — losing it means losing access to all saved credentials. |
| `N8N_JWT_SECRET` | *(32-byte hex)* | Signs user session tokens. Generate with `openssl rand -hex 32`. |

### Optional

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_DB` | `n8n` | Database name. |
| `POSTGRES_USER` | `n8n` | Database user. |
| `TIMEZONE` | `UTC` | Used by n8n for schedule triggers and log timestamps. Full list: [tz database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). |
| `EXECUTIONS_MODE` | `regular` | `regular` for single-process mode. Set to `queue` to enable worker scaling — requires `--profile queue`. |
| `WORKER_REPLICAS` | `2` | Number of `n8n-worker` containers in queue mode. Ignored when `EXECUTIONS_MODE=regular`. |
| `N8N_LOG_LEVEL` | `info` | Log verbosity: `error` / `warn` / `info` / `verbose` / `debug`. |

---

## Docker Compose profiles

Profiles let you opt into optional services without editing the main compose file.

```bash
# Default: Caddy + n8n + Postgres + Redis only
docker compose up -d

# Add Ollama (local LLM for AI classification)
docker compose --profile ai up -d

# Add n8n worker replicas (queue mode)
# Requires EXECUTIONS_MODE=queue in .env
docker compose --profile queue up -d

# Both Ollama and queue mode
docker compose --profile ai --profile queue up -d
```

---

## Workflow settings

These are set inside n8n, not in `.env`.

### Classifier mode

The workflow has two classifier nodes. Only one should be active at a time:

| Node | Default | When to use |
|---|---|---|
| `Keyword Classify` | Active | Zero latency, works offline, no GPU needed. Good for 95% of use cases. |
| `Ollama Classify` | Disabled | Better accuracy on ambiguous emails. Requires `--profile ai` and a pulled model. |

To switch: right-click the node you want to activate → **Enable**. Right-click the other → **Disable**.

### Keyword classifier categories

The keyword classifier scores emails by counting how many category keywords appear in the subject + first 500 characters of body. Highest score wins; ties default to `other`.

Default keyword sets (edit in the `Keyword Classify` Code node):

| Category | Keywords |
|---|---|
| `order` | order, purchase, bought, buy, shipment, shipped, delivery, tracking, receipt, confirmation, item, product, cart, checkout |
| `support` | help, support, issue, problem, broken, error, bug, not working, urgent, ticket, crash, down, fail, cannot, unable |
| `invoice` | invoice, payment, due, billing, overdue, statement, amount due, pay now, balance, subscription, renewal, charge |
| `other` | *(fallback — anything that scores 0 across all categories)* |

To add or change keywords: open the `Keyword Classify` node → edit the `rules` object in the code.

### Ollama model

Default model: `llama3.2`. To use a different model:

1. Pull it: `docker exec inbox-pilot-ollama ollama pull <model-name>`
2. Open the `Ollama Classify` node → edit the `"model"` field in the JSON body

Recommended models by use case:
- `llama3.2` — fast, good for classification (default)
- `mistral` — slightly higher accuracy, more RAM
- `phi3` — very fast, lower RAM, good for Raspberry Pi

### Polling interval

Default: 60 seconds. To change it: open the `Every 60 seconds` node → adjust the interval. Keep it above 30 seconds to avoid Gmail rate limits.

### Google Sheet columns

The `Log to Google Sheets` node appends these columns in order:

| Column | Source | Description |
|---|---|---|
| Timestamp | `$now.toISO()` | ISO 8601 UTC timestamp of processing |
| From | `$json.fromEmail` | Sender email address (display name stripped) |
| Subject | `$json.subject` | Email subject line |
| Category | `$json.category` | `order` / `support` / `invoice` / `other` |
| Score | `$json.categoryScore` | Number of keyword hits (keyword mode) or `1` (Ollama) |
| Preview | `$json.preview` | First 200 characters of plain-text body |
| UID | `$json.uid` | IMAP UID — used by the deduplicator |

To add columns: edit the `columns.value` mapping in the `Log to Google Sheets` node and add the corresponding column header to your Sheet.

### Telegram alert format

Default format:
```
[SUPPORT] New email from john@acme.com — "Our integration is broken"
```

To change the format: open the `Telegram Alert` node → edit the `Text` field expression. Available variables: `$json.category`, `$json.fromEmail`, `$json.subject`, `$json.preview`.

---

## Volumes

Named Docker volumes persist all data across container restarts:

| Volume | Contents | Backup priority |
|---|---|---|
| `inbox-pilot-postgres-data` | All n8n data: workflows, credentials, execution history | 🔴 Critical |
| `inbox-pilot-n8n-data` | n8n config, binary data, static workflow state | 🔴 Critical |
| `inbox-pilot-caddy-data` | TLS certificates | 🟡 Medium (auto-renewed if lost) |
| `inbox-pilot-redis-data` | Job queue state | 🟢 Low (recovers on restart) |
| `inbox-pilot-ollama-models` | Downloaded LLM model weights | 🟢 Low (re-pull if lost) |

**Backup command:**
```bash
# Stop n8n, dump Postgres, restart
docker compose stop n8n
docker exec inbox-pilot-postgres pg_dump -U n8n n8n > backup_$(date +%Y%m%d).sql
docker compose start n8n
```

---

## Networks

| Network | Type | Contains |
|---|---|---|
| `inbox-pilot-proxy` | External | Caddy, n8n |
| `inbox-pilot-internal` | Internal (no internet) | n8n, Postgres, Redis, Ollama, worker |

The `internal: true` flag means Postgres and Redis have no direct internet access — they can only be reached by containers on the same network.
