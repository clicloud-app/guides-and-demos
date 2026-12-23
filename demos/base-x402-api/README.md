# Paid API (x402): demo and tutorial

Sell an API per call in USDC on Base. CLI's paywall takes the payment before a request reaches your app, so the code is ordinary routes with no payment logic. It comes with three working routes on live Base data (the ETH price from Chainlink, gas, and any wallet's ETH and USDC) to replace with your own.

## Who it's for

- **Developers with useful data or a model** who want to charge per call without accounts, API keys or invoices.
- **AI agents' builders**: agents with a wallet can pay for a call and get the answer in one request.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### A free page that says what it sells

![A free page that says what it sells](screenshots/02-free-page.png)

### A call without payment gets a 402 with the price

![The 402 Payment Required response](screenshots/03-402.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=base-x402-api)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Paid API (x402)** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Put a paid API on CLI that charges per call in USDC on Base.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-x402-api apiName="Gas API"
```

## Make it yours

Replace the three routes in `server.js` with yours: anything under `/api/` is paid, everything else is free. Set each route's price in the app's **Paid API** tab, and turn on MCP tools there to sell the same calls to AI agents.

## Settings

```
API_NAME   shown on its page
RPC_URL    your Base RPC (recommended)
NETWORK    base or base-sepolia
```

## Links

- Code: [clicloud-app/starters/x402-api](https://github.com/clicloud-app/starters/tree/main/x402-api)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
