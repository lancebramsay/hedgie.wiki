# Getting Started

## Requirements

Any modern browser on any device — Chrome, Safari, Firefox, or Brave. No install required. No account required.

---

## Option 1 — Use the hosted version

Open Hedgie is available on two channels:

| Channel | URL | Use when |
|---|---|---|
| **Stable** | [hedgie.pages.dev](https://hedgie.pages.dev) | Everyday use — fully tested releases |
| **Pilot** | [lancebramsay.github.io/hedgie](https://lancebramsay.github.io/hedgie) | You want the latest features before they reach stable |

Both load instantly and work fully offline after the first visit.

## Option 2 — Download and run locally

1. Go to the [releases page](https://github.com/lancebramsay/hedgie/releases)
2. Download `index.html` from the latest release
3. Open the file in any browser — double-click it or drag it onto a browser window

The file is self-contained. You can save it anywhere — your desktop, a USB drive, iCloud Drive, Google Drive — and it will always work.

---

## First run

When you open Open Hedgie for the first time, a welcome screen appears asking for your **display name** and letting you pick a **signature color**. The display name stamps your receipts so household members know who logged what; the color appears next to your name on every receipt row.

- Keep the name short — a first name is ideal
- Both can be changed later in Settings → Identity

After entering your name, tap **Get started** to enter the app.

---

## Initial setup checklist

A good order for getting set up:

1. **Set your display name** (welcome screen)
2. **Set up your budget** — go to Budget planner, add your income sources and monthly expense lines
3. **Configure cloud sync** (optional) — go to Settings → Cloud sync if you want to share data across devices or with a partner; see [[Cloud Sync]]
4. **Generate a shared key** (optional) — if using sync, go to Settings → Identity → Generate to create a signing key
5. **Start logging** — head to Log receipt and log your first purchase

---

## Navigation

- **Tap** any tab at the top to switch between Log receipt, Monthly report, and Budget planner
- **Swipe left or right** anywhere in the content area to move between tabs (touch screens only)
- **Gear icon** (bottom-right) opens Settings
- **Bell icon** (top-right) opens Notifications

---

## Browser compatibility

| Browser | Support |
|---|---|
| Chrome (desktop + Android) | ✓ Full |
| Safari (macOS + iOS) | ✓ Full |
| Brave | ✓ Full |
| Firefox | ✓ Full (no PWA install prompt) |

> Encryption and HMAC signing require HTTPS or `localhost`. Running from a `file://` URL skips payload signing but all other features work normally.

---

**→ Next:** [[Cloud Sync]] — Setting up cloud sync
