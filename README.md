# Aditya Wirawan (`@adityawirawan002`)

Building **zero-dependency, non-custodial DeFi, Prediction Market & AI-Agent developer infrastructure** — live CLIs, Official MCP Registry servers, TypeScript & Python AI-agent toolpacks (13 live tools), embeddable Web Components, real-time quant radars, interactive browser terminals, browser extensions, and 55 Open VSX IDE extensions (14,000+ downloads).

Zero custody · Zero KYC · Open Source (MIT).

---

## Live Non-Custodial DeFi & Prediction Market Suite

### 1. Multi-Language DeFi AI-Agent Toolpacks (13 Live Tools)
Zero-dependency TypeScript/ESM and Python toolpacks wrapping **Polymarket CLOB V2**, **Polymarket Perps (89 markets)**, **8-venue perp funding arb**, **Polymarket vs Kalshi arbitrage**, **Solana Rug-Shield + Jupiter Ultra V2**, and **59-chain AgentRoute swaps & bridges**.
- **TypeScript / ESM SDK (`npm`):** `npm i @moni73/defi-agent-tools` (`@moni73/defi-agent-tools@1.1.0`, Vercel AI SDK, OpenAI Node SDK, Anthropic SDK, LangChain.js) — [npm](https://www.npmjs.com/package/@moni73/defi-agent-tools) · [GitHub](https://github.com/adityawirawan002/defi-agent-tools) · [13-Tool Interactive Playground](https://adityawirawan002.github.io/defi-agent-tools/)
- **Python SDK (`v0.2.0`):** [adityawirawan002/defi-agent-tools-py](https://github.com/adityawirawan002/defi-agent-tools-py) — 13 typed tools for OpenAI Agents SDK, LangChain, CrewAI, Anthropic Claude & raw function calling (`pip install git+https://github.com/adityawirawan002/defi-agent-tools-py.git`)
- **DeFi Agent Skills (`SKILL.md`):** [adityawirawan002/defi-agent-skills](https://github.com/adityawirawan002/defi-agent-skills) — 4 drop-in skills (`polymarket-clob-v2`, `polymarket-perps-funding`, `cross-chain-agentroute`, `solana-rug-swap`) for Claude Code, Codex & Cursor

### 2. Sharp Polymarket CLOB V2 Suite
Real-time Polymarket whale-flow signals, **Copy Whales** leaderboard & wallet position mirror, UMA OracleWatch disputes, CLOB V2 orderbook analytics, and non-custodial order routing (**15 bps taker / 5 bps maker** active builder code `0xa5fb3000...ad1a88`).
- **CLI / MCP:** `npx @moni73/sharp-poly-cli@1.2.0` · [adityawirawan002/sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli)
- **Automation Bots:** [polymarket-copy-trading-bot](https://github.com/adityawirawan002/polymarket-copy-trading-bot) ([Live Simulator](https://adityawirawan002.github.io/polymarket-copy-trading-bot/)) · [polymarket-whale-alert-bot](https://github.com/adityawirawan002/polymarket-whale-alert-bot) (zero-server Discord & Telegram whale/cluster/UMA alerts)
- **Official MCP Registry:** `io.github.adityawirawan002/sharp-polymarket` (`https://sharp.monis.dpdns.org/mcp`)
- **Live Web & Browser Apps:** [sharp.monis.dpdns.org](https://sharp.monis.dpdns.org) · [Copy Whales](https://sharp.monis.dpdns.org/copy-whales) · [UMA Disputes](https://sharp.monis.dpdns.org/uma-disputes) · [Telegram Mini-App](https://sharp.monis.dpdns.org/tma) · [GitHub Pages Terminal](https://adityawirawan002.github.io/sharp-poly-cli/) · [Hugging Face Space](https://huggingface.co/spaces/Moni73/polymarket-whale-radar)

### 3. Solana Rug-Shield & Jupiter Ultra V2 MCP + Browser Extension
Pre-trade Solana SPL/Token-2022 safety scanner (mint/freeze authority, liquidity & rug-shield checks) paired with non-custodial Jupiter Ultra V2 swap routing (**40 bps net** referral PDA).
- **CLI / MCP Server:** `npx @moni73/solana-rug-swap-mcp@1.0.0` · [adityawirawan002/solana-rug-swap-mcp](https://github.com/adityawirawan002/solana-rug-swap-mcp)
- **Browser Extension (Firefox & Chrome MV3):** [adityawirawan002/solana-rug-shield-extension](https://github.com/adityawirawan002/solana-rug-shield-extension)
- **Official MCP Registry:** `io.github.adityawirawan002/solana-rug-swap` (`https://swap.monis.dpdns.org/mcp`)
- **Live Web & Browser Apps:** [swap.monis.dpdns.org](https://swap.monis.dpdns.org) · [GitHub Pages Scanner](https://adityawirawan002.github.io/solana-rug-swap-mcp/) · [Hugging Face Space](https://huggingface.co/spaces/Moni73/solana-rug-shield-swap)

### 4. 59-Chain AgentRoute Swap Widget & CLI
Zero-dependency embeddable `<agentroute-swap>` Web Component and terminal CLI comparing 10 liquidity & bridge rails across 59 EVM and Solana chains (Relay.link, deBridge DLN, Across, LI.FI, Mayan Swift, CoW Swap MEV-protected intents, KyberSwap, ParaSwap, 0x, Jupiter; **20–40 bps** protocol-native fee).
- **CLI / Web Component:** `npx @moni73/swap-widget@1.0.0` · [adityawirawan002/cross-chain-swap-widget](https://github.com/adityawirawan002/cross-chain-swap-widget)
- **Official MCP Registry:** `io.github.adityawirawan002/agentroute` (`https://route.monis.dpdns.org/mcp`)
- **Live Web & Browser Apps:** [route.monis.dpdns.org](https://route.monis.dpdns.org) · [Solana → Base Bridge](https://route.monis.dpdns.org/bridge/solana-to-base) · [GitHub Pages Demo](https://adityawirawan002.github.io/cross-chain-swap-widget/) · [Hugging Face Space](https://huggingface.co/spaces/Moni73/agentroute-crosschain-swap)

---

## Quick Start (Zero Install)

```bash
# TypeScript / ESM 13-tool DeFi & Polymarket Perps AI-Agent SDK
npm i @moni73/defi-agent-tools

# Python 13-tool AI-Agent Toolpack (OpenAI Agents SDK, LangChain, CrewAI, Claude)
pip install git+https://github.com/adityawirawan002/defi-agent-tools-py.git

# Polymarket CLOB V2 signals, Copy Whales, orderbook & MCP CLI
npx @moni73/sharp-poly-cli

# Solana Rug-Shield & Jupiter Ultra V2 MCP server
npx @moni73/solana-rug-swap-mcp

# 59-chain cross-chain swap & bridge CLI / Web Component
npx @moni73/swap-widget
```

---

## Live Interactive Apps, 5 GitHub Pages Apps & 5 Hugging Face Spaces

| Service | Focus | Web / GitHub Pages / HF Space | Source |
| --- | --- | --- | --- |
| **DeFi Agent Toolpack (`v1.1.0`)** | 13 live TS & Python tools (CLOB V2, Polymarket Perps, 8-venue funding, Poly×Kalshi, Solana, AgentRoute) | [13-Tool Pages Playground](https://adityawirawan002.github.io/defi-agent-tools/) · [npm](https://www.npmjs.com/package/@moni73/defi-agent-tools) | [defi-agent-tools](https://github.com/adityawirawan002/defi-agent-tools) · [defi-agent-tools-py](https://github.com/adityawirawan002/defi-agent-tools-py) |
| **Sharp Radar & Copy Whales** | Polymarket CLOB V2 whales, leaderboard, mirror & UMA disputes | [Copy Whales](https://sharp.monis.dpdns.org/copy-whales) · [UMA Disputes](https://sharp.monis.dpdns.org/uma-disputes) · [Pages Terminal](https://adityawirawan002.github.io/sharp-poly-cli/) · [Copy Bot Pages](https://adityawirawan002.github.io/polymarket-copy-trading-bot/) · [HF Space](https://huggingface.co/spaces/Moni73/polymarket-whale-radar) | [sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli) · [copy-bot](https://github.com/adityawirawan002/polymarket-copy-trading-bot) · [whale-alert-bot](https://github.com/adityawirawan002/polymarket-whale-alert-bot) |
| **Solana Rug-Shield** | SPL/Token-2022 rug-check + Jupiter Ultra V2 swap, MCP & MV3 extension | [Web](https://swap.monis.dpdns.org) · [Pages Scanner](https://adityawirawan002.github.io/solana-rug-swap-mcp/) · [HF Space](https://huggingface.co/spaces/Moni73/solana-rug-shield-swap) | [solana-rug-swap-mcp](https://github.com/adityawirawan002/solana-rug-swap-mcp) · [solana-rug-shield-extension](https://github.com/adityawirawan002/solana-rug-shield-extension) |
| **AgentRoute** | 59-chain bridge, CoW MEV intent & multi-DEX quote API | [Web](https://route.monis.dpdns.org) · [Solana → Base](https://route.monis.dpdns.org/bridge/solana-to-base) · [Pages Demo](https://adityawirawan002.github.io/cross-chain-swap-widget/) · [HF Space](https://huggingface.co/spaces/Moni73/agentroute-crosschain-swap) | [cross-chain-swap-widget](https://github.com/adityawirawan002/cross-chain-swap-widget) |
| **CrossArb** | Polymarket vs Kalshi (+ Limitless Base) live arbitrage & spread scanner | [Poly vs Kalshi Arb](https://arb.monis.dpdns.org/polymarket-vs-kalshi-arbitrage) · [HF Space](https://huggingface.co/spaces/Moni73/polymarket-kalshi-arb-scanner) | [monis.dpdns.org](https://monis.dpdns.org) |
| **FundingRadar & LoopGuard** | 89-market Polymarket Perps funding (`OPENAI-USD`, `H100-USD`), 8-venue perp arb & Pendle × Morpho loops | [Polymarket Perps Funding](https://funding.monis.dpdns.org/polymarket-perps-funding) · [Pendle × Morpho Loops](https://yield.monis.dpdns.org/pendle-morpho-loops) · [HF Space](https://huggingface.co/spaces/Moni73/defi-funding-yield-radar) | [funding-radar](https://github.com/adityawirawan002/funding-radar) · [loopguard](https://github.com/adityawirawan002/loopguard) |

---

## 55 Open VSX Developer Extensions (14,000+ Downloads)

Zero-dependency extensions for **VS Code, Cursor, Windsurf, and VSCodium** published under the Open VSX namespace:

- **Full Catalog (55 Extensions):** [open-vsx.org/namespace/adityawirawan002](https://open-vsx.org/namespace/adityawirawan002)
- **Top DeFi & Quant Extensions:**
  - [Polymarket, Kalshi, Prediction Market EV, Kelly & Arbitrage DevKit](https://open-vsx.org/extension/adityawirawan002/polymarket-kalshi-arb-devkit)
  - [Solana, SPL, Anchor & Base58 DevKit](https://open-vsx.org/extension/adityawirawan002/solana-spl-devkit)
  - [Cross-Chain Bridge, CoW MEV Intent, EIP-7702 & DEX Route DevKit](https://open-vsx.org/extension/adityawirawan002/crosschain-mev-eip7702-devkit)
  - [Moni Developer Workbench](https://open-vsx.org/extension/adityawirawan002/moni-workbench)
