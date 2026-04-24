# Contributing

Open Hedgie is open source under the MIT license. Contributions are welcome.

**Repository:** [github.com/lancebramsay/hedgie](https://github.com/lancebramsay/hedgie)

---

## Ways to contribute

- **Bug reports** — open an issue describing the problem, steps to reproduce, and your browser/device
- **Feature requests** — open an issue with the feature idea and your use case
- **Pull requests** — see the guidelines below
- **Donations** — [liberapay.com/lancebramsay/donate](https://liberapay.com/lancebramsay/donate)

---

## Pull request guidelines

Open Hedgie is a single HTML file. All code, styles, and markup live in `index.html`. Keep PRs focused and small — one issue per PR.

**Before submitting:**
- Test in Chrome and Safari (desktop and mobile if possible)
- Confirm the payload schema is backward compatible if you touched sync-related code
- Update `CHANGELOG.md` with a brief description under an `[Unreleased]` heading
- If adding a user-facing feature, consider whether `USER_GUIDE.md` or the wiki needs updating

**Code style:**
- Minified JS is fine for small helpers; readability is preferred for complex logic
- CSS variables for all colors — no hardcoded hex values in new rules (use the existing `--` variables)
- New notification types should follow the existing pattern in `buildNotifications()`

---

## Running locally

No build step required:

```bash
git clone https://github.com/lancebramsay/hedgie.git
cd hedgie
open index.html   # or double-click in Finder / Explorer
```

For full sync and encryption functionality, serve over HTTPS or localhost:

```bash
npx serve .
# then open http://localhost:3000
```

---

## Schema changes

If your PR touches the sync payload schema, follow these rules:

1. All new fields must be **optional** with safe defaults
2. Update `buildPayload()` to include the new field
3. Update `_applyData()` to handle the field on restore/pull
4. Update `resetBudgetAndReceipts()` and `resetAll()` if the field needs clearing
5. Document the field shape in `CHANGELOG.md`

Backward compatibility with existing payloads is non-negotiable — old backups must always load correctly.
