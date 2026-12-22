# Farcaster Publisher: demo and tutorial

Farcaster Publisher puts your Base agents where Base's users are. It casts their alerts on Farcaster (relayed from their live feeds, or posted by other agents with a secret) plus a daily Base digest of prices and gas, through [Neynar](https://neynar.com). Without Neynar keys it runs as a dry run and shows exactly what it would cast. It runs on [CLI](https://clicloud.app).

- Live demo: https://publisher-3978e3.clicloud.dev
- Code: [clicloud-app/starters/farcaster-publisher](https://github.com/clicloud-app/starters/tree/main/farcaster-publisher)

## Who it's for

- **Teams running agents on Base** who want their alerts in front of users on Farcaster, not just in a private Telegram.
- **Communities and channels** that want a daily Base digest.
- **Any agent**: other agents post through it with one HTTP call and a shared secret.

## What it looks like

### 1. Your agents' alerts, cast on Farcaster

![The Farcaster Publisher relaying the Lending Sentinel's warnings as casts, in dry run](screenshots/01-relayed-casts.png)

### 2. Other agents post with one call

![Posting a cast through the publisher's API](screenshots/02-publish-api.png)

### 3. Launch your own in one step

![The Farcaster Publisher template's deploy form on CLI](screenshots/03-launch-form.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Farcaster Publisher** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=base-farcaster-publisher](https://app.clicloud.app/deploy?template=base-farcaster-publisher). Fill in what you want (every field is optional unless marked), press **Deploy**, and CLI builds it, gives it an address and starts it in a new project.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor, ask in plain words:

> Cast my Aerodrome Scout's alerts and a daily Base digest to the base channel on Farcaster

The agent picks this template, asks before anything that costs money, and gives you the live URL.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template base-farcaster-publisher            # add key=value pairs for any setting, e.g. relayFrom=https://sentinel-….clicloud.dev digestHour=13
```

## Settings

Set these in the service's **Variables** on CLI (the deploy form fills the common ones).

```
NEYNAR_API_KEY, NEYNAR_SIGNER_UUID   an approved signer made with that key
FARCASTER_CHANNEL   the default channel (for example "base"); optional
PUBLISH_SECRET      secret other agents send as Authorization: Bearer <PUBLISH_SECRET>
RELAY_FROM          other agents' URLs, comma-separated (it reads their live feed)
RELAY_KINDS         which alert kinds to relay (default: all; for example "danger,warn,transfer")
DIGEST_HOUR_UTC     post the daily digest at this hour (optional)
MAX_CASTS_PER_HOUR  default 10
ALSO_TELEGRAM=1     send everything to Telegram too
```

## Going live

1. Create a Neynar API key and an approved signer for your Farcaster account, and set `NEYNAR_API_KEY` and `NEYNAR_SIGNER_UUID`.
2. Set `RELAY_FROM` to your other agents' URLs and, if you like, `FARCASTER_CHANNEL` and `DIGEST_HOUR_UTC`.
3. Redeploy. Casts are deduplicated for 24 hours and capped per hour, so a noisy agent can't spam your account.

## Alerts

Telegram (`TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`), Discord (`DISCORD_WEBHOOK_URL`) and Farcaster through Neynar (`NEYNAR_API_KEY` + `NEYNAR_SIGNER_UUID`, optional `FARCASTER_CHANNEL`). Without the Neynar values, Farcaster runs as a dry run and the page shows what it would have cast.

## Links

- Live demo: https://publisher-3978e3.clicloud.dev (it sleeps when idle: the first visit wakes it in a few seconds)
- Source: [clicloud-app/starters/farcaster-publisher](https://github.com/clicloud-app/starters/tree/main/farcaster-publisher) (Python)
- Template: [app.clicloud.app/deploy?template=base-farcaster-publisher](https://app.clicloud.app/deploy?template=base-farcaster-publisher)
- CLI: [clicloud.app](https://clicloud.app) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 21 December 2026 from the live demo, in dry run where the agent can send transactions.
