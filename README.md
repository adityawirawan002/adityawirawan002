# Aditya Wirawan (`@adityawirawan002`)

Building **zero-dependency, non-custodial DeFi, Prediction Market & AI-Agent developer infrastructure** — **10 Cloudflare Workers**, **11 live npm packages (`5,339+` weekly downloads; `4` scoped `@moni73/*` + `7` standalone MCP bridges)**, **8 Root JSON-RPC 2.0 MCP Servers (54 live tools)** + **15-tool stdio MCP server** — **10 active servers** in the Official MCP Registry (incl. `io.github.adityawirawan002/defi-agent-tools@1.4.0`), **12 live RSS 2.0 & JSON Feed 1.1 syndication feeds (380 live items)**, TypeScript & Python AI-agent toolpacks (**15 live tools**, incl. AutoGen adapter), embeddable Web Components, real-time quant radars, **6 GitHub Pages Interactive Playgrounds**, **7 Hugging Face Static Spaces + 2 live Open Datasets (`259` downloads)**, browser extensions, and **55/55 Open VSX IDE extensions (`25,020+` downloads)** — verified across **268/268 sitemap URLs** (**100%** canonical + OG/Twitter Card parity) and **`67/67 OK`** automated checks.

Zero custody · Zero KYC · Open Source (MIT).

---

## Live Non-Custodial DeFi & Prediction Market Suite

### 1. Sharp Polymarket Terminal v2.4.0 — CLOB V2 & 89 Polymarket Perps
Real-time Polymarket whale-flow signals, **89 live Polymarket Perps** ([`/perps`](https://sharp.monis.dpdns.org/perps) — Pre-IPO AI `OPENAI-USD`, GPU compute `H100-USD`/`B300-USD`, equities, indices & crypto), **Copy Whales** leaderboard & wallet mirror ([`/copy-whales`](https://sharp.monis.dpdns.org/copy-whales)), **UMA OracleWatch disputes** ([`/uma-disputes`](https://sharp.monis.dpdns.org/uma-disputes)), **live RSS 2.0 & JSON Feed 1.1** ([`/feed.xml`](https://sharp.monis.dpdns.org/feed.xml) · [`/feed.json`](https://sharp.monis.dpdns.org/feed.json)), **11 MCP tools**, CLOB V2 orderbook analytics, and non-custodial order routing (**15 bps taker / 5 bps maker** active builder code `0xa5fb3000...ad1a88`).
- **CLI / MCP (`v1.4.2`):** `npx @moni73/sharp-poly-cli@1.4.2` (e.g. `perps --symbol OPENAI-USD`) · [adityawirawan002/sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli)
- **Official MCP Registry (`v1.4.2`):** `io.github.adityawirawan002/sharp-polymarket` — root `POST /` & `POST /mcp` at `https://sharp.monis.dpdns.org/mcp` (11 live tools)
- **CLOB V2 Starter & Playground:** [adityawirawan002/polymarket-clob-v2-starter](https://github.com/adityawirawan002/polymarket-clob-v2-starter) · [GitHub Pages Playground](https://adityawirawan002.github.io/polymarket-clob-v2-starter/) · [HF Space](https://huggingface.co/spaces/Moni73/polymarket-clob-v2-playground)
- **Zero-Server Bots:** [polymarket-copy-trading-bot](https://github.com/adityawirawan002/polymarket-copy-trading-bot) ([Live Simulator](https://adityawirawan002.github.io/polymarket-copy-trading-bot/)) · [polymarket-whale-alert-bot](https://github.com/adityawirawan002/polymarket-whale-alert-bot) (Discord & Telegram whale/cluster/UMA alerts)
- **Live Web & Feeds:** [sharp.monis.dpdns.org](https://sharp.monis.dpdns.org/) · [`/perps`](https://sharp.monis.dpdns.org/perps) · [`/copy-whales`](https://sharp.monis.dpdns.org/copy-whales) · [`/uma-disputes`](https://sharp.monis.dpdns.org/uma-disputes) · [`/feed.xml`](https://sharp.monis.dpdns.org/feed.xml) · [`/feed.json`](https://sharp.monis.dpdns.org/feed.json) · [Telegram Mini-App](https://sharp.monis.dpdns.org/tma) · [Pages Terminal](https://adityawirawan002.github.io/sharp-poly-cli/) · [HF Space](https://huggingface.co/spaces/Moni73/polymarket-whale-radar)

### 2. MoniSwap Top-50 Solana Rug-Shield & Jupiter Ultra V2
Pre-trade Solana SPL/Token-2022 safety scanner covering **50 verified Solana tokens** (mint/freeze authority, liquidity & rug-shield checks) with live syndication ([`/feed.xml`](https://swap.monis.dpdns.org/feed.xml) · [`/feed.json`](https://swap.monis.dpdns.org/feed.json)), a zero-server GitHub Actions watchlist alert bot, browser extension, and non-custodial Jupiter Ultra V2 swap routing (**40 bps net** referral PDA).
- **CLI / MCP Server (`v1.0.2`):** `npx @moni73/solana-rug-swap-mcp@1.0.2` · [adityawirawan002/solana-rug-swap-mcp](https://github.com/adityawirawan002/solana-rug-swap-mcp)
- **Official MCP Registry (`v1.0.2`):** `io.github.adityawirawan002/solana-rug-swap` — root `POST /` & `POST /mcp` at `https://swap.monis.dpdns.org/mcp` (4 live tools)
- **Browser Extension (Firefox & Chrome MV3):** [adityawirawan002/solana-rug-shield-extension](https://github.com/adityawirawan002/solana-rug-shield-extension)
- **Zero-Server Watchlist Bot (Discord/TG):** [adityawirawan002/solana-token-rug-monitor](https://github.com/adityawirawan002/solana-token-rug-monitor)
- **Live Web & Feeds:** [swap.monis.dpdns.org](https://swap.monis.dpdns.org) · [`/feed.xml`](https://swap.monis.dpdns.org/feed.xml) · [`/feed.json`](https://swap.monis.dpdns.org/feed.json) · [Pages Scanner](https://adityawirawan002.github.io/solana-rug-swap-mcp/) · [HF Space](https://huggingface.co/spaces/Moni73/solana-rug-shield-swap)

### 3. AgentRoute — 59-Chain Swap & 40 Live Bridge Corridors
Zero-dependency embeddable `<agentroute-swap>` Web Component and CLI comparing 10 liquidity & bridge rails across **59 chains** and **40 verified `/bridge/<from>-to-<to>` corridors** (incl. [`/bridge/base-to-polygon`](https://route.monis.dpdns.org/bridge/base-to-polygon) & [`/bridge/solana-to-base`](https://route.monis.dpdns.org/bridge/solana-to-base); Relay.link, deBridge DLN, Across, LI.FI, Mayan Swift, CoW Swap MEV intents, KyberSwap, ParaSwap, 0x, Jupiter; **20–40 bps** protocol-native fee).
- **CLI / Web Component (`v1.1.0`):** `npx @moni73/swap-widget@1.1.0` · [adityawirawan002/cross-chain-swap-widget](https://github.com/adityawirawan002/cross-chain-swap-widget)
- **Official MCP Registry (`v2.3.1`):** `io.github.adityawirawan002/agentroute` — root `POST /` & `POST /mcp` at `https://route.monis.dpdns.org/mcp` (8 live tools)
- **Live Web & Feeds:** [route.monis.dpdns.org](https://route.monis.dpdns.org) · [`/bridge/base-to-polygon`](https://route.monis.dpdns.org/bridge/base-to-polygon) · [`/feed.xml`](https://route.monis.dpdns.org/feed.xml) · [`/feed.json`](https://route.monis.dpdns.org/feed.json) · [Pages Demo](https://adityawirawan002.github.io/cross-chain-swap-widget/) · [HF Space](https://huggingface.co/spaces/Moni73/agentroute-crosschain-swap)

### 4. AI-Agent Toolpacks & Skills (`defi-agent-tools` & `defi-agent-skills`)
Zero-dependency TypeScript/ESM and Python toolpacks plus 4 drop-in `SKILL.md` agent instruction packs wrapping **Polymarket CLOB V2**, **89 Polymarket Perps**, **8-venue perp funding arb**, **Polymarket vs Kalshi arbitrage**, **Solana Rug-Shield + Jupiter Ultra V2**, **59-chain AgentRoute swaps & bridges**, and **12 live RSS 2.0 & JSON Feed 1.1 syndication feeds**.
- **TypeScript / ESM SDK & 15-Tool Stdio MCP (`@moni73/defi-agent-tools@1.4.0`):** `npx -y @moni73/defi-agent-tools` · `npm i @moni73/defi-agent-tools@1.4.0` (**15 live tools** for Claude Desktop, Cursor, Codex, Vercel AI SDK, OpenAI, Anthropic & LangChain.js; Official MCP Registry #10 `io.github.adityawirawan002/defi-agent-tools@1.4.0`) — [npm](https://www.npmjs.com/package/@moni73/defi-agent-tools) · [GitHub](https://github.com/adityawirawan002/defi-agent-tools) · [15-Tool Live Feeds Playground](https://adityawirawan002.github.io/defi-agent-tools/) · [HF Space](https://huggingface.co/spaces/Moni73/defi-agent-tools-playground)
- **Python SDK & Stdio MCP (`defi-agent-tools-py@0.5.0`, Release `v0.5.0`):** [adityawirawan002/defi-agent-tools-py](https://github.com/adityawirawan002/defi-agent-tools-py) — **15 live stdlib typed tools** + built-in stdio MCP server (`python3 -m defi_agent_tools.mcp`) + **AutoGen adapter** alongside OpenAI Agents SDK, LangChain, CrewAI & Anthropic Claude (`pip install git+https://github.com/adityawirawan002/defi-agent-tools-py.git@v0.5.0`)
- **DeFi Agent Skills (`SKILL.md`):** [adityawirawan002/defi-agent-skills](https://github.com/adityawirawan002/defi-agent-skills) — 4 drop-in skills (`polymarket-clob-v2`, `polymarket-perps-funding`, `cross-chain-agentroute`, `solana-rug-swap`) for Claude Code, Codex, Cursor & OpenClaw

### 5. Quant Radars & Zero-Server Bots
- **FundingRadar:** 8 perpetual venues (incl. 89 Polymarket Perps) + **30 `/funding/<SYM>` live pages** — [funding.monis.dpdns.org](https://funding.monis.dpdns.org/) · [`/polymarket-perps-funding`](https://funding.monis.dpdns.org/polymarket-perps-funding) · [`/feed.xml`](https://funding.monis.dpdns.org/feed.xml) · [`/feed.json`](https://funding.monis.dpdns.org/feed.json) · [GitHub](https://github.com/adityawirawan002/funding-radar)
- **CrossArb:** Polymarket vs Kalshi (+ Limitless Base) + **10 `/compare/<slug>` live verticals** — [arb.monis.dpdns.org](https://arb.monis.dpdns.org/) · [`/polymarket-vs-kalshi-arbitrage`](https://arb.monis.dpdns.org/polymarket-vs-kalshi-arbitrage) · [`/feed.xml`](https://arb.monis.dpdns.org/feed.xml) · [`/feed.json`](https://arb.monis.dpdns.org/feed.json) · [GitHub](https://github.com/adityawirawan002/crossarb)
- **LoopGuard:** Pendle v2 PT × Morpho Blue + **10 `/strategies/<slug>` leveraged loops** — [yield.monis.dpdns.org](https://yield.monis.dpdns.org/) · [`/pendle-morpho-loops`](https://yield.monis.dpdns.org/pendle-morpho-loops) · [`/feed.xml`](https://yield.monis.dpdns.org/feed.xml) · [`/feed.json`](https://yield.monis.dpdns.org/feed.json) · [GitHub](https://github.com/adityawirawan002/loopguard)
- **Zero-Server Bots & Starters:** [polymarket-copy-trading-bot](https://github.com/adityawirawan002/polymarket-copy-trading-bot) · [polymarket-whale-alert-bot](https://github.com/adityawirawan002/polymarket-whale-alert-bot) · [polymarket-clob-v2-starter](https://github.com/adityawirawan002/polymarket-clob-v2-starter) · [solana-token-rug-monitor](https://github.com/adityawirawan002/solana-token-rug-monitor)

---

## 10 Active Official MCP Registry Servers (8 Root HTTP Servers · 54 Live Tools + 15-Tool Stdio MCP)

All 8 remote servers accept keyless Streamable HTTP JSON-RPC 2.0 on **both `POST /` (root)** and **`POST /mcp`** (`HEAD /mcp` returns `200 OK`), complemented by the unified 15-tool `io.github.adityawirawan002/defi-agent-tools@1.4.0` stdio MCP server:

| MCP Server / Registry ID | Root `POST /` & `/mcp` Endpoint | Live Tools & Focus | Syndication Feed |
| --- | --- | --- | --- |
| `io.github.adityawirawan002/sharp-polymarket` (`v1.4.2`) | `https://sharp.monis.dpdns.org/mcp` | **11 tools** — Sharp v2.4.0 Whales, Copy Whales, 89 Perps, UMA, CLOB V2 | [`/feed.xml`](https://sharp.monis.dpdns.org/feed.xml) · [`/feed.json`](https://sharp.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/solana-rug-swap` (`v1.0.2`) | `https://swap.monis.dpdns.org/mcp` | **4 tools** — Top-50 Solana SPL/Token-2022 Rug-Shield & Jupiter Ultra V2 | [`/feed.xml`](https://swap.monis.dpdns.org/feed.xml) · [`/feed.json`](https://swap.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/agentroute` (`v2.3.1`) | `https://route.monis.dpdns.org/mcp` | **8 tools** — 59-chain swap, 40 bridge corridors & CoW MEV intents | [`/feed.xml`](https://route.monis.dpdns.org/feed.xml) · [`/feed.json`](https://route.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/funding-radar` | `https://funding.monis.dpdns.org/mcp` | **4 tools** — 8-venue perp funding arb & 89 Polymarket Perps | [`/feed.xml`](https://funding.monis.dpdns.org/feed.xml) · [`/feed.json`](https://funding.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/crossarb` | `https://arb.monis.dpdns.org/mcp` | **3 tools** — Polymarket vs Kalshi (+ Limitless Base) spreads | [`/feed.xml`](https://arb.monis.dpdns.org/feed.xml) · [`/feed.json`](https://arb.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/loopguard` | `https://yield.monis.dpdns.org/mcp` | **3 tools** — Pendle v2 PT × Morpho Blue leveraged loops | [`/feed.xml`](https://yield.monis.dpdns.org/feed.xml) · [`/feed.json`](https://yield.monis.dpdns.org/feed.json) |
| `io.github.adityawirawan002/solquant-402` (`v1.2.0`) | `https://x402.monis.dpdns.org/mcp` | **12 tools** — Solana quant alpha, token analytics & x402 API | [x402.monis.dpdns.org](https://x402.monis.dpdns.org/) |
| `io.github.adityawirawan002/moni-watch` (`v2.6.0`) | `https://monitor.monis.dpdns.org/mcp` | **9 tools** — Live MCP server uptime, latency & registry telemetry | [monitor.monis.dpdns.org](https://monitor.monis.dpdns.org/) |
| `io.github.adityawirawan002/defi-agent-tools` (`v1.4.0`) | `npx -y @moni73/defi-agent-tools` (stdio) | **15 tools** — Unified Polymarket, Perps, Funding, CrossArb, Solana Rug-Shield & 59-Chain AgentRoute MCP | [Playground](https://adityawirawan002.github.io/defi-agent-tools/) · [npm](https://www.npmjs.com/package/@moni73/defi-agent-tools) |

---

## Quick Start (Zero Install)

```bash
# 1-Command 15-Tool DeFi & Prediction Market Stdio MCP Server (v1.4.0 — Official MCP Registry #10)
npx -y @moni73/defi-agent-tools
npm i @moni73/defi-agent-tools@1.4.0

# Python 15-Tool Stdlib AI-Agent Toolpack & Stdio MCP (v0.5.0 — OpenAI, LangChain, CrewAI, AutoGen, Claude)
pip install git+https://github.com/adityawirawan002/defi-agent-tools-py.git@v0.5.0
python3 -m defi_agent_tools.mcp

# Polymarket CLOB V2 & 89-market Perps CLI / MCP (v1.4.2)
npx @moni73/sharp-poly-cli@1.4.2 perps --symbol OPENAI-USD

# Solana Rug-Shield & Jupiter Ultra V2 MCP server (v1.0.2)
npx @moni73/solana-rug-swap-mcp@1.0.2

# 59-chain cross-chain swap & 40-corridor bridge CLI / Web Component (v1.1.0)
npx @moni73/swap-widget@1.1.0
```

---

## Live Public Surfaces: 6 GitHub Pages Playgrounds, 7 Hugging Face Spaces + 2 Open Datasets

- **Hugging Face Profile (7 Static Spaces):** [huggingface.co/Moni73](https://huggingface.co/Moni73)
- **Open Hugging Face Datasets (2 live · `259` downloads):** [Moni73/polymarket-whale-uma-perps-snapshot](https://huggingface.co/datasets/Moni73/polymarket-whale-uma-perps-snapshot) (`196` downloads — Polymarket whales, UMA Oracle disputes, 89 Perps funding & Kalshi spreads) · [Moni73/solana-rug-safety-and-defi-funding-snapshot](https://huggingface.co/datasets/Moni73/solana-rug-safety-and-defi-funding-snapshot) (`63` downloads — Solana Top-50 Rug-Shield, 8-venue perp funding & Pendle × Morpho yields · updated `2026-12-28`)
- **Ecosystem Hub & Syndication Index:** [monis.dpdns.org](https://monis.dpdns.org/)
- **Live Verification & SEO Parity:** **10** Cloudflare Workers · **268/268** sitemap URLs (**100%** canonical + OG/Twitter Card parity) · **`67/67 OK`** automated verifier (**8** Root MCP servers / **54** live tools · **12** RSS 2.0 + JSON Feed 1.1 feeds / **380** live items) · **`5,339+`** weekly npm downloads across **11 live npm packages** (`4` scoped `@moni73/*`: `@moni73/sharp-poly-cli@1.4.2`, `@moni73/defi-agent-tools@1.4.0`, `@moni73/solana-rug-swap-mcp@1.0.2`, `@moni73/swap-widget@1.1.0` + `7` standalone MCP bridges) · **10** active Official MCP Registry servers (`io.github.adityawirawan002/defi-agent-tools@1.4.0`)

| Service | Focus | Web / 6 GitHub Pages Playgrounds / 7 HF Spaces | Source |
| --- | --- | --- | --- |
| **Sharp v2.4.0 & CLOB V2 Starter** | Polymarket whales, 89 Perps (`/perps`), Copy Whales, UMA disputes & EIP-712 starter | [Sharp Terminal](https://sharp.monis.dpdns.org/) · [`/perps`](https://sharp.monis.dpdns.org/perps) · [`/copy-whales`](https://sharp.monis.dpdns.org/copy-whales) · [`/uma-disputes`](https://sharp.monis.dpdns.org/uma-disputes) · [CLOB V2 Playground](https://adityawirawan002.github.io/polymarket-clob-v2-starter/) · [Pages Terminal](https://adityawirawan002.github.io/sharp-poly-cli/) · [Copy Bot Pages](https://adityawirawan002.github.io/polymarket-copy-trading-bot/) · [Whale HF Space](https://huggingface.co/spaces/Moni73/polymarket-whale-radar) · [CLOB V2 HF Space](https://huggingface.co/spaces/Moni73/polymarket-clob-v2-playground) | [polymarket-clob-v2-starter](https://github.com/adityawirawan002/polymarket-clob-v2-starter) · [sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli) · [copy-bot](https://github.com/adityawirawan002/polymarket-copy-trading-bot) · [whale-alert-bot](https://github.com/adityawirawan002/polymarket-whale-alert-bot) |
| **DeFi Agent Toolpacks (`v1.4.0` / `v0.5.0`)** | 15 live TS & Python stdlib tools + Stdio MCP (`npx -y @moni73/defi-agent-tools` · `python3 -m defi_agent_tools.mcp`) + AutoGen adapter + 4 `SKILL.md` packs | [15-Tool Live Feeds Playground](https://adityawirawan002.github.io/defi-agent-tools/) · [HF Space](https://huggingface.co/spaces/Moni73/defi-agent-tools-playground) · [npm](https://www.npmjs.com/package/@moni73/defi-agent-tools) | [defi-agent-tools](https://github.com/adityawirawan002/defi-agent-tools) · [defi-agent-tools-py](https://github.com/adityawirawan002/defi-agent-tools-py) · [defi-agent-skills](https://github.com/adityawirawan002/defi-agent-skills) |
| **MoniSwap Top-50 & Rug Monitor** | 50 verified Solana tokens, SPL/Token-2022 rug-check, Jupiter Ultra V2, Discord/TG bot & MV3 extension | [Web](https://swap.monis.dpdns.org) · [Pages Scanner](https://adityawirawan002.github.io/solana-rug-swap-mcp/) · [HF Space](https://huggingface.co/spaces/Moni73/solana-rug-shield-swap) | [solana-token-rug-monitor](https://github.com/adityawirawan002/solana-token-rug-monitor) · [solana-rug-swap-mcp](https://github.com/adityawirawan002/solana-rug-swap-mcp) · [solana-rug-shield-extension](https://github.com/adityawirawan002/solana-rug-shield-extension) |
| **AgentRoute (59 Chains / 40 Corridors)** | 59-chain bridge, 40 `/bridge/<from>-to-<to>` corridors, CoW MEV intent & multi-DEX API | [Web](https://route.monis.dpdns.org) · [Base → Polygon](https://route.monis.dpdns.org/bridge/base-to-polygon) · [Pages Demo](https://adityawirawan002.github.io/cross-chain-swap-widget/) · [HF Space](https://huggingface.co/spaces/Moni73/agentroute-crosschain-swap) | [cross-chain-swap-widget](https://github.com/adityawirawan002/cross-chain-swap-widget) |
| **CrossArb (10 Verticals)** | Polymarket vs Kalshi (+ Limitless Base) live arbitrage & 10 `/compare/<slug>` pages | [Poly vs Kalshi Arb](https://arb.monis.dpdns.org/polymarket-vs-kalshi-arbitrage) · [HF Space](https://huggingface.co/spaces/Moni73/polymarket-kalshi-arb-scanner) | [crossarb](https://github.com/adityawirawan002/crossarb) · [monis.dpdns.org](https://monis.dpdns.org) |
| **FundingRadar (30 Symbols) & LoopGuard (10 Loops)** | 8-venue perp funding arb, 30 `/funding/<SYM>` pages, 89 Polymarket Perps & 10 `/strategies/<slug>` Pendle × Morpho loops | [Polymarket Perps Funding](https://funding.monis.dpdns.org/polymarket-perps-funding) · [Pendle × Morpho Loops](https://yield.monis.dpdns.org/pendle-morpho-loops) · [HF Space](https://huggingface.co/spaces/Moni73/defi-funding-yield-radar) | [funding-radar](https://github.com/adityawirawan002/funding-radar) · [loopguard](https://github.com/adityawirawan002/loopguard) |

---

## 55/55 Open VSX Developer Extensions (`25,020+` Downloads)

Zero-dependency extensions for **VS Code, Cursor, Windsurf, and VSCodium** published at 100% ecosystem parity under the Open VSX namespace:

- **Full Catalog (55/55 Extensions):** [open-vsx.org/namespace/adityawirawan002](https://open-vsx.org/namespace/adityawirawan002)
- **Featured DeFi & Quant Extensions:**
  - [Polymarket, Kalshi, Prediction Market EV, Kelly & Arbitrage DevKit](https://open-vsx.org/extension/adityawirawan002/polymarket-kalshi-arb-devkit)
  - [Solana, SPL, Anchor & Base58 DevKit](https://open-vsx.org/extension/adityawirawan002/solana-spl-devkit)
  - [Cross-Chain Bridge, CoW MEV Intent, EIP-7702 & DEX Route DevKit](https://open-vsx.org/extension/adityawirawan002/crosschain-mev-eip7702-devkit)
  - [Moni Developer Workbench](https://open-vsx.org/extension/adityawirawan002/moni-workbench)
