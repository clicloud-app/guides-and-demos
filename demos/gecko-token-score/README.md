# Token Score API: demo and tutorial

A paid API that scores any token CoinGecko tracks onchain from 0 to 100, with its reasons: liquidity depth, trading, pools and DEXes, recent trades, steadiness and a verified market cap. It charges $0.02 per call in USDC over x402, so people and AI agents can buy one score at a time with no account or key.

> **Data from CoinGecko.** These starters use [CoinGecko](https://www.coingecko.com)'s API and its onchain data (GeckoTerminal). They aren't made by or affiliated with CoinGecko. CLI itself is [listed on CoinGecko](https://www.coingecko.com/en/coins/cli).

## Who it's for

- **Agents and bots** that need a quick quality check before touching a token.
- **Wallets, launchpads and communities** that want a transparent score with reasons, not a black box.

A score is a quick read of liquidity and trading, not financial advice or an audit.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Examples, with every reason shown

![Examples, with every reason shown](screenshots/02-scores.png)

### A call without payment gets a 402 with the price

![The 402 Payment Required response](screenshots/03-402.png)

## How it pays for its data

Every CoinGecko starter shares one small client that picks the best way to reach CoinGecko, in this order:

1. **Your CoinGecko API key**, if you set `COINGECKO_API_KEY` (Pro or Demo).
2. **Pay per call over x402.** Turn on **Paying for APIs** in the app's **Payments** tab (for example $0.02 a call, $1 a day). CLI then pays CoinGecko's x402 API $0.005 USDC per call for the app, from USDC in the project, with no API key and no wallet in the app. Add that USDC with **Add credit → USDC on Base** or any x402 payment; card credit pays for hosting but can't be sent to outside APIs. CoinGecko sells five endpoints this way (simple prices, onchain token prices, pool search, trending pools and token data); other calls use the free API.
3. **The free public APIs**, rate-limited, when neither is set up. If paying fails (no USDC yet, the daily cap reached), the call falls back to the free API instead of failing.

Each page ends with **What the data cost**: every call the app made, how it was made, and what it cost.

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-gecko-token-score)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Gecko Token Score API** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy the CoinGecko token score API on CLI and charge $0.02 a call over x402.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-gecko-token-score
```

## Make it yours

Change the weights in `score()` in `server.js`, and the price in the app's **Paid API** tab. `EXAMPLES` sets the tokens on the free page.

## Links

- Code: [clicloud-app/starters/gecko-token-score](https://github.com/clicloud-app/starters/tree/main/gecko-token-score)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters#coingecko-starters)

Screenshots taken on 23 December 2026 from live deploys on CLI, paying CoinGecko per call over x402. Not financial advice.
