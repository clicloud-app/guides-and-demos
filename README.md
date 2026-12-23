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
| [Blog](demos/blog) | A Markdown blog with an RSS feed: every file in posts/ is a post |
| [Link in bio](demos/link-in-bio) | One page of your links for social profiles, set up from variables |
| [Link shortener + Postgres](demos/url-shortener) | Short links on your own domain, with how often each was opened |
| [Webhook inbox + Postgres](demos/webhook-inbox) | See exactly what Stripe, GitHub or any service sends to a webhook |
| [Contact form + Postgres](demos/contact-form) | Saves messages, emails them to you and lists them on a private page |
| [REST API + Postgres](demos/rest-api) | A JSON API with create, read, update and delete behind an API key |
| [AI summarizer](demos/ai-summarizer) | A summary and key points of any text or link, as a page and an API |
| [Telegram bot](demos/telegram-bot) | A Telegram bot that answers with an AI model, or echoes without one |
| [Data Judge](demos/data-judge) | An AI judge for training data: keep, correct or discard, with blind human checks before its verdicts count. Inspired by [Sapien](https://www.sapien.io) |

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

## Base app demos

Apps on Base that hold no private keys: they read the chain, and anything that moves funds happens in the user's own wallet.

| Demo | What it does |
|---|---|
| [Paid API (x402)](demos/base-x402-api) | Sell an API per call in USDC; CLI's paywall takes the payment, so you write normal routes |
| [Token-gated page](demos/base-token-gate) | Holders of your token or NFT sign in with their wallet to see members-only content |
| [Token indexer](demos/base-token-indexer) | Every transfer of an ERC-20 in your own Postgres: top holders, history and a JSON API |
| [NFT mint page](demos/base-mint-page) | A mint page for your collection; collectors mint from their own wallet |
| [USDC checkout](demos/base-usdc-checkout) | Payment links in USDC, marked paid when the money arrives, with signed webhooks |

## CoinGecko demos

Apps built on [CoinGecko](https://www.coingecko.com)'s market and onchain data. Each one can pay CoinGecko per call over x402 from USDC in its project, with no API key, and shows every call and what it cost. Not made by or affiliated with CoinGecko.

| Demo | What it does |
|---|---|
| [Gecko Agent](demos/gecko-agent) | Watches your coins, Base tokens and trending pools, and alerts on big moves |
| [Portfolio](demos/gecko-portfolio) | Live value of any Base wallets: balances from the chain, prices from CoinGecko |
| [Pool Radar + Postgres](demos/gecko-pool-radar) | New pools with real liquidity, volume and buyers in their first hour, with live charts |
| [Token Score API](demos/gecko-token-score) | A 0–100 token health score with its reasons, sold per call over x402 |
| [Token Hub](demos/gecko-token-hub) | A live home page for a token: price, stats, chart, pools, links and a Buy button |
| [Market Brief + Postgres](demos/gecko-market-brief) | A daily market brief from live data, written by AI or as plain numbers |

The code for every template is in [clicloud-app/starters](https://github.com/clicloud-app/starters).

## Links

[clicloud.app](https://clicloud.app) · [Dashboard](https://app.clicloud.app) · [Docs](https://clicloud.app/docs) · [Templates](https://app.clicloud.app/templates) · [Status](https://clicloud.app/uptime) · [Support](https://clicloud.app/support)
