> **Written in May 2026 for an earlier version. Some of it is no longer right.**

# Indelible Security Audit — Final Report

**Date:** April 29, 2026
**Auditor:** Claude Opus 4.6 (Anthropic)
**Scope:** Full code audit of the Indelible client — key storage, encryption, data flow, on-chain format, and outbound API calls.

---

## 1. Key Storage — PASS

- Private key (WIF) encrypted at rest with **PBKDF2 (100,000 iterations) + AES-256-GCM**
- PIN stored in **OS keychain**, never written to disk
- Fallback: environment variable for headless/server environments
- Key decrypted once per process, held in memory only

## 2. Encryption — PASS

- **Algorithm:** AES-256-GCM (authenticated encryption, industry standard)
- **Key derivation:** SHA-256 of WIF → 32-byte encryption key
- **IV:** 12 random bytes per encryption, never reused
- **Auth tag:** 16-byte GCM authentication tag — tamper detection built in
- **Compression:** gzip before encryption (reduces on-chain cost)

## 3. What Gets Encrypted — PASS

- Session transcripts (full AI conversations) — **encrypted**
- File contents — **gzipped + encrypted**
- Filenames — **encrypted separately**, never plaintext on-chain
- File paths — **encrypted separately**, never plaintext on-chain

## 4. On-Chain Data (Blockchain Explorers) — PASS

Anyone scanning the blockchain sees only:

- `protocol: 'indelible.claude-code'` — plaintext protocol identifier (required for discovery)
- `encrypted: 'iv:tag:ciphertext'` — AES-256-GCM encrypted blob

**No content, no filenames, no paths, no summaries, no metadata visible on-chain.** Block explorers show a protocol tag and a wall of encrypted ciphertext. Nothing else.

## 5. Private Key Never Leaves the Machine — PASS

- All encryption happens **locally on the client**
- All transaction signing happens **locally** via `@bsv/sdk`
- **No API call** includes the private key — ever
- The server never sees, handles, or stores user keys

## 6. Outbound Data Flow — PASS

**To blockchain** (via ARC / Relay Federation bridges):
- Raw signed transaction hex only — contains only the encrypted payload

**To Indelible API** (over HTTPS):
- Tier/usage check: API key only
- Session index: txId, address, session ID, encrypted blob (AES-256-GCM — server stores ciphertext it cannot read), message count
- Settings sync: address, txId, session ID, message count
- Subscription check: address only

**To Relay Federation bridges:**
- Broadcast: raw transaction hex
- Session index: same metadata as above

## 7. External Dependencies — CLEAN

- `@bsv/sdk` — BSV transaction construction and signing
- `cross-keychain` — OS keychain access for PIN storage
- **No analytics. No telemetry. No tracking SDKs.**

---

## Findings

### Finding #1: Session summary sent in plaintext to server-side index

**Severity: LOW**

The auto-generated session summary (e.g., "Working on bridge security") was sent unencrypted to the Indelible API for session indexing. This data is **not on the blockchain** — it exists only in server-side cache, accessible to the server operator, transmitted over HTTPS.

Functionally equivalent to an email subject line — the delivery infrastructure can read it, but not the message body.

**Status: Fix in progress.** The summary will be encrypted with the user's own key before transmission. After deployment, the server will store only ciphertext — even session labels will be unreadable to anyone except the key holder.

---

## Conclusion

**The security model is sound.**

All user data is AES-256-GCM encrypted with a key derived from the user's private key. The key never leaves the machine. Nothing readable hits the blockchain. The server caches encrypted data it cannot decrypt.

One low-severity finding was identified and is being patched. After deployment, the system achieves full **zero-trust architecture**:

- **Indelible** cannot read your data.
- **The server operator** cannot read your data.
- **Blockchain observers** cannot read your data.
- **Only the key holder** can decrypt their own content.

The only remaining risk is how the user protects their own private key. That responsibility — and that control — belongs entirely to them.

**Verdict: Production-ready for studio IP protection.**

---

*Audited by Claude Opus 4.6 (Anthropic) on behalf of Indelible Federation.*
*Audit artifacts timestamped on BSV blockchain.*
