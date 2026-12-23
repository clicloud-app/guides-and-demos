# Market Brief: demo and tutorial

A short daily market brief from live CoinGecko data: your coins' prices and moves and the trending pools on a network. With an AI model it's written as a few readable paragraphs; without one it's a clean data summary. Every brief is kept, and it can be sent to Telegram or Discord.

> **Data from CoinGecko.** These starters use [CoinGecko](https://www.coingecko.com)'s API and its onchain data (GeckoTerminal). They aren't made by or affiliated with CoinGecko. CLI itself is [listed on CoinGecko](https://www.coingecko.com/en/coins/cli).

## Who it's for

- **Communities and newsletters** that want a daily market post written for them.
- **Teams** that want a morning summary in their chat.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Today's brief, and every one before it

![Today's brief, and every one before it](screenshots/02-brief.png)

## How it pays for its data

Every CoinGecko starter shares one small client that picks the best way to reach CoinGecko, in this order:

1. **Your CoinGecko API key**, if you set `COINGECKO_API_KEY` (Pro or Demo).
2. **Pay per call over x402.** Turn on **Paying for APIs** in the app's **Payments** tab (for example $0.02 a call, $1 a day). CLI then pays CoinGecko's x402 API $0.005 USDC per call for the app, from USDC in the project, with no API key and no wallet in the app. Add that USDC with **Add credit → USDC on Base** or any x402 payment; card credit pays for hosting but can't be sent to outside APIs. CoinGecko sells five endpoints this way (simple prices, onchain token prices, pool search, trending pools and token data); other calls use the free API.
3. **The free public APIs**, rate-limited, when neither is set up. If paying fails (no USDC yet, the daily cap reached), the call falls back to the free API instead of failing.

Each page ends with **What the data cost**: every call the app made, how it was made, and what it cost.

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-gecko-market-brief)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Gecko Market Brief** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy a daily CoinGecko market brief on CLI for bitcoin, ethereum and solana, posted to my Telegram.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-gecko-market-brief
```

## Make it yours

Set `COINS`, `AUDIENCE`, `BRIEF_HOUR_UTC` and `NETWORK` in the app's **Variables**. Give it `OPENAI_API_KEY` (any OpenAI-compatible API) for written briefs.

## Links

- Code: [clicloud-app/starters/gecko-market-brief](https://github.com/clicloud-app/starters/tree/main/gecko-market-brief)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters#coingecko-starters)

Screenshots taken on 23 December 2026 from live deploys on CLI, paying CoinGecko per call over x402. Not financial advice.
