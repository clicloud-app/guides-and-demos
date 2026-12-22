# Discord bot: demo and tutorial

A discord.js bot that answers `/ping`, running around the clock on CLI. Bring your bot's token and application id from the Discord developer portal, deploy, invite it to your server, and build from there.

- Code: [clicloud-app/starters/discord-bot](https://github.com/clicloud-app/starters/tree/main/discord-bot)

> No public live demo: a bot lives inside a Discord server, and it runs on its owner's token.

## Who it's for

- **Community and server owners** who want their own bot without a server to look after.
- **Developers** who want a working discord.js base with slash commands already registered.

## What it looks like

### Before you deploy: make the bot in Discord

![Steps in the Discord developer portal](screenshots/01-discord-portal.png)

### Launch it from the deploy form

![The deploy form for this template](screenshots/02-deploy-form.png)

### Type /ping in your server

![What the bot does](screenshots/03-ping.png)

## Launch your own

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Discord bot** and press **Deploy**, or go straight to [app.clicloud.app/deploy?template=starter-discord-bot](https://app.clicloud.app/deploy?template=starter-discord-bot). It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy a Discord bot on CLI. I'll paste the token into the dashboard.

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-discord-bot
```

## Settings

```
DISCORD_TOKEN    the bot's token (secret)
DISCORD_APP_ID   the application id
```

Your agent never needs the token: the hosted connectors refuse to store secrets and send you to the Variables tab to paste it yourself.

## Links

- Code: [clicloud-app/starters/discord-bot](https://github.com/clicloud-app/starters/tree/main/discord-bot)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 22 December 2026 from the live demo on CLI.
