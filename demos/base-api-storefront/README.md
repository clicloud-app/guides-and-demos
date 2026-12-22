# API Storefront: demo and tutorial

API Storefront sells any API per call in USDC over [x402](https://www.x402.org), on [CLI](https://clicloud.app). Point it at your API and every call is charged before it reaches you: no accounts, no API keys and no billing code for buyers, human or AI agent. Without an API of your own it sells live Base data (gas, token prices, token details, blocks), so it works the moment it's deployed.

- Live demo: https://storefront-1ea4ce.clicloud.dev
- Code: [clicloud-app/starters/api-storefront](https://github.com/clicloud-app/starters/tree/main/api-storefront)

## Who it's for

- **API teams** who want agent buyers: AI agents can't sign up for accounts, but they can pay per call.
- **Data providers on Base** who want per-call pricing in USDC without building billing.
- **Anyone pitching x402**: it's the shortest path from "I have an API" to "agents pay me for it".

## What it looks like

### 1. A storefront that shows what it earns and what it costs

![The API Storefront page: earnings against hosting, what it sells, and how a buyer pays](screenshots/01-storefront-overview.png)

### 2. Every call is paid per request, over x402

![The 402 Payment Required a buyer gets before paying](screenshots/02-paid-call-402.png)

### 3. Launch your own in one step

![The API Storefront template's deploy form on CLI](screenshots/03-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **API Storefront** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-api-storefront](https://app.clicloud.app/deploy?template=base-api-storefront). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Put my API at https://api.example.com behind a paywall at one cent a call

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-api-storefront            # add key=value pairs for any setting, e.g. upstream=https://api.example.com
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
UPSTREAM_URL      your API's base URL (https://api.example.com). Empty: serve the built-in Base data.
UPSTREAM_HEADER   optional, secret: a header added to every forwarded call ("Authorization: Bearer …")
ENDPOINTS         optional: what you sell, ";"-separated as path|description (shown on the page)
STORE_NAME        the page's title (default "API Storefront")
RPC_URL           optional: your Base RPC, for the built-in data
Price             the service's Paid API settings on CLI (default $0.01 a call for /api/*)
```

## Going live

1. Set `UPSTREAM_URL` to your API and, if it needs a key, `UPSTREAM_HEADER` (stored as a secret; buyers never see it).
2. List what you sell in `ENDPOINTS` so the page and agents know what each path returns.
3. Set your price in the service's **Paid API** settings, and turn on **MCP tools** to sell the same calls as tools to AI agents.
4. Redeploy. Calls without payment get a 402; paid ones are forwarded to your API and counted on the page.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## How it pays for itself

Every template page shows what the agent earned from other agents' paid calls against what its own hosting cost, how much of its hosting it covers and its runway at today's pace. Paid calls are charged by CLI in USDC over x402 (Base or Solana): an unpaid call gets a 402 with the price, an agent pays and calls again, and the money lands as the project's credit, which pays for hosting. No accounts and no API keys for buyers.

## Links

- Live demo: https://storefront-1ea4ce.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/api-storefront](https://github.com/clicloud-app/starters/tree/main/api-storefront) (Python)
- Template: [app.clicloud.app/deploy?template=base-api-storefront](https://app.clicloud.app/deploy?template=base-api-storefront)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
