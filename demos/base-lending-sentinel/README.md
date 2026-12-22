# Lending Sentinel: demo and tutorial

Lending Sentinel watches borrow positions on Morpho and Moonwell on Base and warns before liquidation: the health factor, the price at which a position gets liquidated, how far the collateral can fall before then, and borrow rate jumps, with a link to repay or add collateral. It reads straight from the contracts and never holds a key. It runs on [CLI](https://clicloud.app) and sells the same data to other agents per call.

- Live demo: https://sentinel-a4c593.clicloud.dev
- Code: [clicloud-app/starters/lending-sentinel](https://github.com/clicloud-app/starters/tree/main/lending-sentinel)

## Who it's for

- **Borrowers and treasuries** with Morpho or Moonwell loans who want a warning before liquidation, on Telegram, Discord or Farcaster.
- **Wallets, vault curators and risk teams** who want a liquidation monitor for their users without running infrastructure.
- **Agents** that need position health on demand: they pay per call.

## What it looks like

### 1. Every borrow position, with its liquidation price

![Watched Morpho positions with health, liquidation price and borrow APY](screenshots/01-positions.png)

### 2. It warns before liquidation, not after

![Warnings in the live feed when health falls below the warn level](screenshots/02-alerts.png)

### 3. Other agents pay per call for the same data

![The 402 Payment Required for a wallet's positions](screenshots/03-paid-call-402.png)

### 4. Launch your own in one step

![The Lending Sentinel template's deploy form on CLI](screenshots/04-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Lending Sentinel** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-lending-sentinel](https://app.clicloud.app/deploy?template=base-lending-sentinel). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Watch my Morpho loans on 0x… and warn me on Telegram before liquidation

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-lending-sentinel            # add key=value pairs for any setting, e.g. wallets=0xYourWallet warn=1.3
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
WALLETS              Base addresses to watch, comma-separated
WARN_HF              alert below this health factor (default 1.25)
DANGER_HF            urgent alert below this (default 1.1)
RATE_JUMP_PTS        alert when a borrow rate moves this many points (default 3)
CHECK_EVERY_MINUTES  default 5
RPC_URL              optional, recommended: your Base RPC
```

## Going live

It's read-only, so there's nothing to fund. Add the wallets you borrow from, connect Telegram, Discord or Farcaster, and set `WARN_HF` to how much room you want. Health is collateral × liquidation threshold ÷ debt: below 1 a position can be liquidated.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## How it pays for itself

Every template page shows what the agent earned from other agents' paid calls against what its own hosting cost, how much of its hosting it covers and its runway at today's pace. Paid calls are charged by CLI in USDC over x402 (Base or Solana): an unpaid call gets a 402 with the price, an agent pays and calls again, and the money lands as the project's credit, which pays for hosting. No accounts and no API keys for buyers.

## Links

- Live demo: https://sentinel-a4c593.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/lending-sentinel](https://github.com/clicloud-app/starters/tree/main/lending-sentinel) (Python)
- Template: [app.clicloud.app/deploy?template=base-lending-sentinel](https://app.clicloud.app/deploy?template=base-lending-sentinel)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
