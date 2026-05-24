# Setup guide

This guide takes you from a fresh server to a fully running inbox-pilot in about 15 minutes.

---

## Prerequisites

- A Linux VPS (Ubuntu 22+ or Fedora 39+), or a local machine running Linux/macOS
- A domain name with an A record pointing to your server's IP
- Port 80 and 443 open in your firewall
- Docker Engine + Docker Compose plugin installed (see below)

**Minimum specs:** 2 GB RAM, 20 GB disk. A Hetzner CX22 ($4/mo) or DigitalOcean Basic Droplet ($6/mo) works fine for Stage 1.

---

## Step 1 — Install Docker

**Ubuntu / Debian:**
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
```

**Fedora:**
```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER && newgrp docker
```

Verify:
```bash
docker compose version
# Docker Compose version v2.x.x
```

---

## Step 2 — Clone and configure

```bash
git clone https://github.com/YOUR_USERNAME/inbox-pilot.git
cd inbox-pilot
cp .env.example .env
```

Open `.env` and fill in these six values:

```bash
DOMAIN=inbox-pilot.yourdomain.com      # must have an A record before starting
POSTGRES_PASSWORD=a_strong_password
REDIS_PASSWORD=another_strong_password
N8N_ENCRYPTION_KEY=$(openssl rand -hex 32)
N8N_JWT_SECRET=$(openssl rand -hex 32)
TIMEZONE=Asia/Kolkata                  # your timezone
```

> **Important:** `N8N_ENCRYPTION_KEY` encrypts all credentials stored in n8n. Write it down somewhere safe — if you lose it you lose access to all saved credentials.

---

## Step 3 — Start the stack

```bash
docker compose up -d
```

Watch the logs until n8n is ready:
```bash
docker compose logs -f n8n
# Wait for: "Editor is now accessible"
```

This typically takes 20–40 seconds on first run while Postgres initialises.

---

## Step 4 — Create your n8n owner account

Open `https://YOUR_DOMAIN` in your browser.

You'll see the n8n setup wizard. Fill in:
- First name, last name
- Email address (this becomes your login)
- Password

Click **Get started**. You're now the owner of this n8n instance.

---

## Step 5 — Import the workflow

1. In n8n, click **+ New workflow**
2. Click the **⋮** menu (top-right of the canvas) → **Import from file**
3. Select `workflows/ops-autopilot.json` from the cloned repo
4. The 14-node canvas loads with two sticky notes explaining setup

---

## Step 6 — Set up credentials

You need three credentials. Create each under **Settings → Credentials → + New credential**.

### Gmail IMAP

1. Enable 2-factor authentication on your Google account (required for App Passwords)
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Create an app password — name it "inbox-pilot", copy the 16-character password
4. In n8n: Credentials → + New → search **IMAP** → fill in:
   - Host: `imap.gmail.com`
   - Port: `993`
   - SSL/TLS: enabled
   - Username: your full Gmail address
   - Password: the 16-character App Password (not your real Gmail password)
5. Click **Save & test** — it should connect successfully
6. Open the `Read Unread Emails` node and assign this credential

### Google Sheets

**Option A — OAuth2 (easier):**
1. In n8n: Credentials → + New → **Google Sheets OAuth2**
2. Click **Sign in with Google** and approve access
3. Open the `Log to Google Sheets` node, assign the credential, and replace `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` with your Sheet's ID (the long string in the Sheet URL)
4. Make sure row 1 of your Sheet has these column headers exactly:
   ```
   Timestamp | From | Subject | Category | Score | Preview | UID
   ```

**Option B — Service Account (better for production):**
1. Google Cloud Console → IAM → Service Accounts → Create service account
2. Download the JSON key
3. In n8n: Credentials → + New → **Google Sheets Service Account** → paste JSON
4. Share your Google Sheet with the service account's email address (give it Editor access)

### Telegram

1. Open Telegram → search for **@BotFather** → send `/newbot`
2. Follow the prompts — copy the bot token (looks like `123456789:AAF...`)
3. In n8n: Credentials → + New → **Telegram API** → paste token → Save
4. Find your Chat ID:
   - Send any message to your new bot in Telegram
   - Visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` in your browser
   - Find `"chat":{"id": 123456789}` — that number is your Chat ID
5. Open the `Telegram Alert` node → replace `REPLACE_WITH_YOUR_TELEGRAM_CHAT_ID` → Save

---

## Step 7 — Test before activating

Before turning on the 60-second loop, run a manual test:

1. In the n8n workflow canvas, click **Test workflow** (▶ button, top bar)
2. Watch the execution log — each node should show green
3. Check your Google Sheet — a new row should appear
4. Check Telegram — you should receive a test alert

If any node shows red, click it to see the error message.

---

## Step 8 — Activate

Toggle **Active** in the top-right of the canvas. The schedule trigger starts the 60-second polling loop.

You can monitor runs under the **Executions** tab at any time.

---

## Step 9 — Share the status page

Open `status-page/index.html` in a browser. Paste your webhook URL when prompted:
```
https://YOUR_DOMAIN/webhook/inbox-pilot-status
```

This page auto-refreshes every 30 seconds. Bookmark it or share it with your team — no login needed.

---

## Common issues

**Caddy returns "certificate error" on first visit**
Caddy needs a valid A record to request a cert. Check `dig YOUR_DOMAIN` returns your server IP, then wait 2–3 minutes and refresh.

**n8n shows "502 Bad Gateway"**
n8n hasn't finished starting. Run `docker compose logs n8n` and wait for "Editor is now accessible".

**IMAP connection refused**
Make sure you're using an App Password, not your regular Gmail password. Also check that "Less secure app access" isn't required (App Passwords bypass this entirely).

**Sheets append fails with "403 Forbidden"**
If using a Service Account, check the sheet is shared with the service account email. If using OAuth2, re-authorise the credential.

**SELinux errors on Fedora (volume mount permission denied)**
```bash
sudo setsebool -P container_manage_cgroup true
docker compose restart
```
