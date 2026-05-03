# Cloud Sync

Cloud sync is optional. Without it, budget data lives only in browser memory and is lost when the tab closes (export a local backup to keep it). With cloud sync configured, data is pushed automatically after every change and pulled back on the next open — shared across devices and household members in real time.

---

## Providers

| Provider | Payload limit | Best for | Cost |
|---|---|---|---|
| **GitHub Gist** | 100 MB | Most users — generous limit, free with GitHub | Free |
| **Dropbox** | 2 GB | Existing Dropbox users | Free tier |
| **JSONBin.io** | 100 KB | Quick start, no GitHub account needed | Free tier |
| **Self-hosted** | User-defined | Homelab / full control over your data | Free (your server) |

The payload limit for the active provider is shown in **Settings → Data** with a progress bar. A warning fires at 80% and an error at 100%.

---

## GitHub Gist setup

1. Go to [gist.github.com](https://gist.github.com) and create a **private** Gist
2. Name the file `hedgie.json` and set the initial content to: `{"_hedgie":true,"version":0}`
3. Copy the **Gist ID** from the URL (the long alphanumeric string after your username)
4. Go to [github.com/settings/tokens](https://github.com/settings/tokens) and generate a **classic** token — fine-grained tokens do not support Gist access. Check the **gist** scope only.
5. In Open Hedgie: Settings → Cloud sync → select **GitHub Gist** → paste Gist ID and token
6. Tap **Push**

---

## Dropbox setup

1. Go to [dropbox.com/developers/apps/create](https://www.dropbox.com/developers/apps/create)
2. Choose **Scoped access** as the API type and **Full Dropbox** as the access type
3. Name your app (e.g. "Hedgie") and click **Create app**
4. Go to the **Permissions** tab and enable `files.content.read` and `files.content.write`, then click **Submit**
5. Go to the **Settings** tab → scroll to **OAuth 2** → click **Generate** under "Generated access token"
6. In Open Hedgie: Settings → Cloud sync → select **Dropbox** → paste the token
7. Tap **Push**

Data is stored as `/hedgie/data.json` in your Dropbox root. 2 GB file limit.

> **Note:** The generated access token does not expire. Store it as you would a password — anyone with the token can read and overwrite your sync data.

---

## JSONBin setup

1. Create a free account at [jsonbin.io](https://jsonbin.io)
2. Click **+ Create Bin**
3. Initialize the bin content with: `{"_hedgie":true,"version":0}`
4. Copy the **Bin ID** (shown in the bin URL) and your **Master Key** (in Account → API Keys)
5. In Open Hedgie: Settings → Cloud sync → select **JSONBin** → paste both values
6. Tap **Push** to upload your data

> **Note:** JSONBin has a 100 KB payload limit. A typical household reaches this around 6 months of regular use. GitHub Gist is recommended for long-term use.

---

## Self-hosted setup

The self-hosted server (`server.js` in the repo) expects:
- **GET** on the configured URL — returns the stored JSON payload
- **PUT** on the same URL — stores the JSON body

Optional Bearer token authentication is supported.

```bash
# Install and run
npm install express
HEDGIE_TOKEN=your_secret_token node server.js
```

In Open Hedgie: Settings → Cloud sync → select **Self-hosted** → paste your server URL and token.

Set a **payload size limit (KB)** in the provider fields to match your server's configuration. The default is 10 MB (10240 KB). The health panel and warnings use this value.

---

## Sync operations

| Action | What it does |
|---|---|
| **Push** | Sends your local data to the cloud, overwriting what's there |
| **Pull** | Fetches the cloud version and applies it locally |
| **Sync** (status bar button) | Smart sync — compares versions and decides automatically |

### How smart sync decides

1. Fetches the cloud payload and compares its version to your last-pulled version
2. If **cloud is newer** and the budget plan differs → shows the [[conflict resolution modal|Cloud Sync#conflict-resolution]]
3. If **cloud is newer** and only receipts differ → merges receipts automatically and pushes the merged result
4. If **local is newer** → pushes local data to cloud
5. If **equal** → no action needed

---

## Sync safety guards

Open Hedgie has two hard guards that prevent data loss:

### Guard 1 — Empty session never pushes

If local data is blank (no income, no expenses, no receipts), no cloud push is ever triggered — including automatic pushes and preference changes like toggling dark mode. A blank session always pulls from the cloud first.

This prevents a fresh device or a cleared browser from overwriting real cloud data.

### Guard 2 — First sync with local data requires confirmation

If you have real local data but haven't synced in the current session (e.g. after restoring from a backup), Open Hedgie fetches the cloud payload first and shows a dialog:

- **Pull from cloud** — replaces local data with the cloud version
- **Push to cloud** — overwrites cloud with local data

You choose explicitly. Nothing happens automatically.

---

## Conflict resolution

A conflict occurs when both the local and cloud versions have budget plan changes since the last sync. A modal appears with:

- A summary of both versions (version number, who last edited, when)
- Receipt counts on each side

**Options:**
- **Take cloud version** — uses the cloud budget plan; receipts from both sides are merged
- **Keep my budget** — keeps the local budget plan; receipts from both sides are merged

Receipts are always merged regardless of choice — no receipts are ever lost from either side.

---

## Status bar

The sync status bar at the top of the app shows the current state:

| State | Meaning |
|---|---|
| Not backed up | Local-only mode, data exists in memory — not persisted |
| No data yet | Local-only mode, no data |
| Ready · use Push to sync | Provider configured, ready to sync |
| Syncing… | Sync in progress |
| Synced to cloud | Last sync successful |
| Saved locally only — cloud unreachable | Provider configured but auto-sync failed; data only in memory |
| Conflict — action required | Manual resolution needed |

---

## HTTPS requirement

HMAC payload signing and AES-GCM encryption both require a **secure context** (`https://` or `localhost`). Syncing from a `file://` URL works but signatures are skipped — the app will warn you if a signed payload is pulled without HTTPS available.

Deploy to **Cloudflare Pages** or **GitHub Pages** for full security at no cost.

---

**→ Next:** [[Log Receipt]] — Logging purchases
