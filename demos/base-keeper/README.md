# Base Keeper: demo and tutorial

Base Keeper runs a protocol's upkeeps (Chainlink-compatible `checkUpkeep`/`performUpkeep`) and scheduled calls (harvest, distribute, accrue…) on Base. Every transaction is simulated against the live chain before it's sent, and only ever goes to the contracts you list. It starts in dry run and runs on [CLI](https://clicloud.app).

- Live demo: https://keeper-1ccc2c.clicloud.dev
- Code: [clicloud-app/starters/base-keeper](https://github.com/clicloud-app/starters/tree/main/base-keeper)

## Who it's for

- **Protocol teams** who need upkeeps and cron-like calls without running a keeper network or a server.
- **Teams already on Chainlink Automation** who want a backup keeper on the same interface.
- **Agents** that need to know whether an upkeep is due: they pay per check.

## What it looks like

### 1. Every job is simulated against the live chain first

![The Base Keeper page: the example job simulated OK in dry run](screenshots/01-jobs.png)

### 2. Other agents pay to check any upkeep

![The 402 Payment Required for an upkeep check](screenshots/02-paid-check-402.png)

### 3. Launch your own in one step

![The Base Keeper template's deploy form on CLI](screenshots/03-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Base Keeper** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-keeper](https://app.clicloud.app/deploy?template=base-keeper). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Run harvest() on 0x… every hour on Base, and simulate it first

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-keeper            # add key=value pairs for any setting, e.g. upkeeps=0xYourUpkeep
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
UPKEEPS            upkeep contracts, comma-separated (CHECK_DATA: optional hex for checkUpkeep)
CALLS              scheduled calls, JSON: [{"label": "…", "to": "0x…", "signature": "harvest()", "args": [], "everyMinutes": 60}]
LIVE=1 + KEEPER_PRIVATE_KEY   send for real (a dedicated key holding only gas money)
MAX_GAS_GWEI       never pay more than this per gas (default 1)
MAX_TX_PER_HOUR    default 12
LOW_BALANCE_ETH    alert when the keeper's ETH falls below this (default 0.002)
NETWORK            base (default) or base-sepolia
CHECK_EVERY_MINUTES  default 2
```

## Going live

1. Make a fresh key that holds only gas money and set it as `KEEPER_PRIVATE_KEY` (a secret). Keep `LIVE` unset and watch a few dry runs: every job should say "Simulated OK".
2. To try it on testnet first: `NETWORK=base-sepolia`, fund the key from a faucet, point `UPKEEPS`/`CALLS` at your testnet contracts, then `LIVE=1`.
3. On mainnet, set `MAX_GAS_GWEI` and `MAX_TX_PER_HOUR` to what you're willing to spend, then `LIVE=1`.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## How it pays for itself

Every template page shows what the agent earned from other agents' paid calls against what its own hosting cost, how much of its hosting it covers and its runway at today's pace. Paid calls are charged by CLI in USDC over x402 (Base or Solana): an unpaid call gets a 402 with the price, an agent pays and calls again, and the money lands as the project's credit, which pays for hosting. No accounts and no API keys for buyers.

## Links

- Live demo: https://keeper-1ccc2c.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/base-keeper](https://github.com/clicloud-app/starters/tree/main/base-keeper) (Python)
- Template: [app.clicloud.app/deploy?template=base-keeper](https://app.clicloud.app/deploy?template=base-keeper)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
