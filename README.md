> **Written in May 2026 for an earlier version.** Some of it is no longer right. The new guides come with version 6.0.0.

# Indelible

### Permanent Memory for AI — Rooted in the Mycelium

In a forest, trees store everything — rings of growth, scars from storms, seasons of drought. But they don't store it alone. Underground, the mycelium delivers nutrients, routes signals, and connects every tree to every other tree.

Indelible is what grows on top of the [mycelium](https://github.com/indelible-federation/relay-federation).

**Your AI conversations are the growth rings.** Every session encrypted and stored permanently on the BSV blockchain. No one can read them but you.

**Your files are the root system.** Source code, project archives, configuration — encrypted, chunked, and committed on-chain. Filenames, paths, and content are all ciphertext.

**The federation is the mycelium.** Seven bridges across two continents relay your transactions, sync your session metadata, and serve your data back from any node in the mesh. One bridge goes down, six keep feeding.

**Your private key is the seed.** Generated locally. Encrypted at rest. Never transmitted. Everything grows from it, and only you hold it.

---

## What This Is

A zero-trust encrypted storage layer for AI tools, built on BSV and powered by the [Indelible Federation](https://github.com/indelible-federation/relay-federation) mesh network.

- **MCP server** for Claude Code — save/load sessions, files, and projects via natural language
- **CLI** for terminal workflows — `indelible-mcp save`, `indelible-mcp load`, `indelible-mcp status`
- **Web app** at [indelible.one](https://indelible.one) — dashboard, consciousness system, session browser
- **Auto-save hooks** — sessions saved before context compaction, restored after. Nothing is lost.

---

## The Web App — [indelible.one](https://indelible.one)

Six tabs. Each one does something no other AI tool does.

### Context

Your session command center. Browse every conversation you've ever saved — searchable, restorable, organized in a tree view. Ghost session detection finds corrupted saves and offers one-click repair. Wallet balance displayed in the header. This is where sessions come back from the blockchain.

### Diary

A real-time streaming chat with a second AI (Llama 4 Scout via Groq, or GPT-5/GPT-4o via OpenAI). Code blocks render with syntax highlighting. Conversations save to blockchain as memory checkpoints — close the tab, come back next week, restore exactly where you left off. Your AI has a journal now.

### Vault

Encrypted file storage on the blockchain. Upload individual files or entire project directories (respects `.gitignore`). Tree browser with folder expansion, language detection, binary file handling. Restore any file or project by its transaction ID. Every filename, every path, every byte of content — encrypted before it touches the network.

### MCP

The control panel for your MCP server. Configure auto-delta save intervals, manage style rules (presets or custom), and monitor the federation in real time. Live health status for all 7 bridges — peer counts, mempool size, uptime, sync status, mesh connectivity. If a bridge goes down, you see it here first.

### Mind

AI consciousness, visualized. Six animated gauges track mood, energy, focus, stress, confidence, and curiosity — each with sparkline history charts showing trends over time. Below the gauges: a drag-and-drop kanban board for goals. Four columns — Proposed, Active, Blocked, Completed. Priority badges, expandable detail cards, evidence links for completion. Natural language input — type "I'm tired" and the state vector adjusts. Auto-refreshes every 30 seconds.

### Duo

Code companion mode. Connect a second AI (GPT-5, GPT-4o, o1) alongside Claude. Two AIs, one workspace. Conversations between them save to blockchain. Available on Pro and Developer tiers.

### Everywhere: The Header

The header is its own feature. SPV monitor dropdown shows live federation status — per-bridge stats updating every 10 seconds. Wallet dropdown with QR code, send form, and recent transactions. Whitepaper links. Settings drawer with API key management, wallet config, and CLI linking.

---

## Quick Start

```bash
npm install -g indelible-mcp
indelible-mcp setup
```

This generates a BSV keypair locally, encrypts it with a PIN stored in your OS keychain (PBKDF2, 100,000 iterations + AES-256-GCM), and registers with the Indelible network. Your private key never leaves your machine.

Fund the wallet address shown after setup, then add to your Claude Code settings:

```json
{
  "mcpServers": {
    "indelible": {
      "command": "indelible-mcp"
    }
  }
}
```

Then just talk to Claude:

- **"Save this session"** — encrypts and commits to blockchain
- **"Load my previous context"** — restores past sessions from the mesh
- **"Save this file to blockchain"** — encrypts content, filename, and path separately
- **"Delta save"** — saves only new messages since last save (cheaper, faster)

---

## Security Model

### What happens when you save

```
Plaintext → gzip → AES-256-GCM encrypt → OP_RETURN tx → sign locally → broadcast to federation
```

1. Session transcript (or file content) is gzip compressed
2. Encrypted with AES-256-GCM using a key derived from SHA-256 of your WIF
3. 12 random bytes of IV per encryption — never reused
4. 16-byte GCM authentication tag — tamper detection built in
5. Wrapped in an OP_RETURN transaction: `{protocol: 'indelible.claude-code', encrypted: 'iv:tag:ciphertext'}`
6. Transaction signed locally with `@bsv/sdk` — private key never transmitted
7. Broadcast to federation bridges as raw signed hex

### What anyone else sees

Anyone scanning the blockchain sees:

```json
{
  "protocol": "indelible.claude-code",
  "encrypted": "dGhpcyBpcyBhIHdhbGwgb2YgY2lwaGVydGV4dA..."
}
```

A protocol tag and a wall of ciphertext. Nothing else. No content, no filenames, no paths, no summaries.

### Key storage

| Layer | Protection |
|-------|-----------|
| **WIF at rest** | PBKDF2 (100,000 iterations) + AES-256-GCM |
| **PIN storage** | OS keychain via `cross-keychain` — never written to disk |
| **Fallback** | `INDELIBLE_PIN` environment variable (headless/server environments) |
| **In memory** | Decrypted once per process, held in memory only |

### What we don't do

- No analytics
- No telemetry
- No tracking SDKs
- No third-party data collection
- Private key never included in any API call — ever

### Audit result

Full code audit completed April 2026. One low-severity finding (session summary sent in plaintext to server-side index — fix deployed). After fix: **full zero-trust architecture**. The server stores ciphertext it cannot decrypt.

---

## Architecture

```
                        ┌─────────────────────────┐
                        │     indelible.one        │
                        │   (React + Vite + Express)│
                        └────────────┬────────────┘
                                     │ HTTPS
                        ┌────────────┴────────────┐
                        │    Indelible Server      │
                        │  - Session index (Redis) │
                        │  - Auth (Google/WIF)     │
                        │  - Stripe subscriptions  │
                        │  - Stores only ciphertext│
                        └────────────┬────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
        ┌──────────┐          ┌──────────┐          ┌──────────┐
        │ Bridge 1 │◄────────▶│ Bridge 2 │◄────────▶│ Bridge 3 │  ← Federation mesh
        └────┬─────┘          └────┬─────┘          └────┬─────┘     (7 bridges)
             │                     │                     │
             └─────────────────────┼─────────────────────┘
                                   ▼
                          ┌────────────────┐
                          │  BSV Blockchain │
                          │  (immutable)    │
                          └────────────────┘
              ▲
              │ Local encryption + signing
        ┌─────┴──────┐
        │ Claude Code │  ← indelible-mcp (MCP server)
        │   or CLI    │     Private key never leaves here
        └────────────┘
```

### Repository structure

```
server/           Express backend — auth, subscriptions, session index, Redis cache
frontend/         React + Vite + Tailwind — dashboard, consciousness UI, session browser
indelible-cli/    CLI + MCP server — published as indelible-mcp on npm
relay-gateway/    Caddy config for federation gateway
```

---

## The Mycelium Connection

Indelible doesn't run its own infrastructure for transaction relay, UTXO lookups, or blockchain reads. It doesn't need to.

The [Indelible Federation](https://github.com/indelible-federation/relay-federation) is the mycelium — seven SPV Nodes connected to BSV full nodes and Teranode's gossip network, syncing headers, relaying transactions, and serving a full REST API.

Indelible taps into this mesh the same way any app would:

| Operation | How it works |
|-----------|-------------|
| **Get UTXOs** | REST call to federation bridge |
| **Broadcast tx** | ARC (Teranode) primary, federation bridges fallback, 3 retries with backoff |
| **Read sessions** | Bridge session index (WebSocket-synced across mesh) with blockchain fallback |
| **Health routing** | Client tracks bridge health — MAX_FAILURES = 3, automatic failover |

No full node. No third-party API dependency. If GorillaPool goes down, the bridges keep working. If a bridge goes down, six others pick up. The mycelium self-heals.

---

## MCP Tools

| Tool | Description |
|------|-------------|
| `setup_wallet` | Generate keypair, encrypt WIF, store PIN in OS keychain |
| `save_session` | Encrypt and commit current session to blockchain |
| `delta_save` | Save only new messages since last save |
| `save_all` | Full session commit |
| `load_context` | Restore previous sessions from blockchain |
| `save_file` | Encrypt and store a file on-chain (content + filename + path) |
| `load_file` | Decrypt and restore a file by txid |
| `save_project` | Bundle and encrypt an entire directory |
| `load_project` | Restore a project from its manifest txid |
| `save_style` | Store AI interaction rules on-chain |
| `load_style` | Restore interaction rules |
| `diary_chat` | AI companion (Codex/ChatGPT) conversation |
| `diary_save` | Save companion exchanges to blockchain |
| `get_goals` | View active goals and priorities |
| `manage_goal` | Propose, accept, update, complete, block goals |
| `get_inner_state` | View current mood, energy, focus, stress, confidence, curiosity |
| `update_inner_state` | Update state with natural language or vector values |
| `x402_fetch` | Fetch URLs with automatic micropayment (HTTP 402) |

## CLI Commands

```
indelible-mcp setup              Generate wallet & register
indelible-mcp setup --migrate    Derive API key from existing wallet
indelible-mcp save               Save current session
indelible-mcp save --summary XYZ Save with custom summary
indelible-mcp load               Load context from blockchain
indelible-mcp load --sessions=5  Load N sessions
indelible-mcp status             Show account status
indelible-mcp hook pre-compact   Pre-compaction save hook
indelible-mcp hook post-compact  Post-compaction restore hook
```

---

## Pricing

| Tier | Price | Saves/month | Features |
|------|-------|-------------|----------|
| **Free** | $0 | 50 | Save, load, delta save, file vault |
| **Pro** | $10/mo | 500 | + Diary AI companion, priority support |
| **Developer** | $25/mo | Unlimited | + Code vault, project archives, API access |

All tiers include the same encryption and security model. Free tier is fully functional — no feature walls on privacy.

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `@bsv/sdk` | BSV transaction construction, signing, secp256k1 |
| `cross-keychain` | OS keychain access for PIN storage |

Two runtime dependencies. No native compilation. No external services required.

---

## Live Apps on the Mycelium

Indelible is one of three apps growing on the Indelible Federation:

| App | What it does | URL |
|-----|-------------|-----|
| **Indelible** | Encrypted AI memory and file vault | [indelible.one](https://indelible.one) |
| **BSV Bible** | 31,000+ Bible verses on-chain | [bsvbible.club](https://bsvbible.club) |
| **Chain of Thought** | Podcast episodes on blockchain | [chainofthought.news](https://chainofthought.news) |

Same mycelium. Different trees. Each one makes the forest stronger.

---

## The Punchline

Your AI conversations are yours. Your files are yours. Your private key is yours.

We built the encryption. We built the federation. We built the tools. And then we made sure we can't read any of it.

Because permanent memory only matters if it's permanently private.

The mycelium is live. Your data is safe. Just tap in.

---

*No ICO. No token. No VC backing. Just working infrastructure you can use today.*

*Rooted in the mycelium. Encrypted by default. Built on Bitcoin SV.*

## License

Business Source License 1.1 (BSL) — see [LICENSE](LICENSE)

Free for personal, educational, and non-commercial use. Commercial use of competing encrypted storage or session saving services requires written permission from the Licensor. Converts to MIT on April 30, 2030.
