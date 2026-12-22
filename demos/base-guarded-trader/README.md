# Guarded Trader: demo and tutorial

Guarded Trader is a trading agent on Base whose every trade goes through hard limits first: allowed tokens only, a cap per trade, a cap per day, a cap on trades per day, a price check against an independent price and a kill switch. Trades that pass are executed with a Coinbase CDP server wallet; trades that don't are blocked and reported. It starts in dry run with real prices and a paper portfolio, and runs on [CLI](https://clicloud.app).

- Live demo: https://trader-3358ac.clicloud.dev
- Code: [clicloud-app/starters/guarded-trader](https://github.com/clicloud-app/starters/tree/main/guarded-trader)

## Who it's for

- **Teams building trading agents** who need the limits to be code, not a prompt.
- **Coinbase CDP and AgentKit builders**: the guard sits between the strategy and the CDP wallet.
- **Anyone pitching agent safety**: every decision, and every block, is on the page with its reason.

## What it looks like

### 1. Hard limits on every trade, in plain sight

![The Guarded Trader page: paper portfolio and its guards with today's usage](screenshots/01-portfolio-and-guards.png)

### 2. Every decision is logged, and every block explained

![The decision log: trades blocked by the daily cap, with the reason](screenshots/02-decisions.png)

### 3. Other agents can pay to see its record

![The 402 Payment Required for the decision log](screenshots/03-paid-call-402.png)

### 4. Launch your own in one step

![The Guarded Trader template's deploy form on CLI](screenshots/04-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Guarded Trader** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-guarded-trader](https://app.clicloud.app/deploy?template=base-guarded-trader). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Deploy a trading agent that keeps half my portfolio in WETH, max $50 a trade

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-guarded-trader            # add key=value pairs for any setting, e.g. strategy=dca maxTrade=25 maxDaily=100
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
STRATEGY           rebalance (default) or dca
TARGET_ETH_PCT     rebalance: the share to keep in WETH (default 50)
DRIFT_PCT          rebalance: trade when the split is off by this much (default 5)
DCA_USD, DCA_EVERY_HOURS   dca: buy this much WETH every so often (default 25 every 24)
MAX_TRADE_USD      the most one trade may move (default 50)
MAX_DAILY_USD      the most all trades may move in a UTC day (default 200)
MAX_TRADES_PER_DAY default 6
MAX_SLIPPAGE_BPS   refuse quotes worse than this vs the independent price (default 100 = 1%)
ADMIN_KEY          secret: pause and resume from the API (POST /api/pause, /api/resume)
Dry run: PAPER_USDC (default 1000), PAPER_WETH (default 0), or WATCH_ADDRESS to plan from a real wallet
Live: LIVE=1, CDP_API_KEY_ID, CDP_API_KEY_SECRET, CDP_WALLET_SECRET, CDP_ACCOUNT_NAME
```

## Going live

1. Create a CDP API key and wallet secret at portal.cdp.coinbase.com and set `CDP_API_KEY_ID`, `CDP_API_KEY_SECRET` and `CDP_WALLET_SECRET` (keep `LIVE` unset).
2. Set `ADMIN_KEY`, then prove the keys with nothing at risk: `curl -X POST $URL/api/self-test -H "authorization: Bearer $ADMIN_KEY"` sends 0 ETH from the CDP wallet to itself on Base Sepolia.
3. Fund the CDP wallet on Base with a small amount of USDC and a little ETH for gas, and keep the caps small.
4. Set `LIVE=1`. Pause any time with `POST /api/pause`. For defence in depth, also add a CDP spend policy on the account.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## How it pays for itself

Every template page shows what the agent earned from other agents' paid calls against what its own hosting cost, how much of its hosting it covers and its runway at today's pace. Paid calls are charged by CLI in USDC over x402 (Base or Solana): an unpaid call gets a 402 with the price, an agent pays and calls again, and the money lands as the project's credit, which pays for hosting. No accounts and no API keys for buyers.

## Links

- Live demo: https://trader-3358ac.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/guarded-trader](https://github.com/clicloud-app/starters/tree/main/guarded-trader) (Python)
- Template: [app.clicloud.app/deploy?template=base-guarded-trader](https://app.clicloud.app/deploy?template=base-guarded-trader)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
