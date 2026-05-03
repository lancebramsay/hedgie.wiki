# Data Management

---

## Where data is stored

Open Hedgie stores **settings and sync state** in browser `localStorage` (display name, provider credentials, sync timestamps). These survive tab closes and browser restarts.

**Budget data** — receipts, archives, income, expenses, vendors — lives only in browser memory during a session. It is not written to `localStorage`. It persists in one of two ways:

- **Cloud sync configured** — data is pushed to your provider automatically after every change and pulled back on the next open. This is the intended persistence path.
- **No cloud sync** — data exists only in memory. Closing the tab without exporting a backup means it is gone permanently.

Open Hedgie shows an amber **"Not backed up"** status and a native browser warning when you attempt to close a tab with unsaved local-only data. If you see this, export a backup or configure cloud sync before closing.

---

## Local backups

### Saving a backup

Budget planner → **Save local** — downloads a timestamped `.json` file named `hedgie-backup-YYYY-MM-DD.json`.

Save this file somewhere safe: iCloud Drive, Google Drive, a USB drive, or any location that syncs across your devices.

Open Hedgie reminds you to save a backup on the **1st of each month** via the monthly local backup reminder notification.

### Restoring from a backup

Budget planner → **Restore local** → select your `.json` backup file.

The app verifies the file is a valid Open Hedgie backup before applying it. If a shared key is configured and the backup has a signature, the signature is verified first.

### Decrypted export

Settings → Data → **Export decrypted backup** — always exports plain JSON regardless of whether encryption is enabled. Use this when:
- You need a readable backup from an encrypted sync setup
- You're migrating to a new device or browser
- You want to archive data outside of Open Hedgie

---

## Auto-archive

Receipts older than the **prior calendar year** are automatically moved to a read-only archive after every cloud sync pull, JSON restore, or app open. For example, in 2026, all receipts from 2024 and earlier are archived.

Archived receipts:
- Don't appear in the monthly log or report
- Are visible in the **Hibernation View** historical bars
- Can be exported from Settings → Data → **Export archived receipts**

---

## Auto-prune (data retention)

Settings → Data → **Receipt data retention** lets you set a maximum age for archived data. Options: 1, 2, 3, 5, 7, or 10 years, or **Keep forever** (default).

When a retention window is set, archived years outside the window are **permanently deleted** on the next sync or app open. The pruned state is pushed to cloud automatically so all devices stay consistent.

> This deletion is permanent and is not reversible within the app. Export archived receipts first if you want to keep a copy before narrowing the retention window.

---

## Payload limits

| Resource | Warning threshold | Hard limit |
|---|---|---|
| Vendor memory | 160 | 200 (oldest vendors auto-pruned) |
| Sync payload (JSONBin) | 80 KB | 100 KB |
| Sync payload (GitHub Gist) | 80 MB | 100 MB |
| Sync payload (Dropbox) | 1.6 GB | 2 GB |
| Sync payload (self-hosted) | 80% of configured limit | User-defined |

The **Data health panel** in Settings → Data shows your current payload size, active receipt count, archived count, vendor count, and retention setting at a glance.

---

## Force refresh (PWA cache)

If you've installed Open Hedgie as a PWA and it appears to be showing a stale cached version after an update:

Settings → Data → **⟳ Force refresh**

This navigates to a cache-busting URL that forces the browser to fetch the latest version from the server, then immediately returns to the clean URL.

---

## Erasing data

Settings → Data → **Danger zone** has three targeted erase options:

| Button | What it clears |
|---|---|
| **Erase identity & sync** | Display name, shared key, all provider credentials |
| **Erase budget & receipts** | Income, expenses, receipts, vendors, archives, recurring bills, sync metadata |
| **Erase everything** | All of the above plus all settings and preferences |

Each button shows a confirmation dialog describing exactly what will be cleared. These actions are not reversible — save a local backup first if you have data you want to keep.

---

**→ Next:** [[Multi-User Households]] — Multi-user households
