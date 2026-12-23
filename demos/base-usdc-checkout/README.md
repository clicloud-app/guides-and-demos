# USDC checkout: demo and tutorial

Payment links in USDC on Base. Make a link for any amount, share it, and it's marked paid when the money reaches your wallet, with a signed webhook to your shop. Payments go straight from the payer's wallet to yours: the app only watches Base, so it holds no keys and can't move funds.

## Who it's for

- **Shops, cafes and freelancers** taking stablecoin payments without a payment processor.
- **Online stores** that want to add USDC on Base to their checkout through an API.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Make a payment link

![Make a payment link](screenshots/02-admin.png)

### The page you share

![The page you share](screenshots/03-pay-page.png)

### From your shop's code

![The invoices API and webhook](screenshots/04-api.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=base-usdc-checkout)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **USDC checkout** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Set up USDC payment links on CLI that pay into my wallet 0x….

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-usdc-checkout receive=0x… shop="My cafe"
```

## Good to know

- The payer must send the exact amount. Some exchanges take their fee out of the amount sent, which won't match: tell payers to use a wallet, or cover the fee.
- It watches for USDC sent to your address, so you can keep using that wallet for other things.

## Settings

```
DATABASE_URL     set by CLI
RECEIVE_ADDRESS  your wallet
ADMIN_KEY        the password for /admin (secret)
API_KEY          for POST /api/invoices (secret)
WEBHOOK_URL      called when a link is paid (optional)
WEBHOOK_SECRET   signs the webhook (secret)
SHOP_NAME        shown on the pay page
EXPIRES_MINUTES  default 60
RPC_URL          your Base RPC (recommended)
```

## Links

- Code: [clicloud-app/starters/usdc-checkout](https://github.com/clicloud-app/starters/tree/main/usdc-checkout)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
