# Token indexer: demo and tutorial

Reads every transfer of an ERC-20 on Base into your own Postgres and keeps each holder's balance: top holders, recent transfers and any wallet's history, as a page and a JSON API. No indexing service, no per-query bill. It catches up from the token's first block, then follows new ones.

## Who it's for

- **Token teams** who want their own holder list and transfer history.
- **Builders** who need token data in their own database for an app, a leaderboard or an airdrop.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### Top holders and recent transfers, from your own database

![Top holders and recent transfers, from your own database](screenshots/02-holders.png)

### The same as JSON

![The JSON API](screenshots/03-api.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=base-token-indexer)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Token indexer** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Index my token 0x… on Base with CLI so I can see its holders.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-token-indexer token=0x… startBlock=…
```

## Settings

```
DATABASE_URL    set by CLI
TOKEN_ADDRESS   the ERC-20 to index
START_BLOCK     its deploy block, for complete balances
CONFIRMATIONS   blocks to wait before reading (default 3)
RPC_URL         your Base RPC (strongly recommended)
```

## Links

- Code: [clicloud-app/starters/base-indexer](https://github.com/clicloud-app/starters/tree/main/base-indexer)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
