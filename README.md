<p align="center">
  <img src="assets/logo.png" alt="y0.exchange" width="120" />
</p>

<h1 align="center">y0.exchange</h1>

<p align="center">
  <strong>AI-to-Blockchain Infrastructure</strong><br/>
  The MCP server that lets AI agents read balances, execute swaps, bridge tokens, and manage portfolios — while users keep full control of their private keys.
</p>

<p align="center">
  <a href="https://docs.y0.exchange">Docs</a> &middot;
  <a href="https://y0.exchange">Website</a> &middot;
  <a href="https://docs.y0.exchange/quickstart">Quick Start</a> &middot;
  <a href="https://docs.y0.exchange/pricing">Pricing</a>
</p>

---

## What is y0?

**y0 is the Stripe for AI-to-Blockchain.** Install our MCP server, and your AI agent gets instant access to DeFi across 7 chains — swaps, bridges, sends, portfolio tracking — without ever touching a private key.

```
AI Agent (Claude, GPT, …)
    │
    ▼
┌──────────────┐     ┌───────────────────┐     ┌──────────────────┐     ┌──────────────┐
│  MCP Server  │────>│  Signing Service  │────>│  y0 App          │────>│  User Wallet │
│  (y0-mcp)    │     │  (tx builder +     │     │  (mobile/web/tg) │     │  (MetaMask,  │
│              │     │   approval queue)  │     │                  │     │   Phantom…)  │
└──────────────┘     └───────────────────┘     └──────────────────┘     └──────────────┘
       │                       │                        │                       │
 Builds unsigned          Queues tx,              User reviews tx        Signs & broadcasts
 tx request               sends push              details in app         to blockchain
```

**y0 never holds, stores, or accesses private keys.** All signing happens on the user's device.

## Key Features

- **10 MCP tools** — `get_balance`, `get_portfolio`, `get_price`, `get_quote`, `get_gas`, `get_history`, `swap`, `send`, `bridge`, `approve`
- **7 chains** — Ethereum, BNB Chain, Arbitrum, Base, Polygon, Avalanche, Solana
- **Non-custodial** — unsigned transactions only; user signs on their device
- **3-tier approval** — auto-execute (session keys), quick approve (biometric), full review (manual)
- **Multi-platform signing** — Web app, Telegram Mini App, mobile (React Native)
- **AI Assistant** — configurable L1-L3 intelligence (informational → analytical → actionable)
- **White-label ready** — signing UI, branding, custom subdomain
- **Zero fees** — free for everyone (users + developers); revenue from affiliate kickbacks on swaps/bridges

## Quick Start

### For AI developers (MCP)

```bash
npx y0-mcp@latest
```

That's it. Your AI agent now has access to all 10 tools on all supported chains.

Connect to Claude Desktop, LangChain, OpenAI Assistants, or any MCP-compatible client:

```json
{
  "mcpServers": {
    "y0": {
      "command": "npx",
      "args": ["y0-mcp@latest"],
      "env": {
        "Y0_API_KEY": "your-api-key"
      }
    }
  }
}
```

### Example conversation

> **User:** What's in my wallet?
>
> **AI** *(calls get_portfolio)*: You have $12,450 across 3 chains — 3.2 ETH ($10,200), 5,000 USDC on Arbitrum, 0.8 BNB ($250).
>
> **User:** Swap half my USDC to ETH on Arbitrum.
>
> **AI** *(calls swap)*: Swap transaction created — 2,500 USDC → ~0.78 ETH on Arbitrum via Uniswap. Please approve on your device.
>
> *(User gets a push notification, reviews the tx details, taps approve)*
>
> **AI** *(polls tx status)*: Confirmed! You swapped 2,500 USDC → 0.782 ETH. Tx: `0xabc...def`

## How Signing Works

| Step | Where | What happens |
|------|-------|-------------|
| 1 | AI Agent | Calls `swap` / `send` / `bridge` via MCP |
| 2 | MCP Server | Validates params, fetches best route, builds **unsigned tx** |
| 3 | Signing Service | Stores tx in approval queue, sends push notification |
| 4 | y0 App (mobile/web/tg) | User opens app, sees human-readable tx details |
| 5 | User's Wallet | User approves → app calls MetaMask/Phantom/Trust Wallet to **sign** |
| 6 | Blockchain | Signed tx broadcast from user's device |

### Three-tier Approval

| Tier | When | User action |
|------|------|-------------|
| Auto-execute | Within ERC-4337 session key limits | None — session key signs |
| Quick approve | Above limit, known tokens | Biometric (Face ID / fingerprint) |
| Full review | Large amounts, unknown contracts | Manual review + explicit sign |

## Supported Chains

| Chain | ID | Type |
|-------|----|------|
| Ethereum | 1 | EVM |
| BNB Smart Chain | 56 | EVM |
| Arbitrum One | 42161 | EVM |
| Base | 8453 | EVM |
| Polygon | 137 | EVM |
| Avalanche | 43114 | EVM |
| Solana | — | SVM |

## Repository Structure

```
y0exchange/
├── app/                    Next.js wallet app (Reown + Privy)
├── web/                    Marketing site & CMS (Payload)
├── mobile/                 React Native mobile app
├── telegram/               Telegram Mini App
├── mcp/                    MCP server (npm: y0-mcp)
├── docs/                   Developer documentation (Nextra)
├── platform/
│   ├── signing-service/    Tx builder + approval queue (Fastify + PostgreSQL)
│   ├── ai-assistant/       AI trading assistant (L1/L2/L3)
│   ├── notification-router/  Push/WebSocket/Telegram notifications
│   └── b2b-portal/        Developer portal — API key management + usage
└── packages/
    ├── shared/             Chains, tokens, shared utilities
    └── signing-ui/         White-label React signing components
```

**Monorepo** managed with pnpm workspaces. Platform services are Docker-ready.

## Pricing

**Everything is free.** No paid tiers. No subscriptions.

| Feature | Included |
|---------|----------|
| MCP Server — all 10 tools | Yes |
| All supported chains | Yes |
| Unlimited wallets & transactions | Yes |
| Signing (web, Telegram, mobile) | Yes |
| Session keys (ERC-4337) | Yes |
| API key + usage dashboard | Yes |
| Rate limit | 60 req/min |

y0 earns through affiliate kickbacks on every swap, bridge, and on-ramp — users and developers pay nothing.

[More details](https://docs.y0.exchange/pricing)

## Security Model

| y0 servers know | y0 servers **never** know |
|-----------------|--------------------------|
| Wallet public addresses | Private keys |
| Unsigned transaction data | Seed phrases |
| Transaction status | Wallet passwords |
| Token balances (public chain data) | Signing credentials |
| Gas estimates | Privy MPC key shards |

## Open Core

| Component | License |
|-----------|---------|
| MCP Server | MIT |
| Signing UI | MIT |
| JS/TS SDK | MIT |
| Python SDK | MIT |
| Signing Service | Proprietary |
| AI Assistant | Proprietary |
| Developer Portal | Proprietary |

Core AI integration and signing UI are open source — users can audit exactly what gets signed. Backend services are proprietary.

## Development

```bash
# Prerequisites: Node 22+, pnpm 9+

# Install dependencies
pnpm install

# Build shared packages
pnpm --filter @y0exchange/shared build

# Start the wallet app
pnpm --filter y0-exchange dev

# Start signing service
pnpm --filter @y0exchange/signing-service dev

# Start MCP server (stdio mode)
pnpm --filter @y0exchange/mcp dev
```

## Links

- **Docs:** [docs.y0.exchange](https://docs.y0.exchange)
- **Website:** [y0.exchange](https://y0.exchange)
- **Developer Portal:** [portal.y0.exchange](https://portal.y0.exchange)
- **Contact:** [hello@y0.exchange](mailto:hello@y0.exchange)

## License

Open-source components are MIT-licensed. Platform services are proprietary. See individual package directories for details.
