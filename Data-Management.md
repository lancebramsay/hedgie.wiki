# Data Management

---

## Where data is stored

Open Hedgie stores **settings and sync state** in browser `localStorage` (display name, provider credentials, sync timestamps). These survive tab closes and browser restarts.

**Budget data** — receipts, archives, income, expenses, vendors — lives only in browser memory during a session. It persists in one of two ways:

- **Cloud sync configured** — data is pushed to your provider automatically after every change and pulled back on the next open. This is the recommended persistence path.
- **No cloud sync** — data exists only in memory. Closing the tab without saving a backup means it is gone permanently.

Open Hedgie shows an amber **"Not backed up"** status and a native browser warning when you attempt to close a tab with unsaved local-only data. Save a backup or configure cloud sync before closing.

---

## Backup and restore

All backup and export options are in **Settings → Data**. The **Export & backup →** link at the bottom of Budget planner takes you there directly.

### Save local

Downloads a timestamped `.json` file. Save this somewhere safe — iCloud Drive, Google Drive, a USB drive.

Local backups are plain JSON — they are never encrypted, regardless of whether sync encryption is enabled. The file includes an HMAC signature if a shared key is configured, which is verified on restore.

Open Hedgie reminds you to save a backup on the **1st of each month** via the monthly local backup reminder notification.

### Restore local

Settings → Data → **Restore local** → select your `.json` backup file.

The app verifies the file is a valid Open Hedgie backup before applying it. If a shared key is configured and the backup has a signature, the signature is verified first.

---

## Export

### Export receipts CSV

Downloads the currently selected month's receipts as a `.csv` file. Settings → Data → **Export receipts CSV**.

### Export budget CSV

Downloads your budget plan (income, categories, expense lines, frequencies) as a `.csv` file. Settings → Data → **Export budget CSV**.

### Copy for Sheets

Copies tab-separated budget plan data ready to paste into Google Sheets or Excel. Settings → Data → **Copy for Sheets**.

### Export archived receipts

Downloads all archived receipt data as a CSV. Settings → Data → **Export archived receipts**.

---

## Auto-archive

Receipts older than the **prior calendar year** are automatically moved to a read-only archive after every cloud sync pull, JSON restore, or app open. In 2026, all receipts from 2024 and earlier are archived.

Archived receipts:
- Don't appear in the monthly log or report
- Are visible in the **Hibernation View** historical bars
- Can be exported via Settings → Data → Export archived receipts

---

## Data retention

Settings → Data → **Receipt data retention** sets a maximum age for archived data. Options: 1, 2, 3, 5, 7, or 10 years, or **Keep forever** (default).

When a retention window is set, archived years outside the window are **permanently deleted** on the next sync or app open. The pruned state is pushed to cloud so all devices stay consistent.

> Export archived receipts first if you want to keep a copy before narrowing the retention window.

---

## Payload limits

| Resource | Warning threshold | Hard limit |
|---|---|---|
| Vendor memory | 160 | 200 (oldest vendors auto-pruned) |
| Sync payload (JSONBin) | 80 KB | 100 KB |
| Sync payload (GitHub Gist) | 80 MB | 100 MB |
| Sync payload (Dropbox) | 1.6 GB | 2 GB |
| Sync payload (self-hosted) | 80% of configured limit | User-defined |

The **Data health panel** in Settings → Sync shows your current payload size, receipt count, archived count, vendor count, and retention setting.

---

## Force refresh

If Open Hedgie appears to be showing a stale cached version after an update:

Settings → Sync → **⟳ Force refresh**

This navigates to a cache-busting URL that forces the browser to fetch the latest version, then returns to the clean URL.

---

## Danger zone

Settings → **Danger zone** (at the bottom of Settings) has two groups of options:

### Targeted

| Action | What it clears |
|---|---|
| **Clear receipts & archives** | All logged receipts and historical archives; budget structure is kept |
| **Clear vendor memory** | Saved vendor autofill suggestions |
| **Clear Den data** | Portfolio positions, liabilities, savings goals, and wallet data |

### Full reset

| Action | What it clears |
|---|---|
| **Erase identity & sync** | Display name, shared key, all provider credentials |
| **Erase budget & receipts** | Income, expenses, receipts, vendors, archives, recurring bills, sync metadata |
| **Erase everything** | All of the above plus all settings and preferences |

Each action shows a confirmation dialog. These actions are not reversible — save a local backup first.

---

**→ Next:** [[Multi-User Households]] — Multi-user households
