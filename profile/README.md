<!-- Org profile for github.com/InvictusLP. Lives in the InvictusLP/.github repo at profile/README.md. -->

# Invictus & Demeter — AI-assisted concentrated liquidity on BNB Chain

**Invictus** lets anyone provide concentrated liquidity (Uniswap v3 / PancakeSwap v3 & v4) from **Telegram** or the **web**, without wrestling with tick math, range calculators, or block explorers. Pick a token, choose a pool and amount, and the platform handles approvals, funding swaps, minting, and live PnL tracking.

For **BNB Hack Bangkok 2026**, we shipped **BNB Chain (Chain ID 56)** support, an **in-app AI LP research agent** on the web dashboard, and **Demeter** — a conversational ReAct AI LP & RWA agent in Telegram (`grammY`) backed by deterministic breakeven math, **CoinMarketCap**, and **Cournot Intelligence Oracle**.

**Neither AI agent ever moves funds on its own.** Positions open or close only after a user reviews the plan and explicitly confirms it.

| | |
|---|---|
| 🌐 **Live app** | `https://lpinvictus.com/` |
| 🤖 **Telegram bot** | `https://t.me/@lpinvictus_bot` |
| 📘 **Docs** | `https://docs.lpinvictus.com/` |
| 🎬 **Demo video** | `https://drive.google.com/file/d/1mDKtM11jrkipiewDmAQbbO9rHvgogDsS/view?usp=drive_link` |
| 🔗 **BNB mainnet proof** | open LP: `https://bscscan.com/tx/0x5ed782b180817a3263d388b21132cceebc75b52debaf3147e2fcc9bc3077437c`<br>close LP: `https://bscscan.com/tx/0xf19be1ed59ef19b24b5e310785502b2714e61eb9f869651a1bf3d1be1493af14` |

---

## The problem

Concentrated liquidity earns far more fees than full-range LP, but only if you pick the right pool, size the range to real volatility, and exit before a token rugs or drifts out of range. In practice, that means jumping between a DEX UI, a range calculator, a token scanner, holder charts, and price feeds. Most people either skip concentrated liquidity altogether or get caught in impermanent loss they could have avoided.

## What we built

- **One-message LP (`hackathon-web` & `hackathon-telegram`).** Paste a contract address, pick a pool, set an amount and range, and let one flow handle approvals, the funding swap, and the mint with live progress updates.
- **Demeter — ReAct AI LP & RWA Agent (`demeter`).** A conversational `grammY` Telegram agent built for **BNB Chain (56)** across PancakeSwap v3/v4, Uniswap v3, Thena, and **Ondo RWA tokenized stocks** (`NVDAon`, `AAPLon`, `TSLAon`, and more).
  - Pulls live quotes from **CoinMarketCap**, optional downside probabilities from **Cournot Intelligence Oracle**, and on-chain safety/orderflow signals from **GoPlus Security**, **GeckoTerminal**, **DexScreener**, and **DefiLlama**.
  - Enforces deterministic math gates in code — including a breakeven volatility gate ($\sigma^* = \sqrt{8 f \tau}$) and US equity session / weekend gap-risk floors for RWA pairs — so the LLM explains the trade-off while code sets the bounds.
  - Supports shadow **Paper Mode** (`/paper`) for testing strategies with zero real funds, 4-layer memory, and one-tap **Confirm / Cancel** execution via `hackathon-backend` or standalone BSC routing.
- **AI LP Research Agent (`hackathon-backend` & `hackathon-web`).** On any pool page, click **Analyze with AI**. The model (`xAI Grok` tool calling) inspects only the evidence it needs:

  | Tool | What it reads |
  |---|---|
  | `get_token_contract_risk` | Proxy type (EIP-1967 / EIP-1167), owner status, mint / blacklist / pause / fee-setter functions, buy-sell honeypot probe |
  | `get_token_holders` | Top-1 / top-10 / pool / deployer / burn concentration from `Transfer` logs |
  | `get_token_supply` | Total supply, burned share, FDV |
  | `get_token_age` | Exact deploy block and deployer |
  | `get_price_action` | Candles, 5m to 1d |
  | `get_cmc_market` | **CoinMarketCap** price, market cap, 24h volume, changes (looked up by contract address, never by symbol) |

  It returns a validated **LP score (0–100)**, a **price range**, confidence level, summary, and risk flags. **Apply to range** only fills the entry form.
- **BNB Chain support & honest PnL.** BNB Chain sits alongside Robinhood Chain and Arc behind a shared network switcher. An append-only ledger records every movement of money in the same database transaction as rollups, so all-time, daily, and shareable PnL cards reflect real settled numbers.

## Safety by design

- **AI is strictly advisory.** Both the web research agent and Demeter's ReAct loop cannot submit transactions. On-chain execution requires an explicit user tap on **Confirm**.
- **Prompt-injection & scope locks.** The web agent's tools are read-only and locked to the target pool, with sanitized names/symbols, masked addresses, and 8 KB tool-output caps. Demeter pins Chain ID `56` and directory-verified pools directly in adapter code.
- **Bounded execution & auditability.** The web AI agent is capped at 6 turns, 10 tool calls, 20s per tool, and 90s total, with full trace storage. Demeter supports cooperative `AbortSignal` interruption (`/stop`) and deterministic fallback planning.
- **Encrypted custodial vaults.** Wallet keys are encrypted with AES-256-GCM (HKDF per user in `hackathon-backend`; scrypt + AAD binding in Demeter's standalone vault), while the master key never touches the database.
- **Transaction guards.** Every mint/close runs honeypot checks, gas-in-USD and swap-loss caps, pre-sign range drift checks, and per-wallet nonce locking.

## Architecture

```mermaid
flowchart TB
  Browser["Browser / Mini App"] --> Web["hackathon-web (Next.js 16)"]
  TgUser["Telegram Users"] --> TgBot["hackathon-telegram (Thin Bot)"]
  TgUser --> Demeter["demeter (ReAct AI LP & RWA Agent)"]

  Web -->|"/api proxy"| Backend["hackathon-backend (Express 5 + viem)"]
  TgBot -->|"/internal/bot/call"| Backend
  Demeter -->|"RPC or standalone BSC"| Backend

  Demeter -->|"Quotes & Risk"| Oracles["CoinMarketCap · Cournot Oracle · GoPlus · DEX Data"]
  Demeter -->|"ReAct Reasoning"| LLM["xAI Grok / OpenAI-compatible LLM"]
  Demeter -->|"Standalone Swaps"| Aggregators["KyberSwap · OpenOcean · Velora"]

  Backend --> DB["PostgreSQL (Append-only Ledger)"]
  Backend --> Cache["Redis (Cache & Rate Limits)"]
  Backend -->|"Tool Calling"| LLM
  Backend -->|"Market Data"| Oracles
  Backend -->|"Signed Txs"| Chains["BNB Chain (56) · Robinhood Chain · Arc"]
```

## Public hackathon repositories

| Repository | Role |
|---|---|
| [`demeter`](https://github.com/InvictusLP/demeter) | Context-aware ReAct AI LP & RWA agent for BNB Chain (`grammY`, quantitative breakeven gates, Paper Mode, standalone or backend-connected). |
| [`hackathon-backend`](https://github.com/InvictusLP/hackathon-backend) | Core API, LP engine, on-chain AI research agent (`src/ai`), encrypted wallets, append-only ledger, and data ingestion. |
| [`hackathon-web`](https://github.com/InvictusLP/hackathon-web) | Next.js 16 dashboard: portfolio, pools, AI analysis card, PnL cards, and admin views. |
| [`hackathon-telegram`](https://github.com/InvictusLP/hackathon-telegram) | Thin Telegram client for Invictus. Holds no database and no keys; delegates all actions to `hackathon-backend`. |

## Built during the hackathon

| Date | Repo | Change |
|---|---|---|
| 2026-11-25 | `hackathon-backend` · `hackathon-web` · `hackathon-telegram` | **BNB Chain (56) support** and shared network switcher |
| 2026-11-25 | `hackathon-backend` · `hackathon-web` | Pool-entry rounding fix; closed-pool modal follows the active network |
| 2026-11-27 | `hackathon-backend` | **AI LP analysis & research agent**: on-chain risk/holders/supply/age, CoinMarketCap enrichment, xAI tool calling, trace storage |
| 2026-11-27 | `hackathon-web` | AI analysis card on the pool page (range side, apply to range, stale detection) |
| 2026-11-27 | `hackathon-backend` · `hackathon-web` | BNB Chain candle intervals and charts |
| 2026-11-27 | `demeter` | **Demeter AI LP & RWA agent**: interruptible ReAct harness, breakeven $\sigma^*$ gate, Cournot Oracle, Ondo RWA stock pools, Paper Mode & autonomous engine |

## Tech stack

TypeScript · Node.js 22 · Express 5 · grammY · PostgreSQL · Redis · viem · Next.js 16 / React 19 · Tailwind CSS 4 · shadcn/ui · xAI Grok · CoinMarketCap API · Cournot Intelligence Oracle · GoPlus · Docker

## Roadmap

- Unified `/analyze` command in Telegram with one-tap range application.
- Continuous position-level monitoring that re-checks open positions and flags exit signals.
- Deeper RWA pool coverage and launchpad integrations on BNB Chain.

---

<sub>© 2026 ENCLAVIUM. All rights reserved. The source code is shared for hackathon evaluation only. See each repository's LICENSE.</sub>
