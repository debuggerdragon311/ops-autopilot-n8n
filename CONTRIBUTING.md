# Contributing

Thanks for your interest in inbox-pilot. Contributions of all kinds are welcome — bug fixes, new features, documentation improvements, and workflow enhancements.

---

## Ways to contribute

- **Bug report** — open an issue using the bug template
- **Feature request** — open an issue using the feature template
- **Code/workflow PR** — fork, branch, change, open PR
- **Docs improvement** — edit any file in `docs/` or `README.md`

---

## Development setup

### 1. Fork and clone

```bash
git clone https://github.com/YOUR_USERNAME/inbox-pilot.git
cd inbox-pilot
```

### 2. Run locally

```bash
# Minimal local stack — no Caddy, no Postgres, SQLite only
cat > docker-compose.local.yml << 'EOF'
version: "3.8"
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_SECURE_COOKIE=false
      - GENERIC_TIMEZONE=UTC
      - N8N_LOG_LEVEL=debug
      - N8N_DIAGNOSTICS_ENABLED=false
    volumes:
      - n8n_local:/home/node/.n8n
volumes:
  n8n_local:
EOF

docker compose -f docker-compose.local.yml up -d
# Open http://localhost:5678
```

### 3. Import the workflow

n8n → ⋮ → Import from file → `workflows/ops-autopilot.json`

### 4. Test without live credentials

Add a **Manual Trigger** node before `Deduplicate` and inject fake email data:
```json
{
  "subject": "Our login is broken",
  "from": "test@acme.com",
  "text": "urgent help needed",
  "uid": "test-001"
}
```

This lets you test the classify → route → static data path without Gmail, Sheets, or Telegram.

---

## Making workflow changes

n8n workflows are edited visually. The source-of-truth file is `workflows/ops-autopilot.json`.

After making changes on the canvas:
1. n8n → ⋮ → Export → Download
2. Replace `workflows/ops-autopilot.json` with the downloaded file
3. Commit the updated JSON

>**Important:** before exporting, make sure no real credentials or personal data are embedded in the workflow. n8n stores credential IDs (not secrets) in the JSON — that's fine. Node-level test data is sometimes embedded — remove it before exporting.

---

## PR checklist

Before opening a pull request, confirm:

- [ ] `docker-compose.yml` is valid YAML (run `python3 -c "import yaml; yaml.safe_load(open('docker-compose.yml'))"`)
- [ ] `.env.example` is updated if new env vars were added
- [ ] `docs/configuration.md` is updated if workflow settings changed
- [ ] Workflow JSON has no embedded test data or personal info
- [ ] Commit messages follow `type: description` format — e.g. `feat: add Slack notifier`, `fix: dedup overflow`, `docs: update setup guide`

---

## Commit message format

```
feat:     new feature
fix:      bug fix
docs:     documentation only
chore:    maintenance (deps, config, CI)
refactor: code change with no behaviour change
```

Examples:
```
feat: add Discord notification node
fix: cap seen-IDs list to prevent memory growth
docs: add Raspberry Pi setup section to setup.md
chore: bump n8n image to latest
```

---

## Code style

- Workflow JavaScript (Code nodes): 2-space indent, single quotes, semicolons
- YAML files: 2-space indent
- Markdown: sentence case headings, blank line between sections

---

## Reporting a bug

Use the [bug report template](.github/ISSUE_TEMPLATE/bug.yml). Include:
- n8n version (`docker exec inbox-pilot-n8n n8n --version`)
- Docker Compose version (`docker compose version`)
- The error message from the n8n execution log
- Relevant section of `docker-compose.yml` (redact passwords)

---


<div align="center">

By contributing you agree your changes will be licensed under the [MIT License](LICENSE).
</div>