> **Written in May 2026 for an earlier version. Some of it is no longer right.**

# Indelible: Sovereign Memory & Agent Economy on BSV

**Technical Whitepaper v3.0**

Permanent AI memory, micropayment-powered agents, and on-chain code storage — built on a federated SPV mesh, MCP protocol, and the BSV blockchain.

---

## The Problem

Every AI conversation you've ever had lives on borrowed time. You pour hours into building context with an AI — explaining your project, your preferences, your goals — and then what?

- **Session ends, memory vanishes.** Close the tab? Gone. Clear your history? Gone. Switch devices? Start over.
- **Company servers, company rules.** They can delete your data, change their terms, get hacked, or shut down entirely. Your memories are at their mercy.
- **You don't own your AI relationship.** You're renting access to your own thoughts.
- **Developer tools are disconnected.** Claude Code, ChatGPT, Copilot — none of them persist context across sessions in a way you control.
- **AI agents can't remember or earn.** Autonomous agents have no persistent memory and no way to pay for services — every task starts from scratch with no economic identity.

---

## The Solution

Indelible stores your AI conversations directly on the BSV blockchain. Not a hash pointing to a server somewhere — the actual encrypted conversation data, written into an OP_RETURN transaction that will exist as long as the blockchain does.

But memory is just the foundation. Indelible also provides the infrastructure layer — a federation of 7 SPV bridges that relay transactions, sync sessions, and serve your data back from any node in the mesh.

This means:

- **No server to shut down.** Your data lives on the global BSV network.
- **No company can delete it.** Not us, not anyone. It's cryptographically impossible.
- **Restore anywhere, instantly.** Log in on any device with your key and your entire history is there.
- **Works in your terminal.** An MCP server brings blockchain memory to Claude Code (VS Code & terminal).
- **Federation-backed.** 7 SPV bridges sync your sessions across the mesh — round-robin failover, no single point of failure.
- **True ownership.** Your keys, your data, your memories. Period.

---

## System Architecture

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Web App     │  │  Claude Code  │  │  Federation   │
│  (React/Vite) │  │ (MCP Server)  │  │  (SPV Mesh)   │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                  │
       └────────────┬────┴──────────────────┘
                    ▼
┌─────────────────────────────────────────────┐
│           Express Server (API)               │
│  Auth │ Stripe │ Redis │ Session Index       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│       Indelible Federation (7 bridges)       │
│    P2P Broadcast │ UTXO Index │ Tx Fetch     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
              BSV Blockchain
           (Immutable OP_RETURN)
```

### 1. Authentication — Google + BSV Keys

Two paths:

- **Google Sign-In** — One-click, JWT verified server-side, sessions in Redis with 7-day expiry. Enables Stripe subscription management.
- **BSV Private Key (WIF)** — Import or generate locally. Key never leaves your device. Signs transactions, derives encryption key, proves ownership. Zero trust required.

### 2. Encryption — AES-256-GCM, Client-Side

Before any data touches the blockchain:

1. Derive AES-256 key from BSV private key (SHA-256)
2. Generate random 12-byte IV per session
3. Encrypt full conversation with AES-256-GCM
4. Output: IV + ciphertext + 16-byte auth tag
5. Encode as base64 for OP_RETURN storage

Anyone with your WIF can decrypt. No one without it can — not us, not the miners, not anyone. The GCM auth tag ensures tamper detection: if a single bit changes, decryption fails.

### 3. SPV Bridge — Federated Mesh Network

Instead of relying on third-party blockchain APIs, Indelible runs a 7-node federation of SPV bridges — pure JavaScript nodes that speak native Bitcoin P2P protocol and subscribe to Teranode's libp2p gossip network.

```
GET  /api/address/:addr/unspent   → UTXOs for tx building
GET  /api/address/:addr/history   → All txs for an address
GET  /api/tx/:txid                → Full transaction data
GET  /api/tx/:txid/hex            → Raw transaction hex
POST /api/broadcast               → P2P broadcast via inv/getdata/tx
GET  /health                      → Node status + peer count
```

**Write Path:** Fetch UTXOs → Build OP_RETURN tx locally with @bsv/sdk → Sign with private key → Bridge sends `inv` to peers → Peers request via `getdata` → Bridge serves raw `tx`. Standard Bitcoin protocol.

**Read Path:** Query address history → Fetch transaction data with automatic failover across 7 bridges → Extract OP_RETURN payload → Decrypt with WIF-derived key.

**Zero third-party dependencies.** No WhatsOnChain, no BlockCypher, no rate limits. Pure JavaScript bridge nodes running on VPS instances starting at $5/month, speaking native Bitcoin P2P protocol with 12-20 network peers each.

### 4. On-Chain Storage — OP_RETURN Transactions

```
BSV Transaction:
├─ Input:  UTXO from your address (signed)
├─ Output 0: OP_FALSE OP_RETURN <encrypted_payload>
│            (AES-256-GCM ciphertext, base64)
├─ Output 1: Change back to your address
└─ Fee:    ~1 sat/byte (typically <$0.01)
```

BSV's unbounded block size means we can store substantial conversation histories in a single transaction. A typical 50-message session is 5-20KB encrypted — costing fractions of a cent to store permanently.

**Delta Saves** — Instead of re-saving the entire conversation each time, Indelible detects which messages are new and commits only the delta. Massive cost savings.

**Session Chaining** — Each session links to its predecessor via `prev_session_id`, creating a cryptographic chain of context. On restore, Indelible walks the chain backwards, merging deltas into complete conversations.

### 5. Recovery — Instant, Verified

Log in on any device with your account:

1. SPV bridge queries address history for all transactions
2. Identifies OP_RETURN outputs (your saved sessions)
3. Extracts encrypted payloads from each transaction
4. Decrypts with your WIF-derived AES key
5. GCM auth tag verifies data hasn't been tampered with
6. Full conversation history restored with complete context

**Result:** Your AI picks up exactly where you left off, with complete context, on any device — verified against the blockchain.

---

## MCP Server — Claude Code Integration

For developers using Claude Code (Anthropic's CLI for VS Code & terminal), Indelible provides an MCP server with 20 tools that bring blockchain-backed memory directly into your workflow.

```bash
npm install -g indelible-mcp
indelible-mcp setup
```

- **Persistent Memory** — Tell Claude "Save this session" and your coding context gets encrypted and committed to BSV. Say "Load my context" to restore it.
- **SPV-First** — Builds transactions locally using @bsv/sdk and broadcasts directly through the federation. No third-party APIs in the critical path.
- **Cross-Platform** — Sessions saved from Claude Code are viewable in the web app and vice versa.
- **Auto-Save & Restore Hooks** — Automatically save before context compaction, restore after. Zero-effort persistent memory.

---

## Code Vault — On-Chain Code Storage

Beyond conversations, Indelible stores entire code files and project directories on the blockchain. Every filename, path, and byte of content — encrypted before it touches the network.

- **Immutable Timestamps** — Prove when code was written, establish prior art, create an audit trail.
- **Encrypted & Private** — Same AES-256-GCM as conversations. Only you can read it.
- **Chunked Storage** — Large files automatically split across multiple transactions.

---

## Why BSV?

| Feature | Why It Matters |
|---------|---------------|
| **Unbounded Blocks** | Store entire conversation histories in single transactions, not just hashes. BSV regularly processes 1GB+ blocks. |
| **Sub-Cent Fees** | A typical 10KB session costs ~0.001 cents to store. Fund your wallet once with pennies. |
| **Instant Propagation** | Transactions propagate in seconds via P2P. No waiting for block confirmations. |
| **True Immutability** | Once written, it's permanent. Same proof-of-work that secures billions in value. |
| **Teranode — 1M+ TPS** | Live on mainnet. As AI agents multiply, the network scales with them. No congestion, no bidding wars. |
| **Chronicle — Protocol Stability** | Base protocol locked since April 2026. The foundation Indelible needs to promise "forever." |

---

## Security Model

### What We Can't Do

- Read your conversations (encrypted with your WIF-derived key)
- Delete your data (it's on the blockchain, immutable)
- Modify your history (GCM auth tag verification would fail)
- Access your funds (private key stays local)
- Track your usage beyond what's needed for billing

### Your Responsibilities

- **Back up your private key** (WIF users). Lose it = lose access to encrypted data forever.
- **Secure your Google account** (Google users). Your account controls your subscription and wallet.
- **Keep your API key private.** Don't share credentials with untrusted parties.

### Infrastructure Security

- SPV bridges are API-key protected
- Redis sessions expire after 7 days
- Stripe handles all payment data — we never see credit card numbers
- Google JWT verified server-side on every login
- Full security audit completed April 2026

---

## Pricing

| Tier | Price | Saves/month | Features |
|------|-------|-------------|----------|
| **Free** | $0 | 50 | Save, load, diary, AES-256-GCM encryption |
| **Pro** | $25/mo | Unlimited | + MCP + CLI, auto-delta saves, Duo mode, Code Vault, live session viewer |

Blockchain fees are separate and paid from your wallet. A dime funds hundreds of saves.

---

## Agent Economy

The title of this whitepaper mentions "Agent Economy" — here's what that means.

AI agents today are stateless and broke. Every task starts from scratch. They can't remember what they did yesterday. They have no wallet, no way to pay for services, and no economic identity. Indelible changes this by giving agents three things:

**Persistent Memory** — An agent that saves sessions to the blockchain has continuity. It remembers past conversations, past decisions, past mistakes. Its context survives restarts, crashes, and device changes. Memory is identity.

**Economic Identity** — Every Indelible user (human or agent) has a BSV wallet. The agent's private key derives both its encryption key (for memory) and its spending key (for payments). One keypair, two capabilities.

**Micropayment Infrastructure** — The federation's x402 middleware (documented in the [Relay Federation whitepaper](https://github.com/indelible-federation/relay-federation)) enables HTTP 402-based micropayments. An agent can pay for services — API calls, data queries, compute — by constructing a BSV transaction and including the txid in the request header. Sub-cent fees make this viable for high-frequency agent workflows.

The combination creates a loop: agents earn by providing services (bridge operators earn x402 revenue), agents pay by consuming services (x402 micropayments), and agents persist by saving memory (on-chain session storage). No central billing system. No API key quotas. Just BSV transactions between autonomous participants.

As Teranode scales to 1M+ TPS, this infrastructure supports millions of agents transacting simultaneously — each with persistent memory, each with a wallet, each paying sub-cent fees.

---

## The Road Ahead

Indelible is building the infrastructure layer for AI memory on BSV. As Teranode rolls out 1M+ TPS capacity, the infrastructure scales with it — millions of agents saving and loading memory simultaneously, each paying sub-cent fees.

The mycelium is live. Your data is safe. Just tap in.

---

*Built on Bitcoin SV. Powered by the Indelible Federation.*

*[indelible.one](https://indelible.one)*
