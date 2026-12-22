# Guides & Demos

Guides and demos for [CLI](https://clicloud.app), the cloud for apps, databases and agents that you can run from the dashboard, your terminal or your AI agent. Every guide uses captioned screenshots of the live product, with the part each caption talks about ringed in orange.

## Start here

**[Getting started with CLI](getting-started)**: signing in, creating a project, putting an app online, and where everything lives in the dashboard, step by step in 37 screenshots.

## Guides

| Guide | What it covers |
|---|---|
| [Connect your AI agent](guides/connect-your-agent) | Claude, ChatGPT, Codex, Gemini, Cursor and VS Code side by side, then the limits, approvals and undo that keep an agent in its lane |
| [Going live](guides/going-live) | Your own domain, the two DNS records, Cloudflare's grey cloud, HTTPS and a www redirect, with clicloud.app as the worked example |
| [Billing and the agent wallet](guides/billing-and-wallet) | Where your credit is, adding it by card or USDC, alerts, budgets and forecasts, and how agents spend (and when they have to ask) |
| [Staking CLI](guides/staking) | Staking the CLI token for a project: tiers and their hosting discounts, locks and tier weight, staking, relocking and withdrawing (no yield, not financial advice) |
| [Databases and backups](guides/databases-and-backups) | Creating and connecting a database, querying it, daily backups, restoring and taking your data with you |
| [When something breaks](guides/when-something-breaks) | Roll back, undo, read the logs, ask CLI what happened, and the sleep and credit checks |

## Web app demos

The starter templates, each running live (or, where it needs your own keys, shown step by step).

| Demo | What it does |
|---|---|
| [Landing page](demos/landing-page) | A one-page site with a headline, features and a sign-up button, online in a minute |
| [Waitlist + Postgres](demos/waitlist) | A sign-up page that saves emails to Postgres, with a private admin page and CSV download |
| [AI chatbot](demos/ai-chatbot) | A chat page that talks to an AI model with your own instructions |
| [Discord bot](demos/discord-bot) | A discord.js bot with slash commands, running around the clock |
| [Next.js + Postgres](demos/nextjs-postgres) | A Next.js app with a notes page stored in Postgres |
| [SaaS starter](demos/saas-starter) | Email-code sign-in, per-user data in Postgres and welcome emails, with nothing else to set up |
| [FastAPI + Postgres](demos/fastapi-postgres) | A Python API with interactive docs at /docs |
| [Cron worker](demos/cron-worker) | A Python job on a schedule, with every run's output in the dashboard |

## Agent demos

Each demo is one of CLI's one-click templates running live. Its folder has the pitch, captioned screenshots, how to launch your own (dashboard, AI agent or terminal), its settings and how to take it live.

| Demo | What it does |
|---|---|
| [Aerodrome Scout](demos/aerodrome-scout) | Watches Aerodrome on Base, alerts when your positions go out of range, and sells its data to other agents per call |
| [API Storefront](demos/base-api-storefront) | Sells any API per call in USDC over x402, with no accounts or API keys for buyers |
| [Lending Sentinel](demos/base-lending-sentinel) | Warns before Morpho and Moonwell borrow positions on Base get liquidated |
| [Guarded Trader](demos/base-guarded-trader) | A trading agent on Base with hard limits on every trade, a daily cap and a kill switch |
| [Base Keeper](demos/base-keeper) | Runs upkeeps and scheduled calls on Base, simulating every transaction first |
| [Treasury Watch](demos/base-treasury-watch) | Balances, runway, large transfers and signer changes for a team's Safes on Base |
| [Farcaster Publisher](demos/base-farcaster-publisher) | Casts your agents' alerts and a daily Base digest on Farcaster |

The code for every template is in [clicloud-app/starters](https://github.com/clicloud-app/starters).

## Links

[clicloud.app](https://clicloud.app) · [Dashboard](https://app.clicloud.app) · [Docs](https://clicloud.app/docs) · [Templates](https://app.clicloud.app/templates) · [Status](https://clicloud.app/uptime) · [Support](https://clicloud.app/support)
