# Telegram bot: demo and tutorial

A Telegram bot that answers with an AI model (CLI's AI models, or your OpenAI key), with your own instructions. Without a model it echoes what you send, so you can check it's running before you add one. It asks Telegram for messages itself, so it needs no webhook or domain.

## Who it's for

- **Shops and communities** that want a helper in Telegram that knows their hours, menu or rules.
- **Builders** who want a bot running around the clock without a server of their own.

## What it looks like

### Launch it from the deploy form

![The deploy form for this template](screenshots/01-deploy-form.png)

### What it answers

![The bot's commands](screenshots/02-commands.png)

## Launch your own

[![Deploy to CLI](https://api.clicloud.app/v1/deploy-button.svg)](https://app.clicloud.app/deploy?template=starter-telegram-bot)

**From the dashboard:** open [Templates](https://app.clicloud.app/templates), pick **Telegram bot** and press **Deploy**, or use the button above. It starts in a new project and gives you a live address when it's up.

**From your AI agent:** with CLI connected to Claude, ChatGPT, Gemini or Cursor (see [Connect your AI agent](../../guides/connect-your-agent)), ask:

> Deploy a Telegram bot on CLI with this token from BotFather: …

**From the terminal:**

```
npm i -g @clicloud-app/cli
cli login
cli template starter-telegram-bot token=123456:ABC…
```

## Settings

```
TELEGRAM_BOT_TOKEN                           from @BotFather (secret)
SYSTEM_PROMPT                                what the bot should do
ALLOWED_USERS                                Telegram user IDs allowed AI replies (optional)
OPENAI_BASE_URL, OPENAI_API_KEY, AI_MODEL    set by CLI's AI models, or your OpenAI key
```

## Links

- Code: [clicloud-app/starters/telegram-bot](https://github.com/clicloud-app/starters/tree/main/telegram-bot)
- [All guides and demos](../..) · [Getting started](../../getting-started) · [Docs](https://clicloud.app/docs) · [Starters guide](https://clicloud.app/docs/starters)

Screenshots taken on 23 December 2026 on the deploy page (a live bot needs your own Telegram token).
