# Token-gated page: demo and tutorial

Holders of your token or NFT on Base sign in with their wallet and see members-only content: a Discord invite, a download, a private link. Signing in is a free signature, never a transaction, and smart wallets (Coinbase Smart Wallet) work too. The app only reads balances: it holds no keys.

## Who it's for

- **Token and NFT projects** rewarding holders with private access.
- **Communities** that want membership checked onchain, not by hand.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Holders sign in with their wallet

![Holders sign in with their wallet](screenshots/02-sign-in.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=base-token-gate)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Token-gated page** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Make a page on CLI that only holders of my token 0x… can see, with our Discord invite.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-token-gate token=0x… min=1000
```

## Settings

```
TOKEN_ADDRESS    your ERC-20 or ERC-721 on Base
MIN_BALANCE      how many they need (default 1)
SITE_TITLE       the page title
MEMBERS_TEXT     what holders see
MEMBERS_LINK     a button for holders (https, optional)
SESSION_SECRET   made by CLI (secret)
RPC_URL          your Base RPC (recommended)
```

## Links

- Code: [clicloud-app/starters/token-gate](https://github.com/clicloud-app/starters/tree/main/token-gate)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
