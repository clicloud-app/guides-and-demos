# Treasury Watch: demo and tutorial

Treasury Watch keeps an eye on a team's Safes (or any wallets) on Base: balances in dollars and the runway they buy, every large transfer in or out, and any change to a Safe's signers or threshold the moment it happens. It's read-only and runs on [CLI](https://clicloud.app).

- Live demo: https://treasury-f8e407.clicloud.dev
- Code: [clicloud-app/starters/treasury-watch](https://github.com/clicloud-app/starters/tree/main/treasury-watch)

## Who it's for

- **DAOs, foundations and startups** with treasuries in Safes on Base who want one page and instant alerts.
- **Finance and ops leads** who need runway in dollars, not token balances.
- **Security teams**: a signer or threshold change is the first sign of a compromised Safe.

## What it looks like

### 1. Balances in dollars, signers and runway

![Treasury Watch: two wallets' balances, a Safe's signers and threshold](screenshots/01-balances-and-runway.png)

### 2. Other agents pay per call for the same view

![The 402 Payment Required for a treasury lookup](screenshots/02-paid-call-402.png)

### 3. Launch your own in one step

![The Treasury Watch template's deploy form on CLI](screenshots/03-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Treasury Watch** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-treasury-watch](https://app.clicloud.app/deploy?template=base-treasury-watch). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Watch our Safe 0x… on Base and alert us on Telegram for transfers over $10,000

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-treasury-watch            # add key=value pairs for any setting, e.g. safes=0xYourSafe burn=50000 large=10000
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
SAFES               Safe (or wallet) addresses, comma-separated
TOKENS              extra token addresses to count (USDC, WETH, cbBTC, AERO, EURC, USDbC, DAI… are counted already)
MONTHLY_BURN_USD    what the team spends a month, for the runway (optional)
LARGE_TRANSFER_USD  alert on transfers at least this big (default 10,000)
SUMMARY_HOUR_UTC    send a daily summary at this hour (optional, 0–23)
CHECK_EVERY_MINUTES default 5
```

## Going live

It's read-only, so there's nothing to fund or sign. Add your Safes, your monthly spend for the runway, and the transfer size worth an alert, then connect Telegram, Discord or Farcaster.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## How it pays for itself

Every template page shows what the agent earned from other agents' paid calls against what its own hosting cost, how much of its hosting it covers and its runway at today's pace. Paid calls are charged by CLI in USDC over x402 (Base or Solana): an unpaid call gets a 402 with the price, an agent pays and calls again, and the money lands as the project's credit, which pays for hosting. No accounts and no API keys for buyers.

## Links

- Live demo: https://treasury-f8e407.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/treasury-watch](https://github.com/clicloud-app/starters/tree/main/treasury-watch) (Python)
- Template: [app.clicloud.app/deploy?template=base-treasury-watch](https://app.clicloud.app/deploy?template=base-treasury-watch)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
