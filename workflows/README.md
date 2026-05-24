# Workflows

This directory contains the n8n workflow that powers inbox-pilot. Import it once and it runs forever.

## Import in 3 steps

**1. Open n8n**
Navigate to `https://YOUR_DOMAIN` and log in.

**2. Import the workflow**
Click the **⋮** menu (top-right) → **Import from file** → select `ops-autopilot.json`.

**3. Configure credentials & placeholders** _(see table below)_ → click **Save** → toggle **Active**.

---

## Credentials to set up

| Credential | Type in n8n | Where to get it |
|---|---|---|
| Gmail IMAP | `IMAP` | Settings → [App Passwords](https://myaccount.google.com/apppasswords) (needs 2FA on) |
| Google Sheets | `Google Sheets OAuth2` | Google Cloud Console → Service Account → JSON key |
| Telegram Bot | `Telegram API` | [@BotFather](https://t.me/BotFather) → `/newbot` |

>Create each under **Settings → Credentials** in n8n, then assign them to the relevant nodes in the workflow.

---

## Placeholders to replace

After importing, open each node below and replace the placeholder values:

| Node | Field | Replace with |
|---|---|---|
| `Log to Google Sheets` | Document ID | Your Sheet's ID (the long string in its URL) |
| `Telegram Alert` | Chat ID | Your Telegram chat/group ID |

To find your Telegram Chat ID: send your bot a message, then visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` and look for `"id"` inside `"chat"`.

---

## Workflow map
<p align="center">
  <img src="ss.png" alt="Lead Intel System — Operator Dashboard" width="100%" />
</p>

---

## Switching to AI classification (Ollama)

1. In the workflow canvas, right-click `Keyword Classify` → **Disable**
2. Right-click `Ollama Classify` → **Enable**
3. Make sure Ollama is running: `docker compose --profile ai up -d`
4. Pull the model (once): `docker exec inbox-pilot-ollama ollama pull llama3.2`
5. Save the workflow

The Ollama node calls `http://ollama:11434/api/generate` — it's on the internal Docker network, no extra configuration needed.

---

## Exporting changes

If you modify the workflow and want to commit the updated version:

1. In n8n → **⋮** → **Export** → **Download**
2. Replace `workflows/ops-autopilot.json` with the downloaded file
3. Commit: `git add workflows/ && git commit -m "feat: update workflow"`
