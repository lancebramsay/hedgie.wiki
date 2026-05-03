# Multi-User Households

Open Hedgie is designed for households where multiple people share a budget. Each member logs receipts on their own device and everything syncs together automatically.

---

## Setup

### Step 1 — First person configures sync

1. Set up cloud sync on the first device (see [[Cloud Sync]])
2. Settings → Identity → tap **Generate** to create a shared secret key
3. Tap **Push** to upload your data

### Step 2 — Share the key

1. Settings → Identity → tap **Copy** to copy the shared key
2. Share it with your household member via **AirDrop**, **iMessage**, or another private channel
3. Never share keys over email

### Step 3 — Second device joins

1. Second person opens Open Hedgie and enters their display name
2. Settings → Identity → paste the shared key
3. Settings → Cloud sync → enter the same provider credentials
4. Tap **Sync** — Open Hedgie fetches the shared data and applies it

Both devices are now in sync. Either person can log receipts and push — the other pulls or taps Sync to see the latest.

---

## How receipts are attributed

Every receipt is stamped with the **display name** of the person who logged it. This appears:
- On the receipt row in the receipt list (shown in a colored label)
- In the **user breakdown** section of the Monthly report
- In the **Hibernation View** per-category sparklines

Each household member should use a distinct display name. Names can be changed anytime in Settings → Identity — the change only affects future receipts.

### Signature color

Each user's label appears in a color. You can choose your own color in:
- **Settings → Identity** — tap the color swatch next to your name
- **Welcome screen** — a color picker appears when first setting up the app

If no color is set, Open Hedgie assigns one automatically from a palette.

---

## Shared budget plan

The budget plan (income, expense lines, categories) is shared between all household members. When one person makes a change and syncs, the other sees the updated plan after their next Sync.

If both members change the budget plan before syncing, a **conflict modal** appears. See [[Cloud Sync#conflict-resolution]] for how to resolve it.

---

## Receipts are always merged

Unlike the budget plan, receipts are **never overwritten** — they are always merged from both sides. If both members have logged receipts since the last sync, all of them are preserved after sync, deduplicated by receipt ID.

---

## Tips for smooth multi-user sync

- **Sync before logging** — especially after opening the app for the first time in a session. The sync prompt notification reminds you when data is empty and a provider is configured.
- **Use distinct display names** — "Lance" and "Partner" works better than "User1" and "User2" for the monthly breakdown.
- **Set up encryption** — if privacy matters, enable **Encrypt sync payload** in Settings → Identity. Both members need the same shared key (which they already have). See [[Encryption]].
- **Keep a local backup** — Open Hedgie reminds you on the 1st of each month. Either member can do this independently.

---

**→ Next:** [[Encryption]] — Payload encryption
