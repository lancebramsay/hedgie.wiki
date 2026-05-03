# Encryption

Open Hedgie supports optional AES-256-GCM payload encryption for cloud sync. When enabled, your budget data is encrypted before it leaves your device — the sync provider stores ciphertext, not readable JSON.

---

## How it works

Encryption uses the **Web Crypto API** built into all modern browsers. The process:

1. Your **shared secret key** (set in Settings → Identity) is fed into **PBKDF2** with 100,000 iterations and the salt `hedgie-aes-v1` to derive an AES-256 key
2. Each sync payload is encrypted with **AES-256-GCM** using a randomly generated 12-byte IV
3. The encrypted payload contains `encrypted: true`, the `iv`, and the `ciphertext` — no plaintext data
4. An **HMAC-SHA256 signature** is computed over `ciphertext + iv + version + lastEditedAt` to detect tampering

The shared secret itself never appears in the payload and never leaves your device.

---

## Enabling encryption

1. Settings → Identity → ensure a **shared key** is set (generate one if not)
2. Toggle **Encrypt sync payload** to on
3. Tap **Push** — the next push will send an encrypted payload

All household members must have the same shared key configured to decrypt each other's payloads.

> **Requires HTTPS.** Encryption is not available on `file://` URLs. The toggle will alert you if HTTPS is not available.

---

## Auto-detection on pull

When you pull an encrypted payload, Open Hedgie automatically:
- Enables the **Encrypt sync payload** toggle
- Saves the setting

This prevents the situation where someone pushed an encrypted payload but the pulling device had encryption toggled off.

---

## Disabling encryption

1. Toggle **Encrypt sync payload** off in Settings → Identity
2. Tap **Push** — the next push sends a plain JSON payload
3. All subsequent devices pulling will receive unencrypted data

---

## Exporting decrypted data

The **Export decrypted backup** button in Settings → Data always exports plain JSON regardless of whether encryption is enabled. Use this to:
- Create a readable backup from an encrypted sync setup
- Migrate to a new device
- Share data with the future Hedgie native app

---

## Key sharing between household members

1. First person: Settings → Identity → **Generate** to create a random 128-bit key
2. Settings → Identity → **Copy** to copy the key to clipboard
3. Share via **AirDrop**, **iMessage**, or another private channel — never email
4. Second person: Settings → Identity → paste the key into the shared key field

Both devices must use the same key. If keys don't match, the signature verification fails and the sync is rejected with a "signature mismatch" error.

---

## Encrypted payload format

```json
{
  "_hedgie": true,
  "version": 12,
  "encrypted": true,
  "iv": "<base64 12-byte IV>",
  "ciphertext": "<base64 AES-GCM ciphertext>",
  "signature": "<HMAC-SHA256 over ciphertext+iv+version+lastEditedAt>"
}
```

Key derivation: `PBKDF2(sharedSecret, salt='hedgie-aes-v1', iterations=100,000, hash=SHA-256) → AES-256 key`

---

## A note on the salt

The PBKDF2 salt (`hedgie-aes-v1`) is hardcoded and public — this is intentional and does not weaken security. A PBKDF2 salt's purpose is to prevent precomputed rainbow table attacks, not to be secret. The actual security comes from the shared secret key, which is never exposed. This is consistent with standard cryptographic practice for application-specific key derivation.

---

**→ Next:** [[Den]] — Den feature set
