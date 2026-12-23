# NFT mint page: demo and tutorial

A mint page for an NFT collection already deployed on Base. Collectors connect their wallet, choose how many, and mint: the transaction goes from their wallet straight to your contract, so the app holds no keys and never touches the money. It shows how many are minted when the contract says.

## Who it's for

- **Artists and NFT projects** who've deployed a contract and need a page to mint from.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### The mint page

![The mint page](screenshots/02-page.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=base-mint-page)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **NFT mint page** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Make a mint page on CLI for my NFT contract 0x… on Base at 0.001 ETH each.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-mint-page contract=0x… price=0.001
```

## Settings

```
CONTRACT_ADDRESS                        your NFT contract
MINT_FUNCTION                           mint(uint256), mint() or mint(address,uint256)
PRICE_ETH                               per item; 0 for free
MAX_PER_TX                              default 5
COLLECTION_NAME, DESCRIPTION, IMAGE_URL what the page shows
MAX_SUPPLY                              if the contract doesn't expose it (optional)
RPC_URL                                 your Base RPC (recommended)
```

Try one mint yourself before sharing the page: if the price or function doesn't match your contract, the wallet will warn that it would fail.

## Links

- Code: [clicloud-app/starters/mint-page](https://github.com/clicloud-app/starters/tree/main/mint-page)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 from a live deploy on CLI.
