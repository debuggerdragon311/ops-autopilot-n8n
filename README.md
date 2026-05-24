<div align="center">

# inbox-pilot

**Self-hosted email automation — classify, log, and alert on every inbox message. One `docker compose up -d` to run.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/built%20with-n8n-orange.svg)](https://n8n.io)
[![Docker](https://img.shields.io/badge/docker-compose-blue.svg)](docker-compose.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---
</div>

<p align="center">
  <img src="workflows/ss.png" alt="Lead Intel System — Operator Dashboard" width="100%" />
</p>

---

## What it does

inbox-pilot watches your Gmail inbox every 60 seconds. Each new email is classified into one of four categories — **order**, **support**, **invoice**, or **other** — then logged to a Google Sheet and pushed to Telegram as an alert.

```
Gmail inbox
    │
    ▼  every 60 s
Deduplicate ──► Classify (keyword or Ollama AI)
                    │
          ┌─────────┴─────────┐
     Google Sheets        Telegram alert
     (audit log)       [SUPPORT] from john@acme.com
```

Everything runs on your own server. No SaaS subscriptions, no data leaving your infrastructure.

---

## Quick start

**Prerequisites:** a Linux server (or local machine) with Docker + Docker Compose installed, and a domain pointing to it.

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/inbox-pilot.git
cd inbox-pilot

# 2. Configure
cp .env.example .env
$EDITOR .env          # fill in 6 values — see comments inside

# 3. Start
docker compose up -d

# 4. Open n8n
# https://YOUR_DOMAIN  →  create owner account  →  import workflow

# 5. Import workflow
# n8n → ⋮ menu → Import from file → workflows/ops-autopilot.json
```

Full step-by-step: [docs/setup.md](docs/setup.md)

---

## Features

- **Gmail IMAP** — polls inbox, marks as read, deduplicates via workflow static data
- **Dual classifier** — fast keyword classifier by default; switch to a local Ollama LLM with one toggle
- **Google Sheets logging** — appends Timestamp, From, Subject, Category, Score, Preview, UID per email
- **Telegram alerts** — instant push: `[SUPPORT] New email from john@acme.com — "Our integration is broken"`
- **Status dashboard** — read-only HTML page for non-technical teammates, no login required
- **Auto HTTPS** — Caddy fetches and renews Let's Encrypt certs automatically
- **Scale-ready** — flip one env var to enable n8n queue mode with worker replicas

---

## Architecture

```
┌─────────────────────── Your server ───────────────────────────┐
│                                                               │
│   Caddy (443) ──► n8n :5678 ◄──► PostgreSQL                   │
│                        │                                      │
│                      Redis  ──  n8n-worker (queue mode)       │
│                        │                                      │
│                    Ollama (optional, --profile ai)            │
│                                                               │
└───────────────────────────────────────────────────────────────┘
         │ webhook /status          │ active workflow
         ▼                          ▼
   status-page/               Gmail IMAP
   index.html              Google Sheets
   (public, no login)         Telegram
```

| Service | Image | Purpose |
|---|---|---|
| Caddy | `caddy:2-alpine` | Reverse proxy, auto HTTPS |
| n8n | `n8nio/n8n:latest` | Workflow engine + UI |
| PostgreSQL | `postgres:16-alpine` | Execution history, credentials |
| Redis | `redis:7-alpine` | Job queue (enables worker scaling) |
| Ollama | `ollama/ollama:latest` | Optional local LLM classifier |

---

## Configuration

All config lives in `.env`. Copy `.env.example`, fill in the required values:

| Variable | Required | Description |
|---|---|---|
| `DOMAIN` | ✅ | Your domain, e.g. `inbox-pilot.yourdomain.com` |
| `POSTGRES_PASSWORD` | ✅ | Database password |
| `N8N_ENCRYPTION_KEY` | ✅ | Credential encryption key (`openssl rand -hex 32`) |
| `N8N_JWT_SECRET` | ✅ | Session token secret (`openssl rand -hex 32`) |
| `REDIS_PASSWORD` | ✅ | Redis auth password |
| `TIMEZONE` | — | Default `UTC` |
| `EXECUTIONS_MODE` | — | `regular` (default) or `queue` |

Full reference: [docs/configuration.md](docs/configuration.md)

---

## Scaling

| Stage | Config | Capacity |
|---|---|---|
| Single node | `EXECUTIONS_MODE=regular` (default) | ~500 emails/day |
| Queue mode | `EXECUTIONS_MODE=queue` + `--profile queue` | ~10k emails/day |
| Swarm / K8s | `docker stack deploy` | unlimited |

Details: [docs/scaling.md](docs/scaling.md)

---

## Using Ollama (AI classifier)

```bash
# Start with Ollama sidecar
docker compose --profile ai up -d

# Pull a model (once)
docker exec inbox-pilot-ollama ollama pull llama3.2
```

Then in n8n: enable `Ollama Classify` node, disable `Keyword Classify`. No other changes needed — Ollama is reachable at `http://ollama:11434` inside the Docker network.

---

## Status page

Open `status-page/index.html` in any browser. Paste your n8n webhook URL once and it auto-polls every 30 seconds, showing live category counts and the last 20 processed emails. No login, no n8n access needed — safe to share with the whole team.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and feature requests via GitHub Issues.

---

## License

[MIT](LICENSE) — free to use, modify, and distribute.

---

## Author

<div align="center">

**Soumyajit Bala**

*Systems engineer. I build automation infrastructure, AI pipelines, and local-first tools.*

[![Email](https://img.shields.io/badge/Email-soumyajit@zelkyr.dev-333?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soumyajit@zelkyr.dev)
[![GitHub](https://img.shields.io/badge/GitHub-debuggerdragon311-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/debuggerdragon311)

**Need a custom automation pipeline, AI integration, or data extraction system built?**
Reach out at [soumyajit@zelkyr.dev](mailto:soumyajit@zelkyr.dev) <<

</div>

---

<div align="center">
  <sub>All inference runs locally self-hosted. Nothing leaves your machine.</sub>
</div>