# Data Management

---

## Where data is stored

Open Hedgie stores all data in browser `localStorage` on the current device. Data is:
- **Persistent** — survives closing and reopening the browser
- **Device-specific** — separate from other browsers or other devices
- **Lost** if the browser's site data is cleared, the browser is uninstalled, or private/incognito mode is used

For data to survive across devices or browser resets, use **cloud sync** or **local backups**.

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

Receipts older than the **prior calendar year** are automatically moved to an archive when the app starts. For example, in 2026, all receipts from 2024 and earlier are archived on the first open of the year.

Archived receipts:
- Don't appear in the monthly report
- Don't count against the active receipt limit (2,000)
- Are visible in the **Hibernation View** historical bars
- Can be exported from Settings → Data → **Export archived receipts**

---

## Payload limits

| Resource | Warning threshold | Hard limit |
|---|---|---|
| Active receipts | 1,600 | 2,000 (auto-archives overflow) |
| Vendor memory | 160 | 200 (oldest vendors auto-pruned) |
| Sync payload (JSONBin) | 80 KB | 100 KB |
| Sync payload (GitHub Gist) | 80 MB | 100 MB |
| Sync payload (Dropbox) | 1.6 GB | 2 GB |
| Sync payload (self-hosted) | 80% of configured limit | User-defined |

The **Data health panel** in Settings → Data shows your current payload size, receipt count, and vendor count at a glance.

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
