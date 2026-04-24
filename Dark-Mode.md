# Dark Mode

Open Hedgie supports a dark color theme that can be toggled at any time.

---

## Toggling dark mode

Tap the **☾ moon button** in the tab bar (to the left of the notification bell) to switch to dark mode. The icon changes to a **☀ sun** — tap again to return to light mode.

---

## Preference sync

Your dark mode preference is saved in `settings.darkMode` and included in the cloud sync payload. This means:

- If you switch to dark mode on your phone and sync, your other devices will be in dark mode after their next pull
- The preference travels with your data automatically — no need to set it on each device separately

---

## Safe preference saves

Toggling dark mode triggers an auto-save. On a fresh session with no data, this does **not** push to the cloud — the empty-session guard prevents preference changes from overwriting real cloud data. The preference is always saved locally immediately, and synced to the cloud on the next push that includes real budget or receipt data.
