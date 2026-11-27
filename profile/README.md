<!-- Org profile for github.com/InvictusLP. Lives in the InvictusLP/.github repo at profile/README.md. -->

# Invictus — AI-assisted concentrated liquidity on BNB Chain

**Invictus** lets anyone provide concentrated liquidity (Uniswap v3-style) from **Telegram** or the **web**, without touching a range calculator or a block explorer. Paste a token, pick a pool, choose an amount, and Invictus runs the approvals, funding swap, mint and receipt for you. It then prices the position live and keeps the PnL honest.

During this hackathon we added **BNB Chain (56)** and an **AI LP research agent**. The agent investigates a pool's token on-chain, pulls market data from CoinMarketCap, and recommends a score and a price range. **The agent never moves funds.** A position opens only after the user reviews the plan and confirms it.

| | |
|---|---|
| 🌐 **Live app** | `https://lpinvictus.com/` |
| 🤖 **Telegram bot** | `https://t.me/@lpinvictus_bot` |
| 📘 **Docs** | `https://docs.lpinvictus.com/` |
| 🎬 **Demo video** | `https://drive.google.com/file/d/1mDKtM11jrkipiewDmAQbbO9rHvgogDsS/view?usp=drive_link` |
| 🔗 **BNB mainnet proof** | open LP: `https://bscscan.com/tx/0x5ed782b180817a3263d388b21132cceebc75b52debaf3147e2fcc9bc3077437c`<br>close LP: `https://bscscan.com/tx/0xf19be1ed59ef19b24b5e310785502b2714e61eb9f869651a1bf3d1be1493af14` |

---

## The problem

Concentrated liquidity earns far more than full-range LP, but only if you choose the right pool and range, and get out before the token dumps. Today that means juggling a DEX UI, a range calculator, a token scanner, a holder explorer and a price chart. Most users either avoid it or lose money to a rug they could have spotted.

## What Invictus does

- **One-message LP.** Telegram or web: contract address → pool → amount → range → done. Approvals, the funding swap and the mint run as one flow, with live progress.
- **AI LP research agent (new).** On a pool page, press **Analyze with AI**. The model (xAI Grok, tool calling) chooses which evidence it needs:

  | Tool | What it reads |
  |---|---|
  | `get_token_contract_risk` | Proxy type (EIP-1967 / EIP-1167), owner status, mint / blacklist / pause / fee-setter functions, buy-sell honeypot probe |
  | `get_token_holders` | Top-1 / top-10 / pool / deployer / burn concentration from Transfer logs |
  | `get_token_supply` | Total supply, burned share, FDV |
  | `get_token_age` | Exact deploy block and deployer |
  | `get_price_action` | Candles, 5m to 1d |
  | `get_cmc_market` | **CoinMarketCap** price, market cap, 24h volume, changes (looked up by contract address, never by symbol) |

  The agent then submits a validated **LP score (0–100)**, a **price range** (both sides, below spot or above spot), a confidence level, a summary and its risks. **Apply to range** only fills the entry form.
- **BNB Chain support (new).** BNB Chain sits alongside Robinhood Chain and Arc, with one network switcher shared by the web app and the bot.
- **Live positions and real PnL.** An append-only ledger records every movement of money, so all-time and daily numbers are recorded, never reconstructed.
- **Shareable PnL cards** for trades, positions, days, weeks and the monthly calendar, each carrying the owner's referral link.

## Safety by design

- **AI is advisory only.** The model's tools are read-only and locked to the pool being analyzed. It has no wallet, balance or identity data and cannot call any write path.
- **Prompt-injection hardening.** Token names and symbols are sanitized and addresses are masked before they reach the model. Tool output is capped at 8 KB.
- **Bounded agent.** It is limited to 6 turns, 10 tool calls, 20 s per tool and 90 s overall. Every answer is validated (units, range side, bounds) before the user sees it. Every run is stored with its full trace for auditing.
- **Custodial keys done carefully.** Each wallet has its own key encrypted with AES-256-GCM under HKDF(master key, user id), and the master key never touches the database. Withdrawals and key exports always need confirmation in Telegram.
- **Transaction guards.** There are caps on gas (USD) and swap loss, a honeypot check before buying, and per-wallet nonce locking.

## Architecture

```
            ┌──────────────┐        ┌──────────────┐
  Browser → │   web        │        │  telegram    │ ← Telegram users
            │ Next.js 16   │        │ Bot API poll │
            └──────┬───────┘        └──────┬───────┘
          /api (proxy)                     │ internal bot API (token-auth)
                   ▼                       ▼
            ┌─────────────────────────────────────┐
            │ backend  (Express 5, TypeScript)    │
            │  • LP engine: plan → swap → mint    │──── viem ───► BNB Chain · Robinhood Chain · Arc
            │  • AI research agent (src/ai)       │──── xAI Grok (tool calling)
            │  • wallets, ledger, PnL, referrals  │──── CoinMarketCap · Kyber · DexScreener · GeckoTerminal
            └──────────┬───────────────┬──────────┘
                    PostgreSQL        Redis (cache only)
```

## Repositories

| Repo | Role |
|---|---|
| [`backend`](https://github.com/InvictusLP/backend) | API, LP engine, AI agent, wallets, ledger and data ingestion. The only service that holds keys. |
| [`web`](https://github.com/InvictusLP/web) | Next.js 16 dashboard: portfolio, pools, AI analysis card, PnL, admin |
| [`telegram`](https://github.com/InvictusLP/telegram) | Thin Telegram client. No database and no keys; it calls the backend for everything. |

## Built during the hackathon

| Date | Repo | Change |
|---|---|---|
| 2026-11-25 | backend #4 · web #11 · telegram #2 | **BNB Chain (56) support** and a shared network switcher |
| 2026-11-25 | backend #8 · web #12 | Pool-entry rounding fix; closed-pool modal follows the current network |
| 2026-11-27 | backend #10 | **AI LP analysis**: on-chain token data (contract risk, holders, supply, age), CoinMarketCap enrichment, validated score and range |
| 2026-11-27 | backend #11 | **AI LP research agent**: xAI tool calling, read-only tools, limits, trace storage, single-mode fallback |
| 2026-11-27 | web #13 | AI analysis card on the pool page (range side, apply to range, stale detection) |
| 2026-11-27 | backend #13 · web #16 | BNB Chain candle intervals and charts |

## Tech stack

TypeScript · Node.js 22 · Express 5 · PostgreSQL · Redis · viem · Next.js 16 / React 19 · Tailwind CSS 4 · shadcn/ui · Telegram Bot API · xAI Grok (tool-calling agent) · CoinMarketCap API · Docker

## Roadmap

- `/analyze` in Telegram: the same agent in chat, with a one-tap "open with this range".
- Position-level monitoring: the agent re-checks open positions and suggests exits.
- RWA pools and launchpad integrations on BNB Chain.

---

<sub>© 2026 ENCLAVIUM. All rights reserved. The source code is shared for hackathon evaluation only. See each repository's LICENSE.</sub>
